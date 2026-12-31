# 12 — Quản lý mẫu & thiết kế (Design Management)

> ✅ Đã chốt 2026-11-05 (khách tự thiết kế — thay quyết định 2026-11-04 "khách đưa mẫu, nhân viên thiết kế"): **chỉ khách tự thiết kế** trên app, trên **khuôn 2D** của quy cách, có **xem trước 3D**. Bỏ luồng khách đưa mẫu cho Sale, nhân viên thiết kế hộ, phân công người thiết kế. Khi khách gửi duyệt, hệ thống **tự kiểm (preflight)**; **Quản lý kinh doanh (Sales Manager)** duyệt kỹ thuật và kiểm duyệt nội dung *(✅ Chốt lại 2026-11-20: nay Điều phối sản xuất — §1 bước 3)*. Duyệt xong, hệ thống **tự xuất file in PDF/X** *(✅ Chốt lại 2026-12-01: nay chốt **file mô tả thiết kế** do trình thiết kế xuất — §3)*, chốt **design snapshot** và sinh **SKU thành phẩm riêng của khách**. **Đặt hàng từ bản thiết kế = yêu cầu báo giá** gửi Sale: khách vẫn không tự đặt, sàn vẫn ẩn giá ([13](../13-catalog/README.md), [14](../14-cart-and-order/README.md), [16](../16-sales-chat/README.md)). Xem [open-questions B18, B7, B8](../../open-questions/README.md).
>
> Đã chốt 2026-11-05: chứng từ gửi sản xuất là **Đơn sản xuất (Production Order)**, gửi cho **đơn vị sản xuất** (xưởng của công ty hoặc đối tác ngoài, ngoài hệ thống). Đơn sản xuất có bước **duyệt mẫu in** ([17](../17-order-management/README.md)): khách duyệt mẫu in thử theo file đã chốt; nếu khách cần **sửa file thiết kế** (không phải lỗi in) thì quay về module này tạo **bản sửa** và sinh **SKU riêng mới** (§4.7).
>
> ✅ Đã chốt 2026-11-06 (góp ý hội đồng): thêm **Dự án thiết kế (Design Project)**. Khách gom nhiều bản thiết kế của **một bộ nhận diện** (ví dụ ly 500ml, ly 700ml, túi giấy cho một chi nhánh mới) vào một dự án. Dự án có **thư viện tài nguyên dùng chung**, cho **gửi duyệt theo dự án** (Quản lý kinh doanh xem cả bộ, quyết định từng bản — *✅ Chốt lại 2026-11-20: nay Điều phối sản xuất*) và **yêu cầu báo giá cả dự án** (một báo giá nhiều dòng). Mỗi bản thiết kế vẫn thuộc một quy cách và đi theo vòng đời hiện có; dự án **không bắt buộc** *(✅ Chốt lại 2026-11-25: nay bắt buộc — BR-23)* (§4.9–§4.11, §5.4). Xem [open-questions B41](../../open-questions/README.md).
>
> ✅ Đã chốt 2026-11-25 *(thay "dự án không bắt buộc" của 2026-11-06)*: **mọi bản thiết kế thuộc đúng một dự án thiết kế** (BR-23). Tạo bản mới, bản sửa, bản nhân bản đều vào một dự án `Active`; không còn "gỡ khỏi dự án", chỉ còn **chuyển** sang một dự án `Active` khác. **Gửi duyệt theo dự án được kèm yêu cầu báo giá dự án** (BR-25): yêu cầu chứa được bản đang chờ duyệt hoặc bị trả lại; Sale chỉ lập báo giá khi **mọi dòng đã `Approved`** và được báo khi yêu cầu **đủ điều kiện báo giá**. Xem [open-questions B41, B42](../../open-questions/README.md).
>
> ✅ Đã chốt 2026-11-29: **Quản lý kinh doanh không tạo, không sửa bản thiết kế** và **không đóng yêu cầu báo giá** từ thiết kế — chỉ xem (BR-01, BR-25.3).
>
> ✅ Chốt lại 2026-11-30: bỏ việc Sale thiết kế hộ khách - chỉ khách tự thiết kế (thay phần tương ứng của quyết định 2026-11-29). Nhân viên, kể cả Sale phụ trách khách, **không tạo, không sửa** bản thiết kế của khách (BR-01, như mốc 2026-11-05); không có phiên làm hộ (§4.12, BR-26 bỏ). **Điều phối sản xuất** vẫn duyệt. Xem [open-questions B38, B49](../../open-questions/README.md).
>
> ✅ Chốt lại 2026-12-01 *(dự án mặc định — thay "tạo bản thiết kế bắt buộc chỉ định dự án" của BR-23.2, 2026-11-25)*: mọi bản thiết kế vẫn thuộc một dự án (BR-23.1), nhưng khách **không phải chọn hay tạo dự án trước** khi thiết kế. Khách bấm **"Thiết kế"** mà không chỉ định dự án thì hệ thống đưa bản thiết kế vào **dự án mặc định** của khách (**"Thiết kế của tôi"**), chưa có thì tự tạo; khách chuyển bản sang dự án khác bất cứ lúc nào (BR-23.4). Xem [open-questions B50](../../open-questions/README.md).
>
> ✅ Chốt lại 2026-12-01 *(thay "hệ thống xuất file in PDF/X-4 theo khuôn, có lề tràn, đường bế" của 2026-11-05 / 2026-11-18)*: cửa hàng **không phải bên sản xuất**. Module này để khách **thiết kế trên khuôn 2D** và **xem trước 3D** (khuôn 2D cuộn lại thành thân sản phẩm), rồi giao **file mô tả thiết kế** — hình nằm ở đâu trên sản phẩm — cho đơn vị sản xuất; **đơn vị sản xuất tự dựng bản in** (lề tràn, đường bế, mép dán, tấm trải phẳng của túi, lót trắng, tách màu). Bộ file do **trình thiết kế xuất khi khách gửi duyệt**; Điều phối sản xuất duyệt chính các file đó; khi duyệt, hệ thống đóng dấu file mô tả và sinh hướng dẫn sản xuất (§3, §4.3, §4.5). Khuôn 2D chỉ hiện đường **thân sản phẩm** và đường **vùng in**; preflight bỏ lề an toàn, lề tràn (BR-05). Model 3D bắt buộc ([01 §4.10](../../warehouse/01-product-creation/README.md)). Xem [open-questions B34, B35, B36, B48](../../open-questions/README.md).
>
> ✅ Chốt lại 2026-12-01 *(thay "gửi duyệt lẻ, gửi duyệt cả bộ từ 2 bản" của 2026-11-06 / 2026-11-25)*: **chỉ gửi duyệt theo dự án**. Khách chọn **từ 1 bản `Draft`** trong dự án rồi bấm "Gửi duyệt" — như chọn hàng trong giỏ; nút "Gửi duyệt" trong trình thiết kế mở lượt gửi với chính bản đang mở. Không còn đường gửi duyệt lẻ, không còn "Gửi duyệt và yêu cầu báo giá" từng bản: gửi duyệt kèm báo giá luôn mở / cộng dòng vào **yêu cầu báo giá dự án** (BR-25.1). Điều phối sản xuất vẫn duyệt từng bản (BR-20). Bản thuộc dự án đã đóng không gửi duyệt được; khách tạo bản sửa vào một dự án `Active` (BR-22, BR-23.3) (§4.3, §4.8, §4.10, BR-19, BR-23.7).
>
> ✅ Chủ dự án chốt 2026-12-03 (báo giá theo dự án — [open-questions D118, D119, D120, D121, D125](../../open-questions/README.md)): **yêu cầu báo giá có địa chỉ giao** (mặc định địa chỉ chính của khách); mỗi dự án có **một yêu cầu mở cho mỗi địa chỉ** (thay "một yêu cầu mở mỗi dự án"); khách hỏi lại **cùng bản thiết kế** đang có trong yêu cầu mở thì phải chọn **Đổi số thùng / Cộng thêm / Báo giá riêng** — không ghi đè lặng lẽ; dự án đang có báo giá dở thì khách chọn **"Gộp vào QT-…"** hoặc **"Báo giá riêng"** (BR-25.8 – BR-25.10, [14](../14-cart-and-order/README.md) BR-44). Bản thiết kế đang nằm trên **báo giá còn sống** hoặc **báo giá bổ sung đang mở** không chuyển dự án được (BR-23.4).

## 1. Mục đích (Purpose)

Cho **khách sỉ tự thiết kế** bản in (logo, nhận diện thương hiệu của quán đồ uống) lên ly và bao bì, rồi chốt bản thiết kế đó thành **bộ file in** và **SKU thành phẩm riêng** của khách. Luồng gồm các bước:

1. **Thiết kế** — Trên sàn ([13](../13-catalog/README.md)), khách chọn một **quy cách** đã có khuôn in ([01 §4.10](../../warehouse/01-product-creation/README.md)), tải ảnh / logo lên, đặt lên **khuôn 2D**, **xem trước 3D**, lưu và xem lại trong **mẫu thiết kế của tôi**.
2. **Gửi duyệt & kiểm tự động** — Trình thiết kế xuất bộ file từ bố cục; hệ thống **preflight**: độ phân giải ở kích thước in, nội dung nằm trong vùng in, định dạng và dung lượng file.
3. **Duyệt** — **Điều phối sản xuất** duyệt kỹ thuật và **kiểm duyệt nội dung** (bản quyền, nội dung không phù hợp): **Duyệt** hoặc **Trả lại** kèm lý do.

> ✅ Chốt lại 2026-11-20 *(thay "Quản lý kinh doanh duyệt")*: **Điều phối sản xuất duyệt bản thiết kế** của khách (cả bản lẻ lẫn lượt duyệt dự án, gồm kiểm duyệt nội dung). Điều phối sản xuất là người đứng giữa doanh nghiệp và đơn vị sản xuất — người chịu trách nhiệm file in có in được không — nên duyệt luôn file khách gửi; Quản lý kinh doanh chỉ còn khai báo **cấu hình in** của quy cách ([01 §4.10](../../warehouse/01-product-creation/README.md)). Xem [open-questions B46](../../open-questions/README.md).
4. **Chốt thiết kế** — Hệ thống **chốt bộ file** khách đã gửi (**file mô tả thiết kế** theo khuôn 2D, ảnh xem trước, đặc tả), đóng dấu file mô tả, sinh hướng dẫn sản xuất, chốt **design snapshot** và sinh **SKU thành phẩm riêng** của khách ([01](../../warehouse/01-product-creation/README.md)).
5. **Yêu cầu báo giá** — Từ bản đã duyệt, khách gửi **yêu cầu báo giá** cho Sale qua [chat](../16-sales-chat/README.md); Sale lập báo giá, đơn, hợp đồng ([14](../14-cart-and-order/README.md)).

Mọi bản thiết kế nằm trong một **dự án thiết kế (Design Project)** — bộ nhận diện của khách (BR-23); dự án chỉ có một bản vẫn đi đủ luồng trên. Khi cần **nhiều sản phẩm in cùng một bộ nhận diện**, khách tải logo / ảnh **một lần** vào thư viện của dự án và dùng lại cho mọi bản, **gửi duyệt theo dự án** (có thể kèm **yêu cầu báo giá**) để Điều phối sản xuất kiểm sự đồng bộ, và **yêu cầu báo giá cả dự án** để Sale lập một báo giá nhiều dòng khi mọi bản đã được duyệt (§4.9–§4.11).

Đầu ra:

- **Design snapshot** — bộ file xuất và nội dung thiết kế đã được duyệt, **bất biến**, mỗi file có **mã kiểm tra (checksum SHA-256)**.
- **SKU thành phẩm riêng của khách (customer-exclusive SKU)** — gắn với khách và snapshot; là **loại hàng duy nhất có tồn và được bán** (không có hàng trơn): tồn, nhập, xuất, báo giá, đơn hàng đều theo SKU này.

Snapshot (qua SKU riêng) được dùng ở các bước sau:

- **Báo giá, đơn hàng & hợp đồng:** [14](../14-cart-and-order/README.md).
- **Đơn sản xuất:** [17](../17-order-management/README.md) — bộ file chốt (file mô tả thiết kế) được đính kèm Đơn sản xuất gửi đơn vị sản xuất, đơn vị sản xuất tự dựng bản in từ đó; mẫu in thử (khi Đơn sản xuất bật cờ duyệt mẫu in) được in theo đúng bộ file này.

Ở mỗi lần gắn snapshot hoặc cấp link tải file, hệ thống kiểm lại checksum để chắc chắn đúng bộ file đã duyệt.

**Ngoài phạm vi — đơn vị sản xuất làm** *(✅ Chốt lại 2026-12-01)*: bản in sẵn sàng in — lề tràn, đường bế, mép dán, tấm trải phẳng của túi, lót trắng cho ly trong, chuẩn PDF/X.

**Ngoài phạm vi hiện tại (phạm vi sau):** tự tách màu theo **kỹ thuật in**; nhiều người cùng sửa một bản thiết kế; tách chủ thể khỏi **ảnh chụp có hậu cảnh** (cần AI). *(✅ Chốt lại 2026-12-23: **thư viện mẫu có sẵn** nay **trong phạm vi** — kho mẫu, §4.13, BR-27. ✅ Chốt lại 2026-12-24: **mẫu chữ nhiều phần** cũng trong phạm vi — BR-28; **xoá nền ảnh có nền một màu** cũng trong phạm vi — BR-29.)*

---

## 2. Actor liên quan

