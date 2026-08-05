# .NET Uygulamasını LGTM Stack'ine Bağlama Rehberi (Faz 3)

Bu rehber, bir ASP.NET Core uygulamasının log, metrik ve trace verilerini bu repo'daki
LGTM stack'ine (Alloy → Loki / Mimir / Tempo) göndermesi için gereken tüm adımları içerir.

## Mimari

```
.NET App ──OTLP──▶ Alloy (4317 gRPC / 4318 HTTP)
                     ├── loglar   ──▶ Loki
                     ├── metrikler ─▶ Mimir
                     └── trace'ler ─▶ Tempo (tail sampling sonrası)
```

Uygulama **sadece Alloy'yi** bilir. Loki/Mimir/Tempo adreslerini bilmesine gerek yok.
PII maskeleme, batching ve tail sampling Alloy tarafında (`alloy-config.alloy`) yapılıyor.

- Uygulama host'ta çalışıyorsa endpoint: `http://localhost:4317` (gRPC) veya `http://localhost:4318` (HTTP)
- Uygulama aynı docker network'ünde (`lgtm-net`) çalışıyorsa: `http://alloy:4317`

---

## 1. NuGet Paketleri

```bash
dotnet add package OpenTelemetry.Extensions.Hosting
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Instrumentation.Http
dotnet add package OpenTelemetry.Instrumentation.Runtime
```

Kullandığın altyapıya göre ek paketler:

| Kullanıyorsan | Paket |
|---|---|
| Entity Framework Core | `OpenTelemetry.Instrumentation.EntityFrameworkCore` |
| Raw ADO.NET / SqlClient | `OpenTelemetry.Instrumentation.SqlClient` |
| StackExchange.Redis | `OpenTelemetry.Instrumentation.StackExchangeRedis` |
| Kafka (Confluent) | `OpenTelemetry.Instrumentation.ConfluentKafka` |
| MassTransit | (dahili destek: `.AddSource("MassTransit")`) |
| gRPC istemci | `OpenTelemetry.Instrumentation.GrpcNetClient` |

> Paket sürümlerini birbirine yakın tut (hepsi 1.x aynı minör civarı).
> `Instrumentation.Runtime` GC, thread pool, heap gibi runtime metriklerini verir — prod için önemli.

---

## 2. Program.cs Kurulumu

```csharp
using OpenTelemetry.Logs;
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

var builder = WebApplication.CreateBuilder(args);

// ---- OpenTelemetry ----
var otel = builder.Services.AddOpenTelemetry();

// Resource: her üç sinyale de eklenen kimlik bilgileri.
// service.name Loki'de label olarak kullanılıyor (alloy-config.alloy), boş bırakma!
otel.ConfigureResource(resource => resource
    .AddService(
        serviceName: "orders-api",                          // kendi servis adın
        serviceVersion: typeof(Program).Assembly.GetName().Version?.ToString() ?? "unknown")
    .AddAttributes(new Dictionary<string, object>
    {
        ["deployment.environment"] = builder.Environment.EnvironmentName.ToLowerInvariant(),
    }));

// ---- Traces ----
otel.WithTracing(tracing => tracing
    .AddAspNetCoreInstrumentation(o =>
    {
        // Health check gibi gürültü yaratan endpoint'leri trace'leme
        o.Filter = ctx => !ctx.Request.Path.StartsWithSegments("/health");
        o.RecordException = true;
    })
    .AddHttpClientInstrumentation()
    // .AddEntityFrameworkCoreInstrumentation(o => o.SetDbStatementForText = true)
    // .AddRedisInstrumentation()
    .AddSource("OrdersApi")); // kendi manuel ActivitySource'un

// ---- Metrics ----
otel.WithMetrics(metrics => metrics
    .AddAspNetCoreInstrumentation()   // http.server.request.duration histogramı (RED)
    .AddHttpClientInstrumentation()
    .AddRuntimeInstrumentation()      // GC, thread pool, heap
    .AddMeter("OrdersApi"));          // kendi manuel Meter'ın

// ---- Tek exporter: OTLP (traces + metrics + logs) ----
otel.UseOtlpExporter();

// ---- Logs ----
builder.Logging.AddOpenTelemetry(logging =>
{
    logging.IncludeFormattedMessage = true;
    logging.IncludeScopes = true;
    logging.ParseStateValues = true;
});

var app = builder.Build();
```

`UseOtlpExporter()` üç sinyali de tek seferde OTLP'ye bağlar; endpoint'i ortam
değişkeninden okur (aşağıda). Kod içinde endpoint hard-code etme.

