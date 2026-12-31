# 01 — Tạo sản phẩm (Product Creation)

## 1. Mục đích (Purpose)

Khai báo và duy trì **dữ liệu gốc về sản phẩm (product master data)** — nguồn dữ liệu dùng chung cho toàn hệ thống: quản lý tồn kho, vận hành kho, Đơn sản xuất (Production Order), báo giá, đơn hàng và catalog trên cổng khách hàng.

Đây là bước **khởi tạo vòng đời sản phẩm**. Không thể lập thiết kế, nhập kho, báo giá, đặt hàng hay đăng bán một mặt hàng chưa được tạo và xuất bản ở module này.

> **Đã chốt 2026-11-04 (cập nhật lần 2):** kho chỉ chứa **thành phẩm đã sản xuất theo mẫu của khách**, do đơn vị sản xuất (xưởng của công ty hoặc đối tác ngoài, ngoài hệ thống) **đóng thùng sẵn** rồi nhập vào. Không có hàng bán chung cho mọi khách; mọi sản phẩm là loại `CUSTOMIZABLE`. Hàng có tồn duy nhất là **SKU thành phẩm theo mẫu của khách**, nhập và xuất **nguyên thùng**.

Module gồm:

- **Danh mục dùng chung (master lists)** — thương hiệu (brand), từ điển thuộc tính (attribute dictionary). ~~Cây danh mục (category), mẫu thuộc tính gợi ý theo danh mục~~ — bỏ *(✅ Chốt lại 2026-12-10 — bỏ danh mục sản phẩm, [open-questions A12](../../open-questions/README.md))*: sản phẩm đã là nhóm của các quy cách ([13](../../ecommerce/13-catalog/README.md), *✅ Chốt lại 2026-12-02*), thêm một tầng danh mục bên trên là thừa.
- **Sản phẩm & quy cách (Product / Variant)** — loại ly / bao bì nhận in: định danh, thương hiệu, nhóm thuế, thuộc tính, các **quy cách** (biến thể theo trục), hình ảnh.
- **SKU thành phẩm theo mẫu của khách (customer-exclusive SKU)** — SKU riêng của một khách, sinh khi Điều phối sản xuất duyệt bản thiết kế khách tự làm (*✅ Chốt lại 2026-11-20*), mã do Điều phối nhập lúc duyệt (*✅ Chốt lại 2026-12-05*) ở [12](../../ecommerce/12-product-design/README.md) (§4.8).
- **Cấu hình in của quy cách** — model 3D, kích thước, khoảng không in, khuôn 2D và vùng in (hệ thống dựng), ràng buộc file để khách tự thiết kế ở [12](../../ecommerce/12-product-design/README.md) (§4.10).
- **Hàng tồn kho (Inventory Item)** — hồ sơ hàng vật lý của từng SKU: đơn vị tính, quy đổi, **quy cách thùng**, mã vạch, cờ cho phép xoay, chính sách tồn.
- **Vòng đời** — xuất bản, ngừng xuất bản, ngừng kinh doanh sản phẩm; xuất bản / ngừng xuất bản từng quy cách; lịch sử thay đổi. Không còn bước gửi duyệt / duyệt sản phẩm *(✅ Chốt lại 2026-12-04 — vòng đời mới)*.

### Sản phẩm, quy cách và SKU riêng

| Đối tượng | Ý nghĩa | Có tồn, có giá, được báo giá / đặt | Ai thấy trên cổng khách hàng |
|-----------|---------|-------------------------------------|------------------------------|
| **Sản phẩm (`Product.type = CUSTOMIZABLE`)** | Loại ly / bao bì nhận in logo, nhận diện thương hiệu của khách | Không | Không có trang riêng trên sàn — chỉ là **nhóm** các quy cách (*✅ Chốt lại 2026-12-02*, [13](../../ecommerce/13-catalog/README.md)) |
| **Quy cách** — biến thể sinh theo trục (§4.2) | Ví dụ ly PP 500 ml trong. **Chỉ là khuôn để in**: mang **cấu hình in** (§4.10) để khách tự thiết kế ở [12](../../ecommerce/12-product-design/README.md) và làm khuôn dữ liệu (kể cả quy cách thùng) cho SKU riêng | **Không** — không tồn, không báo giá / đặt trực tiếp; chỉ có **giá chuẩn nội bộ** — giá tham chiếu cho SKU riêng thiết kế trên quy cách, khai báo ở [13](../../ecommerce/13-catalog/README.md) §4.2, không hiện trên sàn *(✅ Chốt lại 2026-11-26)* | Mọi khách (để xem và bấm **"Thiết kế"** khi quy cách đã có khuôn in — [13](../../ecommerce/13-catalog/README.md), [12](../../ecommerce/12-product-design/README.md)) |
| **SKU thành phẩm theo mẫu của khách** (SKU riêng) | SKU gắn **một khách** và **một design snapshot** (§4.8) | **Có** — thứ duy nhất có tồn, có giá (trên báo giá / đơn / hợp đồng), được báo giá / đặt / nhập / xuất | **Chỉ khách sở hữu** (không hiện giá) |

> ⚠️ Giả định: mỗi bản thiết kế gắn với **một sản phẩm `CUSTOMIZABLE` + một quy cách**. Xem [open-questions](../../open-questions/README.md).

Hai lớp dữ liệu liên kết **1:1** theo từng SKU (quy cách và SKU riêng đều là biến thể, đều có Inventory Item):

| Lớp dữ liệu | Nội dung | Ai cập nhật | Phục vụ chủ yếu |
|-------------|----------|-------------|-----------------|
| **Sản phẩm & Biến thể (Product / Variant)** | Định danh, thương hiệu, nhóm thuế, thuộc tính, mã SKU, hình ảnh, đơn vị bán; với quy cách: **cấu hình in** (§4.10); với SKU riêng: khách sở hữu, design snapshot, quy cách gốc | Quản lý kinh doanh, System Admin; Hệ thống (sinh SKU riêng) | 12 Product Design, 13 Catalog, 14 Quote/Order, 17 Order Management |
| **Hàng tồn kho (Inventory Item)** | Đơn vị cơ sở, đơn vị quy đổi, **quy cách thùng**, mã vạch, cờ cho phép xoay, chính sách tồn (luôn theo lô) | Quản lý kho (quy cách thùng, mã vạch, cờ xoay); người sửa sản phẩm (quy đổi) | 03 → 11, 20 (mảng kho vận) |

---

## 2. Actor liên quan

| Actor | Vai trò trong module |
|-------|----------------------|
| **Quản lý kinh doanh (Sales Manager)** | Toàn quyền trên sản phẩm, quy cách, SKU riêng và từ điển thuộc tính: tạo, sửa, xoá sản phẩm nháp; **xuất bản / ngừng xuất bản / ngừng kinh doanh** sản phẩm; **xuất bản / ngừng xuất bản / ngừng dùng** từng quy cách; tải ảnh và **đăng ảnh** do người khác tải lên; khoá / mở khoá / ngừng dùng SKU riêng *(✅ Chốt lại 2026-12-04 — vòng đời mới)*. Quản lý thương hiệu, thuộc tính; sửa **slug / SEO** ([13](../../ecommerce/13-catalog/README.md) §4.1) — cùng System Admin là người duy nhất làm các việc này (BR-22, *✅ 2026-11-29*). **Khai báo cấu hình in** của quy cách (model 3D — kích thước, chất liệu, khoảng không in đo từ model; ràng buộc file, màu in — §4.10). Khai báo **giá chuẩn** của quy cách ở [13](../../ecommerce/13-catalog/README.md) §4.2 — module này không lưu giá (BR-06, *✅ Đã chốt 2026-11-26*). |
| **Nhân viên Sale (Sales Staff)** | **Không có quyền gì trên sản phẩm, quy cách và SKU riêng** *(✅ Chốt lại 2026-12-04 — vòng đời mới)*: không tạo, sửa, tải ảnh, đổi trạng thái; chỉ **xem** sản phẩm, quy cách và SKU riêng của khách mình phụ trách để lập báo giá. **Không** quản lý thương hiệu, từ điển thuộc tính, slug / SEO (BR-22). |
| **Quản trị hệ thống (System Admin)** | Mọi quyền như Quản lý kinh doanh. |
| **Quản lý kho (Warehouse Manager)** | Cập nhật **quy cách thùng** (kích thước → thể tích thùng), **mã vạch** và **cờ cho phép xoay** trên Inventory Item ([20](../20-inventory-control/README.md)). Chính sách tồn cố định — luôn theo lô (§4.7), không cấu hình |
| **Khách hàng sỉ (B2B Customer)** | Không thao tác trong module này. Trên cổng khách hàng thấy các quy cách của sản phẩm đang bán (quy cách có khuôn in thì tự thiết kế được — [12](../../ecommerce/12-product-design/README.md)) và **SKU riêng của chính mình** (số cái / thùng), **không hiện giá** — giá chỉ có trên báo giá / đơn / hợp đồng ([13](../../ecommerce/13-catalog/README.md), [14](../../ecommerce/14-cart-and-order/README.md)). |
| **Hệ thống** | Tự tạo Inventory Item khi sinh biến thể; sinh mã quy cách theo tổ hợp thuộc tính; **sinh SKU riêng** khi bản thiết kế được duyệt ở [12](../../ecommerce/12-product-design/README.md); cảnh báo sản phẩm có thể trùng; quét virus ảnh, file khuôn và model 3D tải lên; ghi lịch sử thay đổi; tự chuyển quy cách khi sản phẩm ngừng xuất bản / xuất bản lại / ngừng kinh doanh (§4.9); chặn báo giá, đơn mới cho SKU riêng không bán được (BR-04). |

- **Bốn mắt (maker–checker)** chỉ còn ở ảnh: người đăng ảnh phải khác người tải ảnh lên. Sản phẩm không còn bước duyệt *(✅ Chốt lại 2026-12-04 — vòng đời mới)*.

---

## 3. Input / Output

### Input