| Actor | Vai trò |
|-------|---------|
| **Khách hàng sỉ (B2B Customer)** — chủ sở hữu | Trên sàn: bấm **"Thiết kế"** ở một quy cách để tạo bản thiết kế; tải ảnh / logo, đặt lên khuôn 2D, thêm chữ, xem trước 3D; **lưu**, xem lại trong **mẫu thiết kế của tôi** ([13](../13-catalog/README.md)); xoá bản nháp; **gửi duyệt** (có thể kèm yêu cầu báo giá); **tạo bản sửa** từ bản đã duyệt; **yêu cầu báo giá** từ bản đã duyệt. Tạo và đóng **dự án thiết kế** (mọi bản thiết kế thuộc một dự án — BR-23), thêm bản, **chuyển bản** sang dự án khác, quản lý **thư viện tài nguyên** của dự án; **gửi duyệt theo dự án** (có thể kèm yêu cầu báo giá); **yêu cầu báo giá cả dự án**, bỏ dòng khỏi yêu cầu đang mở. Duyệt **mẫu in** của Đơn sản xuất ([17](../17-order-management/README.md)). |
| **Quản lý kinh doanh (Sales Manager)** | Khai báo **cấu hình in** (model 3D, khoảng không in, ràng buộc file) cho quy cách ([01 §4.10](../../warehouse/01-product-creation/README.md)). Không duyệt bản thiết kế, không thấy hàng chờ duyệt; bản đang chờ duyệt chỉ xem được qua yêu cầu báo giá đang mở (BR-03) *(✅ Chốt lại 2026-11-20: chuyển việc duyệt thiết kế sang Điều phối sản xuất; bỏ "duyệt và gửi Đơn sản xuất" — [17](../17-order-management/README.md) BR-23)*. **Không tạo, không sửa bản thiết kế** và **không đóng yêu cầu báo giá** từ thiết kế — chỉ xem yêu cầu *(✅ Đã chốt 2026-11-29)*. |
| **Nhân viên Sale (Sales Staff)** | **Nhận yêu cầu báo giá** từ bản thiết kế hoặc **cả dự án** qua [chat](../16-sales-chat/README.md); tra thiết kế đã duyệt và SKU riêng của khách để báo giá ([14](../14-cart-and-order/README.md)). Với yêu cầu cả dự án: được báo khi yêu cầu **đủ điều kiện báo giá** (mọi dòng đã `Approved`) rồi mới lập báo giá; **đóng yêu cầu** kèm lý do khi yêu cầu treo (BR-25). Không thiết kế, không sửa bản thiết kế của khách. |
| **Điều phối sản xuất (Production Coordinator)** *(thêm 2026-11-07)* | **Duyệt kỹ thuật + kiểm duyệt nội dung** bản thiết kế khách gửi: **Duyệt** hoặc **Trả lại** kèm lý do (quyền **Duyệt kỹ thuật thiết kế**); với **lượt duyệt dự án**, xem cả bộ cạnh nhau và kiểm thêm sự đồng bộ giữa các bản (§4.10) *(✅ Chốt lại 2026-11-20; trước đây Quản lý kinh doanh)*. Lập và gửi **Đơn sản xuất** cho SKU riêng ([17](../17-order-management/README.md)) — snapshot của SKU được đính kèm; tải file theo quyền. |
| **Đơn vị sản xuất** *(ngoài hệ thống — xưởng của công ty hoặc đối tác ngoài)* | Nhận bộ file chốt kèm Đơn sản xuất; **tự dựng bản in** (lề tràn, đường bế, mép dán, tách màu) từ file mô tả thiết kế; in **mẫu in thử** theo bộ file khi Đơn sản xuất cần duyệt mẫu in ([17](../17-order-management/README.md)); không thao tác trong module này. |
| **Hệ thống** | Tạo **dự án mặc định** của khách khi khách bắt đầu thiết kế mà không chọn dự án (BR-23.2); quét mã độc file tải lên; dựng xem trước 2D / 3D; **preflight** khi gửi duyệt; khi duyệt: **đóng dấu file mô tả thiết kế**, sinh hướng dẫn sản xuất, tính checksum, chốt snapshot, **sinh SKU thành phẩm riêng**. Kiểm lại checksum khi gắn báo giá / đơn / Đơn sản xuất và khi cấp link tải. Mở chat kèm thẻ yêu cầu báo giá (nhiều dòng khi yêu cầu cả dự án — [16](../16-sales-chat/README.md)). Chạy preflight từng bản khi gửi duyệt theo dự án, mở và tự đóng **lượt duyệt dự án**; mở **yêu cầu báo giá dự án** khi gửi cả bộ kèm yêu cầu, báo Sale khi yêu cầu đủ điều kiện báo giá, bỏ dòng của bản bị xoá (BR-25). Ghi lịch sử quyết định. |

- Khách là **người tạo duy nhất** của bản thiết kế; người duyệt luôn là nhân viên Điều phối sản xuất *(✅ Chốt lại 2026-11-20; trước đây Quản lý kinh doanh)*, nên người duyệt không bao giờ là người tạo.
- Khả năng nhìn thấy theo trạng thái: xem BR-03.

---

## 3. Input / Output

### Input

| Trường | Mô tả | Bắt buộc |
|--------|-------|----------|
| Khách hàng & chủ sở hữu | Tài khoản khách hàng đang đăng nhập, **thuộc đúng một khách sỉ** ([18](../18-customer-information/README.md)); hệ thống gán | Có |
| Sản phẩm & quy cách | Một sản phẩm in theo mẫu (`CUSTOMIZABLE`) và một **quy cách** (dung tích, chất liệu…) `Published` của sản phẩm `Published` *(✅ Chốt lại 2026-12-04 — vòng đời mới)*, **đã có khuôn in** ([01 §4.10](../../warehouse/01-product-creation/README.md)) | Có |
| **Cấu hình in của quy cách** | Do Quản lý kinh doanh khai báo ở [01 §4.10](../../warehouse/01-product-creation/README.md): **model 3D** (kích thước thật — đo kích thước, xem trước 3D), **khoảng không in**, **ràng buộc file** (độ phân giải tối thiểu ở kích thước in thật, định dạng, dung lượng tối đa); **khuôn 2D** và **vùng in** hệ thống dựng từ kích thước | Có (model 3D bắt buộc) |
| Tên thiết kế | ≤ 200 ký tự, khách đặt | Có |
| **Ảnh / logo tải lên** | File khách tải lên, đúng **định dạng** và **dung lượng** theo ràng buộc file của quy cách | Không khi lưu nháp; bản gửi duyệt phải có ít nhất một phần tử (ảnh hoặc chữ) |
| **Bố cục (layout)** | Các phần tử đặt trên khuôn 2D: ảnh (vị trí, góc xoay, kích thước), chữ (nội dung, phông, cỡ, màu, vị trí, góc xoay) | Có khi gửi duyệt |
| Yêu cầu báo giá *(tuỳ chọn)* | **Số thùng** mong muốn (số nguyên ≥ 1), **ngày giao mong muốn** (nếu có; *✅ 2026-12-04 — D141:* nêu được **nhiều ngày**, 0–20) — §4.8 | Không |
| **Dự án thiết kế** | Tên (≤ 200 ký tự), mô tả (≤ 2.000 ký tự, không bắt buộc); các bản thiết kế thuộc dự án — §4.9. Tạo bản thiết kế vào dự án khách chỉ định (`Active`, còn chỗ), không chỉ định thì vào **dự án mặc định** của khách (BR-23.2) | Có (hệ thống gán dự án mặc định khi khách không chọn) |
| **Tài nguyên dự án** | Logo / ảnh khách tải vào **thư viện** của dự án, dùng lại cho mọi bản trong dự án (BR-18) | Không |
| Yêu cầu báo giá cả dự án *(tuỳ chọn)* | Các bản được chọn trong dự án — `Pending Review`, bị trả lại (`Draft`) hoặc `Approved` (BR-25.2); khi kèm gửi duyệt theo dự án thì là các bản trong lô gửi (§4.10). **Số thùng** mong muốn từng bản (số nguyên ≥ 1), **một ngày giao mong muốn chung** (nếu có) — §4.11 | Không |
| **Quyết định duyệt** | **Duyệt** / **Trả lại**; nhận xét (≤ 2.000 ký tự) — bắt buộc khi Trả lại | Có (người duyệt) |

> ⚠️ Giả định: ràng buộc file mặc định khi Quản lý kinh doanh chưa chỉnh — độ phân giải tối thiểu **300 DPI** ở kích thước in thật; định dạng ảnh tải lên **PNG / JPEG / WEBP** *(cập nhật 2026-12-01)*; dung lượng tối đa **50 MB mỗi file**. Xem [open-questions B34](../../open-questions/README.md).

### Output

| Kết quả | Mô tả | Dùng bởi |
|---------|-------|----------|
| **Bản thiết kế (design)** | Trạng thái, quy cách, bố cục, ảnh tải lên, ảnh xem trước, kết quả preflight gần nhất, quyết định duyệt, phiên bản | Khách (chủ sở hữu), Điều phối sản xuất (người duyệt); Sale, Quản lý kinh doanh (theo BR-03 — bản đang chờ duyệt chỉ qua yêu cầu báo giá đang mở) *(✅ Chốt lại 2026-11-20: Quản lý kinh doanh không còn đọc bản đang chờ duyệt)* |
| **Kết quả preflight** | Đạt / Không đạt, kèm **danh sách lỗi cụ thể** (phần tử nào, lỗi gì) | Khách |
| **Bộ file xuất** | Trình thiết kế xuất khi khách gửi duyệt; khi duyệt hệ thống đóng dấu file mô tả và sinh hướng dẫn sản xuất; mỗi file một **vai trò** (bảng dưới) | [17](../17-order-management/README.md), khách, Sale |
| **Design snapshot** | Bộ file xuất + nội dung thiết kế (bố cục, ảnh gốc khách tải lên) lúc duyệt, checksum từng file và checksum cả bộ, người và thời điểm duyệt. Bất biến. | [14](../14-cart-and-order/README.md), [17](../17-order-management/README.md) |
| **SKU thành phẩm riêng của khách** | SKU mới thuộc sản phẩm và quy cách của bản thiết kế, gắn khách sở hữu và snapshot; chỉ khách đó thấy và được báo giá / đặt | [01](../../warehouse/01-product-creation/README.md), [13](../13-catalog/README.md), [14](../14-cart-and-order/README.md), [17](../17-order-management/README.md), [03](../../warehouse/03-receipt/README.md), [20](../../warehouse/20-inventory-control/README.md) |
| **Yêu cầu báo giá** | Số thùng, ngày giao mong muốn, gắn bản thiết kế / SKU riêng; hiện thành **thẻ yêu cầu báo giá** trong chat | [16](../16-sales-chat/README.md), [14](../14-cart-and-order/README.md) |
| **Dự án thiết kế** | Tên, mô tả, trạng thái (`Active` / `Archived`), danh sách bản thiết kế kèm trạng thái và ảnh xem trước, thư viện tài nguyên | Khách (chủ sở hữu); Điều phối sản xuất (người duyệt), Sale thấy **tên dự án** làm ngữ cảnh (BR-17) |
| **Lượt duyệt dự án** | Các bản gửi duyệt cùng lúc từ một dự án; hiện thành **một mục** trong hàng chờ duyệt; tự đóng khi mọi bản đã có quyết định (§4.10) | Điều phối sản xuất |
| **Yêu cầu báo giá cả dự án** | Dự án, các dòng (bản thiết kế, số thùng, **trạng thái hiện tại** của bản và lý do trả lại nếu có), ngày giao mong muốn chung, số dòng đã duyệt trên tổng số dòng; hiện thành **thẻ yêu cầu báo giá nhiều dòng** trong chat | [16](../16-sales-chat/README.md), [14](../14-cart-and-order/README.md) |
| **Lịch sử quyết định** | Mọi bước của bản thiết kế (BR-13, §5.3) và của dự án (§5.4) | Điều phối sản xuất, Sale, kiểm toán |
| **Link tải file** | Link ngắn hạn, cấp theo quyền; file trong snapshot chỉ cấp khi checksum còn khớp | Khách, Sale, Quản lý kinh doanh, Điều phối sản xuất, đơn vị sản xuất (qua Đơn sản xuất) — mỗi người trong phạm vi BR-03 |

**Vai trò của file trong bộ file xuất:**

| Vai trò | Nội dung | Người dùng chính |
|---------|----------|------------------|
| `PRINT_READY` | **File mô tả thiết kế** (PDF) theo khuôn 2D, **kích thước thật**: đường thân sản phẩm và đường vùng in, ảnh / chữ đặt **đúng vị trí, kích thước** khách đã chọn; **một trang mỗi vùng in** (ly: hình quạt thân ly; túi: từng mặt). **Không có** lề tràn, đường bế, mép dán, tấm trải phẳng — đơn vị sản xuất tự dựng bản in từ file này *(✅ Chốt lại 2026-12-01; mã vai trò giữ `PRINT_READY`)* | Đơn vị sản xuất (qua Đơn sản xuất) |
| `CUSTOMER_PREVIEW` | Ảnh xem trước 2D và 3D | Khách, Điều phối sản xuất, Sale |
| `TECHNICAL_SPEC` | **File đặc tả thiết kế** sinh từ cấu hình in và bố cục, nhiều trang **A4 ngang**: quy cách, **chất liệu** và **cách in** đã chọn — chỉ ghi tên, không kèm chỉ dẫn kỹ thuật in *(✅ 2026-12-02; ✅ Chốt lại 2026-12-23: cách in thay cho "màu in")*, kích thước sản phẩm và vùng in, vị trí / kích thước / màu từng phần tử, độ phân giải hiệu dụng của từng ảnh, phông và mã màu chữ, **ô xác nhận bản in thử** | Điều phối sản xuất, đơn vị sản xuất |
| `PRODUCTION_INSTRUCTION` | Hướng dẫn sản xuất **sinh mặc định từ quy cách thùng** (số cái / thùng, kích thước, khối lượng thùng — [01](../../warehouse/01-product-creation/README.md)) và yêu cầu đóng thùng (đơn vị sản xuất đóng thùng trước khi giao về kho) | Đơn vị sản xuất |

**Tệp gốc của khách** — ảnh, logo khách tải lên mà bố cục đã duyệt dùng (nằm trong design snapshot) được **gửi kèm bộ file** cho đơn vị sản xuất qua Đơn sản xuất ([17](../17-order-management/README.md)), cùng cơ chế link tải có kiểm checksum (BR-10): nhà in cần logo gốc để tách màu khi in màu pha (flexo, in khô).

> ✅ Chốt lại 2026-12-01 *(thay giả định file in chuẩn **PDF/X-4**, OutputIntent FOGRA39, lề trắng, dải thông tin và bảng hộp trang của 2026-11-18)*: `PRINT_READY` là **file mô tả**, không theo chuẩn PDF/X; đơn vị sản xuất dựng file in theo chuẩn và máy in của mình. Xem [open-questions B35](../../open-questions/README.md).

---

## 4. Luồng nghiệp vụ từng bước (Step-by-step)

### 4.1. Bắt đầu thiết kế

1. Trên **trang chi tiết quy cách** ([13](../13-catalog/README.md) §4.4 — *✅ Chốt lại 2026-12-02: sàn hiển thị theo quy cách*), khách bấm **"Thiết kế"**. Nút chỉ có ở quy cách **đang trên sàn** (quy cách và sản phẩm `Published` — [13](../13-catalog/README.md) BR-19, *(✅ Chốt lại 2026-12-04 — vòng đời mới)*) **đã có khuôn in** (cấu hình in: model 3D + kích thước — [01 §4.10](../../warehouse/01-product-creation/README.md)).
2. Hệ thống tạo **bản thiết kế** ở `Draft`, chủ sở hữu là tài khoản khách đang đăng nhập (BR-01), gắn sản phẩm, quy cách và **dự án** — dự án khách chọn (một dự án `Active` của chính khách, còn chỗ), không chọn thì **dự án mặc định** "Thiết kế của tôi" của khách, chưa có thì hệ thống tự tạo (BR-23.2); khách đặt tên (đổi được khi còn `Draft`).
3. Khách cũng tạo bản thiết kế mới từ **mẫu thiết kế của tôi** (chọn dự án, sản phẩm, quy cách), **ngay trong một dự án thiết kế** (§4.9), hoặc tạo **bản sửa** từ bản đã duyệt (§4.7).

