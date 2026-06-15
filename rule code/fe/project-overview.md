# 📋 SP-FE-STATION — Project Overview (Onboarding Guide)

> **Mục đích**: Tài liệu này giúp thành viên mới hiểu toàn bộ kiến trúc, cách vận hành, và patterns của project trong thời gian ngắn nhất.

---

## 1. Tổng Quan Project

### 1.1 Project là gì?
**SP-FE-STATION** là ứng dụng **Angular Frontend** dành cho hệ thống quản lý **Cửa hàng xăng dầu (CHXD)**. Đây là module **Station** trong hệ sinh thái **PetroCloud** — hệ thống quản lý toàn diện cho doanh nghiệp xăng dầu.

### 1.2 Phạm vi nghiệp vụ
| Domain | Mô tả |
|--------|-------|
| **Dashboard** | Tổng quan hoạt động cửa hàng: doanh thu, giao dịch, tồn kho |
| **Sale** | Quản lý ca làm việc (Working Shift), giao dịch bán hàng, hợp đồng, chính sách giá |
| **Goods** | Nhập/Xuất/Tồn kho hàng hóa (xăng dầu + hàng hóa khác) |
| **Automation** | Tích hợp thiết bị tự động hóa (trụ bơm, đọc thẻ, màn hình hiển thị) |
| **Customer** | Quản lý khách hàng: vãng lai, thành viên, hợp đồng, trả trước |
| **Card** | Quản lý thẻ nội bộ, thẻ khuyến mãi, thẻ công nợ |
| **Payment/Receipt** | Thu/Chi, công nợ khách hàng |
| **Invoice** | Xuất hóa đơn (hóa đơn điện tử, tự in, đặt in) |
| **Report** | Báo cáo doanh thu, tồn kho, giao dịch |
| **Asset** | Quản lý tài sản cố định |
| **Analysis** | Phân tích doanh số, sản lượng, doanh thu |
| **System** | Cấu hình hệ thống, quản trị người dùng, phân quyền |

### 1.3 Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| **Framework** | Angular | 5.2.8 |
| **Language** | TypeScript | 2.4.2 |
| **State Management** | NgRx (Store + Effects) | 4.1.1 |
| **UI Components** | PrimeNG | 5.2.7 |
| **CSS Framework** | Bootstrap 3 + Custom SCSS | - |
| **Styling** | SCSS + Custom CSS trong `.component.css/.scss` | - |
| **Charts** | Highcharts + ngx-charts + ng2-charts | - |
| **HTTP** | Angular HttpClient + custom wrapper | - |
| **Real-time** | WebSocket + SignalR | - |
| **Auth** | JWT (angular2-jwt) + Multi-tenancy | - |
| **Calendar** | FullCalendar + FullCalendar Scheduler | - |
| **Table** | PrimeNG p-table + custom tn-table-v2 | - |
| **PDF** | ng2-pdf-viewer + Telerik Report Viewer | - |
| **Excel** | exceljs + xlsx | - |
| **Core Library** | `sm.angular.core` (internal, bundled as .tgz) | 2.0.9 |

---

## 2. Kiến Trúc Tổng Thể

### 2.1 Folder Structure