| Nhóm | Lớp dữ liệu | Trường dữ liệu | Bắt buộc |
|------|-------------|----------------|----------|
| **Định danh** | Product | **Mã sản phẩm** (chữ in hoa, số, `_`, `-`; tối đa 50 ký tự; không đổi được), **tên tiếng Việt** (≤ 255); ~~tên tiếng Anh~~ *(✅ Chốt lại 2026-12-04: bỏ tên tiếng Anh — sản phẩm chỉ có tên tiếng Việt từ 2026-11-27)*. Loại luôn là `CUSTOMIZABLE` (hệ thống gán, không chọn) | Có |
| **Phân loại** | Product | **Thương hiệu** — phải đang hoạt động khi chọn mới. ~~Danh mục chính~~ — bỏ *(✅ Chốt lại 2026-12-10, A12)* | Có trước khi xuất bản |
| **Nhóm thuế (tax class)** | Product | `STANDARD` / `REDUCED` / `EXEMPT` (mức thuế suất, không liên quan loại sản phẩm). ⚠️ Nghĩa của `EXEMPT` (không chịu thuế — KCT — hay thuế suất 0%) và cách áp 0% cho khách khu chế xuất chưa chốt — [open-questions D35](../../open-questions/README.md) | Có |
| **Thuộc tính biến thể (variant axes)** | Product / Variant | Chọn từ từ điển thuộc tính loại `SELECT` hoặc `COLOR` (ví dụ Dung tích × Chất liệu) → tổ hợp sinh ra các **quy cách** | Không (không có trục → một quy cách mặc định) |
| **Thuộc tính mô tả (descriptive)** | Product **khai báo** thuộc tính nào; **Variant (quy cách)** giữ **giá trị** | Giá trị các thuộc tính khác (đường kính miệng, độ dày…) theo kiểu dữ liệu của thuộc tính — **mỗi quy cách một bộ giá trị** *(✅ Chốt lại 2026-12-04: thông số mô tả thuộc quy cách; để ở sản phẩm là sai vì các quy cách khác nhau)* | Không |
| **Hình ảnh** | Variant | Ảnh JPEG / PNG / WebP ≤ 10 MB, ≤ 25 megapixel; tối đa 20 ảnh mỗi biến thể; một **ảnh bìa** | Quy cách có ít nhất một ảnh đã đăng của chính nó trước khi xuất bản quy cách |
| **Cấu hình in (print config)** | Variant (quy cách) | **Model 3D** (kích thước thật, đo được kích thước, mang **chất liệu**), **khoảng không in**, **ràng buộc file** (độ phân giải tối thiểu, định dạng, dung lượng), **cách in** kèm **số màu tối đa** *(✅ Chốt lại 2026-12-23, thay "màu in")*; **khuôn 2D** và **vùng in** do hệ thống dựng — §4.10 | Có thì khách mới thiết kế được; model 3D bắt buộc *(✅ Chốt lại 2026-12-01)* |
| **Thiết kế đã duyệt** | Variant (SKU riêng) | Sự kiện bản thiết kế được Điều phối sản xuất duyệt ở [12](../../ecommerce/12-product-design/README.md): khách sở hữu, quy cách, design snapshot | Có (để sinh SKU riêng) |
| **Đơn vị cơ sở (base UoM)** | Inventory Item | Đơn vị ghi tồn, mặc định `EACH` (cái) | Có (mặc định) |
| **Đơn vị quy đổi (UoM conversion)** | Inventory Item | Đơn vị đóng gói kèm **hệ số nguyên ≥ 1** quy về đơn vị cơ sở (ví dụ *thùng* = 1.000 cái). Mỗi SKU có **đúng một đơn vị đang dùng** — chính là đơn vị thùng (BR-03); hàng được nhập, bán và giao theo đơn vị đó, nên không còn chọn "đơn vị giao mặc định" (*✅ Chốt lại 2026-11-25*) | Có đơn vị *thùng* (cho quy cách thùng) |
| **Quy cách thùng (carton spec)** | Inventory Item | **Đơn vị thùng** (một đơn vị quy đổi; hệ số = **số cái chuẩn / thùng**, cố định cho SKU), **kích thước thùng** (D×R×C — hệ thống tính **thể tích thùng** m³), **khối lượng thùng đầy** | **Có** với SKU riêng (kế thừa từ quy cách — §4.8, BR-03) |
| **Đơn vị bán (sales unit)** | Variant | Với SKU riêng, đơn vị bán **luôn là đơn vị thùng** của quy cách thùng: khách đặt theo **số thùng**, giá ghi **theo cái** (BR-11) | Có với SKU riêng (hệ thống gán theo quy cách thùng) |
| **Mã vạch** | Inventory Item | ≤ 64 ký tự, duy nhất. *(✅ Chốt lại 2026-11-22: Inventory Item **không có** khối lượng, kích thước một đơn vị cơ sở — mọi số đo là của **thùng** trong quy cách thùng, BR-03)* | Không |
| **Cho phép xoay (rotatable)** | Inventory Item | Thùng được xoay hay không; dùng khi lập kế hoạch xếp xe ([09](../09-shipping/README.md)) và khi kiểm **thùng vừa bin** lúc cất hàng — thùng cho phép xoay được xoay ngang (đổi D và R) ([06](../06-warehouse-map-slotting/README.md) §4.4) | Không (mặc định cho phép) |
| **Chính sách tồn (inventory policy)** | Inventory Item | **Luôn theo dõi theo lô** (`LOT`) cho mọi SKU riêng — cố định, không cấu hình; không có chế độ không ghi lô, không theo dõi serial *(✅ Đã chốt 2026-11-05)*. **Lô** là **lô sản xuất** = **mã Đơn sản xuất**, hệ thống tự gán khi nhập kho ([03](../03-receipt/README.md)), dùng để truy vết. Không theo dõi hạn dùng; cách xuất **cố định FIFO** theo ngày nhập, không cấu hình (BR-17) | Không nhập (hệ thống gán) |

### Output

| Kết quả | Mô tả | Được dùng bởi |
|---------|-------|---------------|
| **Product record** | Sản phẩm + danh sách biến thể, trạng thái, phiên bản, lịch sử thay đổi | Toàn hệ thống |
| **Quy cách (Variant)** | Khuôn để khách thiết kế và sinh SKU riêng; hiển thị trên catalog (không giá) | 12, 13 |
| **Cấu hình in** | Model 3D, chất liệu, kích thước, khuôn 2D, vùng in, ràng buộc file, màu in của quy cách (§4.10): trình thiết kế, xem trước 3D, preflight và file mô tả thiết kế dùng | 12, 13 |
| **SKU riêng** | SKU thành phẩm của một khách, gắn design snapshot; mã hàng hoá nhỏ nhất dùng trên mọi chứng từ kho và bán hàng; tồn, nhập, xuất theo SKU này | 03, 05, 07, 08, 09, 11, 13, 14, 17, 20 |
| **Inventory Item** | Hồ sơ hàng vật lý của biến thể (1:1), **tạo tự động** khi sinh biến thể; với SKU riêng: quy cách thùng dùng cho nhập theo thùng, cất, nhãn giao và xếp xe; **thể tích thùng** dùng kiểm còn chỗ khi cất và tính bảng sức chứa kho ([06](../06-warehouse-map-slotting/README.md)) | 03, 05, 06, 07, 08, 09, 11, 20; 13 (ATP); 17 (thể tích Đơn sản xuất) |
| **Tình trạng bán được** | Hệ thống trả lời một SKU riêng có được đưa vào báo giá / đơn / Đơn sản xuất không (và có đúng khách sở hữu không), kèm lý do (`PRODUCT_NOT_PUBLISHED`, `PRODUCT_DISCONTINUED`, `VARIANT_NOT_PUBLISHED`, `SKU_NOT_ACTIVE`) *(✅ Chốt lại 2026-12-04 — vòng đời mới)* | 13, 14, 17 |
| **Danh sách sản phẩm có thể trùng** | Cảnh báo khi tạo / sửa (§4.3) | Người tạo |
| **Sự kiện** | Sản phẩm xuất bản / ngừng xuất bản / ngừng kinh doanh; quy cách xuất bản / ngừng xuất bản; SKU riêng được sinh | 13 Catalog, 20 Inventory Control |

---

## 4. Luồng nghiệp vụ từng bước (Step-by-step)

### 4.1. Danh mục dùng chung

> ✅ Đã chốt 2026-11-29: thương hiệu và từ điển thuộc tính do **Quản lý kinh doanh / System Admin** quản lý — thương hiệu bằng quyền ghi riêng tách khỏi quyền tạo / sửa sản phẩm, từ điển thuộc tính giữ quyền riêng vốn có; Sale chỉ đọc để chọn giá trị khi tạo sản phẩm (BR-22).

> *(✅ Chốt lại 2026-12-10 — [open-questions A12](../../open-questions/README.md))*: **bỏ cây danh mục và mẫu thuộc tính theo danh mục**. Sản phẩm đã là nhóm của các quy cách ([13](../../ecommerce/13-catalog/README.md), *✅ Chốt lại 2026-12-02*); một tầng danh mục bên trên không còn việc gì. Sản phẩm không còn danh mục; dữ liệu danh mục cũ bị xoá.

1. ~~**Cây danh mục**~~ — bỏ *(✅ Chốt lại 2026-12-10)*.
2. **Thương hiệu** — mã không đổi được; chỉ có **đang hoạt động / ngưng**. Thương hiệu ngưng không chọn được cho sản phẩm mới; sản phẩm đã gắn thì giữ.
3. **Từ điển thuộc tính** — mỗi thuộc tính có mã (chữ in hoa, số, `_`; ≤ 50) và **kiểu dữ liệu**:

   | Kiểu | Có danh sách giá trị | Làm trục biến thể |
   |------|----------------------|-------------------|
   | `TEXT`, `NUMBER`, `BOOLEAN` | Không | Không |
   | `SELECT` | Có | **Có** |
   | `MULTISELECT` | Có | Không |
   | `COLOR` | Có (mã màu `#RRGGBB`) | **Có** |

   - Thuộc tính hoặc giá trị **thôi dùng** bằng cách **ngưng** (giá trị ngưng không dùng được cho biến thể mới).
   - Xoá hẳn chỉ khi **không sản phẩm nào dùng**.
