# BE Task Prompt Template

> Dùng file này mỗi khi giao task backend cho AI. Copy block prompt bên dưới, điền service/module/tính năng cần làm.

---

## Prompt Chuẩn

```text
Bạn đang code backend PetroCloud.

PHẢI đọc và tuân thủ:
- D:\rule code\be\rule-code.md
- D:\rule code\be\project-overview.md

Tôi đang code ở service:
- [đường dẫn repo BE hiện tại, ví dụ D:\source\sp-be-svc-dashboard]

Module/tính năng đang sửa:
- [tên module/domain, ví dụ Invoice, Transaction, WorkingShift, InventoryOrder, Payment, Automation, Report, EInvoice...]

Nếu service/path có `sp-be` hoặc project dùng SPS.POS/FW.WAPI.Core thì mặc định áp rule BE. Nếu module này không có trong 2 service mẫu, vẫn tuân thủ rule BE và tham khảo module tương tự nhất trong Dashboard/Sale.

Task:
- [Mô tả yêu cầu cụ thể]

Trước khi code, PHẢI làm:
1. Đọc `D:\rule code\be\rule-code.md` và `D:\rule code\be\project-overview.md`.
2. Xác định đúng service/module đang sửa.
3. Tìm ít nhất 2-3 file cùng module đang có sẵn để bám pattern:
   - Controller cùng domain
   - BLL service/interface cùng domain
   - DTO/entity/event liên quan nếu có
4. Kiểm tra API contract cũ:
   - RequestDTO / RequestDTO<T>
   - ResponseDTO.Data / ResponseDTO.Total / ResponseDTO.Code
   - SearchDTO / request.Searching / PageIndex / PageSize / SortDTO nếu là API danh sách/search
5. Kiểm tra constants/enums/messages:
   - BusinessConst
   - BusinessEnums
   - MessageConst
   - RemoteConfig nếu gọi service khác
6. Ưu tiên method core có sẵn:
   - _repo.GetAsync / _repo.GetManyAsync / _repo.InsertAsync / _repo.Update / _repo.SaveChangesAsync
   - _baseService.GetByCodeAsync / SearchFieldsAysnc / Insert / Update / Delete
   - Chỉ tự query _repo.Root/LINQ/Dapper khi có lý do performance rõ
7. Kiểm tra multi-tenancy:
   - CompanyCode
   - TenantCode
   - IBaseSession
   - ITenantStore.RegisterTenant nếu là background task
8. Nếu có event:
   - Save event log
   - Handler idempotent
   - Publish sau commit
   - Đăng ký DI và eventBus.Subscribe nếu event mới
9. Không bỏ Authorize / Audited / RoleAuthorization.
10. Build solution liên quan hoặc báo rõ dependency môi trường thiếu.

Yêu cầu output:
- Code theo pattern module hiện tại, không đổi kiến trúc.
- Không hardcode code nghiệp vụ, URL, tenant, company.
- Không phá API/FE/remote service/event cũ.
```

---

## Cách Dùng Theo Module

### 1. Làm Dashboard

```text
Service cần làm:
- Dashboard: D:\source\sp-be-svc-dashboard

Module/domain cần làm:
- [Automation / Transaction / WorkingShift / Inventory / Payment / Report / Config]
```

Ưu tiên đọc:

- `SPS.POS.App\Controllers\[Domain]\`
- `SPS.POS.BLL\Services\[Domain]\`
- `SPS.POS.BLL\IServices\[Domain]\`
- `SPS.POS.DAL\DTO\[Domain]\`
- `SPS.POS.DAL\Entities\`
- `SPS.POS.BLL\IntegrationEvents\` nếu có event

### 2. Làm Sale

```text
Service cần làm:
- Sale: D:\source\sp-be-svc-sale

Module/domain cần làm:
- [Invoice / Export / InventoryOrder / EInvoice / Settings / WorkingShift]
```

Ưu tiên đọc:

- `SPS.POS.App\Controllers\[Domain]\`
- `SPS.POS.BLL\Sale\`
- `SPS.POS.BLL\Services\[Domain]\`
- `SPS.POS.BLL\Service\` nếu gọi remote service
- `SPS.POS.DAL\DTO\[Domain]\`
- `SPS.POS.DAL\Entities\`
- `SPS.POS.BLL\IntegrationEvents\` nếu có event

---

## Module Checklist Nhanh

| Nếu task thuộc | Phải kiểm tra thêm |
|----------------|--------------------|
| API danh sách/search | `SearchDTO`, `request.Searching`, paging/non-paging, `response.Total` |
| CRUD entity | `ApiBaseController`, `BaseService`, `_repo`/`_baseService` method có sẵn |
| Invoice/e-invoice | Provider-specific logic, invoice status enum, event log, retry task |
| Transaction/automation | Raw data constants, device command, lock state, invoice/payment side effects |
| WorkingShift/WST | WST status, nozzle child data, audit/close/final close state |
| Payment gateway | Signature/idempotency, partner response format, no secret logging |
| Remote service | `RemoteConfig`, `RemoteService`, `AddHttpClient`, response code check |
| Background task | `IOptions<TSettings>`, `CancellationToken`, `ITenantStore.RegisterTenant`, concurrency |
| Integration event | Event class, handler, DI, subscribe, event log, publish after commit |

---

## Prompt Ngắn Khi Gấp

```text
Đọc và tuân thủ D:\rule code\be\rule-code.md + D:\rule code\be\project-overview.md.
Tôi đang code ở service: [đường dẫn repo BE hiện tại].
Module/tính năng đang sửa: [tên module hoặc domain].
Nếu service/path có sp-be hoặc project dùng SPS.POS/FW.WAPI.Core thì mặc định áp rule BE. Nếu module này không có trong 2 service mẫu, vẫn tuân thủ rule BE và tham khảo module tương tự nhất trong Dashboard/Sale.
Trước khi code hãy đọc controller/service/DTO/entity cùng module, giữ RequestDTO/ResponseDTO/SearchDTO contract, ưu tiên _repo/_baseService method core sẵn có, không hardcode BusinessConst/BusinessEnums/RemoteConfig, giữ multi-tenant/authorization/event flow, build solution liên quan.
```
