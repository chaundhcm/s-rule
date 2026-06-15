# SP-BE — Rule Code (AI Coding Guide)

> Mục đích: bộ quy tắc bắt buộc cho backend PetroCloud khi AI hoặc developer code trên các service ASP.NET Core hiện tại. Trước khi code phải đọc file này và file overview: `D:\rule code\be\project-overview.md`.

Service tham khảo chính:

- `D:\source\sp-be-svc-dashboard`
- `D:\source\sp-be-svc-sale`

---

## Khi Nào Tự Động Áp Rule BE

AI/developer PHẢI tự động áp bộ rule này khi gặp một trong các dấu hiệu sau:

- Đang mở hoặc code trong source có tên/path chứa `sp-be`, ví dụ `D:\source\sp-be-svc-*`.
- Task nói rõ là làm BE/backend/API/service/background task.
- Project là ASP.NET Core dùng `SPS.POS.*`, `FW.WAPI.Core`, `RequestDTO`, `ResponseDTO`, `ApiBaseController`, `BaseService`.
- Module đang sửa không thuộc Dashboard/Sale nhưng vẫn là backend PetroCloud.

Khi trigger rule BE, trước khi code PHẢI đọc:

- `D:\rule code\be\rule-code.md`
- `D:\rule code\be\project-overview.md`

Nếu service/module hiện tại không nằm trong 2 service mẫu, vẫn phải tuân thủ rule BE và tham khảo module tương tự nhất trong Dashboard/Sale.

Nếu dùng Google Antigravity, PHẢI cấu hình `.agents/` trong repo theo hướng dẫn:

- `D:\rule code\be\antigravity-setup.md`

Khi Antigravity mở workspace có path chứa `sp-be`, hoặc project có `SPS.POS.*` / `FW.WAPI.Core`, agent phải tự xem đây là backend PetroCloud và đọc 2 file rule ở trên trước khi code.

Nếu dùng Codex, PHẢI cấu hình `AGENTS.md` trong repo hoặc global `~\.codex\AGENTS.md` theo hướng dẫn:

- `D:\rule code\be\codex-setup.md`

Khi Codex mở workspace có path chứa `sp-be`, hoặc project có `SPS.POS.*` / `FW.WAPI.Core`, agent phải tự xem đây là backend PetroCloud và đọc 2 file rule ở trên trước khi code.

---

## RULE 0: Đảm Bảo Code Cũ Vẫn Hoạt Động Khi Thay Đổi

> Đây là rule quan trọng nhất. Được sửa/refactor code cũ, nhưng không được làm hỏng behavior cũ, contract cũ, dữ liệu cũ, hoặc event flow cũ.

### 0.1 Trước khi sửa phải kiểm tra

- [ ] Method/controller/service đang được gọi từ đâu: FE, service khác, background task, event handler, thiết bị, đối tác thanh toán/hóa đơn.
- [ ] Contract input/output có đang được FE dùng qua `APIUrl` không.
- [ ] Response có dùng `ResponseDTO.Code`, `Data`, `Total`, `Message` theo format cũ không.
- [ ] Có event publish/subscribe nào phụ thuộc entity/DTO này không.
- [ ] Có remote service nào gọi endpoint này không.
- [ ] Có filter `CompanyCode`, `TenantCode`, `ModifiedType != Delete` nào không được bỏ sót không.
- [ ] Có background task hoặc retry job đang dùng cùng service không.
- [ ] Có dữ liệu hóa đơn/giao dịch/ca bán hàng đã phát hành hoặc đã chốt không được sửa tùy tiện không.

### 0.2 Khi đổi behavior cũ

```csharp
// ĐÚNG: mở rộng bằng optional parameter, giữ behavior cũ khi không truyền option
public async Task<TblInvoice> GetInvoice(string code, string companyCode, bool includePartnerStatus = false)
{
    var invoice = await GetInvoiceBase(code, companyCode);
    if (includePartnerStatus)
    {
        await FillPartnerStatus(invoice);
    }

    return invoice;
}

// SAI: đổi ý nghĩa return cũ khiến controller/FE/event handler đang dùng bị lệch
public async Task<TblInvoice> GetInvoice(string code, string companyCode)
{
    // Trước đây trả null khi không có, giờ throw exception mà không kiểm tra caller
    throw new FriendlyException("Không tìm thấy hóa đơn");
}
```

### 0.3 Checklist sau khi code

- [ ] Logic mới chạy đúng yêu cầu.
- [ ] Endpoint cũ liên quan vẫn trả đúng format.
- [ ] Build service liên quan thành công hoặc nêu rõ dependency môi trường bị thiếu.
- [ ] Không đổi package/framework/project reference nếu task không yêu cầu.
- [ ] Không làm mất event publish, event log, retry flow.
- [ ] Không bỏ authorization/audit hiện có.
- [ ] Không thêm hardcode code nghiệp vụ, URL, tenant, company.

