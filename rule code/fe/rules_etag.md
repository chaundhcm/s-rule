# Quy tắc Phát triển Frontend (FE Project Rules)

Dưới đây là các quy tắc phát triển giao diện (UI/UX), cấu trúc dữ liệu và tương tác API được đúc kết qua quá trình triển khai và tối ưu hóa hệ thống.

---

## 1. Tương tác API & TypeScript



### Quy tắc Tìm kiếm/Lọc nâng cao với `SearchDTO`
* **Không dùng Hardcode chuỗi**: Tuyệt đối không viết trực tiếp các giá trị mã loại cứng (như `'LKH.0001'`, `'LKH.0005'`) vào code logic. Phải luôn tìm và sử dụng các hằng số/enum định nghĩa sẵn ở lớp `GeneralConstant` hoặc `GenEnum` (ví dụ: `GeneralConstant.CUSTOMER_TYPE_CODE_MEMBER` thay cho `'LKH.0001'`).
* **Không hardcode đường dẫn URL (API Endpoint)**: Tất cả các đường dẫn gọi API lên Server đều phải được định nghĩa tập trung dưới dạng hằng số trong lớp `APIUrl` (ví dụ: `APIUrl.SEARCH_CUSTOMER`, `APIUrl.GET_LIST_VEHICLE_OF_CUSTOMER`) thay vì viết trực tiếp chuỗi URL vào component. Đối với các API dùng hành động CRUD chuẩn của hệ thống, hãy ghép nối qua các hằng số như `APIUrl.ROOT_URL + 'Controller/' + HttpActionName.INSERT` để bảo đảm tính đồng bộ khi thay đổi cấu hình API.
* **Lọc danh sách theo nhiều mã loại (In Condition)**: Khi lọc danh sách dữ liệu, sử dụng `SearchCondition.In` kèm mảng các hằng số làm giá trị đầu vào:
  ```typescript
  {
    SearchField: 'CustomerTypeCode',
    SearchCondition: SearchCondition.In,
    SearchValue: [GeneralConstant.CUSTOMER_TYPE_CODE_MEMBER, GeneralConstant.CUSTOMER_TYPE_CODE_PREPAY]
  }
  ```
* **Tránh lỗi suy luận kiểu (Strict Typing) của TypeScript**: Khi tạo mảng điều kiện tìm kiếm ban đầu chứa mảng đối tượng, TypeScript sẽ tự động suy luận kiểu dữ liệu dựa trên phần tử đầu tiên. Để tránh lỗi biên dịch khi `push` thêm các điều kiện lọc thông thường khác, hãy khai báo kiểu dữ liệu của mảng là `any[]` hoặc `SearchDTO[]`:
  ```typescript
  const searchs: any[] = [
    {
      SearchField: 'CustomerTypeCode',
      SearchCondition: SearchCondition.In,
      SearchValue: [GeneralConstant.CUSTOMER_TYPE_CODE_MEMBER, GeneralConstant.CUSTOMER_TYPE_CODE_PREPAY]
    }
  ];
  ```

---

## 2. Thiết kế Giao diện (UI/UX) & Khoảng cách

### Quy tắc căn chỉnh Nhãn (Label) và Giá trị (Value)
* Tránh dùng `justify-content: space-between` trong các hộp thông tin chi tiết (Info Box) vì sẽ đẩy nhãn và giá trị ra quá xa hai mép.
* Thay vào đó, hãy xếp chúng nằm sát nhau và giữ khoảng cách tự nhiên bằng `gap` hoặc lề phải:
  ```scss
  .info-row {
    display: flex;
    justify-content: flex-start;
    align-items: center;
    gap: 8px;
  }
  ```

---

## 3. Responsive (Giao diện Mobile & Tablet/iPad)

### Quy tắc thiết kế Bảng (`p-table` PrimeNG) trên Di động
* **Không sử dụng co cột dọc (`[responsive]="true"`)**: Thuộc tính này sẽ bóp méo bảng thành dạng danh sách xếp chồng và ẩn mất thanh tiêu đề (`table header`), gây cực kỳ khó nhìn trên di động.
* **Sử dụng cuộn ngang truyền thống**:
  1. Gỡ bỏ/không cấu hình `[responsive]="true"` ở thẻ `<p-table>`.
  2. Bao bọc bảng bằng một thẻ `div` hỗ trợ cuộn ngang:
     ```html
     <div style="overflow-x: auto; width: 100%;">
       <p-table ...>
         ...
       </p-table>
     </div>
     ```
  3. Cài đặt độ rộng tối thiểu (`min-width`) cho cả cấu phần bảng để tránh các cột bị bóp nghẹt diện tích và chữ bị ngắt dòng. **Lưu ý quan trọng**: Phải áp dụng `min-width` cho toàn bộ container `.ui-table` (không chỉ riêng thẻ `table`) để phần phân trang (paginator footer) dưới chân bảng cùng co giãn và cuộn đồng bộ với bảng:
     ```scss
     :host ::ng-deep {
       .ui-table {
         min-width: 650px; /* Độ rộng tối thiểu đề xuất cho bảng 4 cột */
       }
     }
     ```