> ⚠️ Giả định: mỗi khách có tối đa **50 bản `Draft`** cùng lúc; bản `Draft` lâu không hoạt động **không tự xoá**. Xem [open-questions B37](../../open-questions/README.md).

### 4.2. Thiết kế trên khuôn 2D & xem trước 3D

4. Trình thiết kế hiện **khuôn 2D** của quy cách theo kích thước thật với **hai đường**: đường **thân sản phẩm** và đường **vùng in** (màu đỏ); phần ngoài vùng in được phủ mờ ([01 §4.10](../../warehouse/01-product-creation/README.md)). Ly: một khuôn hình quạt; túi: từng mặt.

   *(✅ Chốt lại 2026-12-26)* Ly in theo **khung chữ nhật** thì trình thiết kế hiện **hình chiếc ly** phía sau khung để khách biết hình nằm chỗ nào trên ly. Hình ly lấy từ **model 3D** của quy cách, chỉ để nhìn: **không in ra**, không tính vào số màu. Phần hình lấn ra ngoài khung được làm mờ. Không hiện hình ly sau khuôn hình quạt, sau mặt túi, và khi xem cả hai mặt ly cùng lúc.

   *(✅ Chốt lại 2026-12-26)* Trình thiết kế **chờ tải xong model 3D rồi mới mở** cho khách thiết kế: tải xong lúc nào mở lúc đó, tối đa **15 giây**. Tải lỗi hoặc quá 15 giây thì **không mở**; khách bấm **"Thử lại"** hoặc quay về dự án. Không phải chờ khi thiết bị không dựng được 3D, và khi chỉ mở bản thiết kế để xem.
5. Khách **tải ảnh / logo lên** (hệ thống quét mã độc, kiểm định dạng và dung lượng ngay — BR-04), đặt lên khuôn: **kéo, xoay, đổi kích thước**; **thêm chữ**; chọn **nền hoạ tiết** và **hình mẫu** từ **kho mẫu** (§4.13 — *✅ Chốt lại 2026-12-23*), chọn **mẫu chữ** nhiều phần rồi sửa lời, đổi màu từng phần (*✅ Chốt lại 2026-12-24*). Ảnh có **nền một màu** thì khách **xoá nền** được ngay trong trình thiết kế (BR-29, *✅ Chốt lại 2026-12-24*).
6. Khách **xem trước 3D** bố cục trên **model 3D** của quy cách: khuôn 2D cuộn lại đúng thành thân sản phẩm, nên hình nằm trên 3D đúng chỗ đã đặt trên 2D.

   > ⚠️ Giả định: xem trước 3D dựng **phía trình duyệt của khách**, có **ảnh tĩnh dựng sẵn** làm dự phòng khi thiết bị không dựng được. Model 3D bắt buộc trong cấu hình in *(✅ Chốt lại 2026-12-01)*. Xem [open-questions B7, B36](../../open-questions/README.md).
7. Khách **lưu**. Mỗi lần lưu tăng **phiên bản** bản thiết kế (BR-11). Bản `Draft` sửa tự do, không giới hạn số lần lưu.
8. Khách xem lại mọi bản thiết kế của mình (mọi trạng thái trừ `Archived`) trong **mẫu thiết kế của tôi** ([13](../13-catalog/README.md)).
9. Khách **xoá bản nháp** → `Archived` (BR-16). Chỉ bản `Draft` xoá được.

### 4.3. Gửi duyệt & kiểm tự động (preflight)

10. Khách **gửi duyệt qua dự án** của bản thiết kế (§4.10): chọn **một hoặc nhiều** bản `Draft` trong dự án rồi bấm **"Gửi duyệt"** — nút "Gửi duyệt" trong trình thiết kế mở lượt gửi đó với chính bản đang mở; có thể **kèm yêu cầu báo giá dự án** (§4.11) *(✅ Chốt lại 2026-12-01: chỉ gửi duyệt theo dự án, cho phép từ 1 bản; trước đây có thêm đường gửi duyệt lẻ và gửi cả bộ từ 2 bản)*. Với mỗi bản, **trình thiết kế xuất bộ file** từ phiên bản đang lưu: `PRINT_READY` (file mô tả thiết kế), `CUSTOMER_PREVIEW`, `TECHNICAL_SPEC` (§3); bộ file phải khớp bố cục và cấu hình in hiện hành, lệch thì khách xuất lại *(✅ Chốt lại 2026-12-01)*. Hệ thống chạy **preflight** trên phiên bản đang lưu (BR-05):
    - có ít nhất một phần tử trên khuôn;
    - mỗi ảnh đạt **độ phân giải tối thiểu ở kích thước in thật** (theo ràng buộc file của quy cách);
    - mọi ảnh, chữ, logo nằm **trong vùng in**; riêng **nền phủ kín vùng in** được cắt theo vùng in *(✅ Chốt lại 2026-12-01: bỏ lề an toàn, lề tràn)*;
    - mọi file đúng **định dạng**, **dung lượng**;
    - **số màu** của bản thiết kế không vượt **số màu tối đa của cách in** khách đã chọn ([01 §4.10](../../warehouse/01-product-creation/README.md)), tính cả màu của chữ, viền chữ, nét vẽ, nền, hình mẫu, miếng lót và ảnh; vượt thì **không đạt**, hoặc để Điều phối sản xuất quyết khi duyệt nếu cách in cho phép. Màu nào cũng dùng được, kể cả cách in **1 màu** (không bắt buộc màu đen) và nền hoạ tiết 1 màu *(✅ Chốt lại 2026-12-23, thay luật chỉ dùng màu đen của 2026-12-02)*;
    - **màu của ảnh do hệ thống tự đọc** *(✅ Chốt lại 2026-12-24, thay việc khách tự khai kiểu ảnh và mực của ảnh)*: khách không phải chọn gì, trình thiết kế chỉ hiện "Ảnh này dùng N màu". Màu trong ảnh **gần như trùng** màu của chữ hay hình bên cạnh (ví dụ logo đen và chữ đen) thì tính là **một** màu; **các màu đen** thì luôn là một màu, kể cả khi mã màu khác nhau (đen của logo thường là #231F20, đen của chữ là #000000), vì xưởng in cùng một mực đen — xanh đen, nâu đen, xám đậm vẫn tính riêng *(✅ Chốt lại 2026-12-25)*. Ảnh **vượt số màu thì không đạt**, kể cả khi số màu chỉ là ước tính. **Ảnh chụp, ảnh chuyển màu** in bằng 4 màu; cách in chỉ in màu đặc thì ảnh đó **không đạt**. Cách in đã đặt "Điều phối sản xuất quyết" thì vẫn gửi được. Lời báo nêu tên ảnh, các màu đọc được, vượt mấy màu và cách xử lý: ảnh ít màu hơn, đổi cách in, hoặc **liên hệ Sale** nếu thấy hệ thống đọc sai;
    - **màu trắng** *(✅ Chốt lại 2026-12-24)*: chất liệu nền trắng thì màu trắng không tính; **mọi chất liệu khác thì trắng là một màu**, kể cả nền trắng của ảnh. Ảnh có nền trắng đặt trên chất liệu không trắng thì nhắc khách phần nền sẽ được in thành ô trắng (chỉ nhắc, không chặn), kèm nút **xoá nền ảnh** (BR-29). Riêng cách in **không có mực trắng** trên chất liệu không trắng: màu trắng **trong ảnh** (logo lẫn ảnh chụp) để trống, lộ màu của chất liệu, không tính là một màu và **vẫn gửi được**, hệ thống nhắc khách và **đánh dấu cho Điều phối sản xuất** khi duyệt, nói rõ nếu ảnh **chỉ có màu trắng** (in ra không thấy gì) *(✅ Chốt lại 2026-12-25)*; **chữ, hình, nền** mà khách tự chọn màu trắng thì **không đạt**, vì không in ra được;
    - ảnh **không đọc được màu** thì vẫn gửi được, đánh dấu để Điều phối sản xuất kiểm (*✅ Chốt lại 2026-12-24*);
    - quy cách và sản phẩm **còn dùng được** (quy cách `Published`, sản phẩm `Published` — ✅ Chốt lại 2026-12-04 — vòng đời mới) và quy cách **đã có quy cách thùng** ([01](../../warehouse/01-product-creation/README.md)) — ✅ đã chốt 2026-11-05, xem [open-questions B25](../../open-questions/README.md).
11. **Không đạt** → hệ thống báo **lỗi cụ thể** (phần tử nào, lỗi gì, ví dụ "logo.png chỉ đạt 180 DPI ở kích thước in, cần ≥ 300"); bản thiết kế **vẫn `Draft`**, khách sửa rồi gửi lại.
12. **Đạt** → `Pending Review`. Bản thiết kế **khoá sửa** (BR-07); hệ thống báo cho Điều phối sản xuất (hàng chờ duyệt).

### 4.4. Duyệt kỹ thuật & kiểm duyệt nội dung

> ✅ Chốt lại 2026-11-20: người duyệt là **Điều phối sản xuất** (trước đây Quản lý kinh doanh) — §1 bước 3, [open-questions B46](../../open-questions/README.md).

13. Điều phối sản xuất mở bản `Pending Review`: xem bố cục trên khuôn 2D, xem trước 3D, kết quả preflight, ảnh gốc khách tải lên. Kiểm:
    - **kỹ thuật** — khả năng in: vị trí, kích thước so với khuôn, độ rõ của ảnh, chữ quá nhỏ / quá sát mép; ảnh mà hệ thống **không đọc được màu** hoặc chỉ **ước tính** thì xem có in được bằng số màu của cách in đã chọn không — không được thì **Trả lại** kèm lý do; ảnh **có màu trắng** mà cách in không có mực trắng thì xem phần trắng bị lộ màu chất liệu có chấp nhận được không *(✅ Chốt lại 2026-12-25)* *(✅ 2026-12-02: hệ thống không tự đổi màu ảnh; ✅ Chốt lại 2026-12-24: ảnh đọc được đã kiểm từ lúc gửi duyệt)*;
    - **nội dung** — bản quyền, nhãn hiệu của bên thứ ba, nội dung không phù hợp ([open-questions B6](../../open-questions/README.md)).

    Màn xem 2D và 3D trên Backoffice *(✅ Chốt lại 2026-12-30)*:
    - 2D và 3D dựng từ **chính file mô tả thiết kế khách đã gửi** và **model 3D** của quy cách (bản đã duyệt: model đông cứng trong snapshot). Khách không phải gửi thêm file; bản gửi trước ngày này cũng xem được;
    - 3D chỉ để xem **vị trí và bố cục**, không phải màu in thật; màn hình ghi rõ điều này;
    - file đã gửi không còn khớp bố cục, cấu hình in hoặc quy tắc in hiện tại (duyệt sẽ bị từ chối) thì **không dựng 2D / 3D**: màn hình báo file đã cũ và cần trả lại khách, kèm ảnh khách gửi;
    - bản không có model 3D: thẻ 3D hiện ảnh khách gửi kèm lý do, thẻ 2D vẫn xem được (nền xám vì không đọc được màu vật liệu);
    - xem 3D **không bắt buộc** trước khi quyết định; ai đọc được bản thiết kế theo BR-03 thì xem được, không thêm quyền.
14. Điều phối sản xuất chọn (BR-06):
    - **Duyệt** (nhận xét không bắt buộc) → §4.5;
    - **Trả lại** kèm **lý do** (bắt buộc, ≤ 2.000 ký tự) → bản thiết kế về `Draft`; khách thấy lý do ở mẫu thiết kế của tôi, sửa rồi gửi duyệt lại (preflight chạy lại).
15. Quyết định gắn với **đúng phiên bản** đang chờ duyệt (BR-11).

### 4.5. Chốt thiết kế: chốt bộ file, snapshot & SKU riêng

16. Khi Điều phối sản xuất **Duyệt**, hệ thống làm trong **cùng một bước** (BR-09):
    - **chốt bộ file** khách đã gửi duyệt (`PRINT_READY` — file mô tả thiết kế, `CUSTOMER_PREVIEW`, `TECHNICAL_SPEC` — §4.3), **đóng dấu** file mô tả thiết kế và **sinh** `PRODUCTION_INSTRUCTION` từ quy cách thùng — §3 *(✅ Chốt lại 2026-12-01)*;
    - chốt **design snapshot**: bộ file xuất + nội dung thiết kế, tính checksum từng file và cả bộ, kiểm file lưu trữ khớp;
    - **sinh SKU thành phẩm riêng** thuộc sản phẩm và quy cách của bản thiết kế, gắn khách sở hữu và snapshot ([01 §4.8](../../warehouse/01-product-creation/README.md)); **quy cách thùng** (số cái chuẩn / thùng — cơ sở để khách đặt theo số thùng ở [14](../14-cart-and-order/README.md); kích thước, khối lượng) của SKU lấy theo quy cách, chỉnh được ở [01](../../warehouse/01-product-creation/README.md);
    - chuyển bản thiết kế → `Approved`. Bản thiết kế từ đây **không sửa được nữa** (BR-08).
17. Hệ thống báo khách: bản thiết kế đã duyệt, SKU riêng đã sinh; khách tải được file xem trước. Nếu khách đã gửi kèm yêu cầu báo giá (§4.8), Sale được báo là đã lập báo giá được.

> ✅ Đã chốt 2026-11-05: SKU riêng ~~được sinh mã tự động (theo mã sản phẩm + mã khách + số thứ tự)~~ có mã do **Điều phối sản xuất nhập khi duyệt**, dạng mã SKU của quy cách – đuôi *(✅ Chốt lại 2026-12-05)*, ở trạng thái `Active` ngay (preflight và Quản lý kinh doanh duyệt — *✅ Chốt lại 2026-11-20: nay Điều phối sản xuất* — thay cho bước kích hoạt biến thể ở [01](../../warehouse/01-product-creation/README.md)). Xem [open-questions B20](../../open-questions/README.md).

SKU riêng **không hiện giá trên sàn** (sàn ẩn giá — [13](../13-catalog/README.md)). Giá có trên báo giá / đơn / hợp đồng do Sale lập ([14](../14-cart-and-order/README.md)); Sale tham khảo **giá nội bộ** do Quản lý kinh doanh khai báo — bảng giá riêng của khách cho SKU, không có thì **giá chuẩn của quy cách** mà bản thiết kế dùng ([13](../13-catalog/README.md) §4.2); báo giá giảm quá ngưỡng so với giá tham chiếu, hoặc không có giá tham chiếu, cần Quản lý kinh doanh duyệt giá ([14](../14-cart-and-order/README.md) BR-10) *(✅ Chốt lại 2026-11-26)*. Lần sản xuất đầu của một SKU riêng (mẫu mới) có **dòng phí khuôn / bản in** trên báo giá và hợp đồng ([14](../14-cart-and-order/README.md)).

### 4.6. Dùng thiết kế đã duyệt

18. Sale tra **danh sách thiết kế đã duyệt và SKU riêng** của khách (lọc theo sản phẩm hoặc SKU) và xem trước, để chọn SKU riêng vào **dòng báo giá / đơn hàng** ([14](../14-cart-and-order/README.md)).
19. Khi đơn thiếu hàng của SKU riêng, Điều phối sản xuất lập và gửi **Đơn sản xuất** ([17](../17-order-management/README.md)) — không qua duyệt *(✅ Chốt lại 2026-11-20, 17 BR-23)*; lúc gửi hệ thống kiểm lại checksum file mô tả thiết kế; snapshot của SKU được **đính kèm** Đơn sản xuất, đơn vị sản xuất nhận bộ file chốt (`PRINT_READY`, `TECHNICAL_SPEC`, `PRODUCTION_INSTRUCTION`) và **tệp gốc của khách** (ảnh, logo bố cục đã dùng — §3) qua link tải có kiểm checksum; đơn vị sản xuất tự dựng bản in từ các file này.
    - **Duyệt mẫu in** ([17](../17-order-management/README.md)) — khi Đơn sản xuất bật cờ "cần duyệt mẫu in" (mặc định bật cho lần sản xuất đầu của SKU), đơn vị sản xuất in mẫu thử **theo đúng bộ file của snapshot**; khách xem ảnh / video mẫu ở mẫu thiết kế của tôi ([13](../13-catalog/README.md)) hoặc thẻ trong [chat](../16-sales-chat/README.md), rồi **Duyệt** hoặc **Yêu cầu in lại** **từng SKU** (*✅ 2026-12-03*).
    - Duyệt mẫu in **không sửa snapshot** (BR-14). Mẫu lỗi in hoặc khách muốn in lại cùng file → in lại vòng mới ở 17. Khách cần **sửa file thiết kế** → tạo bản sửa (§4.7), sinh SKU riêng mới, đổi SKU dòng đơn theo quy trình ở [17](../17-order-management/README.md).
20. Mỗi lần gắn (báo giá, đơn, Đơn sản xuất) và mỗi lần cấp link tải, hệ thống kiểm (BR-10):
    - SKU riêng và snapshot thuộc **đúng khách** của chứng từ;
    - file lưu trữ **còn khớp checksum**.

### 4.7. Sửa thiết kế đã duyệt (tạo bản sửa)

21. Muốn đổi một thiết kế đã duyệt (đổi logo, đổi màu, nội dung mới, hoặc xem mẫu in thử rồi thấy cần sửa file): khách bấm **"Tạo bản sửa"** trên bản `Approved` ở mẫu thiết kế của tôi. Hệ thống tạo **bản thiết kế mới** ở `Draft`:
    - cùng khách, sản phẩm, quy cách;
    - **sao chép nội dung** (bố cục, ảnh) từ snapshot cũ;
    - ghi nguồn là snapshot cũ;
    - **thuộc cùng dự án** với bản gốc nếu dự án đó `Active` và còn chỗ; khách cũng chọn được một dự án `Active` khác của mình. Dự án của bản gốc đã đóng hoặc đã đủ bản thì khách **phải chọn** một dự án `Active` khác; chưa chọn thì hệ thống từ chối, không tạo bản sửa. Bản sửa không bao giờ đứng lẻ (BR-22, BR-23.3).
22. Bản sửa đi lại từ §4.2. Khi bản sửa được duyệt, hệ thống chốt bộ file mới, sinh **snapshot mới và SKU riêng mới**. Snapshot và SKU cũ giữ nguyên, nên báo giá, đơn, Đơn sản xuất và tồn kho đã dùng SKU cũ không bị ảnh hưởng (BR-12).

    **Nhân bản sang quy cách khác** *(✅ Đã chốt 2026-11-25)* — từ một bản thiết kế của mình (trừ bản đã xoá), khách bấm **"Nhân bản"** và chọn **một quy cách khác của cùng sản phẩm** (đã có khuôn in, **đang trên sàn** — *✅ Chốt lại 2026-12-02*; bản gốc nằm trên quy cách đã ngừng xuất bản vẫn nhân bản được sang quy cách khác). Hệ thống tạo **bản thiết kế mới** ở `Draft`: sao chép ảnh, bố cục đã khớp vào vùng in của quy cách đích, ghi nguồn là bản gốc; bản gốc không đổi. Bản nhân bản theo **cùng quy tắc dự án như bản sửa** (bước 21): vào dự án của bản nguồn nếu `Active` và còn chỗ, không thì khách phải chọn một dự án `Active` khác (BR-23.3). Bản nhân bản đi lại từ §4.2 và được duyệt riêng.

> ⚠️ Giả định: SKU riêng cũ **vẫn `Active`** sau khi có bản sửa (còn tồn, còn đơn đang mở); khách chọn SKU nào khi yêu cầu báo giá. Quản lý kinh doanh ngừng SKU cũ theo quy trình ngừng biến thể ở [01](../../warehouse/01-product-creation/README.md). Đổi SKU của một đơn đã chốt sang SKU mới đi theo quy trình thay đổi đơn ở [17](../17-order-management/README.md), chỉ khi Đơn sản xuất liên quan chưa sang `In Production`. Xem [open-questions B5](../../open-questions/README.md).

### 4.8. Yêu cầu báo giá từ bản thiết kế

23. Từ một bản **`Approved`**, khách bấm **"Yêu cầu báo giá"**, nhập **số thùng** mong muốn (số nguyên ≥ 1) và **ngày giao mong muốn** (nếu có). *(✅ Chủ dự án chốt 2026-12-04 — [open-questions D141](../../open-questions/README.md))* Khách nêu được **nhiều ngày giao mong muốn** (0–20 ngày, không trùng, xếp tăng dần, không ở quá khứ); ngày đầu tiên là ngày giao mong muốn; các ngày chỉ là **gợi ý cho Sale**, không ràng buộc ([14](../14-cart-and-order/README.md) BR-19). Hệ thống mở **chat với Sale** gắn ngữ cảnh bản thiết kế / SKU riêng, kèm **thẻ yêu cầu báo giá** ([16](../16-sales-chat/README.md)). *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D119, D120, D121](../../open-questions/README.md))* Khách chọn thêm **địa chỉ giao** (mặc định địa chỉ chính). Dự án đã có yêu cầu mở cùng địa chỉ thì bản này **vào chính yêu cầu đó**; bản đã có trong yêu cầu thì khách chọn **"Đổi số thùng"**, **"Cộng thêm"** hoặc **"Báo giá riêng"** (BR-25.9). Dự án đang có báo giá dở cùng địa chỉ thì khách chọn **"Gộp vào QT-…"** hoặc **"Báo giá riêng"** (BR-25.10).
24. Gửi duyệt **kèm yêu cầu báo giá** đi qua lượt gửi của dự án (§4.10, BR-25.1): yêu cầu là **yêu cầu báo giá dự án** (§4.11), Sale nhận ngay nhưng chỉ **lập báo giá** khi mọi dòng đã `Approved` (BR-15, BR-25.2). Không còn "Gửi duyệt và yêu cầu báo giá" từng bản *(✅ Chốt lại 2026-12-01: chỉ gửi duyệt theo dự án, cho phép từ 1 bản; trước đây có thêm đường gửi duyệt lẻ và gửi cả bộ từ 2 bản)*.
25. Sale lập báo giá / đơn / hợp đồng như ở [14](../14-cart-and-order/README.md): số thùng khách nêu là **gợi ý**; ngày giao mong muốn chép thành **ngày giao khách yêu cầu** của báo giá.
26. Khách **không tự đặt hàng**; sàn không hiện giá ([13](../13-catalog/README.md)).