```
src/app/
├── app.module.ts          # Root module
├── app.routing.ts         # Route definitions (lazy loading)
├── app.component.ts       # Root component
│
├── general/               # 🔧 SHARED CODE (dùng chung toàn project)
│   ├── config/            # Constants, API URLs, colors, date formats
│   ├── enum/              # Enums dùng chung (gen.enum.ts - 1600+ dòng)
│   ├── components/        # Shared components (modal, table, input controls)
│   ├── directive/         # Custom directives (validation, sticky, debounce)
│   ├── pipes/             # Custom pipes (format, transform)
│   ├── validation/        # Custom form validators
│   ├── utilities/         # Utility functions (string, date, message)
│   ├── print-templates/   # HTML print templates cho WST, invoice, receipt
│   └── array/             # Array utilities
│
├── model/                 # 📦 DATA MODELS (interfaces/classes)
│   ├── sale/              # Models cho sale (transaction, WST...)
│   ├── goods/             # Models cho hàng hóa
│   ├── customer/          # Models cho khách hàng
│   ├── automation/        # Models cho thiết bị tự động
│   ├── common/            # Shared models
│   └── ...
│
├── service/               # 🔌 GLOBAL SERVICES
│   ├── http/              # HttpService - wrapper cho API calls
│   ├── data-context/      # DataContext - BehaviorSubject state management
│   ├── signalR/           # SignalR real-time service
│   ├── websocket/         # WebSocket service (thiết bị automation)
│   ├── webHID/            # WebHID service (đọc thẻ, thiết bị USB)
│   ├── user/              # User service
│   ├── menu/              # Menu/Navigation service
│   ├── destroy/           # DestroyService (unsubscribe management)
│   └── ...
│
├── module/                # 📂 FEATURE MODULES (25 modules)
│   ├── dashboard/
│   ├── sale/              # ⭐ Module lớn nhất - 29 sub-features
│   ├── automation/
│   ├── goods/
│   ├── customer/
│   ├── card/
│   ├── invoice/
│   ├── paymentreceipt/
│   ├── report/
│   ├── system/            # Admin, Settings, Company, Items...
│   ├── login/
│   ├── shared-module/     # SharedModule + PrimengModule
│   └── ...
│
├── theme/                 # 🎨 LAYOUT & THEME
│   ├── layouts/admin/     # Main admin layout (sidebar + header + content)
│   ├── shared/            # Navbar, Footer, FixedPlugin, tn-table-v2
│   ├── sidebar/           # Sidebar menu component
│   └── page-notify/       # Notification pages
│
└── utilities/             # 🛠 APP-LEVEL UTILITIES
    ├── handle-api-response/  # Generic API response handler
    └── log-error/            # Error logging utility
```

### 2.2 Luồng Hoạt Động (Data Flow)

```
┌────────────────────────────────────────────────────────────┐
│                      BROWSER                                │
│                                                              │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐    │
│  │  Component    │──>│   Service    │──>│  HttpService  │   │
│  │  (UI Logic)   │<──│  (Business)  │<──│  (API Call)   │   │
│  └──────────────┘   └──────────────┘   └──────┬───────┘    │
│         │                                       │            │
│         │ WebSocket/SignalR                      │ HTTP POST  │
│         ▼                                       ▼            │
│  ┌──────────────┐                     ┌──────────────┐      │
│  │  Automation   │                     │  API Server  │      │
│  │  (Devices)    │                     │ (PetroCloud) │      │
│  └──────────────┘                     └──────────────┘      │
└────────────────────────────────────────────────────────────┘
```

### 2.3 Multi-tenancy Architecture

Project sử dụng **multi-tenancy** — mỗi tenant (công ty) có dữ liệu riêng:
- URL pattern: `/:tenant_id/dashboard`, `/:tenant_id/sale/...`
- `AuthGuardTenant` kiểm tra tenant hợp lệ
- `AuthGuard` kiểm tra user đã đăng nhập
- Tenant code được gửi trong HTTP header mỗi API call

---

## 3. Các Pattern Quan Trọng

### 3.1 API URL Pattern
Tất cả API endpoints định nghĩa trong **một file duy nhất**: `general/config/api.url.ts` (~1672 dòng).

```typescript
// Pattern: public static [ACTION]_[ENTITY]_[VERB] = APIUrl.ROOT_URL + '[Controller]/[Action]'
public static GET_CUSTOMER_LIST = APIUrl.ROOT_URL + 'Customer/GetAll';
public static INSERT_CONTRACT_URL = APIUrl.ROOT_URL + 'Contract/Insert';
public static UPDATE_CONTRACT_URL = APIUrl.ROOT_URL + 'Contract/Update';
public static DELETE_CONTRACT_URL = APIUrl.ROOT_URL + 'Contract/Delete';
public static SEARCH_RECEIPT_LIST = APIUrl.ROOT_URL + 'Receipt/Search';
```