4. ~~**Mẫu thuộc tính theo danh mục**~~ — bỏ cùng danh mục *(✅ Chốt lại 2026-12-10)*: form tạo sản phẩm không điền sẵn trục / thuộc tính; người tạo tự chọn từ từ điển thuộc tính.

### 4.2. Khởi tạo bản nháp

1. **Tạo sản phẩm** — Quản lý kinh doanh / System Admin nhập mã, tên tiếng Việt, nhóm thuế, thương hiệu → `Draft` (loại `CUSTOMIZABLE`).
2. **Khai báo trục biến thể** — chọn các thuộc tính `SELECT` / `COLOR` làm trục (chỉ khi `Draft` và chưa biến thể nào có giá trị trục).
3. **Sinh quy cách** — hệ thống sinh **ma trận tổ hợp** (tối đa **100 tổ hợp mới mỗi lần**).
   - Không có trục: một **quy cách mặc định**, mã = mã sản phẩm.
   - Có trục: mã = `MÃSP-GIÁTRỊ-GIÁTRỊ` (ví dụ `LYPP-500ML-TRONG`). Mã trùng hoặc dài quá 64 ký tự thì bị từ chối, không tự thêm hậu tố. Cũng được nhập mã tay.
   - **Mã biến thể (SKU) duy nhất toàn hệ thống**; mỗi tổ hợp chỉ có một quy cách trong sản phẩm.
   - Mỗi biến thể **tự động có một Inventory Item**; người dùng không tạo thủ công.
4. **Khai báo thuộc tính mô tả** ở sản phẩm, **nhập giá trị ở từng quy cách** (có nút **"Áp dụng cho mọi quy cách"** — ghi cùng bộ giá trị cho mọi quy cách không `Obsolete`, ghi đè bộ cũ), **ảnh, đơn vị quy đổi** (có thể làm cả sau khi xuất bản — §4.6) *(✅ Chốt lại 2026-12-04)*. Gỡ một thuộc tính khỏi khai báo của sản phẩm thì giá trị của nó ở mọi quy cách cũng mất. Thương hiệu vẫn ở sản phẩm.
5. **Quy cách thùng & logistics** — Quản lý kho nhập trên Inventory Item của quy cách (§4.7); SKU riêng sinh sau sẽ kế thừa (§4.8).

### 4.3. Cảnh báo sản phẩm trùng

1. Khi tạo, sửa, xem sản phẩm (và ngay lúc gõ tên), hệ thống tìm sản phẩm **cùng thương hiệu, chưa ngừng kinh doanh** *(✅ Chốt lại 2026-12-10: bỏ điều kiện "cùng danh mục chính" — A12)*, có **tên trùng sau khi chuẩn hoá** (chữ thường, bỏ dấu tiếng Việt, `đ` → `d`, bỏ ký tự không phải chữ / số).
2. Kết quả là **cảnh báo, không chặn**. Chưa có thương hiệu thì không kiểm. Lỗi khi tìm không làm hỏng thao tác lưu.

### 4.4. ~~Gửi duyệt & duyệt (maker–checker)~~ — bỏ

> *(✅ Chốt lại 2026-12-04 — vòng đời mới)*: sản phẩm **không còn bước gửi duyệt / duyệt / từ chối** và không còn trạng thái `Pending Approval`, `Approved`. Quản lý kinh doanh / System Admin xuất bản thẳng từ `Draft` (§4.5); các điều kiện của bước gửi duyệt cũ chuyển thành điều kiện xuất bản. Bốn mắt chỉ còn ở ảnh (BR-12).

### 4.5. Xuất bản sản phẩm và từng quy cách

1. **Xuất bản sản phẩm** — Quản lý kinh doanh / System Admin chuyển `Draft` → `Published` *(✅ Chốt lại 2026-12-04 — vòng đời mới)*. Hệ thống kiểm theo thứ tự: có **thương hiệu** và có **nhóm thuế** *(✅ Chốt lại 2026-12-10: bỏ điều kiện danh mục — A12)* *(✅ Chốt lại 2026-12-04: bỏ tên tiếng Anh — sản phẩm chỉ có tên tiếng Việt từ 2026-11-27)*. **Không** đòi quy cách nào đã xuất bản: sản phẩm `Published` chưa có quy cách `Published` thì sàn chưa hiện gì, back-office nhắc "Chưa có quy cách nào trên sàn". Xuất bản sản phẩm **không** tự xuất bản quy cách `Draft`.
2. **Xuất bản từng quy cách** — Quản lý kinh doanh / System Admin chuyển quy cách `Draft` / `Unpublished` → `Published`, **từng quy cách một** ([13](../../ecommerce/13-catalog/README.md) BR-19). Điều kiện: sản phẩm **`Published`**, quy cách có slug và tiêu đề, có ít nhất một **ảnh đã đăng của chính quy cách**; **không** bắt buộc cấu hình in. Lần xuất bản đầu tiên **khoá mã và giá trị trục** của quy cách (BR-01). *(Thay "đánh dấu quy cách lên sàn / gỡ" của 2026-12-02: dấu lên sàn gộp vào trạng thái `Published` / `Unpublished` của quy cách.)*
3. **Ngừng xuất bản một quy cách** — Quản lý kinh doanh / System Admin chuyển `Published` → `Unpublished` (lý do không bắt buộc), ghi lý do ngừng **"tự thân"**. Quy cách rời sàn; không thiết kế mới, không gửi duyệt thiết kế, không sinh SKU riêng trên quy cách; SKU riêng sinh từ quy cách không báo giá / đặt đơn mới; đơn đang chạy đi tiếp. Thay cho **khoá quy cách** (`Blocked`) cũ.
4. Không kiểm giá: giá chuẩn của quy cách không bắt buộc, chỉ dùng nội bộ và không hiện trên sàn ([13](../../ecommerce/13-catalog/README.md) §4.2); giá bán chỉ có ở SKU riêng, trên báo giá / đơn / hợp đồng (§4.8).
5. **Slug** (đường dẫn trên cổng khách hàng) **thuộc quy cách** *(✅ Chốt lại 2026-12-02 — sản phẩm không còn slug / SEO)*: mặc định là **mã quy cách** viết thường (ký tự khác chữ / số thành `-`; trùng thì thêm hậu tố); **khoá sau lần đầu quy cách lên sàn**. SEO và slug (trước lần đầu) của quy cách sửa được ở mọi trạng thái trừ khi sản phẩm `Discontinued` / quy cách `Obsolete` — chỉ Quản lý kinh doanh / System Admin sửa (BR-22, *✅ 2026-11-29*).
6. Các quy cách **`Published`** của sản phẩm `Published` hiển thị cho mọi khách, **mỗi quy cách một mục** (không giá, không tồn). SKU riêng **không hiện cho khách khác**; chỉ khách sở hữu thấy SKU của mình, trong mẫu thiết kế của tôi (BR-20). Sàn **không hiển thị giá**, kể cả với SKU riêng (BR-06). Chi tiết hiển thị: [13 · Catalog](../../ecommerce/13-catalog/README.md).

### 4.6. Bảo trì sau khi xuất bản

1. **Thông tin chính** (tên, nhóm thuế, thương hiệu) **chỉ sửa được khi `Draft`**. Mã sản phẩm không bao giờ sửa được.
2. **Biến thể, ảnh, khai báo thuộc tính mô tả và giá trị của từng quy cách, đơn vị quy đổi** *(✅ Chốt lại 2026-12-04)* sửa được ở mọi trạng thái **trừ `Discontinued`** (sản phẩm) / `Obsolete` (quy cách) *(✅ Chốt lại 2026-12-04 — vòng đời mới)*. Trục biến thể chỉ đổi khi sản phẩm `Draft`.
3. **Thêm quy cách** cho sản phẩm đã xuất bản → quy cách mới ở `Draft`; Quản lý kinh doanh / System Admin **xuất bản** riêng khi đủ điều kiện (§4.5 mục 2). Các quy cách khác không ảnh hưởng.
4. **Ảnh** — Quản lý kinh doanh / System Admin tải lên → hệ thống **quét virus** (máy quét không chạy được thì coi như chưa sạch) → **người khác** (Quản lý kinh doanh / System Admin) đăng ảnh. Ảnh đầu tiên là ảnh bìa; chọn ảnh bìa khác thì ảnh cũ thôi làm bìa.
5. **Khoá lạc quan** — mọi thao tác sửa / đổi trạng thái gửi kèm **phiên bản** đang đọc; lệch phiên bản (người khác vừa sửa) → từ chối, phải tải lại.
6. **Lịch sử thay đổi** — mọi thay đổi ghi một dòng **không sửa, không xoá**: loại thay đổi, đối tượng (sản phẩm / biến thể / ảnh / quy đổi…), trạng thái trước → sau, lý do, các trường đổi, người, thời điểm. Xem được theo từng sản phẩm.

### 4.7. Hàng tồn kho của biến thể (Inventory Item)

1. **Quy cách thùng** — Quản lý kho khai báo:
   - **đơn vị thùng**: một đơn vị quy đổi, hệ số = **số cái chuẩn trong một thùng** (ví dụ *thùng* = 1.000 cái);
   - **kích thước thùng** (D×R×C) và **khối lượng thùng đầy**. Hệ thống tính **thể tích thùng** = D × R × C (m³) *(Đã chốt 2026-11-05)*.

   Quy cách thùng là căn cứ để kiểm đếm theo thùng khi nhập ([03](../03-receipt/README.md)), cất ([05](../05-putaway/README.md)), in nhãn giao ([08](../08-packing/README.md)) và lập kế hoạch xếp xe 3D ([09](../09-shipping/README.md)). **Thể tích và khối lượng thùng** là căn cứ kiểm **còn chỗ** khi cất (theo thể tích + tải trọng của bin — [05](../05-putaway/README.md)) và tính **Bảng sức chứa kho** (Đang chiếm, Sắp về — [06](../06-warehouse-map-slotting/README.md)). *(Đã chốt 2026-11-05)* **Mọi thùng đúng số cái chuẩn**: đơn vị sản xuất đóng thùng đúng số chuẩn; thùng có số lượng khác số chuẩn **không được nhận** ([03](../03-receipt/README.md)). Không có thùng ít hơn số chuẩn; mọi thùng của một SKU cùng kích thước và khối lượng.