---

## RULE 1: Bám Đúng Kiến Trúc Hiện Tại

Backend này dùng kiến trúc nội bộ `FW.WAPI.Core`, không tự chuyển sang Clean Architecture/CQRS/Minimal API/EF Core mới.

### 1.1 Layer đúng trách nhiệm

| Layer | Được làm | Không được làm |
|-------|----------|----------------|
| `SPS.POS.App` | Controller, filter, startup, API contract | Business logic dài, query phức tạp, event orchestration lớn |
| `SPS.POS.BLL` | Business service, remote service, integration event, helper nghiệp vụ | Entity EF generated, migration tùy tiện |
| `SPS.POS.DAL` | Entity, DTO, DbContext, migrations/scripts | Logic nghiệp vụ gọi remote/event |
| `SPS.POS.BackgroundTask` | Hosted service, scheduled/retry job | Controller/API logic |

### 1.2 Không thay pattern nền

- Controller CRUD kế thừa `ApiBaseController<SPS_POS_LITEContext, TEntity>`.
- Service CRUD kế thừa `BaseService<SPS_POS_LITEContext, TEntity>`.
- Query dùng `IRepository<SPS_POS_LITEContext, TEntity>` hoặc method của `BaseService`.
- Request/response dùng `RequestDTO`, `RequestDTO<T>`, `ResponseDTO`.
- Multi-tenancy dùng `IBaseSession`, `ITenantStore`, config trong `AddCoreService`.

---

## RULE 2: Constants & Enums — Không Hardcode Code Nghiệp Vụ

### 2.1 Luôn kiểm tra file có sẵn trước

Dashboard:

- `SPS.POS.BLL\Gen\BusinessConst.cs`
- `SPS.POS.BLL\Gen\BusinessEnums.cs`
- `SPS.POS.BLL\Gen\MessageConst.cs`
- `SPS.POS.BLL\Gen\CustomUtilities.cs`

Sale:

- `SPS.POS.BLL\Gen\BusinessConst.cs`
- `SPS.POS.BLL\Gen\BusinessEnums.cs`
- `MessageConst` trong `BusinessConst.cs`
- `SPS.POS.BLL\Gen\CustomUtilities.cs`

```csharp
// SAI
if (customerTypeCode == "LKH.0001") { ... }
if (paymentMethod == "PTTT.0000") { ... }
throw new FriendlyException("Không tìm thấy giao dịch. Vui lòng làm mới dữ liệu");

// ĐÚNG
if (customerTypeCode == BusinessConst.CUSTOMER_TYPE_MEMBER) { ... }
if (paymentMethod == BusinessConst.PAYMENT_METHOD_CASH) { ... }
throw new FriendlyException(MessageConst.TRANSACTION_NOT_FOUND);
```

### 2.2 Khi nào thêm constant mới

- Chỉ thêm khi chưa có constant/enum tương đương.
- Thêm vào file `BusinessConst`, `BusinessEnums`, hoặc `MessageConst` đúng service.
- Đặt tên rõ domain: `PAYMENT_METHOD_*`, `SETTING_*`, `EXPORT_TYPE_*`, `TENANT_*`, `MESSAGE_*`.
- Nếu cùng constant cần dùng ở Dashboard và Sale, kiểm tra cả hai service, không tự giả định tên giống nhau.

---

## RULE 3: Controller — ResponseDTO Là Contract Chính

### 3.1 Controller CRUD chuẩn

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

### 3.2 Endpoint custom chuẩn