Ràng buộc tương ứng ở module khác: [13](../13-catalog/README.md) BR-16 (yêu cầu báo giá từ mẫu thiết kế của tôi), [14](../14-cart-and-order/README.md) BR-22 (báo giá từ yêu cầu báo giá của khách), [16](../16-sales-chat/README.md) BR-11 (thẻ yêu cầu báo giá).

### 4.9. Dự án thiết kế & thư viện tài nguyên

27. Trong **mẫu thiết kế của tôi** ([13](../13-catalog/README.md)), khách **tạo dự án thiết kế**: tên (≤ 200 ký tự), mô tả (≤ 2.000 ký tự, không bắt buộc). Dự án ở `Active` (§5.4).
28. Khách đưa bản thiết kế vào dự án (BR-17, BR-23):
    - **tạo bản mới ngay trong dự án** (chọn sản phẩm, quy cách — như §4.1); hoặc
    - **chuyển bản sẵn có** của mình (không phải `Archived`) từ một dự án `Active` khác sang.

    **Không có thao tác "gỡ khỏi dự án"**: bản thiết kế chỉ rời dự án khi được chuyển sang một dự án `Active` khác của cùng khách (BR-23.4). Không chuyển được:
    - bản đang `Pending Review`;
    - bản đang nằm trong một **yêu cầu báo giá dự án đang mở** — khách bỏ dòng đó khỏi yêu cầu trước (§4.11);
    - *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D125](../../open-questions/README.md))* bản đang nằm trên một **báo giá còn sống** (`Draft`, `Changes Requested`, `Sent`, `Accepted` chưa tạo đơn) hoặc một **báo giá bổ sung đang mở** ([14](../14-cart-and-order/README.md) BR-42);
    - bản thuộc dự án đã đóng.

    Chuyển **không đổi trạng thái** bản thiết kế; lịch sử bản thiết kế ghi cả dự án cũ lẫn dự án mới (§5.3).
29. **Thư viện tài nguyên** — khách tải logo / ảnh vào thư viện của dự án **một lần** (quét mã độc, kiểm định dạng và dung lượng — BR-18). Trong trình thiết kế của một bản thuộc dự án, khách chọn tài nguyên từ thư viện để đặt lên khuôn 2D; hệ thống **sao chép** file vào bản thiết kế đó.
    - **Bố cục vẫn làm riêng từng bản** (mỗi quy cách một khuôn 2D).
    - **Preflight vẫn chạy riêng từng bản**: cùng một logo có thể đủ độ phân giải trên ly nhỏ nhưng không đủ trên túi giấy lớn.
30. Màn hình dự án hiện các bản **cạnh nhau** (ảnh xem trước 2D / 3D, trạng thái) để khách so sự đồng bộ của bộ nhận diện.

> ⚠️ Giả định: mỗi dự án tối đa **20 bản thiết kế** (không tính `Archived`); dự án đã đủ thì không tạo bản mới, bản sửa hay chuyển bản vào được; dự án đã đóng (`Archived`) **không mở lại**. Xem [open-questions B42](../../open-questions/README.md).
>
> ⚠️ Giả định: thư viện tài nguyên tối đa **30 file** mỗi dự án; file tải vào thư viện kiểm theo ràng buộc file mặc định (định dạng PNG / JPEG / WEBP, ≤ 50 MB — giả định B34); khi đặt lên một bản, kiểm lại theo ràng buộc file của quy cách bản đó. Xem [open-questions B43](../../open-questions/README.md).

### 4.10. Gửi duyệt theo dự án (lượt duyệt dự án)

> ✅ Chốt lại 2026-11-20: lượt duyệt dự án do **Điều phối sản xuất** duyệt (trước đây Quản lý kinh doanh), như §4.4.

31. Khách chọn **từ 1 bản `Draft` trở lên** trong dự án và bấm **"Gửi duyệt"** — đây là **cách gửi duyệt duy nhất** *(✅ Chốt lại 2026-12-01: chỉ gửi duyệt theo dự án, cho phép từ 1 bản; trước đây có thêm đường gửi duyệt lẻ và gửi cả bộ từ 2 bản)*. Hệ thống chạy **preflight từng bản** (BR-05, BR-19):
    - **có bản không đạt** → **không gửi bản nào**; hệ thống báo lỗi cụ thể theo từng bản; mọi bản vẫn `Draft`;
    - **tất cả đạt** → mọi bản sang `Pending Review` cùng lúc (khoá sửa — BR-07), gắn vào một **lượt duyệt dự án**; hệ thống báo Điều phối sản xuất (lượt duyệt hiện là **một mục** trong hàng chờ duyệt).

    Khách có thể bật **kèm yêu cầu báo giá** cho chính lô gửi (BR-25.1): mỗi dòng là một bản **trong lô**, kèm số thùng mong muốn; một ngày giao mong muốn chung (nếu có). Yêu cầu được kiểm **trước** preflight; yêu cầu sai (bản ngoài lô, một bản nêu hai lần, số thùng hoặc ngày sai) thì **không gửi bản nào**. Gửi thành công thì hệ thống mở **yêu cầu báo giá dự án** cùng lúc với lượt duyệt và báo Sale (§4.11).
32. Điều phối sản xuất mở lượt duyệt, xem các bản **cạnh nhau**; bấm ảnh của một bản để xem 2D / 3D của bản đó ngay trên lượt duyệt và chuyển qua lại giữa các bản *(✅ Chốt lại 2026-12-30)*. Với từng bản, kiểm như §4.4; với cả bộ, kiểm thêm **sự đồng bộ** (logo, màu, chữ giữa các bản). Điều phối sản xuất **quyết định từng bản** (BR-20):
    - **Duyệt** → §4.5 cho bản đó (chốt bộ file, snapshot, SKU riêng);
    - **Trả lại** kèm lý do → bản đó về `Draft`;
    - **"Duyệt tất cả"** → hệ thống duyệt **lần lượt** từng bản còn chờ; bản nào không duyệt được (BR-09) thì ở lại `Pending Review`, các bản khác vẫn được duyệt.
33. Bản bị trả lại: khách sửa rồi gửi duyệt lại trong một **lượt duyệt dự án mới** (một mình bản đó hoặc cùng bản khác). Lượt duyệt **tự đóng** khi mọi bản trong lượt đã có quyết định (duyệt hoặc trả lại).