### 3.2 HTTP Service Pattern
Project sử dụng `sm.angular.core` để gọi API, KHÔNG trực tiếp dùng HttpClient:

```typescript
// ✅ Đúng: Dùng BaseService từ sm.angular.core
this.baseService.getMany<T>(APIUrl.GET_CUSTOMER_LIST, filterData);
this.baseService.getOne<T>(APIUrl.GET_CUSTOMER_BY_CODE, { Code: code });
this.baseService.insert<T>(APIUrl.INSERT_CONTRACT_URL, data);
this.baseService.update<T>(APIUrl.UPDATE_CONTRACT_URL, data);
this.baseService.delete<T>(APIUrl.DELETE_CONTRACT_URL, data);

// ✅ Hoặc dùng HttpService custom
this.httpService.getMany<T[]>(url, postObject, sort, tenantCode, fields, isShowError);
```

### 3.3 API Response Handling Pattern

```typescript
// Cách 1: Dùng handleApiResponse utility
import { handleApiResponse, ApiResponseStatus } from '../../utilities/handle-api-response/handle-api-response';

handleApiResponse<MyData>(
  this.baseService.getOne<ResponseModel>(APIUrl.SOME_URL, data),
  null, // initialValue
  true, // isShowMessageError
).subscribe(response => {
  if (response.status === ApiResponseStatus.Success) {
    // xử lý data
  }
});

// Cách 2: Dùng trực tiếp ResponseModel từ sm.angular.core
this.baseService.getMany<ResponseModel>(url, data).subscribe(response => {
  if (response.Code === ResponseCode.Ok) {
    this.data = response.Data;
  }
});
```

### 3.4 Component Pattern (List + Detail/Form)

Mỗi feature thường có 2 component:
1. **List Component** (`.component.ts/.html`): Hiển thị danh sách, search, filter
2. **Form Component** (`.form.component.ts/.html`): Thêm/Sửa/Xem chi tiết

```
module/sale/contract/
├── contract.component.ts      # List: hiển thị bảng danh sách hợp đồng
├── contract.component.html    # Template list
├── contract.form.component.ts # Form: thêm/sửa/xem chi tiết hợp đồng
├── contract.form.component.html
└── contract.component.css
```

### 3.5 Modal/Popup Pattern

Project sử dụng **Bootstrap Modal** (qua ngx-bootstrap `BsModalService`):

```typescript
// Mở modal
import { BsModalService, BsModalRef } from 'ngx-bootstrap';

this.bsModalRef = this.modalService.show(MyFormComponent, {
  class: 'modal-lg',
  backdrop: 'static',
  keyboard: false,
  initialState: { data: this.selectedItem, formState: FormState.Edit }
});

// Đóng modal
this.bsModalRef.hide();
```

Project cũng có `app-modal-form` component dùng chung cho header/footer của modal:

```html
<app-modal-form [title]="'Tiêu đề'" [formState]="formState"
  [permissionComponent]="permissionComponent"
  (closeForm)="closeModal()" (editForm)="editHandler()" (deleteForm)="deleteHandler()">
  
  <div formBody>
    <!-- Nội dung form -->
  </div>
  
  <div formFooter>
    <button class="btn btn-primary" (click)="save()">Lưu</button>
  </div>
</app-modal-form>
```

### 3.6 Table Pattern (PrimeNG p-table + tn-table-v2)

Project sử dụng 2 loại table:
- **p-table** (PrimeNG): Table cơ bản trong form
- **tn-table-v2**: Table nâng cao với tích hợp pagination, search, filter, export

```html
<!-- tn-table-v2 usage -->
<app-tn-table-v2
  [data]="listData"
  [columns]="columns"
  [totalRecords]="totalRecords"
  [loading]="isLoading"
  (onLazyLoad)="loadData($event)"
  (onRowSelect)="onRowSelect($event)">
</app-tn-table-v2>
```

