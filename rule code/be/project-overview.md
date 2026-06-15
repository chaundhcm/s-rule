# SP-BE — Project Overview (Onboarding Guide)

> Mục đích: tài liệu này giúp AI và developer nắm nhanh kiến trúc backend PetroCloud khi làm việc với các service mẫu:
> - `D:\source\sp-be-svc-dashboard`
> - `D:\source\sp-be-svc-sale`

---

## 1. Tổng quan

Backend hiện tại là hệ thống ASP.NET Core nhiều service, dùng thư viện nội bộ `FW.WAPI.Core` làm nền cho:

- CRUD controller/service generic
- Multi-tenancy theo tenant database
- Repository pattern
- Request/response DTO chuẩn
- Audit log và integration event log
- EventBus/RabbitMQ
- Remote service call giữa các microservice

Hai module chính cần tham khảo:

| Service | Solution | Vai trò chính |
|---------|----------|---------------|
| Dashboard | `SPS.POS.Dashboard.sln` | Giao dịch trụ bơm, automation, ca bán hàng, tồn bồn, payment gateway, dashboard read model |
| Sale | `SPS.POS.Sale.sln` | Hóa đơn, phiếu xuất, đơn hàng nhập/xuất kho, bảng giá, e-invoice provider, sale read/write model |

---

## 2. Tech stack

| Layer | Technology | Version / Ghi chú |
|-------|------------|-------------------|
| Runtime | ASP.NET Core | `netcoreapp2.0` |
| Core library | `FW.WAPI.Core` | Internal DLL |
| ORM | Entity Framework Core | 2.2.x |
| Database provider | PostgreSQL | `Npgsql.EntityFrameworkCore.PostgreSQL` |
| Query hỗ trợ | Dapper | Dùng cho query đặc thù/performance |
| DI / hosting | Microsoft DI + Autofac extension | Theo `Startup.cs` hiện có |
| Event bus | RabbitMQ | `IEventBus`, `EventBusRabbitMQ` |
| Event log | Integration event log table | Dashboard/Sale dùng table riêng |
| Logging | Serilog + `ICoreLogger` + `ILogger<T>` | Tùy module |
| Cache / distributed | Redis | `StackExchange.Redis` |
| Realtime | SignalR | Dashboard có hub/device realtime |
| Mapping | AutoMapper + `Utilities.ConvertObjectToObject` | AutoMapper chỉ dùng khi module đã có |
| Excel | DocumentFormat.OpenXml | Export/template |
| HTTP client | `RemoteService` + `AddHttpClient` | Có `HttpClientDelegatingHandler` |

---

## 3. Solution structure

### 3.1 Dashboard service

```
SPS.POS.MultiTenant/
├── SPS.POS.App/                  # API host
│   ├── Controllers/
│   │   ├── Automation/           # Transaction, pump data, missed data, payment device
│   │   ├── WorkingShift/         # WST manual, WST transaction, product invoice price
│   │   ├── Sale/                 # Transaction query/order/invoice integration, WST transfer
│   │   ├── Inventory/            # Inventory, tank product VCF
│   │   ├── Payment/              # Momo/VETC/PVOIL Easy payment endpoints
│   │   ├── Report/
│   │   └── Config/
│   ├── Attribute/                # Authorization attribute
│   ├── General/
│   ├── Helpers/
│   ├── Templates/
│   ├── Startup.cs
│   └── Program.cs
│
├── SPS.POS.BLL/                  # Business logic
│   ├── Services/
│   │   ├── Automation/
│   │   ├── WorkingShift/
│   │   ├── Transaction/
│   │   ├── Inventory/
│   │   ├── PaymentService/
│   │   ├── Items/
│   │   └── DataMappingServices/
│   ├── IServices/
│   ├── RemoteServices/           # Call sang Sale, Goods, Customer, System...
│   ├── IntegrationEvents/
│   │   ├── Events/
│   │   ├── Handler/
│   │   └── Publisher/
│   ├── Gen/                      # BusinessConst, BusinessEnums, MessageConst, utilities
│   ├── Models/
│   └── MappingProfile/
│
├── SPS.POS.DAL/                  # EF context, entities, DTOs
│   ├── Entities/
│   ├── DTO/
│   └── SPS.POS.DAL.csproj
│
└── SPS.POS.BackgroundTask/       # Hosted services
    ├── Tasks/
    ├── Services/
    ├── Settings/
    └── Startup.cs
```