```csharp
[HttpPost]
public async Task<IActionResult> MyAction([FromBody] RequestDTO request)
{
    var response = new ResponseDTO();

    if (request == null || request.PostObject == null)
    {
        response.Code = _resultCode.NullParams.Code;
        response.Message = _resultCode.NullParams.Message;
        return Ok(response);
    }

    try
    {
        var payload = Utilities.ConvertJsonToObject<MyRequestDTO>(request.PostObject.ToString());

        response.Data = await ((IMyEntityService)_baseService).MyAction(payload);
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

### 3.3 Quy tắc bắt buộc

- API cho FE/service nội bộ mặc định trả `Ok(response)`, không đổi sang `BadRequest()`/`ProblemDetails` nếu endpoint cũ đang theo `ResponseDTO`.
- Thành công phải set `response.Code = _resultCode.Ok.Code`.
- Lỗi nghiệp vụ có thể cho user đọc phải dùng `FriendlyException` và `_resultCode.Friendly.Code`.
- Null input dùng `_resultCode.NullParams`.
- Không để controller parse quá nhiều, tính toán quá nhiều, hoặc query dài nhiều bảng; chuyển xuống service.
- Không đổi tên action public nếu FE/APIUrl đang gọi.
- Không xóa `[Authorize]`, `[Audited(true)]`, `[RoleAuthorization]` nếu đang có.

---

## RULE 4: RequestDTO, DTO Và Contract

### 4.1 Giữ contract cũ

Nhiều endpoint hiện dùng:

```csharp
string companyCode = request.PostObject.CompanyCode.ToString();
DateTime beginTime = request.PostObject.BeginTime.Value;
var invoice = Utilities.ConvertJsonToObject<TblInvoice>(request.PostObject.ToString());
```

Khi sửa endpoint cũ, giữ format payload cũ trừ khi task yêu cầu migration contract.

### 4.2 Với API mới

- Nếu payload phức tạp, tạo DTO rõ ràng trong `DAL\DTO\[Domain]\` hoặc `BLL\Models\[Domain]\` theo pattern folder hiện có.
- Có thể dùng `RequestDTO<T>` nếu controller/service cùng domain đã dùng và FE/API caller support.
- Không dùng `dynamic` mới nếu DTO rõ ràng hơn và không phá pattern xung quanh.

```csharp
public class UpdateInvoiceVatRequestDTO
{
    public string CompanyCode { get; set; }
    public List<string> InvoiceCodes { get; set; }
    public decimal VatRate { get; set; }
}
```

### 4.3 Không đổi property casing

- Entity/DTO C# dùng PascalCase.
- FE cũ đang gửi PascalCase trong `PostObject`; không đổi sang camelCase tùy tiện.
- Không rename property DTO/entity nếu chưa kiểm tra FE, remote service, event, Excel export.

### 4.4 Search, SearchDTO và response paging

Các API dạng search phải tuân thủ contract search hiện có. Không tự chế format filter mới nếu API đã là `Search`, `SearchIncludeChildren`, `SearchFieldsAysnc`, hoặc endpoint danh sách có `request.Searching`.

Quy tắc bắt buộc:

- Filter/search dùng `List<SearchDTO>` từ `request.Searching`.
- Điều kiện server tự thêm cũng phải append bằng `SearchDTO`, không lọc bằng property tùy biến ngoài contract trừ khi endpoint cũ đã dùng `PostObject` như vậy.
- `SearchField` phải là property PascalCase đúng entity/DTO đang search.
- `SearchCondition` phải dùng enum `SearchCondition`, không hardcode toán tử bằng string.
- Search có paging phải dùng `request.PageIndex`, `request.PageSize`, `request.SortDTO`.
- Search không paging thì không tự cắt trang; trả toàn bộ list đã filter theo contract endpoint đó.
- API có paging phải trả `response.Data` là dữ liệu của trang hiện tại và `response.Total` là tổng số bản ghi match toàn bộ filter, không phải `Data.Count()` của trang.
- API không paging nên trả `response.Data` là toàn bộ list đã filter và `response.Total = data.Count`.
- Không trộn lẫn: endpoint paging không được trả all data; endpoint không paging không được âm thầm paging.

```csharp
// ĐÚNG: thêm điều kiện vào request.Searching bằng SearchDTO
var searching = request.Searching ?? new List<SearchDTO>();
searching.Add(new SearchDTO
{
    SearchField = "CompanyCode",
    SearchCondition = SearchCondition.Equal,
    SearchValue = companyCode
});

searching.Add(new SearchDTO
{
    SearchField = "InvoiceDate",
    SearchCondition = SearchCondition.GreaterThanEqual,
    SearchValue = beginDate
});
```

```csharp
// ĐÚNG: search có paging
var result = await ((IInvoiceService)_baseService).SearchInvoices(
    request.Searching,
    request.PageSize,
    request.PageIndex,
    request.SortDTO,
    companyCode);

response.Code = _resultCode.Ok.Code;
response.Message = _resultCode.Ok.Message;
response.Data = result;
response.Total = result != null
    ? (result.FirstOrDefault(x => x.TotalRow > 0)?.TotalRow ?? result.Count())
    : 0;
```

```csharp
// ĐÚNG: search không paging
var data = await _repo.GetManyAsync(x => x.CompanyCode == companyCode
    && x.ModifiedType != ModifiedType.Delete.ToString(), null, true);

var list = data?.ToList() ?? new List<TblMyEntity>();
response.Code = _resultCode.Ok.Code;
response.Message = _resultCode.Ok.Message;
response.Data = list;
response.Total = list.Count;
```

```csharp
// SAI: API tên Search nhưng tự lấy filter riêng, bỏ qua request.Searching
var status = request.PostObject.Status.ToString();
var data = await _repo.Root.Where(x => x.Status == status).ToListAsync();