---

## 3. Ortam Değişkenleri

### Lokal geliştirme (`launchSettings.json` veya terminal)

```json
{
  "profiles": {
    "http": {
      "environmentVariables": {
        "OTEL_EXPORTER_OTLP_ENDPOINT": "http://localhost:4317",
        "OTEL_EXPORTER_OTLP_PROTOCOL": "grpc",
        "OTEL_TRACES_SAMPLER": "parentbased_always_on"
      }
    }
  }
}
```

### Docker Compose ile çalışıyorsa

```yaml
services:
  orders-api:
    image: orders-api:latest
    environment:
      OTEL_EXPORTER_OTLP_ENDPOINT: http://alloy:4317
      OTEL_EXPORTER_OTLP_PROTOCOL: grpc
      OTEL_RESOURCE_ATTRIBUTES: deployment.environment=prod
    networks:
      - lgtm-net

networks:
  lgtm-net:
    external: true
    name: lgm-stack_lgtm-net
```

### Sampling notu

Alloy'de **tail sampling** açık (hatalı ve >500ms trace'ler %100, geri kalan %5).
Bu yüzden uygulamada `parentbased_always_on` (hepsini gönder) kullan; eleme işini Alloy yapsın.
Trafik çok büyürse uygulama tarafında da kısabilirsin:

```
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.25
```

> Uyarı: Uygulamada head sampling yaparsan Alloy'deki tail sampling zaten
> elenmemiş veriyle çalışır; iki kademeli sampling toplam oranı çarpar.

---

## 4. Manuel Enstrümantasyon

### 4.1 Custom Trace (ActivitySource)

```csharp
using System.Diagnostics;

public static class OrdersTelemetry
{
    public const string SourceName = "OrdersApi";
    public static readonly ActivitySource ActivitySource = new(SourceName);
}

// Kritik iş mantığında:
public async Task<Order> ProcessOrderAsync(OrderRequest request)
{
    using var activity = OrdersTelemetry.ActivitySource.StartActivity("ProcessOrder");
    activity?.SetTag("order.id", request.OrderId);
    activity?.SetTag("order.items.count", request.Items.Count);

    try
    {
        var order = await _repository.SaveAsync(request);
        activity?.SetStatus(ActivityStatusCode.Ok);
        return order;
    }
    catch (Exception ex)
    {
        activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
        activity?.AddException(ex);
        throw;
    }
}
```

`ActivityStatusCode.Error` set etmek önemli: Alloy'deki tail sampling "errors"
politikası bu status'e bakarak trace'i %100 saklıyor.

### 4.2 Custom Metrik (Meter)

```csharp
using System.Diagnostics.Metrics;

public class OrdersMetrics
{
    public const string MeterName = "OrdersApi";

    private readonly Counter<long> _ordersCreated;
    private readonly Histogram<double> _orderProcessingDuration;

    public OrdersMetrics(IMeterFactory meterFactory)
    {
        var meter = meterFactory.Create(MeterName);
        _ordersCreated = meter.CreateCounter<long>(
            "orders.created", unit: "{order}", description: "Created orders");
        _orderProcessingDuration = meter.CreateHistogram<double>(
            "orders.processing.duration", unit: "ms", description: "Order processing duration");
    }

    public void OrderCreated(string paymentMethod) =>
        _ordersCreated.Add(1, new KeyValuePair<string, object?>("payment.method", paymentMethod));

    public void RecordProcessingTime(double ms) =>
        _orderProcessingDuration.Record(ms);
}

// DI kaydı:
builder.Services.AddSingleton<OrdersMetrics>();
```

> Metrik etiketlerinde (tag) `user_id`, `order_id` gibi yüksek kardinaliteli
> değerler KULLANMA — Mimir'de seri patlamasına yol açar. `payment.method` gibi
> sınırlı değer kümesi olan etiketler güvenli.

### 4.3 Loglama

`ILogger` kullanmaya devam et; OTel logging provider `trace_id`/`span_id`'yi otomatik ekler:

```csharp
// Structured logging — string interpolation DEĞİL, template kullan:
_logger.LogInformation("Order {OrderId} created with {ItemCount} items",
    order.Id, order.Items.Count);

_logger.LogError(ex, "Payment failed for order {OrderId}", order.Id);
```

Kurallar:
- Prod'da minimum seviye `Information` (gerekirse `Warning`); `Debug`/`Trace` kapalı.
- Şifre, token, kart numarası loglama. (Alloy'de regex tabanlı ikinci bir savunma
  hattı var ama birinci savunma uygulamadır.)
