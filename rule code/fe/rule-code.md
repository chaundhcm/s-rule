# 📏 SP-FE-STATION — Rule Code (AI Coding Guide)

> **Mục đích**: Đây là bộ quy tắc code bắt buộc cho project SP-FE-STATION. AI và developer **PHẢI** tuân thủ khi thực hiện task. Đọc kỹ từng mục trước khi code.

---

## 🔴🔴🔴 RULE 0: Đảm Bảo Code Cũ Vẫn Hoạt Động Khi Thay Đổi

> **ĐÂY LÀ QUY TẮC QUAN TRỌNG NHẤT. VI PHẠM RULE NÀY = THẤT BẠI.**

### 0.1 Nguyên tắc
- **ĐƯỢC** sửa, refactor, thay thế logic code cũ khi cần thiết — KHÔNG bảo thủ.
- **NHƯNG PHẢI** đảm bảo cả logic cũ lẫn logic mới đều **chạy đúng** sau khi sửa.
- Nếu sửa code cũ → phải **hiểu rõ** code đó đang làm gì, ai đang dùng, và kiểm tra kỹ trước khi sửa.

### 0.2 Trước khi sửa code, PHẢI kiểm tra
- [ ] Hiểu rõ logic hiện tại đang làm gì và **ai đang gọi/dùng** function/service này
- [ ] Nếu sửa file chung (`GeneralConstant`, `GenEnum`, `APIUrl`, shared services...) → **kiểm tra kỹ** tất cả nơi đang dùng
- [ ] CSS mới có **leak** ra ngoài component (thiếu scope `::ng-deep`) ảnh hưởng UI khác không?
- [ ] Import paths, module declarations có bị thay đổi làm hỏng module khác không?

### 0.3 Quy tắc khi code
```typescript
// ✅ ĐÚNG — Sửa logic cũ nhưng đảm bảo các nơi đang gọi vẫn chạy đúng
public existingMethod(data: any): void {
  // Refactor/cải tiến logic → OK, miễn là kết quả đầu ra vẫn đúng
  // cho tất cả các nơi đang gọi function này
}

// ✅ ĐÚNG — Mở rộng function cũ bằng parameter optional (backward compatible)
public existingMethod(data: any, newOption?: boolean): void {
  // Logic cũ vẫn chạy bình thường khi không truyền newOption
  if (newOption) {
    // Logic mới chỉ chạy khi có flag
  }
}

// ❌ SAI — Sửa mà KHÔNG kiểm tra nơi khác đang dùng → gây lỗi
public existingMethod(data: any): void {
  // Đổi return type, đổi behavior mà không check ai đang gọi
  // → Phá vỡ module/component khác
}
```

### 0.4 Checklist bắt buộc sau khi code xong
- [ ] Logic mới hoạt động đúng yêu cầu
- [ ] Các feature cũ liên quan vẫn hoạt động bình thường
- [ ] Không có lỗi console mới xuất hiện
- [ ] Các module/component khác dùng code đã sửa không bị ảnh hưởng
- [ ] Build thành công (`ng serve` không lỗi)

---

## 🔴 RULE 1: Constants & Enums — KHÔNG ĐƯỢC Hardcode

### 1.1 Ưu tiên sử dụng constants/enums có sẵn

**LUÔN LUÔN** kiểm tra `GeneralConstant`, `GenEnum`, `APIUrl` trước khi tạo biến mới.

```typescript
// ❌ SAI - Hardcode giá trị
if (customerType === 'LKH.0001') { ... }
if (status === 'Đang hoạt động') { ... }
const apiUrl = 'https://staging.petrocloud.online/api/Customer/GetAll';

// ✅ ĐÚNG - Dùng constants/enums
import { GeneralConstant } from '../../general/config/general.constant';
import { GenEnum } from '../../general/enum/gen.enum';
import { APIUrl } from '../../general/config/api.url';

if (customerType === GeneralConstant.CUSTOMER_TYPE_CODE_MEMBER) { ... }
if (status === GeneralConstant.STATUS_ACTIVE) { ... }
const apiUrl = APIUrl.GET_CUSTOMER_LIST;
```

### 1.2 Tham chiếu nhanh các Constants quan trọng

| Loại | File | Ví dụ |
|------|------|-------|
| **Messages** | `GeneralConstant` | `MESSAGE_CONFIRM_SAVE`, `MESSAGE_NOT_FOUND_DATA` |
| **Customer Types** | `GeneralConstant` | `CUSTOMER_TYPE_CODE_MEMBER = 'LKH.0001'` |
| **Company Types** | `GeneralConstant` | `COMPANY_TYPE_CODE_STATION = 'ST'` |
| **Product Types** | `GeneralConstant` | `PRODUCT_TYPE_FUEL_CODE = 'LSP.0003'` |
| **Payment Methods** | `GeneralConstant` | `PAYMENT_METHOD_CASH = 'PTTT.0000'` |
| **Card Types** | `GeneralConstant` | `CARD_TYPE_CODE_DEBT = 'CT.0001'` |
| **Role Types** | `GenEnum.RoleTypes` | `STATION`, `COMPANY`, `HEAD` |
| **Transaction Types** | `GenEnum.TransactionType` | `CASH = 0`, `DEBT_CARD = 4` |
| **PO States** | `GenEnum.StateForPO` | `New`, `WaitApprove`, `Complete` |
| **Date Formats** | `DATE_FORMATS` | `ONLY_DATE = 'dd/MM/yyyy'` |
| **Column Widths** | `ColumnWidth` | `DATETIME_LONG = 140`, `COL_100 = 100` |
| **Colors** | `ListColorGeneral` | Mảng 87 màu cho charts |

### 1.3 Khi nào tạo constant mới?
- **Chỉ tạo mới** khi giá trị chưa tồn tại trong `GeneralConstant` hoặc `GenEnum`
- Thêm vào file tương ứng, KHÔNG tạo constant riêng trong component
- Đặt tên theo convention: `CATEGORY_SUBCATEGORY_NAME`

---

## 🔴 RULE 2: API Endpoints — Tập trung trong api.url.ts