// SAI: endpoint paging nhưng trả Total bằng số dòng của page
response.Data = pageData;
response.Total = pageData.Count;
```

---

## RULE 5: Service & DI

### 5.1 Service chuẩn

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

### 5.2 Đăng ký DI

Khi thêm service mới:

```csharp
services.AddScoped<IMyEntityService, MyEntityService>();
```

Nếu là remote service:

```csharp
services.AddHttpClient<IMyRemoteService, MyRemoteService>(o =>
{
    o.BaseAddress = new Uri(Configuration.GetSection("RemoteConfig:MyService:BaseUrl").Value);
}).AddHttpMessageHandler<HttpClientDelegatingHandler>();
```

### 5.3 Quy tắc

- Inject dependency chính qua constructor.
- Chỉ dùng `_serviceProvider.GetRequiredService<T>()` khi pattern hiện có cần resolve theo runtime/circular/domain rộng.
- Không tạo `new Service()` thủ công.
- Không tạo `new HttpClient()` thủ công trong service.
- Không đặt business logic trong controller nếu service/interface đã tồn tại.
- Nếu thêm method vào service custom, thêm vào interface tương ứng.

---

## RULE 6: Repository / EF Core Query

### 6.1 Luôn lọc đúng tenant/company và soft delete

```csharp
var invoices = await _repo.Root
    .Where(x => x.CompanyCode == companyCode
        && x.ModifiedType != ModifiedType.Delete.ToString())
    .AsNoTracking()
    .ToListAsync();
```

Checklist query:

- [ ] Có `CompanyCode` hoặc danh sách company đúng data level chưa.
- [ ] Có `ModifiedType != ModifiedType.Delete.ToString()` nếu entity dùng soft delete chưa.
- [ ] Query read-only có `AsNoTracking()` chưa.
- [ ] Có paging/limit cho danh sách lớn chưa.
- [ ] Có tránh `ToList()` quá sớm trước khi filter/sort/paging chưa.
- [ ] Có tránh N+1 query trong vòng lặp chưa.

### 6.2 Ưu tiên method có sẵn của core

Mặc định phải ưu tiên method sẵn của `FW.WAPI.Core` qua `_repo`, `_baseService`, hoặc `IBaseService` nếu không ảnh hưởng performance và vẫn đáp ứng đúng filter/data level.

Ưu tiên `_repo` khi thao tác entity trực tiếp:

- `_repo.GetAsync(...)`
- `_repo.GetManyAsync(...)`
- `_repo.InsertAsync(...)`
- `_repo.InsertRangeAsync(...)`
- `_repo.Update(...)`
- `_repo.Delete(...)`
- `_repo.SaveChangesAsync()`

Ưu tiên `_baseService`/`BaseService` khi thao tác theo contract CRUD/search:

- `GetByCodeAsync`
- `GetByCodeIncludeChildrenAsync`
- `GetByCodeIncludeChildrenFieldAsync`
- `SearchFieldsAysnc`
- `SearchIncludeChildren`
- `Insert`, `Update`, `Delete` của base service khi không cần custom cascade/event

Chỉ tự query `_repo.Root`/LINQ hoặc dùng Dapper khi có lý do rõ:

- Cần projection field để giảm payload.
- Cần aggregate/group/sum phức tạp.
- Cần join nhiều bảng hoặc xử lý paging/sort đặc thù.
- Cần `AsNoTracking()`/include/filter chi tiết mà method core không hỗ trợ tốt.
- Query core gây N+1 hoặc load quá nhiều dữ liệu.

```csharp
// ĐÚNG: dùng core method cho case đơn giản
var invoice = await _repo.GetAsync(x => x.Code == code
    && x.CompanyCode == companyCode
    && x.ModifiedType != ModifiedType.Delete.ToString(), true);

// ĐÚNG: tự query khi cần projection/performance
var invoiceSummary = await _repo.Root
    .Where(x => invoiceCodes.Contains(x.Code)
        && x.CompanyCode == companyCode
        && x.ModifiedType != ModifiedType.Delete.ToString())
    .AsNoTracking()
    .Select(x => new InvoiceSummaryDTO
    {
        Code = x.Code,
        TotalAmount = x.TotalAmount,
        Status = x.Status
    })
    .ToListAsync();