- `appsettings.Production.json` içinde gürültücü kategorileri kıs:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore.Database.Command": "Warning",
      "System.Net.Http.HttpClient": "Warning"
    }
  }
}
```

### Serilog kullanıyorsan

Serilog'dan vazgeçmene gerek yok; OTLP sink'i ekle:

```bash
dotnet add package Serilog.Sinks.OpenTelemetry
```

```csharp
Log.Logger = new LoggerConfiguration()
    .Enrich.FromLogContext()
    .WriteTo.OpenTelemetry(options =>
    {
        options.Endpoint = "http://localhost:4317";
        options.Protocol = OtlpProtocol.Grpc;
        options.ResourceAttributes = new Dictionary<string, object>
        {
            ["service.name"] = "orders-api",
            ["deployment.environment"] = "prod",
        };
    })
    .CreateLogger();
```

---

## 5. Doğrulama Adımları

1. Stack'i başlat: `docker compose up -d` (lgm-stack klasöründe)
2. Uygulamayı `OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317` ile çalıştır
3. Birkaç istek at (birini hata verecek şekilde yapmaya çalış)
4. **Alloy UI** → `http://localhost:12345` → Graph: `otelcol.receiver.otlp` üzerinden
   veri aktığını component sayfalarındaki metriklerden gör
5. **Grafana** → `http://localhost:3000` (admin/admin):
   - **Explore → Tempo**: Search ile `orders-api` servisini seç, trace'leri gör
   - **Explore → Loki**: `{service_name="orders-api"}` sorgusu ile logları gör;
     bir log satırını aç, `TraceID` derived field linkinden Tempo'ya atla
   - **Explore → Mimir**: `http_server_request_duration_seconds_bucket` veya
     `orders_created_total` metriklerini sorgula
6. Trace → Log geçişi: Tempo'da bir trace aç, span üzerinden "Logs for this span" ile Loki'ye geç

Hızlı test (uygulama yazmadan OTLP HTTP ile):

```bash
curl -X POST http://localhost:4318/v1/traces \
  -H 'Content-Type: application/json' \
  -d '{"resourceSpans":[{"resource":{"attributes":[{"key":"service.name","value":{"stringValue":"curl-test"}}]},"scopeSpans":[{"spans":[{"traceId":"5B8EFFF798038103D269B633813FC60C","spanId":"EEE19B7EC3C1B174","name":"test-span","kind":1,"startTimeUnixNano":"'$(date +%s)000000000'","endTimeUnixNano":"'$(date +%s)999000000'"}]}]}]}'
```

---

## 6. Prod Kontrol Listesi

- [ ] `service.name`, `service.version`, `deployment.environment` her ortamda doğru set edildi
- [ ] Health check endpoint'leri trace filtresiyle hariç tutuldu
- [ ] Prod log seviyesi `Information`/`Warning`; EF Core command logları kısıldı
- [ ] Log mesajlarında PII/secret yok (Alloy maskeleme sadece yedek savunma)
- [ ] Metrik etiketlerinde yüksek kardinaliteli değer yok
- [ ] Hata durumlarında `Activity.SetStatus(Error)` çağrılıyor (tail sampling için kritik)
- [ ] Custom metrik/trace isimleri `AddMeter`/`AddSource` ile kayıtlı
- [ ] Uygulamanın OTLP endpoint'i config'den geliyor (hard-code yok)
- [ ] Grafana'da servis için RED dashboard'u oluşturuldu
- [ ] Error rate ve p99 latency alarmları tanımlandı (Faz 4)

## Sık Yapılan Hatalar

| Belirti | Sebep |
|---|---|
| Loglar Loki'de `service_name="unknown_service"` görünüyor | Resource'ta `service.name` set edilmemiş |
| Trace'ler geliyor ama loglarda TraceID yok | `builder.Logging.AddOpenTelemetry(...)` eklenmemiş veya log, request context dışında atılıyor |
| Metrikler Grafana'da görünmüyor | Custom Meter adı `AddMeter(...)` ile kaydedilmemiş; metriklerin default export aralığı 60s — bekle |
| Hatalı trace'ler Tempo'da yok | Exception yutulmuş, `SetStatus(Error)` çağrılmamış → tail sampling %5'lik dilime düşürmüş |
| Hiçbir veri gitmiyor | Endpoint yanlış (container içinden `localhost` değil `alloy` kullanılmalı) |