### 4.11. Yêu cầu báo giá cả dự án

34. Khách mở **yêu cầu báo giá cả dự án** theo một trong hai đường (BR-21, BR-25):
    - kèm khi **gửi duyệt theo dự án** (§4.10) — các dòng là các bản trong lô gửi;
    - trong một dự án `Active`, chọn **một hoặc nhiều bản** `Pending Review`, bị trả lại (`Draft`) hoặc `Approved` và bấm **"Yêu cầu báo giá cả dự án"**.

    Khách nhập **số thùng** mong muốn cho từng bản (số nguyên ≥ 1) và **ngày giao mong muốn chung** (nếu có; *✅ 2026-12-04 — D141:* nêu được nhiều ngày như §4.8) và **địa chỉ giao** *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D119](../../open-questions/README.md); mặc định địa chỉ chính)*. Hệ thống mở **chat với Sale** gắn ngữ cảnh dự án, kèm **thẻ yêu cầu báo giá nhiều dòng**: mỗi dòng một bản thiết kế, kèm **trạng thái hiện tại** của bản (và lý do trả lại nếu có); thẻ hiện **"đã duyệt x/y"** ([16](../16-sales-chat/README.md)).
35. Yêu cầu mở tới khi Sale lập báo giá hoặc yêu cầu đóng (BR-25):
    - Sale chỉ **lập báo giá** khi **mọi dòng đã `Approved`**; không báo giá một phần. Bản cuối cùng của yêu cầu được duyệt thì hệ thống **báo Sale** yêu cầu đã **đủ điều kiện báo giá**.
    - Bản trong yêu cầu bị trả lại: yêu cầu **vẫn mở và chờ**; khách sửa, gửi duyệt lại (lẻ hoặc trong lượt duyệt mới) thì dòng đi tiếp theo bản đó.
    - Khách **bỏ dòng** khi Sale chưa lập báo giá: bản bị bỏ vẫn ở trong dự án, giữ trạng thái, sau này yêu cầu báo giá riêng được. Bỏ hết dòng thì yêu cầu đóng.
    - Khách **xoá** một bản nháp đang nằm trong yêu cầu thì dòng đó tự rơi; yêu cầu hết dòng thì tự đóng.
    - *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D119, D120, D121](../../open-questions/README.md))* Mỗi dự án có **một yêu cầu mở cho mỗi địa chỉ giao**; khách yêu cầu thêm bản cùng dự án, cùng địa chỉ thì bản vào yêu cầu đang mở (bản đã có thì chọn Đổi / Cộng / Riêng — BR-25.9). Khác địa chỉ là yêu cầu riêng (một đơn một địa chỉ, D38).
    - Đã có báo giá từ yêu cầu mà báo giá còn dở thì khách **xin gộp** bản mới vào báo giá (BR-25.10, [14](../14-cart-and-order/README.md) §4.1 bước 4a). Sale **từ chối gộp** thì yêu cầu xin gộp quay về **yêu cầu riêng**; đã có yêu cầu thường cùng dự án và địa chỉ thì yêu cầu xin gộp **đóng**, thẻ cho khách gửi lại thành yêu cầu riêng — không ghi đè lặng lẽ.
    - Khách tự đóng yêu cầu; **Sale đóng yêu cầu kèm lý do** (bắt buộc), ví dụ khi bản bị trả lại mà khách không sửa tiếp.
36. Sale lập **một báo giá** gồm các SKU riêng tương ứng như ở [14](../14-cart-and-order/README.md): số thùng khách nêu là **gợi ý**; ngày giao mong muốn chép thành **ngày giao khách yêu cầu** của báo giá. Một yêu cầu → một báo giá nhiều dòng → một đơn nhiều dòng. Đã có báo giá lập từ yêu cầu thì khách **không sửa yêu cầu nữa**; muốn đổi thì **yêu cầu sửa báo giá** ([14](../14-cart-and-order/README.md) §4.2).

### 4.12. ~~Sale thiết kế hộ khách (phiên làm hộ)~~ *(bỏ 2026-11-30)*

> ✅ Chốt lại 2026-11-30: bỏ việc Sale thiết kế hộ khách - chỉ khách tự thiết kế (thay phần tương ứng của quyết định 2026-11-29). Mục này (bước 37–42 của mốc 2026-11-29) không còn; số mục giữ nguyên để liên kết cũ không trỏ nhầm. Khách cần hỗ trợ thì gửi ảnh chụp / mô tả qua chat (BR-03); bản thiết kế do chính khách làm (BR-01).

### 4.13. Kho mẫu *(✅ Chốt lại 2026-12-23)*

43. **Quản lý kinh doanh** (và Quản trị hệ thống) quản lý **kho mẫu** trên Backoffice, gồm bốn loại: **Nền** (hoạ tiết lặp phủ mặt in, không kèm màu nền), **Hình** (hình trang trí đặt như ảnh), **Chữ** (cụm chữ nhiều phần — bước 48, *✅ Chốt lại 2026-12-24*) và **Mẫu hoàn chỉnh** ghép từ ba loại kia (bước 51, *✅ Chốt lại 2026-12-27*). Nền, hình và chữ xếp theo **nhóm**; nhóm thêm, đổi tên, xếp thứ tự được.
44. Thêm mẫu bằng **file SVG**: 1–4 màu tô, không có nét viền chưa chuyển thành hình, dải chuyển màu, ảnh nhúng hay chữ. Hệ thống đọc file, hiện hình xem trước và các màu; file không dùng được thì báo rõ lý do. File gốc được lưu và tải lại được. Mẫu mới ở trạng thái **Đang ẩn** cho tới khi được bấm **Hiện**.
45. Trong trình thiết kế, khách chỉ thấy mẫu **Đang hiện** và **in được bằng cách in đã chọn**; mẫu vượt số màu bị ẩn, có dòng báo số mẫu đã ẩn và lý do. Chưa chọn cách in thì hiện hết. Mẫu lấy **màu khách đang dùng** trước, thiếu mới dùng màu gốc; khách đổi được từng màu.
46. Hình mẫu có **miếng lót** tuỳ chọn, **mặc định tắt** (tròn, bầu dục, vuông, vuông bo góc, lục giác, nhãn răng cưa); màu miếng lót tính vào số màu.
47. Khách dùng mẫu nào thì hình của mẫu đó được **sao chép vào bản thiết kế** (BR-27): sửa, thay file, ẩn hay xoá mẫu trong kho không đổi bản thiết kế đã có.
48. **Mẫu chữ** *(✅ Chốt lại 2026-12-24)* là một cụm gồm một hay nhiều **phần**; **một phần = một đoạn chữ cùng một định dạng** (phông, cỡ, đậm, nghiêng, màu, viền). "Hello" cùng một kiểu là một phần; năm chữ cái năm màu là năm phần. Quản lý kinh doanh soạn mẫu chữ ngay trên Backoffice (thêm phần, gõ lời, chọn phông, màu, kéo vị trí, tách từng chữ cái), không cần file; mỗi mẫu 1–40 phần, 1–6 màu.
49. Trong trình thiết kế, mẫu chữ được đặt thành **một nhóm**: kéo, phóng, xoay, nhân bản, đổi lớp cả nhóm cùng lúc; bấm vào từng phần để sửa lời, đổi phông, đổi màu riêng phần đó; tách nhóm thành các chữ rời được. Luật ẩn mẫu vượt số màu và lấy màu khách đang dùng áp dụng như bước 45.
50. Trình thiết kế có **14 phông** miễn phí cho dùng thương mại, đủ dấu tiếng Việt: Be Vietnam Pro, Montserrat, Roboto Slab, Playfair Display, Oswald, Dancing Script, Lobster, Pacifico, Amatic SC, Yeseva One, Mali, Great Vibes, Alfa Slab One, Bungee. Kiểu **đậm** và **nghiêng** chỉ dùng được với phông có kiểu đó *(✅ Chốt lại 2026-12-24)*.
51. **Mẫu hoàn chỉnh** *(✅ Chốt lại 2026-12-27)* là một thiết kế ghép sẵn từ nền, hình và chữ của kho mẫu; khách chọn rồi điền tên quán, dòng nhỏ, logo. Trên Backoffice là tab **Mẫu**, trong trình thiết kế là công cụ **Mẫu**. Quản lý kinh doanh thêm, sửa, nhân bản, ẩn, hiện, xoá, xếp thứ tự được. **30 mẫu** trước đây nằm trong phần mềm được đưa vào kho, giữ nguyên hình, màu và thứ tự.
52. Người soạn chọn một trong năm **kiểu bố cục**: nhãn giữa nền, vòng quanh tên, hình dưới chân, dải ngang, chỉ có chữ. Sau đó chọn nền và hình trong kho, kiểu chữ, bốn màu (chính, chữ, sáng, phụ) và vai trò màu của từng hình. Hệ thống **tự xếp** cho từng sản phẩm và cách in; người soạn không kéo vị trí. Có hình xem thử trên sản phẩm trước khi hiện.
53. Mỗi mẫu hoàn chỉnh chọn **loại sản phẩm** dùng được (ly, tô, hộp, túi) và **số thứ tự riêng ở từng loại**, số nhỏ đứng trước. Ba mẫu đầu của một loại hiện ở màn bắt đầu của bản thiết kế trống. Mẫu không in được bằng cách in khách đã chọn thì không hiện.

---

## 5. Trạng thái / Vòng đời (Lifecycle)

### 5.1. Bản thiết kế (Design)

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Draft` | Khách đang thiết kế: tải ảnh, đặt bố cục, xem trước, lưu; sửa tự do | → `Pending Review` (**gửi duyệt theo dự án**, từ 1 bản, **preflight đạt**); → `Archived` (khách xoá bản nháp) | Chủ sở hữu; Hệ thống (preflight) |
| `Pending Review` | Đã qua preflight, chờ Điều phối sản xuất duyệt kỹ thuật và kiểm duyệt nội dung; khoá sửa | → `Approved` (Duyệt — chốt bộ file, snapshot, sinh SKU riêng); → `Draft` (Trả lại, kèm lý do) | Điều phối sản xuất; Hệ thống (chốt bộ file, snapshot, SKU) |
| `Approved` | Đã duyệt; bộ file, snapshot và SKU riêng đã sinh; bất biến | *(cuối)* — đổi nội dung = tạo bản sửa (bản thiết kế mới); yêu cầu báo giá được | Chủ sở hữu (tạo bản sửa, yêu cầu báo giá) |
| `Archived` | Bản nháp khách đã xoá; không còn hiện ở mẫu thiết kế của tôi; giữ lịch sử | *(cuối)* | Chủ sở hữu |

```mermaid
stateDiagram-v2
    state "Pending Review" as PendingReview
    [*] --> Draft: Khách bấm Thiết kế / tạo bản sửa
    Draft --> Draft: Lưu / preflight không đạt
    Draft --> PendingReview: Gửi duyệt theo dự án (từ 1 bản), preflight đạt
    PendingReview --> Draft: Điều phối sản xuất trả lại, có lý do
    PendingReview --> Approved: Duyệt, chốt bộ file và snapshot, sinh SKU riêng
    Draft --> Archived: Khách xoá bản nháp
    Approved --> [*]
    Archived --> [*]
```

Mọi bản thiết kế thuộc một dự án (BR-23) và đi đúng vòng đời này; dự án không thêm trạng thái cho bản thiết kế.

### 5.2. Design snapshot & SKU riêng

Snapshot **không có vòng đời**: sinh ra một lần khi bản thiết kế được duyệt và không bao giờ thay đổi. Mỗi bản thiết kế có tối đa một snapshot và một SKU riêng; mỗi SKU riêng gắn đúng một snapshot.

Vòng đời của SKU riêng (`Active` ⇄ `Blocked`, → `Obsolete`) là của riêng SKU, theo [01](../../warehouse/01-product-creation/README.md) §5.3 — quy cách hoặc sản phẩm ngừng xuất bản không đổi trạng thái SKU, chỉ làm SKU tạm không báo giá được *(✅ Chốt lại 2026-12-04 — vòng đời mới)*; bản sửa là một bản thiết kế khác, có nguồn là snapshot cũ và sinh SKU riêng mới.

### 5.3. Lịch sử quyết định

| Sự kiện | Khi nào |
|---------|---------|
| `CREATED` | Khách tạo bản thiết kế |
| `DERIVED_FROM_SNAPSHOT` | Bản sửa được tạo từ snapshot cũ |
| `PREFLIGHT_FAILED` | Gửi duyệt nhưng preflight không đạt (ghi danh sách lỗi) |
| `SUBMITTED_FOR_REVIEW` | Preflight đạt, bản thiết kế sang `Pending Review` (ghi mã **lượt duyệt dự án**) |
| `RETURNED` | Người duyệt trả lại (ghi lý do) |
| `APPROVED` | Người duyệt duyệt (ghi mã snapshot, SKU riêng đã sinh và checksum bộ file) |
| `ARCHIVED` | Khách xoá bản nháp |
| `QUOTE_REQUESTED` | Khách gửi yêu cầu báo giá (ghi số thùng, ngày giao mong muốn; ghi dự án nếu yêu cầu cả dự án) |
| `ADDED_TO_PROJECT` / `REMOVED_FROM_PROJECT` | Bản thiết kế vào / rời một dự án (ghi dự án). Tạo bản mới, bản sửa, bản nhân bản ghi `ADDED_TO_PROJECT`; chuyển dự án ghi `REMOVED_FROM_PROJECT` (nêu dự án cũ) rồi `ADDED_TO_PROJECT` (nêu dự án mới) |

### 5.4. Dự án thiết kế (Design Project)

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Active` | Dự án đang dùng: thêm / chuyển bản, quản lý thư viện tài nguyên, gửi duyệt theo dự án (có thể kèm yêu cầu báo giá), yêu cầu báo giá cả dự án | → `Archived` (khách đóng dự án; không còn bản `Pending Review` trong dự án, và mọi yêu cầu báo giá dự án đang mở chỉ còn dòng `Approved` — BR-22) | Chủ sở hữu |
| `Archived` | Dự án đã đóng: không thêm bản, không chuyển bản vào hay ra, không gửi duyệt theo dự án, không yêu cầu báo giá cả dự án; các bản thiết kế bên trong **giữ nguyên trạng thái**, vẫn thuộc dự án, xem / xoá bản nháp / yêu cầu báo giá từng bản được (BR-23.5); giữ lịch sử | *(cuối)* — không mở lại (⚠️ giả định B42) | Chủ sở hữu |