```

### 6.3 Không sửa generated context/entity tùy tiện

- `SPS_POS_LITEContext.cs` rất lớn và thường generated.
- Chỉ sửa entity/context/migration khi task liên quan schema rõ ràng.
- Không đổi nullable/type property nếu chưa kiểm tra database, DTO, FE, event.

---

## RULE 7: Transaction Và SaveChanges

### 7.1 Khi cần transaction

Dùng transaction khi:

- Insert/update nhiều bảng liên quan.
- Vừa lưu dữ liệu vừa lưu integration event log.
- Update trạng thái hóa đơn/giao dịch/ca bán hàng và child details.
- Logic không được partial success.

```csharp
using (var scope = _repo.DataContext.Database.BeginTransaction())
{
    // update entity
    await _repo.SaveChangesAsync();

    // save event log in same transaction if needed
    await integrationEvent.SaveEventAsync(evt, scope);

    scope.Commit();
}
```

### 7.2 Publish event sau commit

```csharp
using (var scope = _repo.DataContext.Database.BeginTransaction())
{
    await _repo.InsertAsync(entity);
    await integrationEvent.InsertIntegrationEventLog(evt);
    await _repo.SaveChangesAsync();
    scope.Commit();
}

await integrationEvent.PublishThroughEventBusAsync(evt);
```

Không publish event trước khi commit dữ liệu chính.

### 7.3 Lỗi trong transaction

- Catch lỗi ở tầng controller để trả `ResponseDTO`.
- Trong service, nếu catch để mark event failed hoặc rollback thì phải `throw;`, không `throw ex;`.
- Không swallow exception rồi return success.

---

## RULE 8: Integration Event / RabbitMQ

### 8.1 Khi thêm event mới

Phải đủ các phần:

- Event class trong `IntegrationEvents\Event(s)\[Domain]\`.
- Handler trong `IntegrationEvents\Handler\[Domain]\`.
- DI registration trong `Startup.cs` của App và/hoặc BackgroundTask nếu handler chạy ở đó.
- `eventBus.Subscribe<TEvent, THandler>()` trong `ConfigureEventBus`/`Configure`.
- Publisher service đúng module:
  - Dashboard: `IDashboardIntegrationEvent`
  - Sale: `ISaleIntegrationEvent`
- Event log save/publish đúng flow.

### 8.2 Handler phải idempotent

```csharp
public async Task Handle(MyIntegrationEvent @event)
{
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
}
```

### 8.3 Không làm mất retry

- Không xóa event log khi publish fail.
- Không mark completed trước khi xử lý xong.
- Không publish duplicate nếu event đã processed.
- Không đổi queue/exchange/routing key nếu chưa kiểm tra consumer.

---

## RULE 9: Remote Service

### 9.1 Không hardcode URL

URL service phải nằm trong `RemoteConfig`/`appsettings.json`.

```csharp
var url = _remoteConfig.DashboardService.BaseUrl + _remoteConfig.DashboardService.GetWstManualByCode;
```

Không viết:

```csharp
var url = "http://dashboard/api/WstManual/GetByCodeIncludeChildren";
```

### 9.2 Check response code

```csharp
var response = await Post(url, request);
if (response != null && response.Code == _resultCodeTable.Ok.Code)
{
    return response.Data;
}

throw new WarningException("Get data from remote service failed");
```

### 9.3 Quy tắc

- Dùng `RemoteService` + `AddHttpClient`.
- Dùng `HttpClientDelegatingHandler` để giữ auth/tenant headers.
- Truyền `tenantCode` khi remote method support và cần cross-tenant.
- Không trả default value nếu remote fail mà nghiệp vụ cần fail rõ.
- Không đổi path remote config đang được service khác dùng.

---

## RULE 10: Multi-tenancy

### 10.1 API/service

```csharp
private readonly IBaseSession _baseSession;
private readonly string _companyCode;

public MyController(IBaseSession baseSession)
{
    _baseSession = baseSession;
    _companyCode = baseSession.CompanyCode;
}
```

Nếu request có `CompanyCode`, phải xác định rõ:

- Dùng company trong request khi nghiệp vụ cho phép.
- Fallback `_baseSession.CompanyCode` khi request không truyền.
- Không để user tùy ý truy cập company khác nếu endpoint có rủi ro.

### 10.2 Background task

```csharp
using (var scope = _serviceProvider.CreateScope())
{
    var tenantStore = scope.ServiceProvider.GetRequiredService<ITenantStore>();
    await tenantStore.RegisterTenant(tenantCode);

    var service = scope.ServiceProvider.GetRequiredService<IMyService>();
    await service.ProcessTenant(tenantCode);
}
```

### 10.3 Không hardcode tenant

- Tenant special-case phải dùng constant trong `BusinessConst`.
- Nếu thêm tenant group cho invoice task, kiểm tra pattern group hiện có.
- Không hardcode connection string trong code.

---

## RULE 11: Authorization, Audit, Security

### 11.1 Controller security

API nội bộ/FE mặc định:

```csharp
[Authorize]
[Audited(true)]
public class MyController : ApiBaseController<SPS_POS_LITEContext, TblEntity>
{
}
```

Endpoint cần quyền:

```csharp
[RoleAuthorizationAttribute("Sale.EInvoice", "View")]
[HttpPost]
public async Task<IActionResult> GetData([FromBody] RequestDTO request)
{
}
```

### 11.2 Không bỏ quyền

- Không xóa `[Authorize]`, `[Audited(true)]`, `[RoleAuthorization]`.
- Nếu tạo endpoint mới cho FE, phải hỏi/kiểm tra function code tương ứng hoặc bám endpoint cùng module.
- Callback đối tác payment/e-invoice phải giữ verify signature/token/idempotency theo provider.
- Không log secret/password/token/plain private key.

---

## RULE 12: Exception & Message

### 12.1 Phân loại lỗi

| Loại lỗi | Cách xử lý |
|----------|------------|
| Lỗi nghiệp vụ user hiểu được | `throw new FriendlyException(MessageConst...)` |
| Lỗi remote service | `RemoteServiceException` hoặc `WarningException` theo pattern file |
| Lỗi unexpected | để controller catch `Exception` và trả `_resultCode.HandleRequestFail` |
| Null/missing input | `_resultCode.NullParams` |

### 12.2 Controller catch chuẩn

```csharp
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
```

### 12.3 Không dùng `throw ex`

```csharp
// SAI
catch (Exception ex)
{
    throw ex;
}