2. **Mã vạch và cờ xoay.** *(✅ Chốt lại 2026-11-22: không khai khối lượng, kích thước một đơn vị — chỉ thùng có số đo, BR-03.)* **Đơn vị cơ sở không đổi được khi SKU còn tồn.**
3. **Chính sách tồn** — *(✅ Đã chốt 2026-11-05)* **mọi SKU riêng bắt buộc theo dõi theo lô**; chính sách cố định, không cấu hình. Không có chế độ không ghi lô, không theo dõi serial.
   - **Lô** là **lô sản xuất** = **mã Đơn sản xuất** của phiếu nhập; hệ thống **tự gán** khi nhập kho theo Đơn sản xuất ([03](../03-receipt/README.md) BR-03), người dùng không nhập / sửa. Thùng hàng hoàn **giữ lô gốc**. Lô dùng để truy vết ([20](../20-inventory-control/README.md)).
   - *(Đã chốt 2026-11-05)* Ly / bao bì **không có hạn dùng**: không theo dõi hạn dùng, không có cách xuất để chọn — phân bổ thùng luôn theo **FIFO** (ngày nhập); các thùng cùng ngày nhập thì chọn thùng gần nhất trên bản đồ kho (✅ 2026-11-29, [07](../07-picking/README.md) BR-03).
4. **Đơn vị quy đổi** — hệ số nguyên ≥ 1. Thôi dùng bằng cách ngưng. Đơn vị cơ sở (cái) là thuộc tính của Inventory Item, không phải một đơn vị quy đổi, nên không có gì để ngưng (*✅ Chốt lại 2026-11-25*). Khi đã có chứng từ dùng đơn vị đó, **hệ số và tên của đơn vị bị khoá**.

### 4.8. Sinh SKU thành phẩm theo mẫu của khách

1. **Kích hoạt** — khi **Điều phối sản xuất duyệt** (*✅ Chốt lại 2026-11-20*) một bản thiết kế khách tự làm ở [12](../../ecommerce/12-product-design/README.md) (thiết kế → `Approved`), hệ thống chốt bộ file (file mô tả thiết kế), sinh **design snapshot** và **một SKU riêng** trong **cùng một bước**, trong sản phẩm `CUSTOMIZABLE` của thiết kế.
2. **Dữ liệu của SKU:**
   - **khách sở hữu** (owner) — khách chủ sở hữu bản thiết kế;
   - **design snapshot** — tham chiếu bất biến tới bản thiết kế chốt;
   - **quy cách** — giá trị trục biến thể sao chép từ quy cách của thiết kế;
   - **mã SKU** do **Điều phối sản xuất nhập khi duyệt**, dạng **mã SKU của quy cách – đuôi** (ví dụ `LY-12OZ-XANH`), duy nhất toàn hệ thống, ≤ 64 ký tự; trùng thì không duyệt được cho tới khi đổi đuôi. *(✅ Chốt lại 2026-12-05 — thay cho mã tự sinh theo mã sản phẩm, mã khách và số thứ tự.)*
3. **Inventory Item** được tạo tự động (1:1). Đơn vị cơ sở, đơn vị quy đổi, **quy cách thùng** và cờ cho phép xoay **sao chép từ Inventory Item của quy cách**; sau đó sửa riêng được (§4.7). Chính sách tồn luôn theo lô (§4.7).
4. SKU sinh ra ở **`Active`** ngay (thiết kế đã qua preflight và Điều phối sản xuất duyệt ở 12), không qua bước nào nữa ở module này.
5. **Giá** — SKU riêng **chưa có giá** khi sinh; giá có trên **báo giá / đơn / hợp đồng** do Sale lập sau khi thương lượng với khách ([14](../../ecommerce/14-cart-and-order/README.md)). Quản lý kinh doanh có thể khai báo **bảng giá riêng nội bộ** ([13](../../ecommerce/13-catalog/README.md)) — chỉ nhân viên xem, làm giá gợi ý cho Sale. SKU chưa có bảng giá riêng thì Sale được gợi ý từ **giá chuẩn của quy cách** mà SKU được thiết kế trên đó ([13](../../ecommerce/13-catalog/README.md) §4.2); báo giá giảm quá ngưỡng so với giá tham chiếu cần Quản lý kinh doanh duyệt ([14](../../ecommerce/14-cart-and-order/README.md) BR-10) *(✅ Chốt lại 2026-11-26)*. Module này không lưu giá.
6. **Phạm vi sử dụng** — chỉ khách sở hữu thấy SKU trên cổng khách hàng; chỉ báo giá / đơn / Đơn sản xuất **của khách sở hữu** được dùng SKU này. Tồn, nhập kho, lấy hàng, xuất kho đều theo SKU này, **nguyên thùng**. SKU riêng **bán được** (báo giá, đơn mới) khi SKU `Active`, quy cách gốc `Published` và sản phẩm `Published` *(✅ Chốt lại 2026-12-04 — vòng đời mới)*; không bán được thì đơn đang chạy vẫn đi tiếp (BR-04).
7. **Sửa thiết kế** — **bản sửa** thiết kế được duyệt ([12](../../ecommerce/12-product-design/README.md)) → sinh **SKU riêng mới**. SKU cũ **vẫn `Active`** (tồn cũ vẫn bán được cho khách đó); Quản lý kinh doanh ngừng dùng (`Obsolete`) SKU cũ khi không còn cần.

8. **Xem và quản lý trên Backoffice** *(✅ Chốt lại 2026-12-28)*:
   - có **trang SKU khách** riêng, gồm danh sách SKU của mọi khách và trang chi tiết từng SKU. Danh sách lọc được theo SKU, tên, khách, sản phẩm, quy cách gốc, trạng thái, ngày tạo. Không có chỗ tạo tay: SKU chỉ có từ bước duyệt thiết kế;
   - trang chi tiết cho thấy khách sở hữu, sản phẩm, quy cách gốc, bản thiết kế đã duyệt và **cách in cố định theo bản duyệt**; tồn kho, giữ chỗ, nhập xuất, giá vốn, giá bán gần nhất hiện theo quyền xem của từng người. SKU `Active` mà sản phẩm hoặc quy cách gốc không `Published` thì trang nói rõ là không bán được;
   - trang chi tiết xem được bản thiết kế đã duyệt ở **2D và 3D** ([12](../../ecommerce/12-product-design/README.md) §4.4) và có khối **"File thiết kế"**: file mô tả thiết kế, file đặc tả, hướng dẫn sản xuất, ảnh **có dùng trong bản đã duyệt** và tệp gốc khách tải lên. Chỉ xem và tải về, không sửa, không thay file. Ai đọc được bản thiết kế ([12](../../ecommerce/12-product-design/README.md) BR-03) mới mở được file và 2D / 3D; người chỉ xem được SKU thì thấy ảnh và lý do *(✅ Chốt lại 2026-12-30)*;
   - SKU khách vẽ trên một quy cách hiện ở **trang quy cách đó**, không còn ở trang sản phẩm: SKU phụ thuộc vào quy cách. Trang quy cách cũng cho biết quy cách **in được những kiểu nào**, cùng số liệu với trang tra quy cách in;
   - ai xem được SKU riêng thì xem được ảnh bản thiết kế đã duyệt của nó: Quản lý kinh doanh và Điều phối sản xuất được thêm quyền **chỉ xem** này. Đổi trạng thái SKU vẫn chỉ Quản lý kinh doanh và System Admin (§2).

> ✅ Đã chốt 2026-11-05: chi tiết sinh SKU riêng — snapshot và SKU sinh trong cùng một bước khi bản thiết kế được duyệt (cập nhật 2026-11-05 — khách tự thiết kế, Quản lý kinh doanh duyệt thay cho khách xác nhận); ~~mã = mã sản phẩm – mã khách – số thứ tự~~ mã do Điều phối nhập khi duyệt *(✅ Chốt lại 2026-12-05)*; `Active` ngay, không qua duyệt sản phẩm; chưa có giá tới khi có báo giá; bản sửa thiết kế sinh SKU mới, SKU cũ vẫn `Active`; quy cách hoặc sản phẩm không còn dùng được (quy cách không `Published`, sản phẩm không `Published` — *(✅ Chốt lại 2026-12-04 — vòng đời mới)*) thì không sinh SKU và thiết kế không gửi duyệt được. Xem [open-questions](../../open-questions/README.md).

> ✅ Đã chốt 2026-11-05: quy cách phải có **quy cách thùng** trước khi thiết kế trên quy cách đó được **gửi duyệt** (preflight ở [12](../../ecommerce/12-product-design/README.md) §4.3), để SKU riêng sinh ra luôn có quy cách thùng; SKU riêng chưa có quy cách thùng thì không đưa vào Đơn sản xuất được. Xem [open-questions](../../open-questions/README.md).

### 4.9. Ngừng xuất bản, xuất bản lại, ngừng kinh doanh, xoá

> *(✅ Chốt lại 2026-12-04 — vòng đời mới)*: **ngừng xuất bản** thay cho cả "ẩn khỏi catalog" (`Published` → `Approved`) lẫn "tạm ngưng" (`Inactive`); không còn "tiếp tục". Mọi thao tác dưới do **Quản lý kinh doanh / System Admin**.