### 2.1 Quy tắc
- **TẤT CẢ** API endpoints PHẢI định nghĩa trong [api.url.ts](file:///D:/task/sp-fe-station-moi/src/app/general/config/api.url.ts)
- **KHÔNG** viết URL trực tiếp trong component hay service
- Naming convention: `[VERB]_[ENTITY]_[ACTION]`
- Neu API chi xai cho duy nhat component do thi viet trong component cung duoc

```typescript
// Trong api.url.ts
public static SEARCH_MY_ENTITY = APIUrl.ROOT_URL + 'MyController/Search';
public static INSERT_MY_ENTITY = APIUrl.ROOT_URL + 'MyController/Insert';
public static UPDATE_MY_ENTITY = APIUrl.ROOT_URL + 'MyController/Update';
public static DELETE_MY_ENTITY = APIUrl.ROOT_URL + 'MyController/Delete';
public static GET_MY_ENTITY_BY_CODE = APIUrl.ROOT_URL + 'MyController/GetByCode';
```

---

## 🔴 RULE 3: Components — Sử dụng các shared components có sẵn

### 3.1 Modal/Popup
**PHẢI** dùng `app-modal-form` cho header/footer modal:

```html
<app-modal-form 
  [title]="'Tiêu đề Modal'" 
  [formState]="formState"
  [permissionComponent]="permissionComponent"
  (closeForm)="closeModal()" 
  (editForm)="editHandler()" 
  (deleteForm)="deleteHandler()">
  
  <div formBody>
    <!-- Nội dung form -->
  </div>
  
  <div formFooter>
    <button class="btn btn-default" (click)="closeModal()">Đóng</button>
    <button class="btn btn-primary" (click)="save()">Lưu</button>
  </div>
</app-modal-form>
```

### 3.2 Mở Modal
Dùng `BsModalService` từ `ngx-bootstrap`:

```typescript
import { BsModalService, BsModalRef } from 'ngx-bootstrap';

// Mở modal
this.bsModalRef = this.modalService.show(MyFormComponent, {
  class: 'modal-lg',       // modal-sm, modal-md, modal-lg, modal-xl
  backdrop: 'static',       // Không đóng khi click ngoài
  keyboard: false,           // Không đóng khi nhấn ESC
  initialState: { 
    data: this.selectedItem, 
    formState: FormState.Edit 
  }
});

// Lắng nghe khi modal đóng
this.bsModalRef.content.closeForm.subscribe((result) => {
  if (result) { this.loadData(); }
});
```

### 3.3 Table
- **`p-table`** (PrimeNG): Dùng cho table cần **custom UI phức tạp** (inline edit, dropdown/input trong cell, row state highlight, bulk mode, action column tùy chỉnh...) hoặc table trong form/modal
- **`app-tn-table-v2`**: Dùng cho table **danh sách đơn giản** chỉ cần hiển thị dữ liệu + pagination + search cơ bản, KHÔNG cần custom UI đặc biệt

### 3.4 Confirm Dialog
```typescript
import { ConfirmMessageUtility } from '../../general/utilities/message.utilities';

// Xác nhận trước khi xóa
ConfirmMessageUtility.confirmMessage(
  'Bạn có muốn xóa dữ liệu?',
  null,                    // html content (optional)
  () => this.deleteItem(), // confirm callback
  () => {}                 // cancel callback
);
```

### 3.5 Thông báo đơn giản
```typescript
import { MessageUtitlity } from 'sm.angular.core/core/util/message-utility';

MessageUtitlity.showDialogInformation('Cập nhật thành công');
```

### 3.6 Các component khác đã có sẵn (import `ComponentCoreModule`)
- `app-customer-autocomplete` → Autocomplete khách hàng
- `app-upload-file` → Upload file
- `app-group-multi-select` → Multi-select nhóm
- `app-month-year-picker` → Chọn tháng/năm
- `app-year-picker` → Chọn năm
- `app-tree-company` → Tree cấp công ty
- `app-ellipsis-text` → Text dài tự cắt
- `app-form-control-input` → Input field chuẩn
- `app-form-control-table` → Table control

---

## 🔴 RULE 4: Form — Reactive Forms Only

### 4.1 Bắt buộc dùng Reactive Forms

```typescript
// ✅ ĐÚNG - Reactive Forms với new FormGroup
this.form = new FormGroup({
  Code: new FormControl('', [Validators.required]),
  Name: new FormControl('', [Validators.required, Validators.maxLength(200)]),
  TransactionDate: new FormControl(new Date()),
  IsActive: new FormControl(true),
  CustomerTypeCode: new FormControl(null, [Validators.required]),
});

// ❌ SAI - Template-driven Forms
// <input [(ngModel)]="model.name" ...>

// ❌ SAI - FormBuilder
// this.fb.group({ ... })
```

### 4.2 Custom Validators sử dụng từ `ValidationCustom`
```typescript
import { ValidationCustom } from '../../general/validation/validation-custom';

new FormControl('', [ValidationCustom.telephoneValidator()]);
new FormControl('', [ValidationCustom.validateIdentity()]);
new FormControl('', [ValidationCustom.taxCodeValidator()]);
new FormControl('', [ValidationCustom.noAccentValidator()]);
```

---

## 🔴 RULE 5: Styling — Quy tắc CSS/SCSS

### 5.1 Color Palette hiện tại

| Mục đích | Giá trị | Sử dụng |
|----------|---------|---------|
| **Primary / Active** | `#3ea8dc` | Button active, link, paginator |
| **Font chính** | `#6b6c6e` | Text mặc định |
| **Modal title** | `#777` | Tiêu đề modal |
| **Border** | `#dddddd` | Border card, table |
| **Table header** | `#ebedf0` | Background header bảng |
| **Table border** | `#d5d5d5` | Border ô bảng |
| **Sidebar blue** | `#0a6092` / `#034368` | Background sidebar |
| **Success button** | `.btn-success` | Nút xác nhận |
| **Danger button** | `.btn-danger` | Nút hủy/xóa |
| **Info** | `#17a2b8` | Login header |
| **Search panel** | `#dddddd` border, `#6b6c6e` text | Khung tìm kiếm |

### 5.2 Styling chính: Bootstrap + Custom SCSS

> 🔴 **QUAN TRỌNG**: Project **CHỈ** dùng **Bootstrap 3 grid + custom SCSS**. **KHÔNG dùng TailwindCSS**. Mọi styling đặc thù phải viết trong file `.component.css/.scss` hoặc global `custom.scss`.

```html
<!-- ✅ ĐÚNG — Styling chính của project (Bootstrap + SCSS) -->
<div class="form-group row">
  <label class="col-md-2 col-form-label">Tên</label>
  <div class="col-md-4">
    <input class="form-control" />
  </div>
</div>

<!-- ❌ SAI — KHÔNG dùng Tailwind classes -->
<div class="flex items-center gap-4 mb-1">
<div class="tw-flex tw-items-center tw-gap-10px">
```

**Thứ tự ưu tiên khi styling:**
1. **Bootstrap classes** (`col-md-*`, `form-group`, `form-control`, `btn`, `card`...) — dùng **MẶC ĐỊNH**
2. **Custom SCSS** trong `.component.css/.scss` — cho styling đặc thù
3. **Global SCSS** trong `custom.scss` — cho class dùng lại nhiều nơi
4. **Inline style** — cho trường hợp rất đặc biệt

### 5.3 CSS Class conventions
```html
<!-- Layout -->
<div class="card">
  <div class="card-header">Tiêu đề</div>
  <div class="card-content">Nội dung</div>
  <div class="card-footer">Footer</div>
</div>

<!-- Search panel -->
<div class="search-panel">
  <div class="form-group row">
    <label class="col-md-2 col-form-label">Label</label>
    <div class="col-md-4">
      <input class="form-control" />
    </div>
  </div>
</div>

<!-- Table số - canh phải -->
<td class="number-cell">{{ amount | number }}</td>

<!-- CRUD actions trong header -->
<div class="crud-action detail">
  <a class="btn btn-icon btn-magnify" (click)="add()"><i class="ti-plus"></i></a>
</div>
```

### 5.4 Icon System
- Dùng **Themify Icons** (`ti-*`): `ti-pencil`, `ti-plus`, `ti-minus`, `ti-close`, `ti-search`
- Dùng **PrimeIcons** (`pi-*`): `pi pi-check`, `pi pi-times`

### 5.5 Responsive
- Dùng Bootstrap grid: `col-md-*`, `col-sm-*`, `col-lg-*`
- Project có responsive SCSS riêng trong `assets/sass/responsive-*.scss`

---

## 🔴 RULE 6: File & Naming Convention

### 6.1 File naming
```
[feature-name].component.ts       # List component
[feature-name].component.html
[feature-name].component.css      # hoặc .scss
[feature-name].form.component.ts  # Form/Detail component
[feature-name].form.component.html
[feature-name].module.ts          # Module
[feature-name].model.ts           # Model
```

### 6.2 Variable naming
```typescript
// Private variables: dùng dấu "_" (theo editorconfig)
private _isLoading: boolean = false;
private _dataSubject = new BehaviorSubject(null);

// Public variables: camelCase
public formState: FormState;
public listData: any[] = [];
public totalRecords: number = 0;

// Constants: UPPER_SNAKE_CASE
public static MESSAGE_CONFIRM_SAVE = 'Bạn có muốn lưu dữ liệu?';

// Interface properties: PascalCase (server convention)
interface CustomerModel {
  Code: string;
  Name: string;
  CustomerTypeCode: string;
  IsActive: boolean;
}
```

### 6.3 Access Modifiers
- **LUÔN** khai báo `public` / `private` / `protected` rõ ràng
- KHÔNG bỏ trống (implicit public)

```typescript
// ✅ ĐÚNG
public permissionComponent: FunctionPermission;
private destroyed$ = new Subject();
protected baseService: BaseService;

// ❌ SAI
permissionComponent: FunctionPermission; // thiếu modifier
```

---

## 🔴 RULE 7: Module Structure

### 7.1 Feature Module phải import

```typescript
@NgModule({
  imports: [
    CommonModule,
    FormsModule,
    ReactiveFormsModule,
    RouterModule.forChild(routes),
    
    // PrimeNG + Shared components
    PrimengModule,
    SharedModule,
    ComponentCoreModule,
    
    // Core library
    CoreModule,
    
    // Table module nếu cần
    TnTableV2Module,
  ],
  declarations: [
    // Khai báo tất cả components của module
    MyListComponent,
    MyFormComponent,
  ],
  entryComponents: [
    // Components dùng trong modal PHẢI khai báo ở đây
    MyFormComponent,
  ]
})
```

### 7.2 Lazy Loading
- Mỗi feature module PHẢI lazy load qua routing
- KHÔNG import trực tiếp vào AppModule

---

## 🔴 RULE 8: Memory Management

### 8.1 PHẢI Unsubscribe

```typescript
// Pattern 1: Subject + takeUntil (khuyến khích)
private destroyed$ = new Subject();

ngOnDestroy(): void {
  this.destroyed$.next();
  this.destroyed$.complete();
}

this.service.getData()
  .pipe(takeUntil(this.destroyed$))
  .subscribe(data => { ... });

// Pattern 2: async pipe trong template (tốt nhất)
// <div>{{ data$ | async }}</div>
```

### 8.2 KHÔNG leak subscription
```typescript
// ❌ SAI - Không unsubscribe
ngOnInit() {
  this.service.getData().subscribe(data => this.data = data);
}

// ✅ ĐÚNG
ngOnInit() {
  this.service.getData()
    .pipe(takeUntil(this.destroyed$))
    .subscribe(data => this.data = data);
}
```

---

## 🔴 RULE 9: Data Model

### 9.1 Properties theo PascalCase (match server)
```typescript
// Interface cho data từ API (PascalCase - match C# backend)
export interface CustomerModel {
  Code: string;
  Name: string;
  CustomerTypeCode: string;
  IsActive: boolean;
  CreatedDate: Date;
  TaxCode: string;
}
```

### 9.2 Đặt model trong `src/app/model/[domain]/`
```
model/
├── sale/
│   ├── transaction.model.ts
│   └── working-shift.model.ts
├── customer/
│   ├── customer.model.ts
│   └── driver.model.ts
└── goods/
    └── product.model.ts
```

---

## 🔴 RULE 10: Performance & Quality

### 10.1 trackBy trong *ngFor
```html
<!-- ✅ ĐÚNG -->
<tr *ngFor="let item of items; trackBy: trackByFn">

<!-- ❌ SAI -->
<tr *ngFor="let item of items">
```

```typescript
trackByFn(index: number, item: any): any {
  return item.Code || index;
}
```

### 10.2 Avoid `any` type
```typescript
// ❌ SAI
public data: any;
public items: any[] = [];

// ✅ ĐÚNG
public data: CustomerModel;
public items: CustomerModel[] = [];
```

### 10.3 Giới hạn kích thước
- File: Không quá **400 dòng**
- Function: Không quá **75 dòng**
- Nếu vượt → tách ra service hoặc sub-component

### 10.4 Logic phức tạp → Service
```typescript
// ❌ SAI - logic nghiệp vụ trong component
calculateTotal() {
  this.total = this.items.reduce((sum, item) => {
    const discount = item.DiscountType === 'P' ? item.Amount * item.Discount / 100 : item.Discount;
    return sum + item.Amount - discount;
  }, 0);
}

// ✅ ĐÚNG - tách ra service
// Trong service
calculateTotal(items: TransactionItem[]): number { ... }

// Trong component
this.total = this.transactionService.calculateTotal(this.items);
```

---

## 🔴 RULE 11: Date & Number Formatting

### 11.1 Date Format
```typescript
import { DATE_FORMATS } from '../../general/config/date-format.constants';

// Sử dụng constants, không hardcode
DATE_FORMATS.ONLY_DATE      // 'dd/MM/yyyy'
DATE_FORMATS.LONG_DATE      // 'DD/MM/YYYY HH:mm:ss'
DATE_FORMATS.ONLY_TIME      // 'HH:mm:ss'
```

### 11.2 PrimeNG Calendar
```html
<p-calendar 
  [formControl]="form.controls['TransactionDate']"
  dateFormat="dd/mm/yy"
  [showTime]="true"
  [showIcon]="true"
  appendTo="body">
</p-calendar>
```

### 11.3 Number Display
```typescript
// Dùng StringUtilities.CheckNullForNumber cho hiển thị số
import { StringUtilities } from '../../general/utilities/string-utilities';
StringUtilities.CheckNullForNumber(value, 2); // "1,234.56"
```

---

## 🔴 RULE 12: Permission

### 12.1 Luôn kiểm tra quyền
```typescript
@Input() permissionComponent: FunctionPermission;

// Hoặc lấy từ BaseService
this.permissionComponent = this.baseService.getFunctionPermission();
```

```html
<!-- Ẩn nút khi không có quyền -->
<button *ngIf="permissionComponent?.isInsert" (click)="add()">
  <i class="ti-plus"></i> Thêm
</button>

<button *ngIf="permissionComponent?.isEdit" (click)="edit()">
  <i class="ti-pencil"></i> Sửa
</button>

<button *ngIf="permissionComponent?.isDelete" (click)="delete()">
  <i class="ti-minus"></i> Xóa
</button>

<button *ngIf="permissionComponent?.isApprove" (click)="approve()">
  Phê duyệt
</button>
```

---

## 🔴 RULE 13: Import Paths

### 13.1 Core library imports
```typescript
// ✅ ĐÚNG - import từ sm.angular.core
import { BaseService, FormState, ResponseCode, ResponseModel } from 'sm.angular.core/core';
import { MessageUtitlity } from 'sm.angular.core/core/util/message-utility';
import { NumberUtility } from 'sm.angular.core/core/util/number-utility';
import { Utility, Global, TranslateService } from 'sm.angular.core/core';
import { FunctionPermission } from 'sm.angular.core/core/model/metadata/permission';

// ✅ ĐÚNG - import từ project
import { GeneralConstant } from '../../general/config/general.constant';
import { GenEnum } from '../../general/enum/gen.enum';
import { APIUrl } from '../../general/config/api.url';
import { ConfirmMessageUtility } from '../../general/utilities/message.utilities';
import { ValidationCustom } from '../../general/validation/validation-custom';
import { handleApiResponse } from '../../utilities/handle-api-response/handle-api-response';
```

---

## 🔴 RULE 14: Template (HTML) Conventions

### 14.1 Structure
```html
<!-- Dùng ng-container thay div khi chỉ cần structural directive -->
<ng-container *ngIf="isVisible">
  <span>Content</span>
</ng-container>

<!-- Dùng ng-content cho reusable component -->
<ng-content select="[formBody]"></ng-content>
```

### 14.2 Form Layout
```html
<!-- Standard form layout: label 2 cols, input 4 cols -->
<div class="form-group row">
  <label class="col-md-2 col-form-label">Tên</label>
  <div class="col-md-4">
    <input class="form-control" [formControl]="form.controls['Name']" />
    <app-error-context [control]="form.controls['Name']"></app-error-context>
  </div>
  
  <label class="col-md-2 col-form-label">Mã</label>
  <div class="col-md-4">
    <input class="form-control" [formControl]="form.controls['Code']" />
    <app-error-context [control]="form.controls['Code']"></app-error-context>
  </div>
</div>
```

### 14.3 Dropdown
```html
<p-dropdown 
  [options]="customerTypes"
  [formControl]="form.controls['CustomerTypeCode']"
  [filter]="true"
  placeholder="Chọn loại KH"
  appendTo="body">
</p-dropdown>
```

---

## 🟡 RULE 15: Testing & Verification Checklist

### Sau khi hoàn thành task, PHẢI kiểm tra:

#### 15.1 UI Check
- [ ] Layout không bị vỡ trên các màn hình khác nhau
- [ ] Modal hiển thị đúng, có thể mở/đóng
- [ ] Table hiển thị đúng dữ liệu, pagination hoạt động
- [ ] Form validation hoạt động (required, format...)
- [ ] Button permission hiển thị đúng theo quyền
- [ ] Loading indicator hiển thị khi gọi API
- [ ] Thông báo success/error hiển thị đúng
- [ ] Dropdown/Calendar hoạt động (không bị che bởi modal)

#### 15.2 Logic Check
- [ ] CRUD hoạt động đúng (Create, Read, Update, Delete)
- [ ] Dữ liệu refresh sau khi thêm/sửa/xóa
- [ ] Filter/Search trả về kết quả đúng
- [ ] Không có console error
- [ ] Không có memory leak (unsubscribe đúng)
- [ ] Không ảnh hưởng code/logic của module khác

#### 15.3 Build Check
- [ ] `ng serve` chạy không lỗi
- [ ] Không có warning quan trọng trong console
- [ ] `ng build --prod` build thành công (nếu là feature lớn)

---

## 🟡 RULE 16: Code Review Checklist (Tư vấn thêm)

### 16.1 Trước khi commit
- [ ] Không có `console.log` debug trong production code
- [ ] Không có code comment-out không cần thiết
- [ ] Không có `any` type khi có thể define cụ thể
- [ ] Không có magic strings/numbers → dùng constants
- [ ] Import paths đúng và nhất quán
- [ ] File không quá 400 dòng
- [ ] Function không quá 75 dòng

### 16.2 Best Practices bổ sung
- Sử dụng `OnPush` change detection khi có thể
- Sử dụng `| async` pipe thay vì subscribe trong template
- Tách logic phức tạp ra service
- Viết comment JSDoc cho public methods
- Dùng `const` thay `let` khi biến không thay đổi

---

## 🔴 RULE 17: Error Handling — Xử lý lỗi đúng cách

### 17.1 API Error Handling
```typescript
// ✅ ĐÚNG — Dùng handleApiResponse (recommended)
import { handleApiResponse, ApiResponseStatus } from '../../utilities/handle-api-response/handle-api-response';

handleApiResponse<MyData>(
  this.baseService.getOne<ResponseModel>(APIUrl.SOME_URL, data),
  null,   // initialValue
  true,   // isShowMessageError
).pipe(takeUntil(this.destroyed$))
 .subscribe(response => {
   if (response.status === ApiResponseStatus.Success) {
     this.data = response.data;
   }
 });

// ✅ ĐÚNG — Xử lý lỗi trực tiếp (khi cần control flow đặc biệt)
this.baseService.getMany<ResponseModel>(url, data)
  .pipe(takeUntil(this.destroyed$))
  .subscribe(
    response => {
      if (response.Code === ResponseCode.Ok) {
        this.data = response.Data;
      } else {
        MessageUtitlity.showDialogInformation(response.Message || 'Có lỗi xảy ra');
      }
    },
    error => {
      MessageUtitlity.showDialogInformation('Lỗi kết nối server');
    }
  );

// ❌ SAI — Không xử lý lỗi
this.baseService.getMany(url, data).subscribe(res => { this.data = res.Data; });
```

### 17.2 Quy tắc chung
- **LUÔN** xử lý cả trường hợp lỗi (error callback hoặc `handleApiResponse`)
- **LUÔN** thông báo cho người dùng khi xảy ra lỗi (dùng `MessageUtitlity`)
- **LUÔN** reset loading state trong cả success lẫn error (xem Rule 18)

---

## 🔴 RULE 18: Loading State — Trạng thái tải dữ liệu

### 18.1 Pattern chuẩn
```typescript
// ✅ ĐÚNG — Set loading trước khi gọi API, reset trong cả success lẫn error
public isLoading: boolean = false;

loadData(): void {
  this.isLoading = true;
  this.baseService.getMany<ResponseModel>(url, data)
    .pipe(
      takeUntil(this.destroyed$),
      finalize(() => this.isLoading = false)  // ← LUÔN reset dù success hay error
    )
    .subscribe(response => {
      if (response.Code === ResponseCode.Ok) {
        this.data = response.Data;
      }
    });
}

// ❌ SAI — Chỉ reset loading trong success, bỏ quên error
loadData(): void {
  this.isLoading = true;
  this.baseService.getMany(url, data).subscribe(res => {
    this.data = res.Data;
    this.isLoading = false; // ← Error sẽ khiến loading mãi mãi
  });
}
```

### 18.2 Hiển thị Loading
```html
<!-- ✅ ĐÚNG — Dùng loading indicator có sẵn -->
<app-loading-wave [isShow]="isLoading"></app-loading-wave>

<!-- Hoặc disable nút khi đang xử lý -->
<button class="btn btn-primary" [disabled]="isLoading" (click)="save()">
  <i *ngIf="isLoading" class="pi pi-spin pi-spinner"></i>
  {{ isLoading ? 'Đang xử lý...' : 'Lưu' }}
</button>
```

### 18.3 Quy tắc
- **LUÔN** dùng `finalize()` operator để reset loading state
- **LUÔN** disable nút Submit/Save khi đang loading để tránh double-click
- **LUÔN** hiển thị loading indicator cho các thao tác tải dữ liệu chính

---

## 🟡 RULE 19: `::ng-deep` — Sử dụng có kiểm soát

### 19.1 Khi nào PHẢI dùng `::ng-deep`
- Override style PrimeNG components (`p-dropdown`, `p-table`, `p-calendar`...)
- Style con của third-party components mà không thể truyền class vào
- **KHÔNG** có cách nào khác ngoài `::ng-deep`

### 19.2 Quy tắc bắt buộc
```css
/* ✅ ĐÚNG — Scope narrow bằng component selector */
::ng-deep app-my-component .ui-dropdown {
  border-radius: 8px;
}

/* ✅ ĐÚNG — Dùng :host để giới hạn scope */
:host ::ng-deep .ui-table .ui-table-thead > tr > th {
  background-color: #f7f7f9;
}

/* ❌ SAI — Global scope, ảnh hưởng toàn app */
::ng-deep .ui-dropdown {
  border-radius: 8px;
}
```

### 19.3 Checklist
- **LUÔN** đặt selector component trước `::ng-deep` (hoặc dùng `:host`)
- **KHÔNG** dùng `::ng-deep` khi có thể dùng CSS thông thường
- **Ghi comment** giải thích tại sao cần `::ng-deep` nếu logic phức tạp
- Đặt tất cả `::ng-deep` rules vào **cuối file** `.component.css` để dễ quản lý

---

## 🟡 RULE 20: Code Templates — Boilerplate tiêu chuẩn

### 20.1 List Component Template
```typescript
import { Component, OnInit, OnDestroy } from '@angular/core';
import { Subject } from 'rxjs/Subject';
import { takeUntil } from 'rxjs/operators';
import { BaseService, FormState, ResponseCode, ResponseModel } from 'sm.angular.core/core';
import { FunctionPermission } from 'sm.angular.core/core/model/metadata/permission';
import { BsModalService, BsModalRef } from 'ngx-bootstrap';
import { GeneralConstant } from '../../general/config/general.constant';
import { APIUrl } from '../../general/config/api.url';

@Component({
  selector: 'app-my-feature',
  templateUrl: './my-feature.component.html',
  styleUrls: ['./my-feature.component.css'],
})
export class MyFeatureComponent implements OnInit, OnDestroy {
  public permissionComponent: FunctionPermission;
  public listData: any[] = [];
  public totalRecords: number = 0;
  public isLoading: boolean = false;

  private destroyed$ = new Subject();
  private bsModalRef: BsModalRef;

  constructor(
    private baseService: BaseService,
    private modalService: BsModalService,
  ) {}

  ngOnInit(): void {
    this.permissionComponent = this.baseService.getFunctionPermission();
    this.loadData();
  }

  ngOnDestroy(): void {
    this.destroyed$.next();
    this.destroyed$.complete();
  }

  public loadData(): void {
    this.isLoading = true;
    // TODO: Implement
  }

  public trackByFn(index: number, item: any): any {
    return item.Code || index;
  }
}
```

### 20.2 Form Component Template
```typescript
import { Component, OnInit, OnDestroy, EventEmitter, Output } from '@angular/core';
import { FormGroup, FormControl, Validators } from '@angular/forms';
import { Subject } from 'rxjs/Subject';
import { takeUntil, finalize } from 'rxjs/operators';
import { BaseService, FormState, ResponseCode, ResponseModel } from 'sm.angular.core/core';
import { MessageUtitlity } from 'sm.angular.core/core/util/message-utility';
import { FunctionPermission } from 'sm.angular.core/core/model/metadata/permission';
import { GeneralConstant } from '../../general/config/general.constant';
import { APIUrl } from '../../general/config/api.url';

@Component({
  selector: 'app-my-feature-form',
  templateUrl: './my-feature.form.component.html',
  styleUrls: ['./my-feature.form.component.css'],
})
export class MyFeatureFormComponent implements OnInit, OnDestroy {
  @Output() public closeForm = new EventEmitter<boolean>();

  public form: FormGroup;
  public formState: FormState;
  public permissionComponent: FunctionPermission;
  public data: any;
  public isSaving: boolean = false;

  private destroyed$ = new Subject();

  constructor(private baseService: BaseService) {}

  ngOnInit(): void {
    this._initForm();
    if (this.data) {
      this._patchFormData();
    }
  }

  ngOnDestroy(): void {
    this.destroyed$.next();
    this.destroyed$.complete();
  }

  private _initForm(): void {
    this.form = new FormGroup({
      Code: new FormControl('', [Validators.required]),
      Name: new FormControl('', [Validators.required, Validators.maxLength(200)]),
      IsActive: new FormControl(true),
    });
  }

  private _patchFormData(): void {
    this.form.patchValue(this.data);
    if (this.formState === FormState.View) {
      this.form.disable();
    }
  }

  public save(): void {
    if (this.form.invalid) { return; }
    this.isSaving = true;
    const formData = this.form.getRawValue();
    const url = this.formState === FormState.Add ? APIUrl.INSERT_MY_ENTITY : APIUrl.UPDATE_MY_ENTITY;
    this.baseService.insert<ResponseModel>(url, formData)
      .pipe(
        takeUntil(this.destroyed$),
        finalize(() => this.isSaving = false),
      )
      .subscribe(response => {
        if (response.Code === ResponseCode.Ok) {
          MessageUtitlity.showDialogInformation('Lưu thành công');
          this.closeForm.emit(true);
        }
      });
  }

  public closeModal(): void {
    this.closeForm.emit(false);
  }
}
```

### 20.3 Form HTML Template
```html
<app-modal-form
  [title]="'Tiêu đề Form'"
  [formState]="formState"
  [permissionComponent]="permissionComponent"
  (closeForm)="closeModal()"
  (editForm)="formState = 1">

  <div formBody>
    <div class="form-group row">
      <label class="col-md-2 col-form-label">Mã <span class="text-danger">*</span></label>
      <div class="col-md-4">
        <input class="form-control" [formControl]="form.controls['Code']" />
        <app-error-context [control]="form.controls['Code']"></app-error-context>
      </div>

      <label class="col-md-2 col-form-label">Tên <span class="text-danger">*</span></label>
      <div class="col-md-4">
        <input class="form-control" [formControl]="form.controls['Name']" />
        <app-error-context [control]="form.controls['Name']"></app-error-context>
      </div>
    </div>
  </div>

  <div formFooter>
    <button class="btn btn-default" (click)="closeModal()">Đóng</button>
    <button class="btn btn-primary" (click)="save()" [disabled]="isSaving || form.invalid">
      <i *ngIf="isSaving" class="pi pi-spin pi-spinner"></i>
      {{ isSaving ? 'Đang lưu...' : 'Lưu' }}
    </button>
  </div>
</app-modal-form>
```

---

## 🔴 RULE 21: Chuyển UI Design từ Google AI Studio / External Tool vào Project

### 17.1 Vấn đề
Khi bạn dùng Google AI Studio (Gemini), ChatGPT, v8, hoặc bất kỳ AI nào để thiết kế giao diện demo (HTML/CSS), output thường là:
- HTML thuần + CSS inline hoặc TailwindCSS v3+ (KHÔNG có prefix `tw-`)
- Không dùng Angular components (không có `p-dropdown`, `p-table`, `p-calendar`...)
- Không dùng Bootstrap grid của project
- Không dùng shared components đã có (`app-modal-form`, `app-error-context`...)
- Không tuân thủ form layout, color palette, icon system của project

→ **Copy thẳng vào project sẽ bị lỗi hoặc không đồng bộ UI.**

### 17.2 Quy trình chuẩn: Design → Angular Code

#### Bước 1: Xuất HTML/Screenshot từ AI Studio
- Lưu file HTML demo hoặc chụp screenshot giao diện
- Đặt file vào thư mục tạm: `D:\rule code\fe\ui-designs\` hoặc bất kỳ đâu bạn muốn

#### Bước 2: Gửi cho AI (Gemini / Claude) kèm 3 thứ

Khi nhờ AI convert, **PHẢI** đính kèm prompt như sau:

```
Tôi có giao diện demo (HTML/Screenshot đính kèm).
Hãy convert sang Angular component cho project SP-FE-STATION.

PHẢI tuân thủ file rule code: D:\rule code\fe\rule-code.md
PHẢI đọc file project overview: D:\rule code\fe\project-overview.md

Yêu cầu bắt buộc:
1. Dùng Reactive Forms (new FormGroup/FormControl), KHÔNG dùng ngModel
2. Dùng PrimeNG components: p-dropdown, p-calendar, p-table, p-checkbox, p-multiSelect
3. Dùng Bootstrap grid: col-md-*, form-group row, col-form-label
4. Dùng app-modal-form nếu là modal/popup
5. Dùng app-error-context cho validation error
6. TailwindCSS phải có prefix "tw-" (vd: tw-flex, tw-gap-10px)
7. Dùng constants từ GeneralConstant, GenEnum, APIUrl - KHÔNG hardcode
8. Dùng icons: ti-* (Themify) hoặc pi-* (PrimeIcons)
9. Colors theo project: primary=#3ea8dc, font=#6b6c6e, border=#dddddd
10. CSS class: card, card-header, card-content, search-panel, number-cell
```

#### Bước 3: Mapping Table — Chuyển đổi UI Elements

| UI Design (HTML thuần) | → Project Angular (Phải convert thành) |
|----------------------|---------------------------------------|
| `<select>` / custom dropdown | `<p-dropdown [options]="..." appendTo="body">` |
| `<input type="date">` | `<p-calendar dateFormat="dd/mm/yy" appendTo="body">` |
| `<input type="checkbox">` | `<p-checkbox>` |
| `<table>` HTML thuần | `<p-table [value]="data">` hoặc `<app-tn-table-v2>` |
| `<input type="text">` | `<input class="form-control" [formControl]="...">` |
| `<textarea>` | `<textarea class="form-control" [formControl]="...">` |
| `<button>` primary | `<button class="btn btn-primary">` |
| `<button>` danger | `<button class="btn btn-danger">` |
| `<button>` default | `<button class="btn btn-default">` |
| Modal/Dialog | `BsModalService.show()` + `<app-modal-form>` |
| Toast/Alert | `MessageUtitlity.showDialogInformation()` |
| Confirm dialog | `ConfirmMessageUtility.confirmMessage()` |
| `<label>` trong form | `<label class="col-md-2 col-form-label">` |
| Icon SVG/FontAwesome | `<i class="ti-pencil">` (Themify) hoặc `<i class="pi pi-check">` |
| `flex gap-4` (Tailwind) | Viết CSS trong `.component.css`: `display: flex; gap: 16px;` |
| `text-sm` (Tailwind) | `font-size: 14px` trong CSS |
| `mb-2`, `p-4` (Tailwind) | `margin-bottom: 8px`, `padding: 16px` trong CSS |
| `rounded-lg` (Tailwind) | `border-radius: 8px` trong CSS |
| Multi-select | `<p-multiSelect [options]="...">` |
| Toggle/Switch | `<p-inputSwitch>` |
| Tree view | `<p-tree>` hoặc `<p-treeTable>` |
| Tab view | PrimeNG TabView hoặc Bootstrap nav-tabs |
| File upload | `<app-upload-file>` hoặc `<app-file-upload>` |
| Autocomplete | `<app-customer-autocomplete>` (cho KH) hoặc PrimeNG AutoComplete |
| Color picker | `<p-colorPicker>` |
| Loading spinner | `<app-loading-wave [isShow]="isLoading">` |

#### Bước 4: Chuyển đổi Tailwind/Inline CSS → Custom SCSS

Khi AI output chứa Tailwind classes hoặc inline styles, **PHẢI** chuyển toàn bộ sang CSS trong file `.component.css/.scss`:

| AI Output (Tailwind/Inline) | → Project (Custom CSS trong .component.css) |
|----------------------------|---------------------------------------------|
| `flex`, `items-center`, `justify-between` | `display: flex; align-items: center; justify-content: space-between;` |
| `gap-2`, `gap-4` | `gap: 8px;`, `gap: 16px;` |
| `p-2`, `p-4`, `px-3`, `py-2` | `padding: 8px;`, `padding: 16px;`, `padding: 0 12px;`, `padding: 8px 0;` |
| `m-2`, `mb-4`, `mt-2` | `margin: 8px;`, `margin-bottom: 16px;`, `margin-top: 8px;` |
| `w-full`, `h-auto` | `width: 100%;`, `height: auto;` |
| `text-sm`, `text-lg`, `text-xl` | `font-size: 14px;`, `font-size: 18px;`, `font-size: 20px;` |
| `font-bold`, `font-semibold` | `font-weight: bold;`, `font-weight: 600;` |
| `text-gray-500` | `color: #6b6c6e;` (dùng project palette) |
| `bg-white`, `bg-blue-500` | `background-color: #fff;`, `background-color: #3ea8dc;` |
| `border`, `rounded`, `rounded-lg` | `border: 1px solid #ddd;`, `border-radius: 4px;`, `border-radius: 8px;` |
| `shadow-md` | `box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);` |
| `hidden`, `block` | `display: none;`, `display: block;` |
| `relative`, `absolute` | `position: relative;`, `position: absolute;` |

> 🔴 **KHÔNG** dùng bất kỳ Tailwind class nào (kể cả có prefix `tw-`). Viết CSS thuần trong `.component.css/.scss`.

#### Bước 5: Form Layout Conversion

```html
<!-- ❌ AI Studio output (HTML thuần) -->
<div style="display: flex; gap: 16px; margin-bottom: 12px;">
  <div style="flex: 1;">
    <label>Tên khách hàng</label>
    <input type="text" placeholder="Nhập tên..." />
  </div>
  <div style="flex: 1;">
    <label>Loại KH</label>
    <select>
      <option>Thành viên</option>
      <option>Vãng lai</option>
    </select>
  </div>
</div>

<!-- ✅ Convert sang Angular project -->
<div class="form-group row">
  <label class="col-md-2 col-form-label">Tên khách hàng</label>
  <div class="col-md-4">
    <input class="form-control" [formControl]="form.controls['Name']" 
           placeholder="Nhập tên..." />
    <app-error-context [control]="form.controls['Name']"></app-error-context>
  </div>
  
  <label class="col-md-2 col-form-label">Loại KH</label>
  <div class="col-md-4">
    <p-dropdown [options]="customerTypes" 
                [formControl]="form.controls['CustomerTypeCode']"
                placeholder="Chọn loại KH"
                appendTo="body">
    </p-dropdown>
    <app-error-context [control]="form.controls['CustomerTypeCode']"></app-error-context>
  </div>
</div>
```

#### Bước 6: Checklist sau khi convert

- [ ] Tất cả `<select>` → `<p-dropdown>`
- [ ] Tất cả `<input type="date">` → `<p-calendar>`
- [ ] Tất cả `<table>` → `<p-table>` hoặc `<app-tn-table-v2>`
- [ ] Form dùng Reactive Forms (FormGroup/FormControl)
- [ ] Layout dùng Bootstrap grid (`col-md-*`)
- [ ] KHÔNG có Tailwind classes (kể cả prefix `tw-`), styling viết trong `.component.css/.scss`
- [ ] Không còn CSS inline phức tạp (chuyển vào `.component.css/.scss`)
- [ ] Colors đúng theo project palette
- [ ] Icons dùng `ti-*` hoặc `pi-*`
- [ ] Modal dùng `app-modal-form`
- [ ] Validation errors dùng `app-error-context`
- [ ] Không hardcode strings → dùng constants/enums
- [ ] `appendTo="body"` cho tất cả dropdown/calendar trong modal

### 17.3 Prompt Template (Copy-Paste cho mỗi lần convert)

Dưới đây là prompt mẫu bạn gửi cho AI khi muốn convert:

```
## CONTEXT
- Project: Angular 5.2, PrimeNG 5.2.7, Bootstrap 3 + Custom SCSS (KHÔNG dùng TailwindCSS)
- Core library: sm.angular.core (BaseService, FormState, ResponseModel...)
- Form: Reactive Forms only (new FormGroup/FormControl), KHÔNG dùng ngModel/FormBuilder
- Modal: BsModalService (ngx-bootstrap) + <app-modal-form> component
- Table: PrimeNG p-table hoặc app-tn-table-v2

## TASK
Convert giao diện đính kèm (HTML/Screenshot) thành Angular component.

## RULES
1. Đọc và tuân thủ: D:\rule code\fe\rule-code.md
2. Tham khảo project structure: D:\rule code\fe\project-overview.md
3. Output: .component.ts + .component.html + .component.css (3 files)
4. PHẢI map đúng UI elements theo bảng mapping trong RULE 17
5. KHÔNG dùng TailwindCSS, viết CSS trong .component.css/.scss
6. Đặt file trong: src/app/module/[tên-module]/[tên-feature]/

## DESIGN ATTACHED
[Đính kèm HTML/Screenshot ở đây]
```

---

## 📎 Quick Reference: File Locations

| Cần gì? | File path |
|---------|-----------|
| Thêm API URL | `src/app/general/config/api.url.ts` |
| Thêm Constants | `src/app/general/config/general.constant.ts` |
| Thêm Enum | `src/app/general/enum/gen.enum.ts` |
| Colors cho charts | `src/app/general/config/list-color.ts` |
| Date formats | `src/app/general/config/date-format.constants.ts` |
| Column widths | `src/app/general/config/column.width.ts` |
| Regex patterns | `src/app/general/config/reg-pattern.ts` |
| Custom validators | `src/app/general/validation/validation-custom.ts` |
| Confirm dialog | `src/app/general/utilities/message.utilities.ts` |
| String utilities | `src/app/general/utilities/string-utilities.ts` |
| API response handler | `src/app/utilities/handle-api-response/handle-api-response.ts` |
| Modal Form component | `src/app/general/components/shared/modal-form/` |
| Shared directives | `src/app/module/shared-module/shared.module.ts` |
| PrimeNG module | `src/app/module/shared-module/primeng.module.ts` |
| Core components | `src/app/general/components/component-core.module.ts` |
| Table V2 | `src/app/theme/shared/tn-table-v2/` |
| Environment | `src/environments/environment.ts` |

| Prettier config | `.prettierrc` |
| Editor rules | `.editorconfig` |
| Global styles | `src/custom.scss` |
| Print templates | `src/app/general/print-templates/` |

---

## 📎 Prettier & EditorConfig Summary

```json
// .prettierrc
{
  "singleQuote": true,     // Dùng dấu nháy đơn
  "tabWidth": 2,           // Indent 2 spaces
  "printWidth": 120,       // Max line width
  "htmlWhitespaceSensitivity": "ignore"
}
```

```ini
# .editorconfig
indent_style = space
indent_size = 2
max_line_length = 120
charset = utf-8
quote_type = single       # [*.ts]
```

---

> ⚠️ **LƯU Ý CUỐI**: Khi AI nhận task, hãy đọc file này ĐẦU TIÊN, sau đó kiểm tra các file constants/enums/shared components trước khi bắt đầu code. Mục tiêu là code consistent, senior-level, tuân thủ patterns có sẵn, và KHÔNG tạo thêm debt kỹ thuật.