// ĐÚNG
catch
{
    throw;
}
```

---

## RULE 13: Logging

### 13.1 Dùng logger hiện có

- Dùng `ILogger<T>` cho service/background task đã inject logger.
- Dùng `ICoreLogger` khi module hiện có dùng core logger.
- Log đủ context: task name, tenant, company, code/id, duration, exception.

```csharp
_logger.LogError(ex, "Publish invoice failed. Tenant: {TenantCode}, Invoice: {InvoiceCode}", tenantCode, invoiceCode);
```

### 13.2 Không log dữ liệu nhạy cảm

Không log:

- Password e-invoice/payment.
- Token/JWT/API key.
- Private key/signature secret.
- Full card/security code nếu không có masking.

---

## RULE 14: Async & Performance

### 14.1 Async all the way

- Không dùng `.Result`, `.Wait()` trong API/service async.
- Không dùng `Task.Run` trong controller để né async.
- Background task phải respect `CancellationToken`.
- Delay trong background task dùng `Task.Delay(interval, stoppingToken)`.

### 14.2 Query performance

- Có paging cho danh sách lớn.
- Dùng `Select` field cần thiết nếu response không cần full entity.
- Dùng `Contains` với list đã chuẩn hóa để query nhiều code.
- Tránh gọi remote service trong vòng lặp nếu có thể batch.
- Với query cực lớn/aggregate đặc thù, có thể dùng Dapper nếu module đã có pattern.

---

## RULE 15: Background Task

### 15.1 Template chuẩn

```csharp
public class MyTask : Microsoft.Extensions.Hosting.BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<MyTask> _logger;
    private readonly MyTaskSettings _settings;

    public MyTask(
        IServiceScopeFactory scopeFactory,
        ILogger<MyTask> logger,
        IOptions<MyTaskSettings> settings)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;
        _settings = settings.Value;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                using (var scope = _scopeFactory.CreateScope())
                {
                    var tenantStore = scope.ServiceProvider.GetRequiredService<ITenantStore>();
                    var tenants = await tenantStore.CacheAllTenantActive();
                    // process tenants
                }
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "MyTask failed");
            }

            await Task.Delay(TimeSpan.FromSeconds(_settings.IntervalSeconds), stoppingToken);
        }
    }
}
```

### 15.2 Khi thêm task

- Thêm settings class trong `Settings`.
- Thêm section trong `appsettings.json`.
- Register `services.Configure<MyTaskSettings>(...)`.
- Register `services.AddHostedService<MyTask>()`.
- Nếu chạy theo tenant, gọi `ITenantStore.RegisterTenant`.
- Nếu task retry event, không tự xóa event log.

---

## RULE 16: File & Naming Convention

### 16.1 Controller

```
SPS.POS.App\Controllers\[Domain]\MyEntityController.cs
```

```csharp
namespace SPS.POS.App.Controllers.Domain
{
    public class MyEntityController : ApiBaseController<SPS_POS_LITEContext, TblMyEntity>
    {
    }
}
```

Sale service namespace có tiền tố `SPS.POS.Sale.*`, Dashboard service thường là `SPS.POS.*`.

### 16.2 Service

```
SPS.POS.BLL\Services\[Domain]\MyEntityService.cs
SPS.POS.BLL\IServices\[Domain]\IMyEntityService.cs
```

Hoặc nếu domain hiện gom interface trong cùng file service thì giữ pattern đó.

### 16.3 DTO/model

```
SPS.POS.DAL\DTO\[Domain]\MyRequestDTO.cs
SPS.POS.DAL\DTO\[Domain]\MyResponseDTO.cs
SPS.POS.BLL\Models\[Domain]\MyBusinessModel.cs
```

Quy tắc:

- Class/interface: PascalCase.
- Private field: `_camelCase`.
- Async method: hậu tố `Async` nếu file/domain hiện đang dùng.
- Interface: `I...Service`.
- Entity: giữ prefix `Tbl...`.

---

## RULE 17: Mapping & Serialization

### 17.1 Dùng helper hiện có

```csharp
var entity = Utilities.ConvertJsonToObject<TblInvoice>(request.PostObject.ToString());
var evt = Utilities.ConvertObjectToObject<InsertInvoiceIntegrationEvent>(entity);
var json = JsonUtilities.ConvertObjectToJson(payload);
```

### 17.2 AutoMapper

Chỉ dùng AutoMapper nếu service/profile hiện có pattern rõ. Nếu chưa có profile, không thêm AutoMapper chỉ để map vài property đơn giản.

### 17.3 Không tự serialize tùy tiện

- Không dùng `ToString()` trên object để tạo JSON trừ pattern `request.PostObject.ToString()`.
- Không đổi JSON field name của partner payment/e-invoice.
- Không serialize entity EF có navigation lớn nếu response chỉ cần DTO.

---

## RULE 18: High-risk Domains

### 18.1 Invoice / E-invoice (Sale)

Khi sửa `InvoiceController`, `InvoiceService`, hoặc provider như Hilo/Misa/Vnpt/Viettel/Fast:

- Không đổi trạng thái hóa đơn nếu chưa kiểm tra `BusinessEnums.EInvoiceStatus`, `InvoiceStatusText`, partner response.
- Không publish invoice event trước commit.
- Không bỏ log request/response cần cho tra soát, nhưng phải mask secret.
- Không gom nhiều provider vào một nhánh xử lý làm mất behavior riêng.
- Không tự retry phát hành hóa đơn trong API nếu background task đang chịu trách nhiệm retry.

### 18.2 Transaction / Automation (Dashboard)

Khi sửa `TransactionService`, raw data, device command:

- Dùng `BusinessConst.RAWDATA_*`, `RawDataEnums`, `DeviceCommandKey`.
- Không đổi frame length, command code, order no wraparound nếu không có test/thông số thiết bị.
- Không bỏ xử lý `NpgsqlException`, `TimeoutException` ở endpoint thiết bị nếu endpoint đang trả HTTP 500 cho thiết bị.
- Không sửa trạng thái giao dịch đã khóa/đã xuất hóa đơn nếu chưa kiểm tra lock/state.

### 18.3 Working shift / WST

Khi sửa WST:

- Kiểm tra `BusinessEnums.WstStatus`.
- Không cho end time vượt `DateTime.Now` nếu flow cũ đang clamp.
- Không làm mất cascade update child nozzles/employees/revenues.
- Không sửa ca đã audit/closed/final closed nếu nghiệp vụ không cho phép.

### 18.4 Payment gateway

Khi sửa Momo/VETC/PVOIL Easy:

- Verify signature/extraData/status mapping.
- Callback phải idempotent.
- Không trả response format khác spec đối tác.
- Không log token/signature/password.

---

## RULE 19: Cleanup Trước Khi Bàn Giao

- [ ] Xóa import không dùng.
- [ ] Xóa code debug, `Console.WriteLine`, comment TODO tạm nếu không còn việc thật.
- [ ] Không để method public không được gọi nếu không phải API/interface.
- [ ] Không để endpoint test/simulate public trong controller thật.
- [ ] Không duplicate constant/message.
- [ ] Không thêm package NuGet khi chưa cần.
- [ ] Không format lại file lớn không liên quan.
- [ ] Không sửa `.csproj`, `Startup.cs`, `appsettings.json` ngoài phạm vi task.

---

## RULE 20: Build & Verification

### 20.1 Lệnh build

Dashboard:

```powershell
cd D:\source\sp-be-svc-dashboard\SPS.POS.MultiTenant
dotnet restore .\SPS.POS.Dashboard.sln
dotnet build .\SPS.POS.Dashboard.sln
```

Sale:

```powershell
cd D:\source\sp-be-svc-sale\SPS.POS.MultiTenant
dotnet restore .\SPS.POS.Sale.sln
dotnet build .\SPS.POS.Sale.sln
```

### 20.2 Nếu build fail do môi trường

Báo rõ:

- Thiếu `FW.WAPI.Core.dll`.
- Thiếu .NET Core SDK/package cũ.
- Không truy cập được network share chứa DLL.
- Missing appsettings/env var.

Không tự nâng framework/package để build qua lỗi môi trường.

---

## RULE 21: Code Templates

### 21.1 Controller custom endpoint

```csharp
using FW.WAPI.Core.Attribute;
using FW.WAPI.Core.BaseController;
using FW.WAPI.Core.DAL.DTO;
using FW.WAPI.Core.DAL.Model.Configuration;
using FW.WAPI.Core.ExceptionHandling;
using FW.WAPI.Core.General;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Options;
using SPS.POS.DAL.Entities;
using System;
using System.Threading.Tasks;