1. **Ngừng xuất bản sản phẩm** — `Published` → `Unpublished`, **lý do bắt buộc** (≤ 500 ký tự):
   - ẩn khỏi sàn; mọi quy cách `Published` → `Unpublished` với lý do ngừng **"do sản phẩm"** (hệ thống ghi);
   - chặn thiết kế mới, gửi duyệt thiết kế, sinh SKU riêng trên các quy cách; SKU riêng của sản phẩm **không báo giá, không đặt đơn mới**;
   - **đơn đang chạy đi tiếp** (kể cả Đơn sản xuất lập cho đơn đó, nhập kho, giao hàng); trạng thái SKU riêng không đổi.
2. **Xuất bản lại sản phẩm** — `Unpublished` → `Published` (cùng điều kiện §4.5 mục 1):
   - quy cách ngừng **"do sản phẩm"** tự về `Published`;
   - quy cách ngừng **"tự thân"** và quy cách `Draft` **giữ nguyên** — muốn lên sàn phải xuất bản từng cái (§4.5 mục 2).

   > ⚠️ Giả định: quy cách ngừng do sản phẩm mà lúc xuất bản lại **không còn đủ điều kiện** xuất bản quy cách (ví dụ ảnh của nó đã bị gỡ) thì ở lại `Unpublished` và back-office báo danh sách quy cách chưa lên lại. Xem [open-questions G19](../../open-questions/README.md).
3. **Ngừng kinh doanh** — `Draft` / `Published` / `Unpublished` → `Discontinued`, **lý do bắt buộc** (≤ 500 ký tự).
   - Hệ thống **cảnh báo, không chặn** nếu còn **dòng Đơn sản xuất đang mở** hoặc **dòng đơn chưa giao**, kèm danh sách chứng từ.
   - **Mọi quy cách và SKU riêng → `Obsolete`** (kể cả quy cách mặc định).
   - Báo giá, đơn và Đơn sản xuất mới bị chặn; chứng từ đang mở vẫn xử lý tiếp.
4. **Xoá** — chỉ sản phẩm `Draft` mà **chưa biến thể nào được chứng từ nào tham chiếu**. Sản phẩm khác: ngừng xuất bản hoặc ngừng kinh doanh.

### 4.10. Cấu hình in của quy cách (print config)

> ✅ Đã chốt 2026-11-05 (khách tự thiết kế): cấu hình in **vào phạm vi hiện tại** — là "khuôn" để khách tự thiết kế trên app ở [12](../../ecommerce/12-product-design/README.md). Xem [open-questions B8, B18](../../open-questions/README.md).
>
> ✅ Chốt lại 2026-12-01 *(thay bảng cấu hình in có lề an toàn, lề tràn của 2026-11-05 và tấm trải phẳng túi giấy — mép dán, gấp đáy — của 2026-11-18)*: cửa hàng **không phải bên sản xuất**. Cấu hình in chỉ để khách **thiết kế trên khuôn 2D** và **xem trước 3D**, rồi cửa hàng giao **file mô tả thiết kế** (hình nằm ở đâu trên sản phẩm) cho đơn vị sản xuất. **Lề tràn, lề an toàn, mép dán, đường bế, tấm trải phẳng của túi, tách màu** là việc **đơn vị sản xuất** làm khi dựng bản in ([12](../../ecommerce/12-product-design/README.md) §3). **Model 3D bắt buộc**. Xem [open-questions B35, B36, B48](../../open-questions/README.md).
>
> ✅ Chốt lại 2026-12-02: **chất liệu đọc từ model 3D** (không nhập tay) và xem trước 3D **giữ nguyên chất liệu của file** — hình in chỉ chồng lên trên, không vẽ lại vùng in theo một ô chất liệu riêng; thêm **màu in** (In màu / Chỉ in đen) thay cho "hệ màu" và "số màu tối đa" *(✅ Chốt lại 2026-12-23: bỏ "màu in", dùng lại **số màu tối đa** theo **cách in**)*. Chất liệu và màu in chỉ là **thông tin mô tả** cho đơn vị sản xuất, cửa hàng không ghi chỉ dẫn kỹ thuật in (lót trắng, tách màu…).
>
> ✅ Chốt lại 2026-12-03: **khoảng không in của túi đo từ model 3D như ly** — phần gấp miệng và dải sát đáy là phần thân túi nằm trên / dưới lưới vùng in, người dựng model quyết định; **không còn nhập tay "gấp miệng"**. **Quai túi** (và mọi chi tiết trang trí như gờ miệng ly) **không phải thông số của cấu hình in** — chỉ là hình trong model để xem trước 3D cho giống thật, không vào khuôn 2D, file mô tả thiết kế hay kích thước.

1. Với mỗi **quy cách** của sản phẩm `CUSTOMIZABLE`, **Quản lý kinh doanh** khai báo **cấu hình in**:

   | Thành phần | Mô tả | Bắt buộc |
   |------------|-------|----------|
   | **Model 3D** | File 3D (glTF nhị phân `.glb`) của quy cách, dựng **đúng kích thước thật**, đơn vị **mét** (theo chuẩn glTF); mỗi vùng in là một lưới riêng. Dùng để khách **xem trước 3D** và để **đo kích thước** sản phẩm | Có |
   | **Chất liệu** *(✅ 2026-12-02)* | **Đọc từ model 3D**: chất liệu (material) của lưới vùng in đặt tên `stock:<mã>`. Ly: `paper-white` (giấy), `kraft`, `pet-clear` (nhựa PET), `pp` (nhựa PP); túi: `kraft-white`, `kraft-brown`. Trông thế nào (màu, độ trong) là do file; mã chỉ để ghi tên chất liệu trên file đặc tả và tô nền khuôn 2D. Thiếu `stock:<mã>` hoặc mã lạ → từ chối lưu | Có (đọc từ model) |
   | **Kích thước sản phẩm** | **Đo từ hình học** của model 3D (toạ độ đỉnh — không lấy từ UV, vì UV không mang đơn vị đo): ly — đường kính miệng, đường kính đáy, chiều cao; túi — rộng mặt, hông, cao của **thân túi** (gồm phần gấp miệng và dải sát đáy; không tính quai — lưới tên `handle…`) | Có (đo từ model) |
   | **Khoảng không in** | Phần của sản phẩm không đặt hình, **đo từ lưới vùng in của model** (người dựng model đặt lưới vùng in tới đâu thì vùng in tới đó): ly — dải sát miệng và sát đáy; túi — **phần gấp miệng** (thân túi phía trên lưới vùng in) và **dải sát đáy** (thân túi phía dưới) *(✅ Chốt lại 2026-12-03)*. Chiều ngang không có khoảng không in: ly quấn trọn vòng thân, mỗi mặt in của túi rộng hết mặt túi | Có (đo từ model) |
   | **Khuôn 2D (template 2D)** | Bản trải phẳng thân sản phẩm theo **kích thước thật**, **hệ thống dựng** từ kích thước: ly — **hình quạt** (thân ly côn trải phẳng, khép đúng một vòng, không có mép dán); túi — **từng mặt** hình chữ nhật (trước, hông phải, sau, hông trái) | Hệ thống dựng |
   | **Vùng in (print area)** | Phần khuôn 2D được đặt hình = thân sản phẩm trừ khoảng không in | Hệ thống dựng |
   | **Chi tiết trang trí** *(✅ 2026-12-03)* | Quai túi, gờ cuộn miệng ly…: chỉ có trong model để xem trước 3D; **không** là thông số cấu hình in, không vào khuôn 2D, file mô tả thiết kế | Không |
   | **Ràng buộc file** | **Độ phân giải tối thiểu** ở kích thước thật, **định dạng** ảnh tải lên, **dung lượng tối đa** mỗi file, **font** được dùng | Có (hệ thống điền mặc định, Quản lý kinh doanh chỉnh được) |
   | **Cách in** *(✅ Chốt lại 2026-12-23, thay "Màu in" của 2026-12-02)* | Các cách in dùng được cho quy cách (ví dụ in lụa, in kỹ thuật số), mỗi cách in có **số màu tối đa**; khách chọn một cách in trong trình thiết kế. Màu nào cũng dùng được miễn không vượt số màu tối đa — cách in **1 màu** không bắt buộc màu đen và **dùng được nền hoạ tiết 1 màu**. Màu trắng trên chất liệu nền trắng không tính là màu in; trên mọi chất liệu khác, trắng là một màu *(✅ Chốt lại 2026-12-24)*. Ảnh khách tải lên **giữ nguyên**, không tự đổi màu; hệ thống tự đọc số màu và chặn khi vượt *(✅ Chốt lại 2026-12-24)*, ảnh không đọc được màu thì Điều phối sản xuất kiểm khi duyệt ([12](../../ecommerce/12-product-design/README.md) §4.3, §4.4) | Có |

   > ⚠️ Giả định: mặc định **300 DPI** ở kích thước thật; định dạng tải lên **PNG / JPEG / WEBP** *(cập nhật 2026-12-01 cho khớp hệ thống)*; dung lượng tối đa **50 MB mỗi file**. Xem [open-questions B34](../../open-questions/README.md).
2. **Khuôn 2D chỉ hiện hai đường** *(✅ Chốt lại 2026-12-01)*: đường **thân sản phẩm** và đường **vùng in** (màu đỏ); phần ngoài vùng in được phủ mờ. Khuôn 2D cuộn lại đúng thành thân sản phẩm của bản xem trước 3D, nên hình khách đặt trên 2D nằm đúng chỗ đó trên 3D.
3. File model 3D tải lên phải qua **quét virus** như ảnh sản phẩm (BR-18).
4. Quy cách **chưa có cấu hình in** (model 3D + kích thước) thì khách **không bắt đầu thiết kế được** trên quy cách đó (không có nút "Thiết kế" — [13](../../ecommerce/13-catalog/README.md)). Quy cách vẫn xuất bản lên sàn được (chỉ có "Chat với Sale"); xuất bản quy cách và xuất bản sản phẩm **không kiểm** cấu hình in (§4.5, *✅ Chốt lại 2026-12-02*).
5. Trình thiết kế, xem trước 3D, **preflight** (độ phân giải, phần tử nằm trong vùng in, định dạng, dung lượng, màu in) và **file mô tả thiết kế** ở [12](../../ecommerce/12-product-design/README.md) đều dựa trên cấu hình in này. Quy cách thùng vẫn bắt buộc trước khi gửi duyệt thiết kế (§4.8, [open-questions B25](../../open-questions/README.md)).
6. **Sửa cấu hình in** không ảnh hưởng bản thiết kế đã duyệt và SKU riêng (snapshot bất biến — [12](../../ecommerce/12-product-design/README.md) BR-08).

   > ⚠️ Giả định: bản thiết kế chưa duyệt (`Draft`, `Pending Review`) theo cấu hình in **hiện hành**; preflight chạy lại theo cấu hình mới khi khách gửi duyệt. Xem [open-questions B39](../../open-questions/README.md).