### 3.7 Form Pattern (Reactive Forms)

Project sử dụng **Reactive Forms** (KHÔNG Template Forms):

```typescript
// ✅ Đúng: new FormGroup / new FormControl
this.form = new FormGroup({
  Code: new FormControl('', [Validators.required]),
  Name: new FormControl('', [Validators.required, Validators.maxLength(200)]),
  TransactionDate: new FormControl(new Date()),
  Amount: new FormControl(0, [Validators.required])
});

// ❌ Sai: FormBuilder (project không ưu tiên dùng)
```

### 3.8 Permission/Auth Pattern

Mỗi component kiểm tra quyền thông qua `FunctionPermission`:

```typescript
permissionComponent: FunctionPermission;

// Trong template
<button *ngIf="permissionComponent?.isInsert" (click)="add()">Thêm</button>
<button *ngIf="permissionComponent?.isEdit" (click)="edit()">Sửa</button>
<button *ngIf="permissionComponent?.isDelete" (click)="delete()">Xóa</button>
```

### 3.9 Confirm/Alert Message Pattern

```typescript
// SweetAlert (swal) - confirm dialog
import { ConfirmMessageUtility } from '../../general/utilities/message.utilities';

ConfirmMessageUtility.confirmMessage(
  'Bạn có muốn xóa dữ liệu?',
  null,
  () => { /* confirmCallback */ this.deleteItem(); },
  () => { /* cancelCallback */ }
);

// MessageUtitlity từ sm.angular.core - thông báo đơn giản
import { MessageUtitlity } from 'sm.angular.core/core/util/message-utility';
MessageUtitlity.showDialogInformation('Cập nhật thành công');
```

### 3.10 Destroy/Unsubscribe Pattern

```typescript
// ✅ Dùng DestroyService hoặc takeUntil
private destroyed$ = new Subject();

ngOnDestroy(): void {
  this.destroyed$.next();
  this.destroyed$.complete();
}

// Trong subscribe
this.service.getData()
  .pipe(takeUntil(this.destroyed$))
  .subscribe(data => { ... });
```

---

## 4. Constants & Enums (Cực Kỳ Quan Trọng!)

### 4.1 GeneralConstant — `general/config/general.constant.ts`
~397 dòng chứa **tất cả** constants dùng chung:
- Messages (confirm, error, success)
- Key Storage
- Role Codes
- Company Types (`HD`, `CO`, `BR`, `ST`)
- Customer Types (`LKH.0001`, `LKH.0002`...)
- Payment Methods
- Product Types
- Date Formats
- Status values

### 4.2 GenEnum — `general/enum/gen.enum.ts`
~1665 dòng chứa **tất cả** enums dùng chung. Một số quan trọng:
- `RoleTypes` (STATION, COMPANY, HEAD...)
- `CompanyTypeCode` (CO, ST, HD, BR)
- `TransactionType` (CASH, DEBT_CARD, PROMOTION...)
- `RetailDetailDataType` (Bán lẻ, Hợp đồng, Khuyến mãi...)
- `CustomerType`, `ProductType`, `ExportType`...

### 4.3 APIUrl — `general/config/api.url.ts`
~1672 dòng định nghĩa **tất cả** API endpoints.

### 4.4 Các constants khác
- `ColumnWidth` (`general/config/column.width.ts`): Chiều rộng cột table
- `ListColorGeneral` (`general/config/list-color.ts`): Bảng màu cho charts
- `DATE_FORMATS` (`general/config/date-format.constants.ts`): Format ngày
- `RegPatter` (`general/config/reg-pattern.ts`): Regex patterns
- `LANGUAGES_DICTIONARY` (`general/config/pos_language.ts`): Đa ngôn ngữ

---

## 5. Shared Components (Đã Có Sẵn - Chỉ Cần Lấy Ra Xài)