Dashboard entities thường có hậu tố `Dashboard`, ví dụ:

- `TblTransaction`
- `TblWstManual`
- `TblCompanyDashboard`
- `TblProductDashboard`
- `TblPaymentDashboard`
- `TblIntegrationEventlog`

### 3.2 Sale service

```
SPS.POS.MultiTenant/
├── SPS.POS.App/                  # API host
│   ├── Controllers/
│   │   ├── Sale/
│   │   │   ├── Invoice/
│   │   │   ├── Export/
│   │   │   └── Settings/
│   │   ├── InventoryOrder/
│   │   └── WorkingShift/
│   ├── Attribute/
│   ├── Filter/
│   ├── Configuration/
│   ├── Templates/
│   ├── Startup.cs
│   └── Program.cs
│
├── SPS.POS.BLL/
│   ├── Sale/                     # InvoiceService, ExportFuelService, e-invoice providers
│   ├── Services/
│   │   ├── EInvoice/
│   │   ├── FastService/
│   │   └── InventoryOrder/
│   ├── Service/                  # Remote services: Dashboard, Customer, Goods...
│   ├── System/
│   ├── IntegrationEvents/
│   │   ├── Event/
│   │   └── Handler/
│   └── Gen/
│
├── SPS.POS.DAL/
│   ├── Entities/
│   ├── DTO/
│   ├── Migrations/
│   └── SPS.POS.Sale.DAL.csproj
│
└── SPS.POS.BackgroundTask/
    ├── Tasks/                    # Publish invoice, retry invoice, event cleanup
    ├── Services/
    ├── Settings/
    └── Startup.cs
```

Sale entities thường có hậu tố `Sale` hoặc là entity hóa đơn/phiếu xuất trực tiếp:

- `TblInvoice`
- `TblInvoiceDetail`
- `TblGoodsIssue`
- `TblGoodsIssueDetail`
- `TblCompanySale`
- `TblProductSale`
- `TblPaymentMethodSale`
- `TblInventoryOrder`
- `TblIntegrationEventlog`

---

## 4. Request/response flow

Luồng API phổ biến:

```
FE / service caller
  -> Controller method [HttpPost]
  -> RequestDTO / RequestDTO<T>
  -> ApiBaseController or custom action
  -> BLL service (BaseService/IBaseService/custom interface)
  -> IRepository<SPS_POS_LITEContext, TEntity>
  -> EF Core / Dapper
  -> ResponseDTO
  -> Ok(response)
```

Các class nền hay gặp:

| Class/interface | Vai trò |
|-----------------|---------|
| `RequestDTO` | Payload chuẩn từ FE/service caller, gồm `PostObject`, `Searching`, `PageIndex`, `PageSize`, `SortDTO`, `Fields` |
| `ResponseDTO` | Response chuẩn, gồm `Code`, `Message`, `Data`, `Total` |
| `DataResponseDTO<T>` | Response mở rộng cho vài endpoint cần total amount/group |
| `ApiBaseController<TContext, TEntity>` | CRUD controller generic |
| `BaseService<TContext, TEntity>` | Business service generic |
| `IBaseService<TContext, TEntity>` | Interface service generic |
| `IRepository<TContext, TEntity>` | Repository EF Core |
| `IBaseSession` | Lấy `TenantCode`, `CompanyCode`, thông tin session |
| `ResultCodeTable` | Bảng mã response: `Ok`, `Friendly`, `NullParams`, `HandleRequestFail` |

---

## 5. Controller pattern

Controller CRUD chuẩn kế thừa:

```csharp
[Authorize]
[Audited(true)]
public class MyEntityController : ApiBaseController<SPS_POS_LITEContext, TblMyEntity>
{
    public MyEntityController(
        IMyEntityService baseService,
        IOptions<ResultCodeTable> resultCodeSettings)
        : base(baseService, resultCodeSettings)
    {
    }
}
```

Endpoint đặc thù thường:

```csharp
[HttpPost]
public async Task<IActionResult> MyAction([FromBody] RequestDTO request)
{
    var response = new ResponseDTO();

    try
    {
        var payload = Utilities.ConvertJsonToObject<MyRequestDTO>(request.PostObject.ToString());
        response.Data = await ((IMyEntityService)_baseService).DoSomething(payload);
        response.Code = _resultCode.Ok.Code;
        response.Message = _resultCode.Ok.Message;
        response.Total = 1;
    }
    catch (FriendlyException ex)
    {
        response.Code = _resultCode.Friendly.Code;
        response.Message = ex.Message;
    }
    catch (Exception ex)
    {
        response.Code = _resultCode.HandleRequestFail.Code;
        response.Message = ex.Message;
    }

    return Ok(response);
}
```

Ghi chú quan trọng:

- FE hiện tại thường kỳ vọng HTTP 200 và phân biệt lỗi bằng `ResponseDTO.Code`.
- Chỉ trả `StatusCode(500, ...)` cho endpoint hạ tầng/thiết bị đã có pattern rõ ràng.
- Controller không nên chứa business logic dài; logic dài phải chuyển xuống BLL service.

---

## 6. Service pattern

Service chuẩn:

```csharp
public interface IMyEntityService : IBaseService<SPS_POS_LITEContext, TblMyEntity>
{
    Task<MyResultDTO> DoSomething(MyRequestDTO request);
}

public class MyEntityService : BaseService<SPS_POS_LITEContext, TblMyEntity>, IMyEntityService
{
    public MyEntityService(
        IRepository<SPS_POS_LITEContext, TblMyEntity> repository,
        IOptions<List<TableConfig>> tabletSettings,
        IOptions<DistributedCompany> distributedCompany,
        IBaseSession baseSession,
        IServiceProvider serviceProvider)
        : base(repository, tabletSettings, distributedCompany, baseSession, serviceProvider)
    {
    }
}
```

Các field sẵn từ `BaseService` thường dùng:

- `_repo`: repository chính của entity
- `_session`: session hiện tại
- `_serviceProvider`: resolve service phụ khi cần

Khi query:

```csharp
var data = await _repo.Root
    .Where(x => x.CompanyCode == companyCode
        && x.ModifiedType != ModifiedType.Delete.ToString())
    .AsNoTracking()
    .ToListAsync();
```

---

## 7. Multi-tenancy

Backend chạy theo tenant:

- API dùng `IBaseSession` để lấy `TenantCode`, `CompanyCode`.
- Background task phải lấy danh sách tenant từ `ITenantStore.CacheAllTenantActive()`.
- Trước khi xử lý từng tenant trong background task phải gọi `tenantStore.RegisterTenant(tenantCode)`.
- Event phát qua RabbitMQ thường cần set `TenantCode`.
- Remote service call có thể cần truyền `tenantCode` để gọi đúng tenant.

Không được hardcode tenant/company trừ khi dùng constant có sẵn như `BusinessConst.TENANT_*`, `BusinessConst.COMPANY_CODE_HEAD`, `BusinessConst.COMPANY_CODE_HEAD_FIXED`.

---

## 8. Constants/enums/utilities

Các file cần kiểm tra trước khi thêm giá trị mới:

| Cần gì | Dashboard path | Sale path |
|-------|----------------|-----------|
| Business code/string | `SPS.POS.BLL\Gen\BusinessConst.cs` | `SPS.POS.BLL\Gen\BusinessConst.cs` |
| Business enum | `SPS.POS.BLL\Gen\BusinessEnums.cs` | `SPS.POS.BLL\Gen\BusinessEnums.cs` |
| Raw data/device enum | `RawDataEnums` trong `BusinessEnums.cs` | `RawDataEnums` trong `BusinessEnums.cs` |
| User-facing message | `SPS.POS.BLL\Gen\MessageConst.cs` hoặc `BusinessConst.cs` | `MessageConst` trong `BusinessConst.cs` |
| Common helper | `SPS.POS.BLL\Gen\CustomUtilities.cs` | `SPS.POS.BLL\Gen\CustomUtilities.cs` |
| App settings DTO | `SPS.POS.DAL\DTO\AppSetting\` | `SPS.POS.DAL\DTO\AppSetting\` |

Ví dụ:

```csharp
if (customerTypeCode == BusinessConst.CUSTOMER_TYPE_MEMBER)
{
    // ...
}

if (transaction.Type == ((int)BusinessEnums.TransactionType.DEBT_CARD).ToString())
{
    // ...
}
```

---

## 9. EF Core và dữ liệu

Các quy ước dữ liệu quan trọng:

- Entity dùng PascalCase property, map trong `SPS_POS_LITEContext`.
- Soft delete thường dùng `ModifiedType != ModifiedType.Delete.ToString()`.
- Dữ liệu nghiệp vụ phải lọc theo `CompanyCode` và/hoặc tenant.
- Query read-only nên dùng `AsNoTracking()`.
- Nếu dùng navigation/children, ưu tiên method sẵn của `_baseService` như `GetByCodeIncludeChildrenAsync`, `SearchFieldsAysnc`, `SearchIncludeChildren`.
- Transaction nhiều bước dùng `_repo.DataContext.Database.BeginTransaction()` và chỉ publish event sau `Commit()`.
- Không sửa migration/context/entity generated lớn nếu task không yêu cầu rõ.

---

## 10. Integration event / outbox

Hai service dùng event log riêng:

| Service | Publisher | Event log table |
|---------|-----------|-----------------|
| Dashboard | `IDashboardIntegrationEvent` / `DashboardIntegrationEvent` | `tbl_integration_eventlog_dashboard` |
| Sale | `ISaleIntegrationEvent` / `SaleIntegrationEvent` | `tbl_integration_eventlog_sale` |

Pattern phát event an toàn:

1. Tạo event từ entity/DTO bằng `Utilities.ConvertObjectToObject<TEvent>()`.
2. Set `TenantCode` nếu event đi qua tenant.
3. Lưu event log trong cùng transaction với dữ liệu.
4. `SaveChangesAsync()`.
5. `Commit()`.
6. Publish event sau commit.
7. Nếu publish fail, event log được mark failed để background task retry.

Handler cần idempotent:

```csharp
var integrationLogService = _serviceProvider.GetRequiredService<IIntegrationEventLogService>();
var alreadyExist = await integrationLogService.CheckEventExist(@event.Id.ToString());

if (alreadyExist == null
    || alreadyExist.State == EventState.ProcessFailed.ToString()
    || alreadyExist.State == EventState.Processing.ToString())
{
    if (alreadyExist == null)
    {
        await integrationLogService.SaveEventProcessing(@event);
    }

    try
    {
        // process
    }
    catch
    {
        await integrationLogService.SaveEventProcessFailed(@event);
        throw;
    }
}
```

---

## 11. Remote service

Remote services kế thừa `RemoteService`, đăng ký bằng `AddHttpClient`, cấu hình URL trong `RemoteConfig`.

Ví dụ:

```csharp
public class DashboardService : RemoteService, IDashboardService
{
    private readonly RemoteConfig _remoteConfig;
    private readonly ResultCodeTable _resultCodeTable;