7. **Ngoài phạm vi (đơn vị sản xuất làm):** bản in sẵn sàng in — lề tràn, lề an toàn, đường bế, mép dán, tấm trải phẳng của túi, lót trắng cho ly trong, tách màu theo **kỹ thuật in**. **Phạm vi sau:** bảng màu in nhiều màu cố định (ví dụ chỉ đỏ, đen + trắng) *(✅ Chốt lại 2026-12-23: **cách in** và **số màu tối đa** đã có trong cấu hình in)*.
8. **Đổi màu in** của quy cách là đổi cái được in: bản thiết kế đang `Pending Review` trên quy cách đó phải gửi lại (preflight chạy theo màu in mới) — như đổi model 3D hay vùng in *(✅ 2026-12-02)*.

---

## 5. Trạng thái / Vòng đời (Lifecycle)

### 5.1. Trạng thái sản phẩm (Product status)

> *(✅ Chốt lại 2026-12-04 — vòng đời mới)*: bốn trạng thái `Draft` → `Published` ⇄ `Unpublished` → `Discontinued`. Bỏ `Pending Approval`, `Approved`, `Inactive` (gửi duyệt, duyệt, từ chối, ẩn, tạm ngưng, tiếp tục).

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Draft` (Nháp) | Đang soạn; sửa được mọi thông tin (trừ mã); chưa dùng được cho nghiệp vụ nào | → `Published` (xuất bản — có thương hiệu, nhóm thuế); → `Discontinued`; xoá (nếu chưa biến thể nào được tham chiếu) | Quản lý kinh doanh / System Admin |
| `Published` (Đã xuất bản) | Các quy cách `Published` hiện trên sàn; dùng được cho thiết kế, và qua SKU riêng: báo giá, đơn, Đơn sản xuất, nhập kho | → `Unpublished` (lý do bắt buộc; quy cách `Published` → `Unpublished` "do sản phẩm"), → `Discontinued` | Quản lý kinh doanh / System Admin |
| `Unpublished` (Ngừng xuất bản) | Ẩn khỏi sàn; chặn thiết kế mới, sinh SKU riêng, báo giá và đơn mới; đơn đang chạy đi tiếp | → `Published` (xuất bản lại; quy cách ngừng "do sản phẩm" tự lên lại), → `Discontinued` | Quản lý kinh doanh / System Admin |
| `Discontinued` (Ngừng kinh doanh) | Vĩnh viễn; mọi quy cách và SKU riêng `Obsolete` | *(cuối)* | Quản lý kinh doanh / System Admin |

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Published: Xuất bản (có thương hiệu, nhóm thuế)
    Published --> Unpublished: Ngừng xuất bản, có lý do (quy cách ngừng "do sản phẩm")
    Unpublished --> Published: Xuất bản lại (quy cách "do sản phẩm" tự lên lại)
    Draft --> Discontinued: Ngừng kinh doanh
    Published --> Discontinued: Ngừng kinh doanh
    Unpublished --> Discontinued: Ngừng kinh doanh
    Draft --> [*]: Xoá bản nháp
    Discontinued --> [*]
```

### 5.2. Trạng thái quy cách (biến thể theo trục)

> *(✅ Chốt lại 2026-12-04 — vòng đời mới)*: bốn trạng thái `Draft` → `Published` ⇄ `Unpublished`, → `Obsolete`. `Published` / `Unpublished` thay cho `Active` / `Blocked` và cho dấu "lên sàn / gỡ khỏi sàn".

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Draft` (Nháp) | Mới tạo; mã và giá trị trục còn sửa được; chưa hiện trên sàn | → `Published` (chỉ khi sản phẩm `Published`; có slug, tiêu đề, ít nhất một ảnh đã đăng của quy cách); → `Obsolete` | Quản lý kinh doanh / System Admin |
| `Published` (Đã xuất bản) | Hiện trên sàn cho mọi khách; khách thiết kế được (khi có cấu hình in — §4.10), gửi duyệt thiết kế, sinh SKU riêng | → `Unpublished` ("tự thân" — người; "do sản phẩm" — hệ thống khi sản phẩm ngừng xuất bản), → `Obsolete` | Quản lý kinh doanh / System Admin; Hệ thống |
| `Unpublished` (Ngừng xuất bản) | Ẩn khỏi sàn; không thiết kế mới, không gửi duyệt thiết kế, không sinh SKU riêng; SKU riêng sinh từ nó không báo giá / đặt đơn mới; đơn đang chạy đi tiếp. Ghi **lý do ngừng**: "do sản phẩm" hoặc "tự thân" | → `Published` (người bật tay khi sản phẩm `Published` và đủ điều kiện; hệ thống khi sản phẩm xuất bản lại — chỉ "do sản phẩm"), → `Obsolete` | Quản lý kinh doanh / System Admin; Hệ thống |
| `Obsolete` | Ngừng dùng vĩnh viễn; không nhận ảnh mới | *(cuối)* | Quản lý kinh doanh / System Admin; Hệ thống (khi sản phẩm ngừng kinh doanh) |

- **Mã và giá trị trục bị khoá từ lần xuất bản đầu tiên**; `Unpublished` không quay về `Draft`.
- Sản phẩm xuất bản **không** tự xuất bản quy cách `Draft`; xuất bản lại chỉ đưa lên lại quy cách ngừng "do sản phẩm".
- **Quy cách mặc định** không chuyển riêng sang `Obsolete` được (chỉ theo sản phẩm khi ngừng kinh doanh).

```mermaid
stateDiagram-v2
    [*] --> Draft: Sinh quy cách theo trục / thêm quy cách
    Draft --> Published: Xuất bản (sản phẩm Published)
    Published --> Unpublished: Ngừng tự thân / sản phẩm ngừng xuất bản
    Unpublished --> Published: Bật lại / sản phẩm xuất bản lại (chỉ "do sản phẩm")
    Draft --> Obsolete
    Published --> Obsolete: Ngừng dùng
    Unpublished --> Obsolete: Ngừng dùng
    Obsolete --> [*]
```

### 5.3. Trạng thái SKU riêng

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Active` | Sinh thẳng ở trạng thái này khi bản thiết kế được duyệt (quy cách gốc phải `Published`). Bán được khi quy cách gốc và sản phẩm đều `Published` (BR-04) | → `Blocked`, → `Obsolete` | Hệ thống (sinh); Quản lý kinh doanh / System Admin |
| `Blocked` | Khoá riêng SKU của một khách: không báo giá, đơn, Đơn sản xuất mới | → `Active`, → `Obsolete` | Quản lý kinh doanh / System Admin |
| `Obsolete` | Ngừng dùng vĩnh viễn | *(cuối)* | Quản lý kinh doanh / System Admin; Hệ thống (khi sản phẩm ngừng kinh doanh) |

Sản phẩm hoặc quy cách gốc ngừng xuất bản **không đổi trạng thái** SKU riêng — SKU chỉ tạm không bán được *(✅ Chốt lại 2026-12-04 — vòng đời mới)*.

```mermaid
stateDiagram-v2
    [*] --> Active: Sinh SKU riêng (thiết kế được duyệt ở 12)
    Active --> Blocked: Khoá
    Blocked --> Active: Mở khoá
    Active --> Obsolete: Ngừng dùng / sản phẩm ngừng kinh doanh
    Blocked --> Obsolete: Ngừng dùng / sản phẩm ngừng kinh doanh
    Obsolete --> [*]
```

---

## 6. Ràng buộc nghiệp vụ (Business Rules) & Edge case

### Business rules