namespace SPS.POS.App.Controllers.MyDomain
{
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

        [HttpPost]
        public async Task<IActionResult> MyAction([FromBody] RequestDTO request)
        {
            var response = new ResponseDTO();

            if (request == null || request.PostObject == null)
            {
                response.Code = _resultCode.NullParams.Code;
                response.Message = _resultCode.NullParams.Message;
                return Ok(response);
            }

            try
            {
                var payload = Utilities.ConvertJsonToObject<MyRequestDTO>(request.PostObject.ToString());
                response.Data = await ((IMyEntityService)_baseService).MyAction(payload);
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
    }
}
```

### 21.2 Service

```csharp
using FW.WAPI.Core.DAL.Model.Configuration;
using FW.WAPI.Core.ExceptionHandling;
using FW.WAPI.Core.General;
using FW.WAPI.Core.Repository;
using FW.WAPI.Core.Runtime.Session;
using FW.WAPI.Core.Service;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Options;
using SPS.POS.BLL.Gen;
using SPS.POS.DAL.Entities;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using static FW.WAPI.Core.General.EnumTypes;

namespace SPS.POS.BLL.Services.MyDomain
{
    public interface IMyEntityService : IBaseService<SPS_POS_LITEContext, TblMyEntity>
    {
        Task<MyResultDTO> MyAction(MyRequestDTO request);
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