```mermaid
stateDiagram-v2
    [*] --> Active: Khách tạo dự án
    Active --> Active: Thêm / chuyển bản, thư viện, gửi duyệt theo dự án, yêu cầu báo giá cả dự án
    Active --> Archived: Khách đóng dự án, không còn bản Pending Review, yêu cầu báo giá dự án đang mở chỉ còn dòng Approved
    Archived --> [*]
```

**Lượt duyệt dự án** không có vòng đời riêng: mở khi khách gửi duyệt theo dự án thành công, **tự đóng** khi mọi bản trong lượt đã được duyệt hoặc trả lại (§4.10).

Lịch sử của dự án (BR-13):

| Sự kiện | Khi nào |
|---------|---------|
| `PROJECT_CREATED` | Khách tạo dự án |
| `ASSET_ADDED` / `ASSET_REMOVED` | Khách thêm / xoá tài nguyên trong thư viện |
| `BATCH_PREFLIGHT_FAILED` | Gửi duyệt theo dự án nhưng có bản không đạt preflight (ghi lỗi từng bản) |
| `BATCH_SUBMITTED` | Gửi duyệt theo dự án thành công, mở lượt duyệt (ghi các bản trong lượt) |
| `BATCH_CLOSED` | Lượt duyệt tự đóng (ghi kết quả từng bản) |
| `PROJECT_QUOTE_REQUESTED` | Khách yêu cầu báo giá cả dự án, kể cả kèm khi gửi duyệt theo dự án (ghi các bản, số thùng từng bản, ngày giao mong muốn) |
| `PROJECT_ARCHIVED` | Khách đóng dự án |

---

## 6. Ràng buộc nghiệp vụ (Business Rules) & Edge case

### Business rules

- **BR-01:** Mỗi bản thiết kế thuộc **đúng một khách**, **một sản phẩm `CUSTOMIZABLE`** và **một quy cách**. Chủ sở hữu là tài khoản khách hàng đang hoạt động **của chính khách đó** (mỗi khách một tài khoản đăng nhập) và là **người tạo duy nhất**; nhân viên không tạo, không sửa bản thiết kế của khách.
- **BR-02:** Chỉ bắt đầu thiết kế (và nhân bản sang) được trên quy cách **`Published`** của sản phẩm **`Published`** ([13](../13-catalog/README.md) BR-19), **đã có cấu hình in** (model 3D + kích thước — [01 §4.10](../../warehouse/01-product-creation/README.md)) *(✅ Chốt lại 2026-12-04 — vòng đời mới)* ~~quy cách `Active` đã được đánh dấu lên sàn của sản phẩm `Approved` / `Published`~~. Bản đã có: mở / sửa bản nháp, tạo bản sửa vẫn được khi quy cách hoặc sản phẩm `Unpublished`, nhưng **gửi duyệt** (preflight — §4.3) và sinh SKU riêng chỉ được khi quy cách và sản phẩm `Published` ([01](../../warehouse/01-product-creation/README.md) §5.2); quy cách `Obsolete` hoặc sản phẩm `Discontinued` thì không gửi duyệt được nữa.
- **BR-03:** **Phạm vi nhìn thấy.** Bản `Draft` chỉ chủ sở hữu thấy. Bản `Pending Review` thêm Điều phối sản xuất (hàng chờ duyệt) và nhân viên xem qua **yêu cầu báo giá đang mở** gắn bản đó — Sale, Quản lý kinh doanh (chỉ xem) *(✅ Chốt lại 2026-11-20: Quản lý kinh doanh không còn thấy hàng chờ duyệt, chỉ còn đường yêu cầu báo giá)*. Thiết kế **đã duyệt** và SKU riêng thì Sale, Quản lý kinh doanh và Điều phối sản xuất tra được theo khách (để báo giá, lập đơn, lập Đơn sản xuất). Khách chỉ thấy thiết kế và SKU của chính mình; với người khác coi như không tồn tại.

  > ⚠️ Giả định: nhân viên **không xem** bản `Draft` của khách (khách cần hỗ trợ thì gửi ảnh chụp / mô tả qua chat). Xem [open-questions B38](../../open-questions/README.md).
- **BR-04:** File tải lên phải đúng **định dạng**, **dung lượng** theo ràng buộc file của quy cách và qua **quét mã độc**; sai thì từ chối ngay, không lưu. Chỉ bản `Draft` nhận file và sửa bố cục.
- **BR-05:** **Preflight bắt buộc** trước `Pending Review`: có phần tử; độ phân giải tối thiểu ở kích thước in thật; mọi ảnh, chữ, logo **nằm trong vùng in** (nền phủ kín vùng in được cắt theo vùng in — *✅ Chốt lại 2026-12-01: bỏ lề an toàn, lề tràn*); định dạng, dung lượng; **số màu** không vượt số màu tối đa của cách in đã chọn, trừ khi cách in cho Điều phối sản xuất quyết (*✅ Chốt lại 2026-12-23*); màu của ảnh do hệ thống đọc, vượt thì chặn kể cả khi là ước tính (*✅ Chốt lại 2026-12-24 — §4.3*); quy cách / sản phẩm còn dùng được và **quy cách đã có quy cách thùng** (✅ đã chốt 2026-11-05 — [open-questions B25](../../open-questions/README.md)). Không đạt thì báo lỗi cụ thể và bản thiết kế ở lại `Draft`.
- **BR-06:** **Preflight không thay cho duyệt người.** Chỉ Điều phối sản xuất đang hoạt động (quyền **Duyệt kỹ thuật thiết kế**, mặc định gán Điều phối sản xuất — *✅ Chốt lại 2026-11-20; trước đây Quản lý kinh doanh*) được Duyệt / Trả lại; mỗi lần duyệt gồm **duyệt kỹ thuật** và **kiểm duyệt nội dung**. Trả lại bắt buộc lý do.
- **BR-07:** Bản `Pending Review` **khoá sửa**: không nhận file, không đổi bố cục, không xoá. Muốn sửa thì chờ kết quả duyệt.
- **BR-08:** **Snapshot bất biến từ lúc duyệt.** Snapshot gồm bộ file xuất, nội dung thiết kế, checksum SHA-256 của từng file và của cả bộ. Bản `Approved` không nhận file, không sửa bố cục, không xoá.
- **BR-09:** **Duyệt = chốt bộ file (đóng dấu file mô tả thiết kế, sinh hướng dẫn sản xuất) + snapshot + SKU riêng, trong cùng một bước.** Bộ file không còn khớp bố cục / cấu hình in, không chốt được bộ file hoặc không sinh được SKU riêng (ví dụ trùng mã, sản phẩm / quy cách không còn `Published` — ✅ Chốt lại 2026-12-04 — vòng đời mới) thì việc duyệt bị từ chối, bản thiết kế ở lại `Pending Review`.
- **BR-10:** **Toàn vẹn thiết kế.**
  - SKU riêng chỉ được báo giá, đặt và đưa vào Đơn sản xuất cho **đúng khách sở hữu**.
  - Ở mọi lần dùng (gắn báo giá / đơn / Đơn sản xuất, tải file), file lưu trữ phải khớp checksum đã chốt.
  - Lệch thì từ chối; không bao giờ gửi sản xuất theo file chưa được duyệt.
- **BR-11:** Mọi thao tác ghi (lưu, gửi duyệt, duyệt, trả lại, xoá) gửi kèm **phiên bản** bản thiết kế người dùng đang xem. Ai đó đã đổi trước thì thao tác bị từ chối, người dùng tải lại.
- **BR-12:** Báo giá, đơn, Đơn sản xuất và tồn kho đã dùng một SKU riêng thì **giữ SKU (và snapshot) đó**; bản sửa sinh SKU mới, không ảnh hưởng tới chúng.
- **BR-13:** Mọi quyết định ghi **lịch sử**: người, nội dung / lý do, phiên bản, thời điểm (§5.3).
- **BR-14:** **Duyệt mẫu in không thay cho duyệt thiết kế và không sửa snapshot.** Mẫu in thử của Đơn sản xuất ([17](../17-order-management/README.md)) được in theo bộ file của snapshot đã chốt; khách chỉ **Duyệt** hoặc **Yêu cầu in lại** (cùng file). Mọi thay đổi file thiết kế đi qua bản sửa (§4.7) → snapshot mới + SKU riêng mới.
- **BR-15:** **Yêu cầu báo giá không phải đơn hàng.** Khách gửi yêu cầu báo giá từ bản `Approved`, hoặc kèm khi gửi duyệt; Sale chỉ **lập báo giá** khi bản đã `Approved` (SKU riêng đã sinh). Khách không tự đặt; sàn không hiện giá.
- **BR-16:** Chỉ bản `Draft` xoá được (→ `Archived`); `Archived` không khôi phục, không dùng lại. Bản `Pending Review` / `Approved` không xoá được.
- **BR-17:** **Dự án thiết kế thuộc đúng một khách**; chỉ chủ sở hữu tạo, đổi tên, thêm / chuyển bản, quản lý thư viện và đóng dự án. Một bản thiết kế thuộc **đúng một dự án** (BR-23) *(✅ Chốt lại 2026-11-25; trước đây dự án không bắt buộc)*, và chỉ bản **của cùng khách** mới thêm vào được; bản `Archived` không thêm được; bản `Pending Review` không chuyển dự án được. Thêm / chuyển không đổi trạng thái bản thiết kế. **Phạm vi nhìn thấy** như BR-03: dự án chỉ chủ sở hữu thấy; Điều phối sản xuất (người duyệt) và Sale chỉ thấy **tên dự án** làm ngữ cảnh trên lượt duyệt và thẻ yêu cầu báo giá.
- **BR-18:** **Thư viện tài nguyên.** File tải vào thư viện qua quét mã độc, kiểm định dạng và dung lượng như BR-04. Đặt tài nguyên lên một bản = **sao chép** file vào bản đó và kiểm lại theo ràng buộc file của quy cách bản đó; sai thì không đặt được. Xoá tài nguyên khỏi thư viện **không ảnh hưởng** bản đã dùng nó (kể cả snapshot — BR-08).
- **BR-19:** **Gửi duyệt theo dự án là tất cả hoặc không.** Gửi được từ **1 bản `Draft` trở lên** của một dự án `Active`; không có đường gửi duyệt nào khác *(✅ Chốt lại 2026-12-01: chỉ gửi duyệt theo dự án, cho phép từ 1 bản; trước đây có thêm đường gửi duyệt lẻ và gửi cả bộ từ 2 bản)*. Preflight chạy từng bản; có bản không đạt thì **không bản nào** sang `Pending Review`. Tất cả đạt thì mọi bản sang `Pending Review` cùng lúc trong một **lượt duyệt dự án**.
- **BR-20:** **Duyệt chung nhưng quyết định từng bản.** Trong lượt duyệt dự án, mỗi bản vẫn được Duyệt / Trả lại riêng theo BR-06, BR-09, BR-11; "Duyệt tất cả" là duyệt lần lượt từng bản còn chờ. Bản không duyệt được ở lại `Pending Review`, không chặn các bản khác. Lượt duyệt tự đóng khi mọi bản đã có quyết định.
- **BR-21:** *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D119, D121](../../open-questions/README.md): yêu cầu có **địa chỉ giao**; dòng mới vào báo giá lập từ yêu cầu **chỉ qua yêu cầu xin gộp của khách** — BR-25.8, BR-25.10)* **Yêu cầu báo giá cả dự án** gồm các bản của một dự án `Active` (ít nhất một bản) theo BR-25 *(✅ Chốt lại 2026-11-25: trước đây chỉ gồm bản `Approved` và ở mức dự án không có "Gửi duyệt và yêu cầu báo giá")*; số thùng từng bản là **gợi ý**; **một ngày giao mong muốn chung** thành ngày giao khách yêu cầu của báo giá. Sale lập **một báo giá nhiều dòng** khi mọi dòng đã `Approved` (~~bỏ / thêm dòng theo thoả thuận với khách~~ *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D107](../../open-questions/README.md))* dòng lấy từ yêu cầu **khoá SKU** và Sale **không thêm dòng**; bỏ dòng theo thoả thuận với khách — [14](../14-cart-and-order/README.md) BR-22). Như BR-15: không phải đơn hàng, không giữ hàng, không có giá.
- **BR-22:** **Đóng dự án** (`Active` → `Archived`) chỉ khi không còn bản `Pending Review` trong dự án. Dự án có **yêu cầu báo giá dự án đang mở** thì chỉ đóng được khi **mọi dòng** của yêu cầu đã `Approved`; yêu cầu đó vẫn đi tiếp tới báo giá. Còn dòng chưa duyệt (chờ duyệt hoặc bị trả lại) thì hệ thống từ chối; khách bỏ dòng (BR-25.4) hoặc đóng yêu cầu (BR-25.3) trước *(✅ Đã chốt 2026-11-25)*. Dự án `Archived` không nhận bản mới, không cho chuyển bản vào hay ra, không gửi duyệt theo dự án, không yêu cầu báo giá cả dự án; các bản bên trong giữ trạng thái, vẫn thuộc dự án và yêu cầu báo giá từng bản được (BR-23.5). Bản sửa tạo từ bản thuộc dự án đã đóng phải vào **một dự án `Active` khác** của khách (BR-23.3) *(✅ Chốt lại 2026-11-25; trước đây bản sửa không thuộc dự án nào)*.
- **BR-23:** **Mọi bản thiết kế thuộc một dự án** *(✅ Đã chốt 2026-11-25)*.
  - **BR-23.1:** Mọi bản thiết kế luôn thuộc **đúng một** dự án của chính khách đó, ở mọi trạng thái; không có thiết kế lẻ.
  - **BR-23.2:** Tạo bản thiết kế vào dự án khách chỉ định — một dự án `Active` của khách đang đăng nhập, **còn chỗ** (dưới 20 bản — ⚠️ giả định B42). **Không chỉ định** thì vào **dự án mặc định** của khách *(✅ Chốt lại 2026-12-01)*: mỗi khách có tối đa **một** dự án mặc định ("Thiết kế của tôi"), hệ thống tự tạo lần đầu cần đến; dự án mặc định là dự án bình thường (đổi tên, chuyển bản, gửi duyệt theo dự án, đóng được). Dự án mặc định đã đầy hoặc đã đóng thì hệ thống tạo dự án mặc định mới (⚠️ giả định — [open-questions B50](../../open-questions/README.md)).
  - **BR-23.3:** Bản sửa và bản nhân bản vào **cùng dự án với bản nguồn** nếu dự án đó `Active` và còn chỗ. Nếu không thì khách phải chỉ định một dự án `Active` khác của mình; không đứng lẻ.
  - **BR-23.4:** **Không có thao tác "gỡ khỏi dự án".** Bản thiết kế chỉ **chuyển** sang một dự án `Active` khác của cùng khách. Không chuyển được bản `Pending Review` (BR-17), bản thuộc dự án đã đóng (BR-22), và bản đang nằm trong một **yêu cầu báo giá dự án đang mở** — khách bỏ dòng đó khỏi yêu cầu trước (BR-25.4), để yêu cầu của dự án này không chứa bản đã sang dự án khác. *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D125](../../open-questions/README.md))* Cũng không chuyển được bản đang nằm trên **báo giá còn sống** (`Draft`, `Changes Requested`, `Sent`, `Accepted` chưa tạo đơn) hoặc **báo giá bổ sung đang mở**: báo giá gắn một dự án và mọi dòng thuộc dự án đó ([14](../14-cart-and-order/README.md) BR-42).
  - **BR-23.5:** Bản thiết kế trong dự án đã đóng vẫn thuộc dự án đó: xem, xoá bản nháp, yêu cầu báo giá từng bản như cũ (BR-22). Muốn sửa tiếp thì tạo bản sửa vào một dự án `Active` (BR-23.3).
  - **BR-23.6:** Bản thiết kế lẻ có từ trước được gom vào **dự án mặc định** của khách khi chuyển đổi dữ liệu; từ đó hệ thống chặn hẳn bản thiết kế không có dự án, cả ở dữ liệu *(✅ Chốt lại 2026-12-01 — thay "để nguyên tới khi nạp lại dữ liệu mẫu")*.
  - **BR-23.7:** Bản thiết kế chỉ gửi duyệt qua dự án của nó (BR-19), kể cả khi gửi một bản *(✅ Chốt lại 2026-12-01: trước đây dự án có một bản `Draft` gửi duyệt lẻ)*. Bản thuộc dự án đã đóng không gửi duyệt được (BR-22); muốn gửi thì tạo bản sửa vào một dự án `Active` (BR-23.3).