- **BR-01:** **Mã sản phẩm không bao giờ đổi.** **Mã biến thể (SKU) và giá trị trục bị khoá từ lần quy cách xuất bản đầu tiên** *(✅ Chốt lại 2026-12-04 — vòng đời mới)*; chỉ được đổi thuộc tính mô tả. SKU duy nhất toàn hệ thống, tối đa 64 ký tự (chữ in hoa, số, `.`, `_`, `-`).
- **BR-02:** Chỉ xoá được sản phẩm `Draft` mà chưa biến thể nào được chứng từ tham chiếu. Sản phẩm khác chỉ được ngừng xuất bản / ngừng kinh doanh; thuộc tính đang dùng chỉ được ngưng.
- **BR-03:** **Quy cách thùng** *(Đã chốt 2026-11-04)*: SKU riêng phải có quy cách thùng — đơn vị thùng (**số cái chuẩn / thùng, cố định cho SKU** — BR-10, BR-11), kích thước thùng (→ thể tích thùng), khối lượng thùng đầy — kế thừa từ quy cách khi sinh (✅ đã chốt 2026-11-05, §4.8). *(✅ Chốt lại 2026-11-22)* Inventory Item **không có** khối lượng, kích thước một đơn vị cơ sở (trước đây là trường không bắt buộc): mọi số đo hệ thống dùng — cất hàng, bảng sức chứa kho, nhãn giao, xếp xe — là của **thùng**; vì vậy thùng chưa có kích thước, khối lượng thùng đầy thì **không nhập kho** theo Đơn sản xuất được ([03](../03-receipt/README.md) BR-13). Xem [open-questions C21](../../open-questions/README.md). **Mỗi SKU riêng chỉ có một quy cách thùng** *(✅ Đã chốt 2026-11-06)*: không hỗ trợ nhiều quy cách thùng / nhiều cấp đóng gói (ví dụ cái → cây → thùng, hoặc thùng 500 và thùng 1.000) trên cùng một SKU — đây là giới hạn có chủ đích, khớp với việc đơn vị sản xuất đóng thùng theo một chuẩn cố định cho mỗi loại ly / bao bì và kho không mở thùng. Khách cần kiểu thùng khác thì đó là **SKU riêng khác** (bản thiết kế / bản sửa được duyệt với quy cách thùng khác). Xem [open-questions A11](../../open-questions/README.md).
- **BR-04:** Chỉ quy cách **`Published`** của sản phẩm `Published` hiển thị trên catalog *(✅ Chốt lại 2026-12-04 — vòng đời mới)*. Chỉ **SKU riêng** `Active` có quy cách gốc `Published` và sản phẩm `Published` được đưa vào báo giá, đơn mới; quy cách không bao giờ. Sản phẩm / quy cách ngừng xuất bản không dừng đơn đang chạy: Đơn sản xuất lập cho đơn đã có vẫn lập, gửi được ([17](../../ecommerce/17-order-management/README.md) §4.3). Ngừng kinh doanh chặn cả Đơn sản xuất mới (§4.9).
- **BR-05:** Xuất bản sản phẩm đòi: thương hiệu, nhóm thuế *(✅ Chốt lại 2026-12-04: bỏ tên tiếng Anh — sản phẩm chỉ có tên tiếng Việt từ 2026-11-27; ✅ Chốt lại 2026-12-10: bỏ danh mục — A12)*; **không** đòi quy cách nào đã xuất bản. Xuất bản quy cách đòi: sản phẩm **`Published`**, slug, tiêu đề, ít nhất một ảnh đã đăng của quy cách; từng quy cách một — sản phẩm xuất bản không tự xuất bản quy cách `Draft` *(✅ Chốt lại 2026-12-04 — vòng đời mới)*. Slug **của quy cách** khoá sau lần đầu quy cách lên sàn *(✅ Chốt lại 2026-12-02)*.
- **BR-06:** Module này **không lưu giá**. Quy cách không có giá bán; SKU riêng có giá trên báo giá / đơn / hợp đồng ([14](../../ecommerce/14-cart-and-order/README.md)); **giá chuẩn nội bộ** của quy cách và bảng giá riêng nội bộ của SKU riêng khai báo ở [13](../../ecommerce/13-catalog/README.md) §4.2, chỉ là giá gợi ý / giá tham chiếu cho Sale *(✅ Chốt lại 2026-11-26: trước đây quy cách không có giá nào)*. Sàn không hiển thị giá *(Đã chốt 2026-11-05)*.
- **BR-07:** Mỗi biến thể có **đúng một** Inventory Item (1:1), tạo tự động khi sinh biến thể. Không bán combo / bundle ([G7](../../open-questions/README.md)).
- **BR-08:** Inventory Item chỉ chứa dữ liệu hàng vật lý và kiểm soát tồn; **không** chứa nội dung bán hàng.
- **BR-09:** Tồn kho có thể ghi nội bộ theo **đơn vị cơ sở** (cái) để truy vết; mọi màn hình nghiệp vụ, chứng từ và tồn khả dụng của SKU riêng hiển thị theo **số thùng** kèm số cái *(Đã chốt 2026-11-05)*. Hệ số quy đổi là số nguyên ≥ 1. Không sinh SKU mới cho từng quy cách đóng gói.
- **BR-10:** Đơn vị quy đổi đã có chứng từ dùng thì **không sửa được hệ số**. Với quy cách (khuôn), đổi quy cách thùng = khai báo đơn vị mới, ngưng đơn vị cũ. ✅ Đã chốt 2026-11-05: **số cái / thùng của SKU riêng bị khoá** khi SKU đã có tồn hoặc chứng từ (báo giá, đơn, Đơn sản xuất — dòng báo giá / đơn chốt số cái / thùng lúc lập, [14](../../ecommerce/14-cart-and-order/README.md) BR-08); quy cách thùng mới chỉ áp dụng cho SKU riêng sinh sau (bản sửa thiết kế được duyệt). Xem [open-questions](../../open-questions/README.md).
- **BR-11:** **Đơn vị bán là thùng, giá theo cái** *(Đã chốt 2026-11-05)*. Mỗi SKU riêng có **số cái chuẩn / thùng cố định** (hệ số của đơn vị thùng trong quy cách thùng). Số lượng trên báo giá, đơn, hợp đồng và Đơn sản xuất là **số thùng** (số nguyên ≥ 1); số cái của dòng = số thùng × số cái / thùng, hiển thị kèm. Đơn giá ghi **theo cái**; thành tiền dòng = số thùng × số cái / thùng × đơn giá cái; MOQ và bậc giá tính theo số thùng ([13](../../ecommerce/13-catalog/README.md), [14](../../ecommerce/14-cart-and-order/README.md)). Phân bổ một dòng = chọn **đủ N thùng** của SKU theo FIFO — ngày nhập ([07](../07-picking/README.md), [20](../20-inventory-control/README.md)). Xem [open-questions A9, C32](../../open-questions/README.md).
- **BR-12:** **Bốn mắt:** người đăng ảnh ≠ người tải ảnh. ~~Người duyệt sản phẩm ≠ người gửi duyệt~~ — sản phẩm không còn bước duyệt *(✅ Chốt lại 2026-12-04 — vòng đời mới)*.
- **BR-13:** Thông tin chính (tên, nhóm thuế, thương hiệu) chỉ sửa khi `Draft`. ~~Gửi duyệt đòi …; sản phẩm `Pending Approval` không sửa được gì~~ — điều kiện chuyển sang xuất bản (BR-05) *(✅ Chốt lại 2026-12-04 — vòng đời mới)*.
- **BR-14:** **Chỉ Quản lý kinh doanh / System Admin** thao tác trên sản phẩm, quy cách và SKU riêng (tạo, sửa, xoá nháp, ảnh, xuất bản, ngừng xuất bản, ngừng kinh doanh, khoá / ngừng dùng SKU riêng); **Sale chỉ xem** *(✅ Chốt lại 2026-12-04 — vòng đời mới)*. Ngừng xuất bản và ngừng kinh doanh sản phẩm **bắt buộc lý do**; ngừng xuất bản quy cách không bắt buộc. Sản phẩm ngừng xuất bản → quy cách `Published` ngừng **"do sản phẩm"**; xuất bản lại → chỉ quy cách "do sản phẩm" tự lên lại. Ngừng kinh doanh **cảnh báo** chứng từ đang mở nhưng **không chặn**.
- **BR-15:** Mọi sửa đổi gửi kèm phiên bản (khoá lạc quan); mọi thay đổi ghi lịch sử không sửa, không xoá.
- **BR-16:** Cảnh báo trùng sản phẩm chỉ **cảnh báo**, không chặn.
- **BR-17:** Đơn vị cơ sở không đổi khi SKU còn tồn. **Lô bắt buộc** *(✅ Đã chốt 2026-11-05)*: mọi SKU riêng theo dõi theo lô, không cấu hình, không có chế độ không ghi lô, không serial; lô là lô sản xuất = **mã Đơn sản xuất**, hệ thống tự gán khi nhập ([03](../03-receipt/README.md) BR-03); hàng hoàn giữ lô gốc. **Không theo dõi hạn dùng** *(Đã chốt 2026-11-05)*: cách xuất cố định FIFO theo ngày nhập.
- **BR-18:** Ảnh phải qua quét virus; máy quét không chạy được thì ảnh không được nhận là sạch.
- **BR-19:** **Một loại sản phẩm** *(Đã chốt 2026-11-04)*: mọi sản phẩm là `CUSTOMIZABLE`. **Quy cách chỉ là khuôn để in**: không tồn, không giá bán (chỉ có giá chuẩn nội bộ làm giá tham chiếu — BR-06, *✅ Chốt lại 2026-11-26*), không báo giá / đặt trực tiếp. Tồn, nhập, xuất, báo giá và đặt **chỉ qua SKU riêng**.
- **BR-20:** **SKU riêng** *(Đã chốt 2026-11-04; cập nhật 2026-11-05)*: sinh khi bản thiết kế được duyệt ở [12](../../ecommerce/12-product-design/README.md); gắn **đúng một khách** và **đúng một design snapshot**, không đổi được. Chỉ khách sở hữu thấy; chỉ báo giá / đơn / Đơn sản xuất của khách sở hữu được dùng SKU này. Mỗi lần một bản thiết kế được duyệt (kể cả bản sửa) sinh một SKU mới; nhiều SKU riêng được phép có cùng giá trị trục trong một sản phẩm.
- **BR-21:** **Cấu hình in** *(✅ Đã chốt 2026-11-05)*: do **Quản lý kinh doanh** khai báo theo từng quy cách (model 3D bắt buộc — chất liệu và khoảng không in đọc từ model *(✅ 2026-12-03 cho túi)*, ràng buộc file, màu in; khuôn 2D và vùng in hệ thống dựng từ kích thước đo trên model — §4.10). Cấu hình in chỉ mô tả **hình nằm ở đâu** trên sản phẩm; lề tràn, lề an toàn, mép dán, đường bế là việc của đơn vị sản xuất *(✅ Chốt lại 2026-12-01)*. Quy cách chưa có cấu hình in thì khách không thiết kế được; sửa cấu hình in không làm đổi snapshot / SKU riêng đã sinh. Kỹ thuật in là phạm vi sau.
- **BR-22:** **Quyền ghi thương hiệu, thuộc tính và nội dung sàn** *(✅ Đã chốt 2026-11-29; ✅ Chốt lại 2026-12-10: bỏ danh mục — A12)*. Tạo / sửa thương hiệu và **slug / SEO** ([13](../../ecommerce/13-catalog/README.md) BR-18) chỉ **Quản lý kinh doanh / System Admin** làm, bằng quyền ghi riêng — **không** đi theo quyền tạo / sửa sản phẩm. Từ điển thuộc tính vốn đã có quyền riêng của Quản lý kinh doanh / System Admin, giữ như cũ. Khi tách quyền, mọi vai trò làm được các việc này trước khi tách (kể cả vai trò tự tạo) **giữ** quyền mới, **trừ Sale**. Sale chỉ đọc các danh mục dùng chung; ~~Sale vẫn tạo, sửa, gửi duyệt sản phẩm nháp; bốn mắt khi duyệt sản phẩm giữ nguyên~~ — Sale không còn quyền trên sản phẩm, sản phẩm không còn bước duyệt (BR-14) *(✅ Chốt lại 2026-12-04 — vòng đời mới)*.