### 5.1 ComponentCoreModule — `general/components/component-core.module.ts`
Import module này để sử dụng:

| Component | Selector | Mục đích |
|-----------|----------|----------|
| `ModalFormComponent` | `app-modal-form` | Header/Footer modal chuẩn |
| `FormControlInputComponent` | `app-form-control-input` | Input field với label |
| `FormControlTableComponent` | `app-form-control-table` | Table trong form |
| `TableWrapperComponent` | - | Bọc table với scroll |
| `EllipsisTextComponent` | `app-ellipsis-text` | Text cắt ngắn |
| `CustomerAutocompleteComponent` | `app-customer-autocomplete` | Autocomplete khách hàng |
| `UploadFileComponent` | `app-upload-file` | Upload file |
| `GroupMultiSelectComponent` | `app-group-multi-select` | Multi-select nhóm |
| `MonthYearPickerComponent` | `app-month-year-picker` | Chọn tháng/năm |
| `TreeCompanyComponent` | `app-tree-company` | Tree hiển thị cấp công ty |
| `ConfirmPasswordComponent` | - | Popup xác nhận mật khẩu |
| `ImportFileModalComponent` | - | Popup import file |
| `ExcelImportModalComponent` | - | Popup import/export Excel |
| `BundleComponent` | `app-bundle` | Nhóm field |
| `FileUploadComponent` | `app-file-upload` | Upload file đơn |
| `YearPickerComponent` | `app-year-picker` | Chọn năm |

### 5.2 SharedModule — `module/shared-module/shared.module.ts`
Chứa validation directives:
- `ValidateNumberDirective`
- `NotEmptyDirective`
- `CompareLessNumberDirective`
- `LocalizedNumericInputDirective`
- `CheckDaysBetweenTwoDates`
- v.v...

### 5.3 PrimengModule — `module/shared-module/primeng.module.ts`
Re-export tất cả PrimeNG modules thường dùng.

### 5.4 TnTableV2 — `theme/shared/tn-table-v2/`
Table component nâng cao tự xây dựng.

### 5.5 CoreModule — `sm.angular.core`
Core library nội bộ cung cấp:
- `BaseService`: CRUD operations
- `FormState`: enum (View=0, Edit=1, Add=2)
- `AuthGuard`, `AuthGuardTenant`
- `ResponseModel`, `ResponseCode`
- `TranslateService`, `Utility`
- `MessageUtitlity`
- Loading components
- v.v...

---

## 6. Styling System

### 6.1 Fonts
- **Primary**: `montserrat` (thực tế map tới CALIBRI.TTF)
- **Secondary**: `HelveticaNeue`, `Helvetica-Medium`, `Helvetica-Bold`

### 6.2 Color System (từ SCSS variables)
- **Primary**: `#3ea8dc` (xanh dương nhạt) — highlight, active state
- **Font color**: `$font-color` → `#6b6c6e`
- **Border**: `#dddddd`
- **Background header**: `#ebedf0`
- **Sidebar blue**: `#0a6092`
- **Warning sidebar**: `#ffc107`
- **Card header**: `#777` for modal title

### 6.3 Styling Approach
- **CHỈ** dùng **Bootstrap 3 + Custom SCSS**
- **KHÔNG dùng TailwindCSS** — mọi styling đặc thù viết trong `.component.css/.scss`
- Kết hợp Bootstrap grid + custom CSS cho layout

### 6.4 SCSS Variables quan trọng
- `$font-family-primary`: Font chính
- `$font-color`: Màu chữ mặc định
- `$height-td`: Chiều cao ô trong bảng

---

## 7. Real-time Communication

### 7.1 WebSocket
Dùng cho giao tiếp với thiết bị automation (trụ bơm, Master device):
- Connect/Disconnect thông qua mã bảo mật (encrypted)
- Send/Receive commands (UPD, RES, GCA, PAS...)