- **BR-25:** **Gửi duyệt theo dự án kèm yêu cầu báo giá; yêu cầu báo giá dự án chờ đủ bộ được duyệt** *(✅ Đã chốt 2026-11-25)*. Mã BR-24 để dành cho một quyết định khác.
  - **BR-25.1:** Gửi duyệt theo dự án được kèm **một yêu cầu báo giá dự án**: mỗi dòng là một bản **trong lô gửi**, kèm số thùng; một ngày giao mong muốn chung cho cả yêu cầu. Yêu cầu sai thì không bản nào được gửi (tất cả hoặc không — BR-19).
  - **BR-25.2:** Yêu cầu báo giá dự án chứa được bản `Pending Review`, bản bị trả lại (`Draft`) hoặc `Approved`. Sale **chỉ lập báo giá khi mọi dòng đã `Approved`**; không báo giá một phần. Bản cuối cùng của yêu cầu được duyệt thì hệ thống **báo Sale** yêu cầu đã **đủ điều kiện báo giá**; thẻ yêu cầu trong chat hiện **"đã duyệt x/y"** ([16](../16-sales-chat/README.md) BR-11).
  - **BR-25.3:** Bản trong yêu cầu bị trả lại: yêu cầu **vẫn mở và chờ**; khách sửa và gửi duyệt lại thì yêu cầu đi tiếp. Mỗi dòng hiện trạng thái hiện tại của bản và lý do trả lại (nếu có). Yêu cầu không treo mãi: khách tự đóng được, và **Sale đóng được kèm lý do** (bắt buộc). Quản lý kinh doanh **không** đóng yêu cầu, chỉ xem *(✅ Đã chốt 2026-11-29)*.
  - **BR-25.4:** Khách được **bỏ một dòng** khỏi yêu cầu đang mở, khi Sale chưa lập báo giá từ yêu cầu đó. Bản bị bỏ vẫn ở trong dự án, không đổi trạng thái; sau này yêu cầu báo giá riêng, thành báo giá và đơn khác. Bỏ hết dòng thì yêu cầu đóng.
  - **BR-25.5:** Xoá (`Archived`) một bản đang nằm trong yêu cầu thì dòng đó tự rơi khỏi yêu cầu. Yêu cầu không còn dòng nào thì **tự đóng**.
  - **BR-25.6:** Một yêu cầu báo giá dự án → **một báo giá nhiều dòng** → một đơn nhiều dòng ([14](../14-cart-and-order/README.md)). *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D107](../../open-questions/README.md))* Mỗi dòng báo giá giữ đúng SKU riêng của dòng yêu cầu (khoá SKU); Sale không thêm dòng ngoài yêu cầu ([14](../14-cart-and-order/README.md) BR-22). *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D121](../../open-questions/README.md))* Dòng mới vẫn **vào thêm** báo giá được, nhưng **chỉ khi khách xin gộp** (BR-25.10); Sale không tự gõ thêm.
  - **BR-25.7:** Đã có báo giá lập từ yêu cầu thì khách **không sửa yêu cầu nữa**; muốn đổi thì yêu cầu sửa báo giá ([14](../14-cart-and-order/README.md) §4.2). *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D121](../../open-questions/README.md))* Muốn **thêm sản phẩm** thì có đường **xin gộp có cấu trúc** (BR-25.10) thay vì chỉ "yêu cầu sửa" bằng chữ; với báo giá đã gửi, hệ thống làm "Yêu cầu sửa" thay khách.
  - **BR-25.8:** *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D119](../../open-questions/README.md))* **Yêu cầu báo giá có địa chỉ giao** — chọn trong sổ địa chỉ của khách, mặc định địa chỉ chính. Mỗi dự án có **một yêu cầu mở cho mỗi địa chỉ** (một yêu cầu mở mỗi cặp dự án + địa chỉ). **Giữ một đơn một địa chỉ** ([open-questions D38](../../open-questions/README.md)): cùng sản phẩm giao tới địa chỉ khác là yêu cầu và báo giá riêng. Báo giá lập từ yêu cầu lấy sẵn địa chỉ đó ([14](../14-cart-and-order/README.md) BR-38).
  - **BR-25.9:** *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D120](../../open-questions/README.md))* **Hỏi lại cùng bản thiết kế.** Khách yêu cầu báo giá một bản đang có trong yêu cầu mở (hoặc trong yêu cầu xin gộp đang chờ) thì phải chọn **"Đổi số thùng"** (thay số cũ), **"Cộng thêm"** (cộng vào số cũ) hoặc **"Báo giá riêng"**; hệ thống **không ghi đè lặng lẽ**. Bản đã nằm trong một hợp đồng đã ký thì lựa chọn hiện "đặt lại theo HĐ …" và đi báo giá mới.
  - **BR-25.10:** *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D121](../../open-questions/README.md))* **Xin gộp vào báo giá đang dở.** Dự án có báo giá còn sửa được (chưa ai ký) cùng địa chỉ thì khách chọn **"Gộp vào QT-…"** hoặc **"Báo giá riêng"**; chỉ thấy lựa chọn hợp lệ, kèm lý do khi không gộp được. Sale thêm vào báo giá hoặc từ chối có lý do; từ chối thì yêu cầu thành yêu cầu riêng, hoặc đóng khi đã có yêu cầu thường cùng dự án và địa chỉ (khách gửi lại); khách rút được khi Sale chưa thêm. Luật đầy đủ ở [14](../14-cart-and-order/README.md) BR-43, BR-44.
- **BR-26:** ~~Sale thiết kế hộ khách~~ *(bỏ 2026-11-30)* — ✅ Chốt lại 2026-11-30: bỏ việc Sale thiết kế hộ khách - chỉ khách tự thiết kế (thay phần tương ứng của quyết định 2026-11-29). BR-01 áp dụng: chỉ khách tạo, sửa bản thiết kế của mình. Số BR giữ nguyên, không dùng lại.

- **BR-27:** **Kho mẫu** *(✅ Chốt lại 2026-12-23)*. Mẫu là **bản gốc**, sửa và xoá tự do; dùng vào bản thiết kế là **sao chép**, không liên kết về kho — bản nháp, bản chờ duyệt và snapshot đã chốt đều giữ nguyên hình lúc khách đặt. Khách muốn hình mới thì chọn lại mẫu. Mẫu không được là nhãn hiệu, logo mạng xã hội hay dấu chứng nhận của bên thứ ba. Số lượng mẫu không giới hạn.
- **BR-28:** **Mẫu chữ** *(✅ Chốt lại 2026-12-24)*. Một phần chỉ có **một định dạng**; muốn khác định dạng thì tách thành phần khác. Dùng mẫu chữ vào bản thiết kế là sao chép như BR-27: mỗi phần thành một phần tử chữ thường của bản thiết kế, sửa được hết, chịu mọi luật của chữ (số màu, cỡ tối thiểu, nằm trong vùng in — BR-05). Nhóm chỉ để thao tác cùng lúc, không đổi cách in.
- **BR-29:** **Xoá nền ảnh** *(✅ Chốt lại 2026-12-24)*. Dùng cho ảnh có **nền một màu** (trắng hoặc màu khác). Hệ thống tự nhận màu nền, khách **xem trước** kết quả, chỉnh mức xoá, chọn có xoá cả phần nền nằm **bên trong hình** hay không (lỗ chữ O), rồi mới áp dụng. Không dùng AI, không gửi ảnh ra dịch vụ ngoài.
- **BR-30:** **Mẫu hoàn chỉnh** *(✅ Chốt lại 2026-12-27)*. Lúc lưu, hình và chữ lấy từ kho được **sao chép vào mẫu**: sửa, ẩn hay xoá nền, hình, mẫu chữ gốc không đổi mẫu hoàn chỉnh; muốn dùng hình mới thì chọn lại. Dùng mẫu vào bản thiết kế cũng là sao chép như BR-27. Tên quán và dòng nhỏ phải **đọc được** trên thứ chúng nằm lên: tương phản tối thiểu **3:1** với màu nhãn, hoặc với màu trắng khi không có nhãn; màu chữ của mẫu cũng phải đạt 3:1 với màu trắng, vì in ít màu thì mọi thứ về màu này. Tên mẫu không trùng nhau. Mẫu mới ở trạng thái **Đang ẩn**.
  - Kết quả là một **ảnh mới** của bản thiết kế, thay đúng ảnh đang chọn, giữ vị trí và kích thước; ảnh gốc không bị sửa, khách hoàn tác được. Ảnh mới chịu mọi luật của ảnh (BR-04, BR-05), màu được đọc lại.
  - **Bóng đổ** mờ dần trên nền được bỏ cùng với nền; khách tắt được nếu phần mờ đó là của hình. Ảnh có **chữ hoặc hình màu xám** thì hệ thống **không tự bỏ bóng**, vì bóng và phần xám có thể lẫn vào nhau; khách tự chỉnh mức xoá *(✅ Chốt lại 2026-12-25)*.
  - Ảnh chụp có hậu cảnh, ảnh hoa văn hoặc phủ kín mép: báo rõ là chưa xoá được, không đổi gì.
  - **Tệp gốc gửi đơn vị sản xuất** (§3) là ảnh **đã xoá nền** mà bố cục đã duyệt dùng, không kèm ảnh khách tải lên lúc đầu *(✅ Chốt lại 2026-12-25)* ([open-questions D150](../../open-questions/README.md)).

### Edge case