### Quy tắc chống vỡ dòng điều khiển
* Đối với các cụm điều khiển chứa văn bản đi kèm ô nhập liệu (ví dụ: `Tự động làm mới (giây): [ 10 ]`), luôn gom chúng vào một nhóm (ví dụ: `.refresh-interval-group`) với định kiểu `white-space: nowrap` và `display: flex; align-items: center; gap: 8px;`. 
* Điều này giúp nhãn và ô nhập luôn dính liền nhau thành một khối thống nhất, không bao giờ bị ngắt dòng/xuống hàng đơn lẻ trên màn hình di động hẹp.

### Quy tắc phân chia cột và khoảng cách khi xếp chồng
* Khi thiết kế giao diện hai cột (ví dụ: trong modal), sử dụng điểm ngắt lớn `col-lg-6` thay vì `col-md-6` để hai cột xếp chồng dọc gọn gàng trên màn hình iPad Portrait (chiều rộng `< 992px`) thay vì bị bóp hẹp sang hai bên.
* Bổ sung khoảng cách lề trên thích hợp khi xếp chồng bằng lớp tiện ích responsive như `mt-4 mt-lg-0`.
* Sử dụng đường gạch phân tách ngang thay cho viền dọc khi chuyển sang màn hình nhỏ:
  ```scss
  .border-right {
    @media (min-width: 992px) {
      border-right: 1px solid #dee2e6;
    }
    @media (max-width: 991.98px) {
      border-right: none !important;
      border-bottom: 1px solid #dee2e6;
      padding-bottom: 24px;
      margin-bottom: 24px;
    }
  }
  ```

### Quy tắc Tự động cuộn (Auto-Scroll) khi chuyển bước
* Trên các thiết bị di động nơi giao diện bị xếp chồng dọc, khi người dùng nhấp chọn một dòng ở cột trên (ví dụ: Chọn khách hàng), hãy tự động cuộn màn hình mượt mà xuống phần nội dung ở cột dưới (ví dụ: Danh sách xe) để người dùng thấy ngay bước tiếp theo mà không cần dùng tay vuốt kéo xuống:
  ```typescript
  setTimeout(() => {
    const element = document.querySelector('.vehicle-section-target');
    if (element) {
      element.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }
  }, 150);
  ```

---

## 4. Dọn dẹp Code thừa sau khi hoàn thành tính năng

### Quy tắc bắt buộc review trước khi bàn giao
* Sau khi hoàn thành một tính năng hoặc chỉnh sửa, **bắt buộc rà soát và xóa toàn bộ code thừa** trước khi bàn giao. Các loại code thừa cần kiểm tra:
  1. **Import không sử dụng**: Kiểm tra tất cả `import` ở đầu file `.ts` — nếu symbol nào không được dùng trong file thì phải xóa.
  2. **CSS/SCSS class không dùng**: Kiểm tra tất cả class trong file `.scss` — nếu class nào không xuất hiện trong file `.html` tương ứng thì phải xóa.
  3. **Method/Function không gọi**: Kiểm tra các method `public` trong `.ts` — nếu không được binding trong `.html` hoặc gọi bởi method khác trong file thì phải xóa.
  4. **Dummy API call / Code tạm**: Xóa triệt để các dòng gọi API vô nghĩa, code debug tạm (`console.log`), hoặc comment kiểu `// TODO`, `// Dummy call`.
  5. **Magic number trong Template**: Không dùng số cứng (ví dụ `1`, `2`, `3`) trong biểu thức `*ngIf`, `*ngSwitch`, v.v. ở file HTML. Phải khai báo biến `public` trong `.ts` gán giá trị từ `enum`/`const`, rồi dùng biến đó trong template.
     ```typescript
     // Trong .ts
     public cardAuthTypeCard: number = GenEnum.CardAuthTypes.Card;
     ```
     ```html
     <!-- Trong .html — ĐÚNG -->
     *ngIf="linkCardAuthType !== cardAuthTypeCard"
     <!-- SAI: *ngIf="linkCardAuthType !== 1" -->
     ```
  6. **Dòng trống thừa**: Không để quá 1 dòng trống liên tiếp trong file.