        public async Task<MyResultDTO> MyAction(MyRequestDTO request)
        {
            var entity = await _repo.Root
                .Where(x => x.CompanyCode == request.CompanyCode
                    && x.Code == request.Code
                    && x.ModifiedType != ModifiedType.Delete.ToString())
                .AsNoTracking()
                .FirstOrDefaultAsync();

            if (entity == null)
            {
                throw new FriendlyException(BusinessConst.MESSAGE_NOT_FOUND_DATA);
            }

            return Utilities.ConvertObjectToObject<MyResultDTO>(entity);
        }
    }
}
```

### 21.3 Event handler

```csharp
public class InsertMyEntityIntegrationEventHandler : IIntegrationEventHandler<InsertMyEntityIntegrationEvent>
{
    private readonly IServiceProvider _serviceProvider;

    public InsertMyEntityIntegrationEventHandler(IServiceProvider serviceProvider)
    {
        _serviceProvider = serviceProvider;
    }

    public async Task Handle(InsertMyEntityIntegrationEvent @event)
    {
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
                var service = _serviceProvider.GetRequiredService<IBaseService<SPS_POS_LITEContext, TblMyEntity>>();
                var entity = Utilities.ConvertObjectToObject<TblMyEntity>(@event);
                await service.Insert(entity, @event, null, EventState.ProcessCompleted);
            }
            catch
            {
                await integrationLogService.SaveEventProcessFailed(@event);
                throw;
            }
        }
    }
}
```

---

## Quick Prompt Khi Giao Task BE Cho AI

```text
Bạn đang code backend PetroCloud.

PHẢI đọc:
- D:\rule code\be\rule-code.md
- D:\rule code\be\project-overview.md

Service tham khảo:
- Dashboard: D:\source\sp-be-svc-dashboard
- Sale: D:\source\sp-be-svc-sale

Yêu cầu bắt buộc:
1. Giữ contract RequestDTO/ResponseDTO hiện có.
2. Không hardcode code nghiệp vụ, URL, tenant, company; dùng BusinessConst/BusinessEnums/MessageConst/RemoteConfig.
3. Controller kế thừa ApiBaseController nếu CRUD entity.
4. Business logic đặt ở BLL service, không nhồi vào controller.
5. Query EF phải lọc CompanyCode/Tenant và ModifiedType delete nếu entity dùng soft delete.
6. Search/list API phải dùng SearchDTO/request.Searching; phân biệt đúng search có paging và không paging, response.Total phải đúng tổng bản ghi match.
7. Event phải lưu event log, idempotent handler, publish sau commit.
8. Remote service dùng RemoteService + AddHttpClient + RemoteConfig.
9. Không bỏ Authorize/Audited/RoleAuthorization.
10. Build solution liên quan hoặc báo rõ dependency môi trường thiếu.
```

---

## Lưu ý cuối

Khi AI nhận task backend, phải đọc rule này trước, sau đó đọc code cùng domain trong Dashboard/Sale. Mục tiêu không phải viết .NET mới theo sở thích, mà là code đúng contract, đúng event flow, đúng multi-tenancy và không làm gãy dữ liệu vận hành.