| Tình huống | Hướng xử lý |
|------------|-------------|
| Khách chưa có dự án nào bấm "Thiết kế" | Hệ thống tạo dự án mặc định "Thiết kế của tôi" và đưa bản thiết kế vào đó (BR-23.2); khách không phải tạo dự án trước. |
| Dự án mặc định đã đủ 20 bản hoặc khách đã đóng nó | Hệ thống tạo dự án mặc định mới ("Thiết kế của tôi 2"…), dự án cũ giữ nguyên các bản (⚠️ giả định — [open-questions B50](../../open-questions/README.md)). |
| Quy cách chưa có cấu hình in (model 3D + kích thước) | Không có nút "Thiết kế"; khách liên hệ Sale qua chat, Quản lý kinh doanh khai báo cấu hình in ở [01 §4.10](../../warehouse/01-product-creation/README.md). |
| Thiết bị của khách không dựng được 3D | Hiện ảnh tĩnh dự phòng (⚠️ giả định §4.2). Khách vẫn thiết kế được, không có hình ly phía sau khung in (§4.2 bước 4, *✅ Chốt lại 2026-12-26*). |
| Model 3D của quy cách tải lỗi hoặc quá 15 giây | Không mở trình thiết kế; báo lỗi kèm nút "Thử lại" và đường quay về dự án (§4.2 bước 4, *✅ Chốt lại 2026-12-26*). |
| Ảnh khách tải lên độ phân giải thấp | Lưu nháp được; khi gửi duyệt preflight báo lỗi phần tử đó (DPI thực tế ở kích thước in so với ngưỡng); bản thiết kế ở lại `Draft`. |
| Logo / chữ lấn ra ngoài vùng in | Preflight không đạt, chỉ rõ phần tử; khách kéo vào trong rồi gửi lại. |
| Đổi sang cách in ít màu hơn khi đã đặt mẫu | Mẫu đã đặt giữ nguyên; trình thiết kế báo vượt số màu để khách tự chỉnh (BR-05, *✅ Chốt lại 2026-12-23*). |
| Hệ thống đọc sai số màu của ảnh (ảnh nén kém, viền nhoè) và báo vượt | Vẫn chặn gửi duyệt. Khách dùng ảnh rõ hơn / ít màu hơn, đổi cách in, hoặc nhắn **Sale** ngay từ trình thiết kế (§4.3 bước 10, *✅ Chốt lại 2026-12-24*). |
| Logo có chữ trắng in lên ly nhựa trong | Trắng là một màu in và tính vào số màu (§4.3 bước 10, *✅ Chốt lại 2026-12-24*). |
| Logo có màu trắng, ảnh chụp có vùng trắng (mây, áo trắng) in offset lên túi kraft | Offset không có mực trắng: phần trắng để trống, lộ màu giấy. Chỉ nhắc khách, vẫn gửi được; khách cần màu trắng thật thì đổi cách in (§4.3 bước 10, *✅ Chốt lại 2026-12-24*). Điều phối sản xuất cũng thấy lời nhắc đó khi duyệt và quyết định duyệt hay **Trả lại** (*✅ Chốt lại 2026-12-25*). |
| Ảnh logo nền trắng đặt lên túi kraft, ly nhựa trong | Trình thiết kế nhắc phần nền sẽ in thành ô trắng, kèm nút xoá nền (BR-29, *✅ Chốt lại 2026-12-24*). |
| Xoá nền xong còn sót bóng đổ (ảnh có chữ hoặc hình màu xám), hoặc hình bị mất phần có màu gần giống nền | Khách chỉnh mức xoá trong màn xem trước; đã áp dụng thì hoàn tác rồi làm lại (BR-29, *✅ Chốt lại 2026-12-24*). |
| Ảnh sau khi xoá nền nặng hơn giới hạn dung lượng của quy cách | Không áp dụng, báo rõ giới hạn; khách dùng ảnh gốc nhỏ hơn (BR-29, *✅ Chốt lại 2026-12-24*). |
| Kho mẫu chưa có mẫu, hoặc không tải được | Trình thiết kế ghi rõ "Chưa có mẫu" / cho thử lại; mọi việc khác vẫn dùng được (*✅ Chốt lại 2026-12-23*). |
| Khách xoá bớt phần của mẫu chữ, còn một phần | Phần còn lại thành chữ rời, hết nhóm (*✅ Chốt lại 2026-12-24*). |
| Mẫu chữ có phông cấu hình in không cho dùng | Không hiện mẫu đó, kèm dòng báo số mẫu đã ẩn (*✅ Chốt lại 2026-12-24*). |
| Bản nháp dùng một trong 6 hoạ tiết nền cũ | Mở lên thành **không nền** kèm thông báo; khách chọn hoạ tiết mới. Bộ file của bản đã duyệt không đổi (*✅ Chốt lại 2026-12-23*). |
| Quy cách chưa có quy cách thùng khi khách gửi duyệt | Preflight không đạt (BR-05); khách liên hệ Sale, Quản lý kho khai báo quy cách thùng ([01](../../warehouse/01-product-creation/README.md)). |
| Điều phối sản xuất trả lại (vi phạm bản quyền, chữ quá nhỏ…) | Về `Draft` kèm lý do; khách sửa, gửi duyệt lại (preflight chạy lại). |
| Khách muốn sửa khi bản đang `Pending Review` | Không sửa được (BR-07); chờ kết quả duyệt, hoặc tạo bản thiết kế mới. |
| Hai người cùng thao tác trên một bản thiết kế (khách mở hai tab; hai Điều phối sản xuất cùng duyệt) | Người sau bị từ chối vì phiên bản đã đổi (BR-11); tải lại rồi làm tiếp. |
| Quy cách / sản phẩm ngừng xuất bản hoặc ngừng dùng / ngừng kinh doanh khi bản đang `Pending Review` *(✅ Chốt lại 2026-12-04 — vòng đời mới)* | Không sinh được SKU riêng → duyệt bị từ chối (BR-09); Điều phối sản xuất trả lại kèm lý do; khách chọn quy cách khác bằng bản thiết kế mới, hoặc chờ quy cách xuất bản lại rồi gửi duyệt lại. |
| Không chốt được bộ file khi duyệt (đóng dấu, sinh hướng dẫn sản xuất lỗi) | Duyệt bị từ chối, bản thiết kế ở lại `Pending Review` (BR-09); Điều phối sản xuất duyệt lại sau. |
| Quản lý kinh doanh sửa cấu hình in sau khi khách gửi duyệt | Bộ file không còn khớp cấu hình in → không duyệt được (BR-09); Điều phối sản xuất trả lại kèm lý do, khách xuất lại bộ file và gửi duyệt lại. |
| Khách đã đạt số bản nháp tối đa | Không tạo bản mới; khách xoá bớt bản nháp (⚠️ giả định §4.1). |
| Gửi duyệt kèm yêu cầu báo giá nhưng một bản bị trả lại | Yêu cầu báo giá dự án vẫn mở; Sale chờ tới khi bản đó được gửi lại và duyệt mới lập báo giá (BR-15, BR-25.3). ⚠️ Giả định — xem [open-questions B40](../../open-questions/README.md). |
| Khách muốn đổi thiết kế sau khi đã duyệt | Tạo bản sửa từ snapshot (§4.7) → gửi duyệt → duyệt → SKU riêng mới. |
| Mẫu in thử bị lỗi in (lệch màu, nhoè, sai vị trí so với file) | Không đụng thiết kế: khách **Yêu cầu in lại**, vòng mẫu mới ghi lý do lỗi in của bên sản xuất ([17](../17-order-management/README.md)). |
| Xem mẫu in thử, khách muốn đổi logo / màu / nội dung file | Không sửa snapshot (BR-14): tạo bản sửa (§4.7) → duyệt → SKU riêng mới; Sale đổi SKU dòng đơn, Điều phối sản xuất xử lý Đơn sản xuất theo quy trình ở [17](../17-order-management/README.md). |
| Gắn SKU riêng của khách khác vào báo giá / đơn | Hệ thống từ chối (BR-10). |
| File trong kho lưu trữ bị thay / hỏng sau khi duyệt | Kiểm checksum thất bại: không gắn báo giá / đơn / Đơn sản xuất, không cấp link tải. Khách tạo bản sửa (Sale hướng dẫn qua chat), gửi duyệt lại → SKU mới. |
| File tải lên nhiễm mã độc / sai định dạng / quá dung lượng | Từ chối ngay, không lưu (BR-04). |
| Gửi duyệt nhiều bản nhưng một bản không đạt preflight | Không gửi bản nào (BR-19); hệ thống báo lỗi theo từng bản. Khách sửa bản lỗi, hoặc bỏ chọn bản đó rồi gửi các bản còn lại. |
| "Duyệt tất cả" nhưng một bản không sinh được SKU riêng (quy cách vừa ngừng) | Bản đó ở lại `Pending Review` (BR-09), các bản khác vẫn được duyệt (BR-20); Điều phối sản xuất trả lại bản đó kèm lý do để lượt duyệt đóng. |
| Khách muốn chuyển bản đang `Pending Review` sang dự án khác, hoặc đóng dự án còn bản `Pending Review` | Không được (BR-17, BR-22, BR-23.4); chờ kết quả duyệt. |
| Khách đóng dự án khi còn yêu cầu báo giá dự án đang mở | Mọi dòng đã `Approved` → đóng được, yêu cầu vẫn đi tiếp tới báo giá. Còn dòng chờ duyệt hoặc bị trả lại → từ chối; khách bỏ dòng đó hoặc đóng yêu cầu trước (BR-22). |
| Khách nhân bản một bản thuộc dự án đã đóng hoặc đã đủ bản | Như bản sửa: khách phải chọn một dự án `Active` khác còn chỗ; chưa chọn thì từ chối (BR-23.3). |
| Khách muốn đưa một bản ra khỏi dự án thành bản lẻ | Không có thao tác này (BR-23.4); khách chuyển bản sang một dự án `Active` khác, hoặc xoá bản nháp. |
| Khách muốn chuyển một bản đang nằm trong yêu cầu báo giá dự án đang mở | Không được (BR-23.4); khách bỏ dòng đó khỏi yêu cầu (BR-25.4) rồi chuyển. |
| Khách muốn chuyển một bản thuộc dự án đã đóng | Không được (BR-22); bản vẫn thuộc dự án cũ (BR-23.5). Muốn sửa tiếp thì tạo bản sửa vào một dự án `Active`. |
| Dự án đích đã đủ 20 bản khi tạo bản mới, tạo bản sửa hoặc chuyển bản vào | Hệ thống từ chối (⚠️ giả định B42); khách chọn dự án khác hoặc tạo dự án mới. |
| Khách chỉ muốn gửi một bản | Chọn đúng bản đó trong dự án (hoặc bấm "Gửi duyệt" trong trình thiết kế) — lượt duyệt dự án một bản (BR-19, BR-23.7). |
| Khách muốn gửi duyệt một bản thuộc dự án đã đóng | Không được (BR-22, BR-23.7); khách tạo bản sửa vào một dự án `Active` rồi gửi duyệt từ đó (BR-23.3). |
| Khách xoá logo khỏi thư viện khi logo đã dùng trên các bản | Các bản giữ bản sao của file; snapshot đã chốt không đổi (BR-18). |
| Logo trong thư viện hợp lệ nhưng sai định dạng / quá dung lượng theo ràng buộc của một quy cách | Không đặt được lên bản thuộc quy cách đó; hệ thống báo lỗi (BR-18). |
| Logo đủ độ phân giải trên ly nhỏ nhưng thiếu trên túi giấy lớn | Preflight của bản túi giấy không đạt (preflight chạy riêng từng bản — §4.9); khách tải logo độ phân giải cao hơn. |
| Khách muốn yêu cầu báo giá cả dự án khi có bản chưa duyệt | Được: yêu cầu chứa được bản `Pending Review` hoặc bị trả lại (BR-25.2); Sale được báo khi yêu cầu đủ điều kiện báo giá. Muốn Sale báo giá ngay phần đã duyệt thì khách chỉ chọn bản `Approved`, hoặc bỏ các dòng chưa duyệt (BR-25.4). |
| Khách tạo bản sửa từ một bản thuộc dự án đã đóng hoặc đã đủ bản | Khách phải chọn một dự án `Active` khác còn chỗ; chưa chọn thì hệ thống từ chối, không tạo bản sửa (BR-22, BR-23.3). |
| Gửi duyệt theo dự án kèm yêu cầu báo giá, yêu cầu nêu một bản ngoài lô gửi | Không gửi bản nào, không mở yêu cầu (BR-25.1); khách sửa yêu cầu rồi gửi lại. |
| Gửi duyệt theo dự án kèm yêu cầu báo giá, một bản trong lô bị trả lại | Yêu cầu vẫn mở; dòng đó hiện `Draft` kèm lý do trả lại (BR-25.3). Khách sửa và gửi duyệt lại, hoặc bỏ dòng đó (BR-25.4); Sale lập báo giá khi mọi dòng đã `Approved`. |
| Sale lập báo giá khi yêu cầu còn dòng chưa `Approved` | Hệ thống từ chối, nêu các bản chưa duyệt (BR-25.2). |
| Bản bị trả lại mà khách không sửa tiếp, yêu cầu treo | Sale đóng yêu cầu kèm lý do; khách cũng tự đóng được (BR-25.3). |
| Khách xoá bản nháp đang nằm trong yêu cầu báo giá dự án | Dòng đó tự rơi; yêu cầu hết dòng thì tự đóng (BR-25.5). |
| Khách bỏ dòng sau khi Sale đã lập báo giá từ yêu cầu | Hệ thống từ chối vì yêu cầu đã có báo giá (BR-25.7); khách yêu cầu sửa báo giá ([14](../14-cart-and-order/README.md)). |
| Khách yêu cầu báo giá cùng dự án nhưng giao tới địa chỉ khác *(✅ 2026-12-03)* | Mở yêu cầu riêng cho địa chỉ đó; thành báo giá và đơn riêng (BR-25.8, D38) |
| Khách yêu cầu báo giá lại một bản đang có trong yêu cầu mở | Phải chọn Đổi số thùng / Cộng thêm / Báo giá riêng; không ghi đè (BR-25.9) |
| Khách thêm bản mới khi dự án đang có báo giá đã gửi | Chọn "Gộp vào QT-…" (hệ thống làm "Yêu cầu sửa" thay khách) hoặc "Báo giá riêng" (BR-25.10) |
| Khách chuyển sang dự án khác một bản đang nằm trên báo giá còn sống | Không được (BR-23.4); chờ báo giá xong (tạo đơn, hết hạn, huỷ) |
| Khách bỏ dòng đúng lúc Sale bấm lập báo giá | Thao tác nào tới trước thì thắng. Sale trước: khách bị từ chối như dòng trên. Khách trước: Sale thấy yêu cầu đã đổi, lập báo giá theo danh sách mới nếu mọi dòng còn lại đã `Approved`. |
| Quản lý kinh doanh muốn sửa bản thiết kế của khách, hoặc đóng một yêu cầu báo giá đang treo | Không được (BR-01, BR-25.3): thiết kế do chính khách sửa; yêu cầu treo thì Manager nhờ Sale phụ trách khách đóng kèm lý do |

---

## 7. Liên kết với các module khác

| Module | Quan hệ |
|--------|---------|
| [01 · Product Creation](../../warehouse/01-product-creation/README.md) | Sản phẩm `CUSTOMIZABLE`, quy cách và **cấu hình in** của quy cách (model 3D, kích thước, khuôn 2D, vùng in, ràng buộc file — §4.10) mà khách thiết kế trên đó; quy cách thùng là điều kiện preflight; SKU thành phẩm riêng của khách được sinh vào sản phẩm khi bản thiết kế được duyệt (§4.8) |
| [13 · Catalog](../13-catalog/README.md) | Nút **"Thiết kế"** trên quy cách có khuôn in; **mẫu thiết kế của tôi** — tạo, sửa, xem lại, gửi duyệt, xoá bản nháp, tạo bản sửa, yêu cầu báo giá; **dự án thiết kế** (mọi bản thiết kế thuộc một dự án; thư viện tài nguyên, chuyển bản, gửi duyệt theo dự án kèm yêu cầu báo giá, yêu cầu báo giá cả dự án); SKU riêng, tình trạng còn hàng và **mẫu in chờ duyệt** |
| [14 · Báo giá, Đơn hàng & Hợp đồng](../14-cart-and-order/README.md) | Sale lập báo giá từ yêu cầu báo giá (số thùng gợi ý, ngày giao khách yêu cầu) — **một báo giá nhiều dòng** khi yêu cầu cả dự án, lập khi mọi dòng đã `Approved` (BR-25); dòng báo giá / đơn / hợp đồng dùng SKU riêng mang snapshot; hệ thống kiểm khách và checksum khi gắn |
| [16 · Sales Chat](../16-sales-chat/README.md) | Hội thoại gắn ngữ cảnh bản thiết kế / SKU riêng (hoặc dự án) kèm **thẻ yêu cầu báo giá** (nhiều dòng khi yêu cầu cả dự án, mỗi dòng có trạng thái, "đã duyệt x/y"); thông báo Sale yêu cầu **đủ điều kiện báo giá**; thẻ duyệt mẫu in |
| [17 · Order Management](../17-order-management/README.md) | Đơn sản xuất đính kèm snapshot (file mô tả thiết kế) của SKU riêng gửi đơn vị sản xuất, đơn vị sản xuất tự dựng bản in; **duyệt mẫu in** theo snapshot (khách cần sửa file → quay về 12 tạo bản sửa, SKU mới); đổi SKU của đơn đã chốt theo quy trình thay đổi đơn |
| [18 · Customer Information](../18-customer-information/README.md) | Chủ sở hữu là tài khoản đăng nhập của khách; thiết kế và SKU riêng gắn theo khách |
| [03 · Receipt](../../warehouse/03-receipt/README.md) | Nhập kho thành phẩm theo SKU riêng khi đơn vị sản xuất giao hàng |
| [20 · Inventory Control](../../warehouse/20-inventory-control/README.md) | Tồn và ATP của SKU riêng (chỉ dành cho khách sở hữu) |