    public DashboardService(
        HttpClient httpClient,
        IConfiguration configuration,
        IOptions<RemoteConfig> remoteConfig,
        IOptions<ResultCodeTable> resultCodeTable)
        : base(httpClient, configuration)
    {
        _remoteConfig = remoteConfig.Value;
        _resultCodeTable = resultCodeTable.Value;
    }
}
```

Khi gọi remote:

- Lấy URL từ `_remoteConfig`, không hardcode URL.
- Đóng gói body theo API đích, thường là `RequestDTO`.
- Check `response.Code == _resultCodeTable.Ok.Code` hoặc `900` theo service hiện có.
- Ném `RemoteServiceException`, `WarningException`, hoặc `FriendlyException` theo ngữ cảnh.
- Không nuốt lỗi remote rồi trả dữ liệu rỗng nếu nghiệp vụ cần biết lỗi.

---

## 12. Background task

Background task kế thừa `Microsoft.Extensions.Hosting.BackgroundService`.

Pattern chung:

- Inject `IServiceProvider` hoặc `IServiceScopeFactory`.
- Dùng `IOptions<TSettings>` cho interval, start/end time, concurrency.
- Respect `CancellationToken`.
- Tạo scope cho mỗi vòng xử lý hoặc mỗi tenant.
- Gọi `ITenantStore.RegisterTenant(tenantCode)` trước khi dùng service theo tenant.
- Log start/finish/duration/error.
- Dùng concurrency limit (`SemaphoreSlim`, chia group tenant) nếu chạy nhiều tenant.

Ví dụ logic tenant:

```csharp
using (var scope = _serviceProvider.CreateScope())
{
    var tenantStore = scope.ServiceProvider.GetRequiredService<ITenantStore>();
    await tenantStore.RegisterTenant(tenantCode);

    var service = scope.ServiceProvider.GetRequiredService<IMyService>();
    await service.ProcessTenant(tenantCode);
}
```

---

## 13. Security / authorization

Các controller chính dùng:

- `[Authorize]`
- `[Audited(true)]`
- `[RoleAuthorization(...)]` hoặc `[RoleAuthorizationAttribute(...)]` cho endpoint cần quyền cụ thể

Không mở endpoint public nếu không có lý do rõ. Với callback từ đối tác thanh toán/hóa đơn, phải giữ pattern xác thực/chữ ký hiện có của provider.

---

## 14. Build / run

Tham khảo lệnh build theo solution:

```powershell
dotnet restore .\SPS.POS.Dashboard.sln
dotnet build .\SPS.POS.Dashboard.sln

dotnet restore .\SPS.POS.Sale.sln
dotnet build .\SPS.POS.Sale.sln
```

Trong môi trường cũ, restore/build có thể phụ thuộc:

- `FW.WAPI.Core.dll`
- NuGet fallback packages cho .NET Core 2.x
- Biến môi trường `DB_CONNECTION_STRING` khi build/run release
- Config trong `appsettings.json`

Nếu không build được do thiếu dependency môi trường, phải báo rõ dependency thiếu, không tự sửa project sang framework/package khác.

---

## 15. Quick reference

| Tác vụ | Nơi cần xem trước |
|-------|-------------------|
| Thêm API CRUD entity | Controller cùng domain + `ApiBaseController` pattern |
| Thêm business logic | BLL service/interface cùng domain |
| Thêm DTO request/response | `SPS.POS.DAL\DTO\[Domain]\` hoặc `SPS.POS.BLL\Models\[Domain]\` theo pattern hiện có |
| Thêm constant | `BusinessConst.cs`, `BusinessEnums.cs`, `MessageConst.cs` |
| Thêm remote call | Remote service hiện có + `RemoteConfig` + `Startup.AddHttpClient` |
| Thêm event publish | `IntegrationEvents\Event(s)\[Domain]\`, publisher, event log |
| Thêm event handler | `IntegrationEvents\Handler\[Domain]\`, DI registration, eventBus.Subscribe |
| Thêm background job | `SPS.POS.BackgroundTask\Tasks`, `Settings`, `Startup.AddHostedService` |
| Query dữ liệu | `IRepository.Root`, `BaseService`, existing service method |
| Xử lý lỗi người dùng | `FriendlyException` + `_resultCode.Friendly.Code` |