### Edge case cần lưu ý

| Tình huống | Hướng xử lý |
|------------|-------------|
| Gõ tên trùng một sản phẩm cùng thương hiệu | Hiện danh sách sản phẩm có thể trùng; người dùng tự quyết, không bị chặn |
| Hai người cùng sửa một sản phẩm | Người lưu sau bị từ chối vì lệch phiên bản; tải lại rồi sửa |
| Sai tên / thương hiệu sau khi đã xuất bản | Không sửa được thông tin chính; tạo sản phẩm mới đúng, ngừng kinh doanh sản phẩm cũ (cảnh báo chứng từ mở) |
| Thêm quy cách mới vào sản phẩm đang `Published` | Quy cách mới ở `Draft`, xuất bản riêng khi đủ điều kiện; quy cách hiện có không ảnh hưởng |
| Sinh ma trận quá 100 tổ hợp | Từ chối; sinh theo từng phần |
| Mã quy cách sinh tự động bị trùng hoặc quá 64 ký tự | Từ chối; nhập mã tay (SKU riêng: Điều phối đổi đuôi mã khi duyệt) |
| Gộp / tách SKU do sai khai báo | Không sửa trực tiếp; tạo SKU mới + điều chỉnh tồn có duyệt ([20](../20-inventory-control/README.md)), ngừng dùng SKU cũ |
| Sản phẩm `Discontinued` nhưng còn tồn kho / Đơn sản xuất đang mở | Đơn sản xuất và đơn đang mở tiếp tục; báo giá, đơn và Đơn sản xuất mới bị chặn; tồn còn lại xử lý bằng điều chỉnh tồn có duyệt ([20](../20-inventory-control/README.md)) |
| Đổi đơn vị cơ sở khi đã có tồn | Không cho đổi; tạo SKU mới |
| Đơn vị sản xuất đổi quy cách thùng (1.000 → 500 cái/thùng) | Khai báo đơn vị thùng mới trên quy cách, ngưng đơn vị cũ (BR-10). SKU riêng đã có tồn / chứng từ giữ số cái / thùng cũ; dùng quy cách thùng mới thì cần SKU riêng mới (✅ đã chốt 2026-11-05, BR-10) |
| Thùng sản xuất về có số cái khác số chuẩn của SKU | Không nhận thùng đó; trả lại đơn vị sản xuất ([03](../03-receipt/README.md)) |
| Quy cách chưa có quy cách thùng khi khách gửi duyệt thiết kế | Preflight không đạt, chặn gửi duyệt; Quản lý kho khai báo quy cách thùng trước (✅ đã chốt 2026-11-05, §4.8) |
| Quy cách chưa có khuôn in (cấu hình in: model 3D + kích thước) | Khách không bắt đầu thiết kế được trên quy cách đó; Quản lý kinh doanh khai báo cấu hình in (§4.10, BR-21) |
| Quy cách chưa có model 3D | Chưa có cấu hình in — khách không thiết kế được; Quản lý kinh doanh tải model 3D lên (§4.10, *✅ Chốt lại 2026-12-01*) |
| Đổi model 3D / khoảng không in / ràng buộc file khi quy cách đã có bản thiết kế | Bản `Approved` và SKU riêng không ảnh hưởng (snapshot bất biến); bản chưa duyệt theo cấu hình mới (⚠️ giả định §4.10) |
| Model 3D sai kích thước thật (ví dụ dựng theo cm) hoặc thiếu lưới vùng in | Từ chối lưu cấu hình in, báo lỗi cụ thể; Quản lý kinh doanh tải lại file đúng (§4.10) |
| Model 3D không có chất liệu `stock:<mã>` trên lưới vùng in, hoặc mã lạ | Từ chối lưu cấu hình in, báo lỗi cụ thể; sửa tên chất liệu trong Blender rồi tải lại (§4.10, *✅ 2026-12-02*) |
| Ảnh nhiễm virus / máy quét không chạy | Ảnh bị từ chối, tải lại sau |
| Người tải ảnh tự đăng ảnh của mình | Từ chối; người khác đăng |
| Ngừng xuất bản rồi xuất bản lại sản phẩm | Quy cách ngừng "do sản phẩm" tự lên lại; quy cách ngừng tự thân và quy cách `Draft` giữ nguyên, xuất bản từng cái (§4.9) |
| Ngừng xuất bản sản phẩm khi còn đơn / Đơn sản xuất đang chạy | Đơn đang chạy đi tiếp (kể cả Đơn sản xuất của đơn đó, nhập kho, giao); chỉ chặn báo giá, đơn mới (BR-04) |
| Xuất bản quy cách khi sản phẩm còn `Draft` / `Unpublished` | Từ chối; xuất bản sản phẩm trước (BR-05) |
| Sale định tạo / sửa sản phẩm hoặc xuất bản quy cách | Từ chối; chỉ Quản lý kinh doanh / System Admin (BR-14) |
| Bản sửa của một thiết kế đã có SKU được duyệt | Sinh SKU mới; SKU cũ giữ tồn và bán tiếp cho khách đó; Quản lý kinh doanh ngừng dùng SKU cũ khi hết nhu cầu |
| Sale định báo giá SKU riêng của khách A cho khách B | Từ chối (khác khách sở hữu); khách B cần thiết kế riêng ở [12](../../ecommerce/12-product-design/README.md) |
| Sale định báo giá trực tiếp một quy cách | Từ chối (BR-19); khách cần tự thiết kế và được duyệt để có SKU riêng ([12](../../ecommerce/12-product-design/README.md)) |
| Đổi quy cách thùng / logistics của quy cách sau khi đã sinh SKU riêng | Không lan sang SKU đã sinh; sửa riêng Inventory Item của từng SKU nếu cần |

---

## 7. Liên kết với các module khác

| Module | Quan hệ |
|--------|---------|
| [03 · Receipt](../03-receipt/README.md) | Nhập kho SKU riêng theo **số thùng**; quy cách thùng (số cái chuẩn / thùng) là căn cứ kiểm đếm — thùng lệch số chuẩn không nhận; mọi thùng mang lô = mã Đơn sản xuất, hệ thống tự gán (BR-17) |
| [05 · Putaway](../05-putaway/README.md) & [06 · Slotting](../06-warehouse-map-slotting/README.md) | **Kích thước thùng** (D × R × C) và cờ cho phép xoay để kiểm thùng vừa bin; **thể tích / khối lượng thùng** để kiểm còn chỗ (thể tích + tải trọng) khi chọn bin; thể tích thùng tính Bảng sức chứa kho |
| [07 · Picking](../07-picking/README.md) | Lấy nguyên thùng theo LPN của SKU riêng; phân bổ đủ số thùng của dòng đơn |
| [08 · Outbound Check & Labeling](../08-packing/README.md) | Kích thước / khối lượng thùng từ quy cách thùng in trên nhãn giao hàng |
| [09 · Shipping](../09-shipping/README.md) | Kế hoạch xếp xe 3D dùng kích thước / khối lượng thùng và cờ xoay |
| [11 · Intra-warehouse Transfer](../11-intra-warehouse-transfer/README.md) | Di chuyển nguyên thùng trong kho tham chiếu SKU riêng |
| [12 · Design Management](../../ecommerce/12-product-design/README.md) | Khách tự thiết kế trên **cấu hình in** của quy cách (khuôn 2D, vùng in, model 3D, ràng buộc file — §4.10); quy cách thùng là điều kiện gửi duyệt; Điều phối sản xuất duyệt thiết kế → sinh SKU riêng gắn design snapshot (§4.8) |
| [13 · Catalog](../../ecommerce/13-catalog/README.md) | Nội dung catalog và slug **của quy cách**, trạng thái `Published` của sản phẩm và **của từng quy cách** (BR-19 của 13); mỗi quy cách một mục cho mọi khách, nút "Thiết kế" trên quy cách có khuôn in; sàn không hiển thị giá; bảng giá riêng nội bộ cho SKU riêng và **giá chuẩn của quy cách** (giá gợi ý / giá tham chiếu cho Sale); chỉ khách sở hữu thấy SKU riêng; ATP tính trên Inventory Item |
| [14 · Quote, Order & Contract](../../ecommerce/14-cart-and-order/README.md) | Báo giá / đơn chỉ nhận SKU riêng bán được, của đúng khách sở hữu; số lượng theo **số thùng**, đơn giá theo cái (BR-11) |
| [16 · Sales Chat](../../ecommerce/16-sales-chat/README.md) | Khách gửi yêu cầu báo giá từ bản thiết kế đã duyệt (SKU riêng) qua chat với Sale ([12](../../ecommerce/12-product-design/README.md) §4.8) |
| [17 · Order Management](../../ecommerce/17-order-management/README.md) | Đơn sản xuất chỉ nhận SKU riêng bán được và có quy cách thùng; thể tích thùng × số thùng là thể tích Đơn sản xuất dùng so với Bảng sức chứa kho |
| [20 · Inventory Control](../20-inventory-control/README.md) | FIFO (ngày nhập), lô sản xuất để phân bổ đủ N thùng và truy vết; thùng LPN; tồn khả dụng theo số thùng kèm số cái |