### 7.2 SignalR
Dùng cho notifications real-time từ server:
- Thông báo giao dịch mới
- Cập nhật trạng thái thiết bị

---

## 8. Routing & Lazy Loading

Tất cả feature modules đều **lazy loaded** thông qua `loadChildren`:

```typescript
// Pattern (Angular 5 string-based)
{ path: 'sale', loadChildren: './module/sale/sale.module#SaleModule' }
{ path: 'dashboard', loadChildren: './module/dashboard/dashboard.module#DashboardModule' }
```

Route structure: `/:tenant_id/:module/:feature`

---

## 9. Validation System

### 9.1 Custom Validators — `general/validation/validation-custom.ts`
- `validateIdentity()`: CMND (9 số) / CCCD (12 số) / Passport
- `telephoneValidator()`: Số điện thoại VN
- `multiEmails()`: Nhiều email phân tách bởi `;`
- `validateInteger()`: Số nguyên >= 0
- `validateLicensePlates()`: Biển số xe VN
- `taxCodeValidator()`: Mã số thuế (10/12/10-3)
- `dateGreaterThanEqual()`, `dateLessThanEqual()`: So sánh ngày
- `notBeforeToday()`: Không được nhỏ hơn hôm nay
- `noAccentValidator()`: Không dấu tiếng Việt
- `createNoDuplicateValidator()`: Kiểm tra trùng trong FormArray

### 9.2 Validation Directives
- `validate-number.directive.ts`: Chỉ cho nhập số
- `not-empty.directive.ts`: Không để trống
- `compare-number.directive.ts`: So sánh số
- `debounce-input.directive.ts`: Debounce input
- `localized-numberic.directive.ts`: Số có dấu phẩy

---

## 10. Utilities Đã Có

| File | Mục đích |
|------|----------|
| `string-utilities.ts` | Mã hóa/giải mã, number to word, UUID, remove accents |
| `date.utilites.ts` | Xử lý ngày tháng |
| `data.utilities.ts` | Xử lý dữ liệu chung |
| `message.utilities.ts` | Confirm dialog (SweetAlert) |
| `data-table-utilities.ts` | Xử lý data table |
| `convert-select-item.utilities.ts` | Convert data sang SelectItem |
| `cookie.utilities.ts` | Xử lý cookie |
| `byte.utilities.ts` | Xử lý byte |
| `vcf.utilities.ts` | Tạo vCard |

---

## 11. Development Workflow

### 11.1 Chạy project
```bash
npm start           # ng serve (default port 4200)
npm run host        # ng serve --host 10.89.3.30 --port 4201
npm run build:pro   # ng build --prod
```

### 11.2 Environment
- **Dev**: `staging.petrocloud.online` (environment.ts)
- **Prod**: Cấu hình riêng (environment.prod.ts)

### 11.3 Tạo feature mới (Checklist)
1. ✅ Tạo folder trong `module/[tên-module]/[tên-feature]/`
2. ✅ Tạo model trong `model/[tên-domain]/`
3. ✅ Thêm API URL trong `general/config/api.url.ts`
4. ✅ Thêm route trong module routing
5. ✅ Import SharedModule/PrimengModule/ComponentCoreModule nếu cần
6. ✅ Sử dụng constants/enums có sẵn, KHÔNG hardcode
7. ✅ Dùng Reactive Forms
8. ✅ Implement unsubscribe pattern
9. ✅ Kiểm tra permission

---

## 12. Quy Trình Debug Thường Gặp

| Vấn đề | Kiểm tra |
|--------|----------|
| API không gọi được | Kiểm tra `APIUrl`, tenant header, auth token |
| Component không hiển thị | Kiểm tra module declarations/exports, route config |
| Data không cập nhật | Kiểm tra subscribe, change detection, BehaviorSubject |
| Modal không mở | Kiểm tra BsModalService, entryComponents |
| Quyền không đúng | Kiểm tra FunctionPermission, role mapping |
| Style bị override | Kiểm tra specificity, `!important`, encapsulation |
