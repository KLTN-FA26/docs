# Sơ đồ luồng dữ liệu & trạng thái (Flow & State Diagrams)

Tất cả sơ đồ vẽ bằng **Mermaid**. Trên GitHub/GitLab và hầu hết trình xem Markdown, các khối ```mermaid``` được render tự động. Nếu trình xem không hỗ trợ, dán nội dung vào <https://mermaid.live>.

> **Đã chốt 2026-11-04:** kho chỉ là **kho thành phẩm**; **sản xuất nằm ngoài hệ thống** — hệ thống chỉ gửi **Đơn sản xuất (Production Order)** ([17](../ecommerce/17-order-management/README.md)) và **nhập kho thành phẩm** ([03](../warehouse/03-receipt/README.md)); kho không kiểm tra chất lượng khi nhập, chỉ đếm đủ / thiếu / thừa. Mỗi đơn có một **hợp đồng mua bán**, khách thanh toán theo **các đợt của hợp đồng** ([14](../ecommerce/14-cart-and-order/README.md), [15](../ecommerce/15-payment/README.md)).
>
> **Đã chốt 2026-11-04 (bổ sung):** **không còn hàng trơn** — mọi dòng đơn là **SKU thành phẩm riêng của khách**; **Đơn sản xuất chỉ phát sinh từ đơn bán** (lập cho phần thiếu). Thành phẩm về kho đã được **đơn vị sản xuất** **đóng thùng sẵn (LPN)**: kho nhập, cất, di chuyển, lấy và xuất **nguyên thùng**, không mở thùng, không lấy lẻ. **Thùng LPN chính là kiện giao**: khâu đóng gói thay bằng **Kiểm thùng & Dán nhãn giao hàng** ([08](../warehouse/08-packing/README.md)) — không chọn loại kiện, không cân đo, không niêm phong.
>
> **Đã chốt 2026-11-05:** khách sỉ **đặt theo số thùng** (báo giá, đơn, hợp đồng, Đơn sản xuất ghi **số thùng**, kèm số cái); **giá vẫn theo cái**, MOQ và bậc giá theo số thùng ([01](../warehouse/01-product-creation/README.md) BR-11, [14](../ecommerce/14-cart-and-order/README.md) BR-08). **Mọi thùng đúng số cái chuẩn** của SKU: kho đếm số thùng, **thùng lệch số chuẩn không nhận** ([03](../warehouse/03-receipt/README.md) BR-13); không còn thùng lẻ. Giữ hàng / phân bổ một dòng = **chọn đủ N thùng** theo **FIFO** (ngày nhập); thiếu thùng thì phần thiếu (tính theo thùng) đi Đơn sản xuất ([07](../warehouse/07-picking/README.md) BR-03).
>
> **Đã chốt 2026-11-05 (bổ sung):**
> - **Vai trò:** **Nhân viên Sale** chọn kho xuất *(✅ 2026-12-06: khi hệ thống không tự chọn được kho của báo giá; đổi khi còn đổi được)*, treo / gỡ treo đơn, cho phép giao một phần, nhắc khách duyệt mẫu in (thẻ do hệ thống tự đăng) và báo tiến độ cho khách. *(✅ Cập nhật 2026-11-07:)* **Điều phối sản xuất** lập và theo dõi Đơn sản xuất (ghi nhận `Accepted`, tiến độ, mẫu in, đóng thiếu / huỷ, Đơn sản xuất bù). **Quản lý kinh doanh (Sales Manager)** duyệt và gửi Đơn sản xuất *(✅ Chốt lại 2026-11-20: Điều phối sản xuất gửi, không duyệt; Sales Manager được báo khi Đơn sản xuất được gửi)*. **Quản lý kho** của kho xuất release đơn, tạo task và giao người, quyết định khu chờ xuất, chuyển task sang khu xuất hàng (`DISPATCH`), xem lại / sửa kết quả giao do tài xế ghi *(✅ 10/12/2026 — XR-3)*. Không còn role Điều phối đơn hàng hay Inventory Planner.
> - **Đơn sản xuất** (tên cũ "Yêu cầu sản xuất") là **một chứng từ chung** cho xưởng của công ty và đối tác ngoài, gửi qua **kênh kết nối** của đơn vị sản xuất; Đơn sản xuất bật cờ **cần duyệt mẫu in** phải được khách duyệt mẫu trước khi in hàng loạt ([17](../ecommerce/17-order-management/README.md) §4.3).
> - **Mỗi đơn bán có đúng một kho xuất**; mọi Đơn sản xuất của đơn có kho nhận = kho xuất; không tách giao từ hai kho, **không có chuyển kho** (module chuyển kho giữa các kho đã bỏ) ([17](../ecommerce/17-order-management/README.md) BR-22, [20](../warehouse/20-inventory-control/README.md) BR-17).
> - Ly / bao bì **không có hạn dùng**: không FEFO, không cảnh báo cận hạn; **lô bắt buộc** — hệ thống tự gán lô = mã Đơn sản xuất khi nhập kho, hàng hoàn giữ lô gốc.
> - **Sức chứa kho** đo bằng thể tích (m³) kèm tải trọng — thể tích vị trí **hệ thống tự tính** (bin: kích thước × chiều cao lọt của tầng; khu vực không có sức chứa — chốt lại 2026-11-13); **Bảng sức chứa kho** (có %, xem theo zone / kệ / khu, nhân hệ số sử dụng của kho) cảnh báo (không chặn) khi lập Đơn sản xuất / chọn kho xuất; kho đầy thì hàng về được cất vào khu tạm `OVERFLOW` ([06](../warehouse/06-warehouse-map-slotting/README.md) §4.6).
> - **Sàn không hiển thị giá**; Sale lập báo giá theo **giá gợi ý** từ bảng giá riêng nội bộ (*✅ 2026-11-26:* không có thì giá chuẩn của quy cách; giảm quá ngưỡng thì Quản lý kinh doanh duyệt giá — §3.1); mẫu mới có **dòng phí khuôn / bản in**, hợp đồng ghi **số lần in mẫu miễn phí** ([13](../ecommerce/13-catalog/README.md), [14](../ecommerce/14-cart-and-order/README.md)).
> - **Hàng hoàn** (RTO, thùng khách gửi trả theo hồ sơ khiếu nại — mã RMA, *✅ 10/12/2026*) nhập lại qua **phiếu nhập loại Hàng hoàn** vào khu `QUARANTINE` ([03](../warehouse/03-receipt/README.md)).
> - **Không còn khu kiểm thùng riêng:** kiểm thùng & dán nhãn giao hàng làm tại **khu xuất hàng (`DISPATCH`)** — thùng lấy xong đưa thẳng về đây, kiểm, dán nhãn tại chỗ, gom shipment, chờ xe. Đích lấy hàng là `DISPATCH` (mặc định) hoặc `STAGING` ([06](../warehouse/06-warehouse-map-slotting/README.md) BR-22, [07](../warehouse/07-picking/README.md)).
>
> **Đã chốt 2026-11-05 (khách tự thiết kế):** **chỉ khách tự thiết kế** trên app — trên **khuôn 2D** của quy cách (cấu hình in do Quản lý kinh doanh khai báo — [01](../warehouse/01-product-creation/README.md) §4.10), có **xem trước 3D**; bỏ luồng khách đưa mẫu cho Sale, nhân viên thiết kế hộ *(✅ Chốt lại 2026-11-30: bỏ việc Sale thiết kế hộ khách - chỉ khách tự thiết kế (thay phần tương ứng của quyết định 2026-11-29))*. Gửi duyệt → hệ thống **preflight** → **Quản lý kinh doanh** *(✅ Chốt lại 2026-11-20: nay Điều phối sản xuất)* duyệt kỹ thuật & kiểm duyệt nội dung → hệ thống **xuất file in PDF/X** *(✅ Chốt lại 2026-12-01: nay chốt **file mô tả thiết kế** do trình thiết kế xuất khi gửi duyệt; đơn vị sản xuất tự dựng bản in)*, chốt snapshot, sinh SKU riêng. Vòng đời bản thiết kế `Draft` / `Pending Review` / `Approved` / `Archived`. Đặt hàng từ bản thiết kế = **yêu cầu báo giá** gửi Sale ([12](../ecommerce/12-product-design/README.md), §3.1).
>
> **✅ Đã chốt 2026-11-05 (giao hàng):** **bỏ gửi kiện qua hãng** — **mọi đơn giao nguyên chuyến**, đi qua kế hoạch xếp hàng 3D; bỏ bước Sale chọn cách giao. Mỗi xe / chuyến có **mã chuyến** ([09](../warehouse/09-shipping/README.md) §4.1). *(Cập nhật 10/12/2026 — [open-questions §M](../open-questions/README.md) XR-0 … XR-4: xe và tài xế của công ty; mã chuyến là mã duy nhất của chuyến, bỏ mã vận đơn; mốc hành trình và kết quả giao do tài xế ghi trên app — thay phần "bên vận chuyển báo lại, Quản lý kho ghi tay".)*
>
> ~~**✅ Đã chốt 2026-11-06 (đặt xe qua API bên vận chuyển):** thêm kiểu kết nối **tích hợp API đặt xe** cho đơn vị vận chuyển xe tải / van nội thành. Ghi nhận đặt xe → **hệ thống tạo đơn ở bên vận chuyển**: mỗi chuyến một đơn, điểm 0 là kho xuất, **mỗi shipment một điểm giao**; mã đơn ở bên vận chuyển là mã vận đơn của chuyến; kết quả giao về **theo từng điểm giao** qua webhook (xác thực bằng header). Hãng khác giữ cách cũ ([09](../warehouse/09-shipping/README.md) §4.1, §4.2 bước 6, §4.5, BR-29; §2.2).~~ *(Bỏ — Quyết định 02/12/2026: không còn đặt xe qua API bên vận chuyển.)*
>
> ~~**Quyết định 02/12/2026 (giao hàng khai báo tay):** kho đặt xe ngoài hệ thống rồi khai báo tay hãng, giá đã thoả thuận, biển số, tài xế, mã vận đơn; mốc hành trình và kết quả giao do Quản lý kho ghi.~~ *(Lỗi thời 10/12/2026 — XR-0, XR-2, XR-6.)* Phần còn hiệu lực: hệ thống không gọi API, không nhận webhook; bỏ ngân sách chuyến, duyệt vượt ngân sách, báo cáo lãi lỗ vận chuyển, gợi ý phí giao lại; gợi ý địa chỉ Goong giữ; ước tính phí vận chuyển trên báo giá — chờ đợt riêng ([open-questions E28, E29, GT-23](../open-questions/README.md)).
>
> ~~**✅ Quyết định 04/12/2026 (đặt xe không chọn hãng — open-questions §K):** ghi nhận đặt xe không chọn hãng (biển số, tài xế, giá đã thoả thuận, ghi chú); mã vận đơn do hệ thống sinh khi đặt xe; khách chỉ thấy biển số, mã vận đơn, mốc hành trình.~~ *(Lỗi thời 10/12/2026 — XR-2: phân xe & tài xế, mã chuyến theo định dạng của §K NC-2c.)*
>
> **✅ Đã chốt 2026-11-06 (hoá đơn điện tử):** hệ thống **tự phát hành hoá đơn VAT điện tử** qua **API của nhà cung cấp hoá đơn điện tử** ([21](../ecommerce/21-e-invoice/README.md)): mỗi **shipment `Delivered`** sinh một hoá đơn nháp, **Kế toán bấm phát hành**, hệ thống **hỏi lại kết quả** (nhà cung cấp không có webhook); hoá đơn đã phát hành chỉ thay đổi bằng **điều chỉnh / thay thế**. Hoá đơn **không theo đợt thanh toán** (§3.1, §3.5).
>
> **✅ Đã chốt 10/12/2026 (đội xe riêng & giao thất bại — [open-questions §M](../open-questions/README.md) XR-0 … XR-6, GT-1 … GT-14):** chỉ **xe và tài xế của công ty**. Chuyến `Planned` (hệ thống sinh **mã chuyến**) → **`Assigned`** (Dispatch Staff / Quản lý kho **phân xe & tài xế**, thay đặt xe) → `Dispatched` (bàn giao, tài xế ký nhận) → **`Completed`** (xe về kho). **Tài xế** (role `DRIVER`, app di động) bấm mốc `DEPARTED` / `ARRIVED` / `RETURNED` và ghi kết quả giao từng shipment (POD, từng thùng, bảo lưu, ảnh); Quản lý kho xem lại, sửa khi sai; mất / hư ghi **sự cố vận chuyển**. Giao thất bại: ~~xe **chờ giao lại tại chỗ** hoặc **chở về kho xuất** — Quản lý kho quyết với tài xế qua điện thoại, ngoài app~~ *(11/12/2026 — bỏ giao lại tại chỗ: tài xế tự xử lý với khách ngoài app rồi mới ghi kết quả, mỗi shipment một lần; hàng theo xe về kho xuất, giao lại bằng shipment mới)*; **không treo đơn** (bỏ `On Hold` `DELIVERY_FAILED`), mở **ca giao thất bại** ngay, Sale ghi **nhóm lỗi** (do khách / do bên bán) và quyết định (§3.6). Thiếu do bên bán: thẻ **"Giao thiếu N thùng"** — bớt / giao bù kèm đợt sau (§3.7) / **giao bù riêng** *(✅ 11/12/2026 — GT-20)*; bỏ tất toán ngay cho `LOST` / `DAMAGED`.
>
> **✅ Đã chốt 10/12/2026 (khiếu nại sau nhận & trả hàng, đợt 3 — [open-questions §N](../open-questions/README.md) KN-1 … KN-11):** lỗi bên trong thùng sau khi nhận đi **hồ sơ khiếu nại** (khách gửi kèm ảnh / video, hoặc Sale gửi thay — "làm hộ") thay "yêu cầu trả hàng"; **đơn không đổi trạng thái** — bỏ `Return Requested` (§3.2). Sale xem xét / yêu cầu bổ sung → **đề xuất** in bù / bớt trên thẻ "Khiếu nại" → khách đồng ý → **mã RMA** → khách tự gửi thùng lỗi về kho xuất → phiếu Hàng hoàn, **Quản lý kho kiểm từng thùng** (§1.3) → Sale giải quyết cho thùng lỗi đã xác nhận: **in bù / giao bù** hoặc **bớt** (§3.8).
>
> **✅ Đã chốt 10/12/2026 (tiền & hoá đơn, đợt 4 — [open-questions §O](../open-questions/README.md) TT-1 … TT-10):** **bỏ trạng thái đơn `Refunded` / `Partially Refunded`** — đơn `Returned` → `Closed` khi không còn tiền phải hoàn (§3.2; ✅ TT-14); **bớt** ghi "giảm do bớt", giảm đợt chưa thu trước, còn dư thì thành số tiền phải trả khách — **khách chọn hoàn hoặc khoản trừ**, Kế toán dùng khoản trừ bằng **phiếu thu đối trừ** (§3.9); đợt gắn đợt giao có ngoại lệ tách **đợt con "phần còn lại"** (§3.7); khiếu nại: bớt → **điều chỉnh giảm** mỗi hồ sơ một nháp, in bù → điều chỉnh giảm **+ hoá đơn mới** cho shipment giao bù, tiền đối trừ 0; cước gửi trả "người nhận trả cước" do bên bán chịu (§3.8); phí giao thất bại / giao lại là **phí dịch vụ có thuế GTGT**, giữ hàng chờ khách chưa lập hoá đơn tới khi giao lại; sửa tay tăng số thùng nhận → **điều chỉnh tăng** (§3.5, §3.6).

Mục lục:

1. [Luồng nhập kho thành phẩm: Đơn sản xuất (gửi, duyệt mẫu in) → Nhập kho theo thùng LPN → Putaway](#1-luồng-nhập-kho-thành-phẩm) — kèm nhập hàng hoàn vào khu `QUARANTINE` (§1.3)
2. [Luồng Fulfillment: Order → chọn kho xuất, kiểm tồn (Đơn sản xuất) → Picking nguyên thùng → (Khu chờ xuất) → Kiểm thùng & Dán nhãn giao hàng → Shipping](#2-luồng-fulfillment) — kèm vòng đời Đơn sản xuất (§2.3), phiên kiểm thùng & thùng giao (§2.4) kế hoạch chuyến xe (§2.5), chuyến bàn giao & shipment (§2.6)
3. [Phụ lục: Luồng bán sỉ theo hợp đồng, vòng đời đơn hàng, hợp đồng & đợt thanh toán, di chuyển nguyên thùng trong một kho, hoá đơn điện tử (§3.5), ca giao thất bại (§3.6), giao thiếu — thẻ "Giao thiếu N thùng" (§3.7), khiếu nại sau nhận & trả hàng (§3.8), tiền phải trả khách — hoàn hoặc khoản trừ (§3.9)](#3-phụ-lục)
4. [Ghi chú về sơ đồ](#4-ghi-chú-về-sơ-đồ)

---

## 1. Luồng nhập kho thành phẩm

Chi tiết: [17 · Order Management §4.3](../ecommerce/17-order-management/README.md) (Đơn sản xuất), [03 · Nhập kho thành phẩm](../warehouse/03-receipt/README.md), [05 · Putaway](../warehouse/05-putaway/README.md), [06 · Bảng sức chứa kho §4.6](../warehouse/06-warehouse-map-slotting/README.md). Nhập kho theo Đơn sản xuất đi **2 bước**: WH/Input (khu `RECEIVING`) → WH/Stock (bin). Đơn sản xuất **chỉ phát sinh từ đơn bán**: **Điều phối sản xuất lập** *(2026-11-07; trước đó Sale)* cho phần thiếu sau khi đã kiểm tồn SKU riêng tại kho xuất, **Điều phối sản xuất gửi**, không qua duyệt — Sales Manager được báo khi gửi ([17](../ecommerce/17-order-management/README.md) BR-23, *✅ Chốt lại 2026-11-20*; trước đây Sales Manager duyệt và gửi, người duyệt ≠ người lập). **Kho nhận = kho xuất** của đơn bán; đơn vị sản xuất phải giao đúng kho nhận. Kho chỉ nhập **theo thùng LPN** do đơn vị sản xuất đóng sẵn ([03](../warehouse/03-receipt/README.md) BR-12), đếm **số thùng**; thùng có số cái khác **số cái chuẩn / thùng** không được nhận ([03](../warehouse/03-receipt/README.md) BR-13).

### 1.1. Flowchart tổng thể

```mermaid
flowchart TD
    START_ORDER(["Đơn Confirmed, đã có kho xuất (kho của báo giá, hoặc Sale chọn)<br/>kiểm tồn SKU riêng tại kho xuất, tính cho đợt giao sớm nhất trước<br/>một đợt giao còn thiếu thùng — cảnh báo PO_NEEDED nếu sắp tới hạn"]) --> PO_DRAFT["Điều phối sản xuất lập Đơn sản xuất cho phần thiếu của một đợt giao — Draft<br/>ngày cần hàng = ngày bắt đầu cửa sổ giao của đợt<br/>đơn vị sản xuất chọn từ danh mục, kho nhận = kho xuất của đơn<br/>dòng: SKU riêng, số thùng thiếu, số cái / thùng, bộ file thiết kế đã chốt<br/>cờ cần duyệt mẫu in: mặc định bật khi SKU sản xuất lần đầu"]
    PO_DRAFT --> CAP{"Thể tích Đơn sản xuất lớn hơn còn trống dự kiến<br/>hoặc còn trống nếu duyệt hết của kho nhận?"}
    CAP -->|"Có — cảnh báo Điều phối sản xuất, không chặn"| PO_SEND
    CAP -->|Không| PO_SEND["Điều phối sản xuất thoả thuận với đơn vị sản xuất rồi gửi — không qua duyệt<br/>bảng sức chứa tính lại lúc gửi, vượt thì cảnh báo, không chặn"]
    PO_SEND --> PO_FILES{"File in còn khớp<br/>bản thiết kế đã chốt?"}
    PO_FILES -->|"Không — chặn, không gửi gì"| PO_DRAFT
    PO_FILES -->|Khớp| PO_SENT["Hệ thống xuất phiếu PDF kèm bộ file<br/>gửi qua kênh kết nối của đơn vị sản xuất<br/>Đơn sản xuất: Sent — đơn bán: Awaiting Stock"]
    PO_SENT -.->|"thông báo INFO"| SM_NOTE["Sales Manager<br/>được báo Đơn sản xuất đã gửi, xem lại sau"]
    PO_SENT --> EXT[["Đơn vị sản xuất — ngoài hệ thống<br/>xưởng của công ty hoặc đối tác ngoài"]]
    PO_SENT -.->|"thông báo INFO; WARN nếu còn trống dự kiến chuyển sang âm"| WHM_NOTE["Quản lý kho của kho nhận<br/>biết hàng sắp về, chuẩn bị chỗ"]
    EXT -.->|"xác nhận nhận đơn, ngày hoàn thành dự kiến"| PO_ACC["Điều phối sản xuất ghi nhận tay, ghi chú tuỳ chọn<br/>Đơn sản xuất: Accepted<br/>ngày dự kiến muộn hơn ngày cần hàng: cảnh báo AT_RISK<br/>quá ngày cần hàng chưa nhận đủ: PRODUCTION_LATE"]
    PO_ACC --> FLAG{"Cờ cần duyệt mẫu in?"}
    FLAG -->|Có| SAMPLE["Đơn vị sản xuất in mẫu thử theo bộ file đã chốt<br/>Điều phối sản xuất tải ảnh / video của vòng mẫu, mỗi tệp gắn SKU, ghi ngày gửi mẫu vật nếu có<br/>Hệ thống báo khách: chuông, email, tự đăng thẻ duyệt mẫu in<br/>Đơn sản xuất: Sample Pending"]
    SAMPLE --> CUST_SAMPLE{"Khách trả lời từng SKU<br/>trên sàn — trang Mẫu in chờ duyệt<br/>hoặc thẻ duyệt mẫu in trong chat"}
    CUST_SAMPLE -->|"Có SKU yêu cầu in lại, kèm ghi chú"| REPRINT["Điều phối sản xuất ghi lý do in lại: PRINT_DEFECT / CUSTOMER_CHANGE<br/>mở vòng mẫu mới chỉ gồm các SKU bị gửi lại — vẫn Sample Pending<br/>vượt số lần in mẫu miễn phí của hợp đồng: cảnh báo, không chặn"]
    REPRINT --> SAMPLE
    CUST_SAMPLE -.->|"Cần sửa file thiết kế"| REDESIGN(["Khách tạo bản sửa ở 12, được duyệt thì sinh SKU mới<br/>Sale đổi SKU dòng đơn<br/>Điều phối sản xuất huỷ Đơn sản xuất này, lập Đơn sản xuất mới"])
    CUST_SAMPLE -->|"Mọi SKU đã duyệt mẫu"| PO_INPROD["Đơn sản xuất: In Production<br/>đơn vị sản xuất in hàng loạt, đóng thùng đúng số cái chuẩn"]
    FLAG -->|"Không — đơn vị sản xuất báo bắt đầu"| PO_INPROD
    PO_INPROD --> DELIVER["Giao các thùng thành phẩm về đúng kho nhận<br/>kèm phiếu giao ghi số Đơn sản xuất, số thùng"]

    DELIVER --> RC_GATE{"Đơn sản xuất<br/>nhận được hàng?"}
    RC_GATE -->|"Cờ bật, mẫu chưa duyệt: Sent / Accepted / Sample Pending"| RC_BLOCK(["Chặn tạo phiếu nhập<br/>không nhận hàng, báo Điều phối sản xuất"])
    RC_GATE -->|"In Production / Partially Received, hoặc Sent / Accepted khi không bật cờ"| RC_CREATE["NV kho tạo phiếu nhập theo một Đơn sản xuất, tại kho nhận<br/>Phiếu nhập: Draft"]
    RC_CREATE --> RC_STD{"Từng thùng: số cái<br/>đúng số chuẩn / thùng của SKU?"}
    RC_STD -->|"Lệch số chuẩn"| RC_REJ["Không nhận thùng lệch<br/>trả lại đơn vị sản xuất<br/>phần đó vẫn mở trên Đơn sản xuất"]
    RC_REJ -.->|"tính là thiếu"| CMP
    RC_STD -->|"Đúng số chuẩn"| RC_COUNT["Đếm số thùng theo dòng Đơn sản xuất<br/>lô tự gán = mã Đơn sản xuất<br/>mỗi thùng mang số cái chuẩn<br/>cấp và dán nhãn LPN — thùng Receiving<br/>khu nhận hàng WH/Input — RECEIVING"]
    RC_COUNT --> CMP{"Số thùng nhận luỹ kế<br/>so với số thùng trên Đơn sản xuất?"}
    CMP -->|Thừa| OVER["Chặn: không nhận thùng làm vượt số thùng còn mở<br/>trả nguyên thùng lại đơn vị sản xuất"]
    OVER --> RC_COUNT
    CMP -->|"Đủ / Thiếu"| RC_CONFIRM["Xác nhận phiếu nhập<br/>tồn Inbound trong từng thùng tại khu RECEIVING, thùng In Stock<br/>Phiếu nhập: In Putaway"]

    RC_CONFIRM --> PO_CHECK{"Đơn sản xuất<br/>đã nhận đủ mọi dòng?"}
    PO_CHECK -->|Chưa| PO_PARTIAL["Đơn sản xuất: Partially Received<br/>phần thiếu vẫn mở"]
    PO_PARTIAL -->|"giao tiếp"| DELIVER
    PO_PARTIAL -.->|"không giao nốt"| PO_CLOSE(["Điều phối sản xuất đóng thiếu<br/>Đơn sản xuất: Closed, có lý do"])
    PO_CHECK -->|Đủ| PO_RECEIVED["Đơn sản xuất: Received"]

    RC_CONFIRM --> PA_TASK["Mở nhiệm vụ cất<br/>mỗi thùng LPN một nhiệm vụ — Pending"]
    PA_TASK --> PA_SUGGEST{"Gợi ý tối đa 10 bin hợp lệ<br/>còn thể tích m³ và tải trọng<br/>cùng lô → bin trống nhỏ nhất chứa được cả lô → cùng SKU lô khác → SKU khác<br/>trong nhóm lấp đầy bin đang dở trước; bin thiếu thể tích xếp cuối"}
    PA_SUGGEST -->|"Có bin"| PA_MOVE["NV kho quét LPN + quét bin đích, cất cả thùng<br/>hệ thống kiểm lại ràng buộc cứng"]
    PA_TASK -.->|"cất theo lượt — 05 §4.5"| PA_TRIP["Lượt cất: quét nhiều thùng lên xe<br/>bắt đầu đi: gán bin cho cả xe, giữ chỗ — nhả sau 30 phút không thao tác<br/>lộ trình láng giềng gần nhất từ khu nhận, OVERFLOW cuối"]
    PA_TRIP --> PA_MOVE
    PA_SUGGEST -->|"Gợi ý rỗng — kho đầy"| PA_OVF["Quét vị trí khu tạm OVERFLOW để hoàn tất nhiệm vụ<br/>Quản lý kho dời lên bin khi có chỗ — 11"]
    PA_MOVE --> PA_DONE["Nhiệm vụ cất Done<br/>tồn Inbound → Available"]
    PA_OVF --> PA_DONE
    PA_DONE --> RC_CLOSE(["Cất xong mọi thùng của phiếu<br/>Phiếu nhập: Closed"])
    PA_DONE --> HOLD["Thùng cất xong được giữ cho đơn liên quan — 17"]
    HOLD --> ORDER_CHECK{"Mọi Đơn sản xuất của đơn<br/>đã Received và đã giữ đủ thùng?"}
    ORDER_CHECK -->|Chưa| WAIT(["Đơn tiếp tục Awaiting Stock"])
    ORDER_CHECK -->|Rồi| RTF(["Đợt đủ hàng: báo Quản lý kho, chờ xuất kho → luồng §2"])
    HOLD -.->|"thùng lỗi phát hiện sau nhập kho"| DEFECT["Quản lý kho cách ly, ghi giảm DAMAGED có duyệt — 20<br/>hệ thống báo Điều phối sản xuất"]
    DEFECT -.->|"đơn bán còn thiếu: Đơn sản xuất bù<br/>tham chiếu Đơn sản xuất gốc và phiếu điều chỉnh"| PO_DRAFT
```

> Đơn sản xuất **không bật** cờ cần duyệt mẫu in mà hàng về khi còn `Sent` / `Accepted` vẫn được nhận; lúc xác nhận phiếu, hệ thống tự chuyển Đơn sản xuất qua `In Production` rồi `Partially Received` / `Received`. Đơn sản xuất **bật** cờ mà mẫu chưa được khách duyệt thì **chặn** nhập ([03](../warehouse/03-receipt/README.md) BR-15, [17](../ecommerce/17-order-management/README.md) §4.3 bước 11) — ✅ đã chốt 2026-11-05, xem [open-questions](../open-questions/README.md). Hàng giao rời, chưa đóng thùng thì không nhận. Thùng lỗi thấy rõ khi kiểm đếm không được nhận, trả nguyên thùng lại đơn vị sản xuất ngay; thùng lỗi phát hiện sau khi xác nhận phiếu được cách ly nguyên thùng sang khu `QUARANTINE` / điều chỉnh tồn ([20](../warehouse/20-inventory-control/README.md)) và đổi trả với đơn vị sản xuất ngoài hệ thống — ✅ đã chốt 2026-11-05, xem [open-questions](../open-questions/README.md). Hàng làm lại cho phần đơn còn thiếu đi qua **Đơn sản xuất bù** do Điều phối sản xuất lập ([17](../ecommerce/17-order-management/README.md) §4.13 — ✅ 2026-11-07; ⚠️ [open-questions B45](../open-questions/README.md)).

> **Duyệt mẫu in** *(Đã chốt 2026-11-05)*: cờ do Điều phối sản xuất bật / tắt theo từng Đơn sản xuất, mặc định bật khi SKU sản xuất lần đầu, tắt khi mặc định bật thì bắt buộc lý do. Mỗi vòng mẫu ghi số vòng, ảnh / video, ngày gửi mẫu vật, kết quả, lý do in lại. Vòng in lại `PRINT_DEFECT` (lỗi in của đơn vị sản xuất) không tính vào **số lần in mẫu miễn phí** của hợp đồng ([14](../ecommerce/14-cart-and-order/README.md) BR-18); vượt số lần miễn phí chỉ cảnh báo, phí phát sinh xử lý bằng phụ lục ngoài hệ thống (phạm vi sau). ✅ Đã chốt 2026-11-05: số lần in mẫu tính trên từng Đơn sản xuất, gồm cả vòng đầu; Điều phối sản xuất phân loại lý do in lại (cập nhật 2026-11-07). Xem [open-questions](../open-questions/README.md).

> **Sức chứa** *(Đã chốt 2026-11-05)*: cảnh báo dựa trên **còn trống dự kiến** = Sức chứa − Đang chiếm − Sắp về; Sắp về là phần chưa nhận của các Đơn sản xuất `Sent` / `Accepted` / `Sample Pending` / `In Production` / `Partially Received` có kho nhận là kho đó ([06](../warehouse/06-warehouse-map-slotting/README.md) BR-20, BR-21). Kho đầy không chặn nhận. ✅ Đã chốt 2026-11-05: chỉ cất vào `OVERFLOW` khi gợi ý bin rỗng; thùng ở `OVERFLOW` là tồn `Available`, giữ cho đơn được ngay ([05](../warehouse/05-putaway/README.md) BR-13). Xem [open-questions](../open-questions/README.md). **Chờ duyệt** (Đơn sản xuất **chưa gửi** — `Draft`; tên cột giữ từ khi còn bước duyệt, *✅ Chốt lại 2026-11-20*) hiện riêng và chỉ trừ ở **còn trống nếu duyệt hết**; Điều phối sản xuất xem lại khi gửi; Đơn sản xuất được gửi thì báo Quản lý kho kho nhận ([06](../warehouse/06-warehouse-map-slotting/README.md) §4.6).

> **Đã chốt 2026-11-05:** đơn vị sản xuất đóng **mọi thùng đúng số cái chuẩn / thùng** của SKU; kho đếm **số thùng**, thùng lệch số chuẩn không nhận và phần đó vẫn mở trên Đơn sản xuất ([03](../warehouse/03-receipt/README.md) BR-13, [open-questions B24](../open-questions/README.md)). ✅ Đã chốt 2026-11-05: thùng phát hiện lệch số chuẩn **sau khi xác nhận nhập** không được phân bổ, chuyển sang khu `QUARANTINE` rồi ghi giảm cả thùng bằng điều chỉnh có duyệt — xem [open-questions C34](../open-questions/README.md).

### 1.2. Sequence diagram (trình tự tác nhân)

```mermaid
sequenceDiagram
    autonumber
    actor SALE as Sale
    actor PC as Điều phối sản xuất
    actor SM as Sales Manager
    participant PO as Đơn sản xuất (17)
    participant CAPB as Bảng sức chứa kho (06)
    participant PRODEXT as Đơn vị sản xuất (ngoài hệ thống)
    actor CUST as Khách hàng sỉ
    actor WH as NV kho
    actor WHM as Quản lý kho kho nhận
    participant RC as Phiếu nhập (03)
    participant SLOT as Gợi ý bin (05)
    participant INVSYS as Tồn kho (20)
    participant OM as Đơn hàng (17)

    PC->>PO: Lập Đơn sản xuất cho phần thiếu của đơn (Draft), kho nhận = kho xuất
    PO->>CAPB: Lấy còn trống dự kiến của kho nhận
    CAPB-->>PC: Cảnh báo nếu thể tích Đơn sản xuất vượt còn trống (không chặn)
    PC->>PRODEXT: Thoả thuận trước (điện thoại / Zalo / email, ngoài hệ thống)
    PC->>CAPB: Xem lại bảng sức chứa tính tại thời điểm gửi
    CAPB-->>PC: Cảnh báo nếu vượt còn trống (không chặn)
    PC->>PO: Gửi, không qua duyệt → Sent (file in kiểm lại, không khớp thì chặn)
    PO->>PRODEXT: Gửi phiếu PDF kèm bộ file thiết kế qua kênh kết nối
    PO->>OM: Đơn bán → Awaiting Stock
    PO-->>WHM: Thông báo hàng sắp về (WARN nếu còn trống dự kiến chuyển sang âm)
    PO-->>SM: Thông báo Đơn sản xuất đã gửi (giám sát sau khi gửi)
    PRODEXT-->>PC: Xác nhận nhận đơn, ngày hoàn thành dự kiến
    PC->>PO: Ghi nhận tay, ghi chú tuỳ chọn → Accepted
    alt Cần duyệt mẫu in
        loop Mỗi vòng mẫu
            PRODEXT-->>PC: In mẫu thử theo bộ file đã chốt
            PC->>PO: Tải ảnh / video mẫu, ngày gửi mẫu vật (nếu có) → Sample Pending
            PO-->>CUST: Mẫu in chờ duyệt (sàn 13)
            PO-->>CUST: Hệ thống tự đăng thẻ duyệt mẫu in (chat 16)
            CUST->>PO: Từng SKU: Duyệt, hoặc Yêu cầu in lại kèm ghi chú
        end
        Note over PC,PO: Yêu cầu in lại thì Điều phối sản xuất ghi lý do PRINT_DEFECT / CUSTOMER_CHANGE, vượt số lần miễn phí chỉ cảnh báo
        PO->>PO: Mọi SKU được duyệt mẫu → In Production
    else Không cần duyệt mẫu in
        PC->>PO: Đơn vị sản xuất báo bắt đầu → In Production
    end
    PRODEXT->>WH: Giao các thùng đã đóng sẵn về kho nhận + phiếu giao ghi số Đơn sản xuất, số thùng
    WH->>RC: Tạo phiếu nhập theo một Đơn sản xuất (Draft)
    opt Cờ duyệt mẫu in bật mà mẫu chưa được khách duyệt
        RC-->>WH: Chặn tạo phiếu, báo Điều phối sản xuất
    end
    opt Thùng có số cái khác số chuẩn / thùng
        WH->>PRODEXT: Không nhận, trả lại thùng lệch (phần đó vẫn mở trên Đơn sản xuất)
    end
    WH->>RC: Đếm số thùng đúng chuẩn (lô tự gán = mã Đơn sản xuất)
    RC-->>WH: Cấp mã LPN từng thùng, in nhãn để dán
    opt Nhận vượt số thùng trên Đơn sản xuất
        RC-->>WH: Chặn — không nhận thùng làm vượt số thùng còn mở
        WH->>PRODEXT: Trả nguyên thùng thừa
    end
    WH->>RC: Xác nhận phiếu → In Putaway
    RC->>INVSYS: Ghi tồn Inbound trong từng thùng tại khu RECEIVING (thùng In Stock)
    RC->>PO: Cập nhật số thùng đã nhận → Partially Received / Received
    RC->>WH: Mở nhiệm vụ cất (mỗi thùng LPN một nhiệm vụ)
    opt Cất theo lượt (05 §4.5)
        WH->>SLOT: Quét các thùng lên xe, bắt đầu đi cất
        SLOT-->>WH: Bin gán cho từng thùng (giữ chỗ) + lộ trình qua các điểm đứng
    end
    WH->>SLOT: Xem nhiệm vụ cất
    SLOT-->>WH: Tối đa 10 bin hợp lệ (còn thể tích, tải trọng)
    alt Có bin hợp lệ
        WH->>INVSYS: Quét LPN + quét bin, cất cả thùng (WH/Stock) → tồn Available
    else Kho đầy, gợi ý rỗng
        WH->>INVSYS: Cất vào khu OVERFLOW → tồn Available, dời lên bin khi có chỗ (11)
    end
    INVSYS->>OM: Giữ thùng cho đơn liên quan
    OM->>OM: Mọi Đơn sản xuất đã Received, giữ đủ thùng → báo Quản lý kho (đợt chờ xuất kho)
    RC->>RC: Cất hết mọi thùng → Closed
    opt Đơn vị sản xuất không giao nốt
        PC->>PO: Đóng thiếu (Closed, có lý do)
    end
```

### 1.3. Nhập hàng hoàn (phiếu nhập loại Hàng hoàn)

Chi tiết: [03 · Nhập kho §4.2](../warehouse/03-receipt/README.md), [09 · Giao hàng §4.3](../warehouse/09-shipping/README.md), [17 · Order Management §4.10](../ecommerce/17-order-management/README.md), [20 · Inventory Control §4.4, §4.8](../warehouse/20-inventory-control/README.md). *(Đã chốt 2026-11-05)* Hàng xe của công ty chở về kho xuất (RTO — shipment giao thất bại, thùng bị từ chối khi giao có ngoại lệ; *✅ 10/12/2026 — GT-3, GT-8*) và thùng khách gửi trả theo **hồ sơ khiếu nại** (mã RMA — *✅ 10/12/2026, KN-8*; §3.8) **luôn** nhập lại kho qua phiếu loại **Hàng hoàn** (`RETURN`), vào thẳng khu `QUARANTINE` — không qua `RECEIVING`, không cộng thẳng vào tồn khả dụng ([03](../warehouse/03-receipt/README.md) BR-14, [20](../warehouse/20-inventory-control/README.md) BR-15).

```mermaid
flowchart TD
    RTO(["Shipment Delivery Failed, hoặc thùng bị khách từ chối khi giao có ngoại lệ<br/>hàng theo xe về kho xuất — 09"]) --> RT_CREATE
    RMA(["Hồ sơ khiếu nại Awaiting Return — khách đã đồng ý đề xuất, hệ thống cấp mã RMA<br/>khách tự gửi các thùng lỗi về kho xuất — 17, §3.8"]) --> RT_CREATE
    RT_CREATE["NV kho tạo phiếu nhập Hàng hoàn — Draft<br/>tham chiếu một shipment xe chở về hoặc một hồ sơ khiếu nại tra theo mã RMA<br/>chọn khu QUARANTINE của kho"] --> RT_SCAN["Quét LPN từng thùng về kho<br/>giữ nguyên mã LPN, SKU, lô, số cái chuẩn / thùng<br/>ghi chú tình trạng bên ngoài nếu có"]
    RT_SCAN --> RT_BELONG{"Thùng thuộc shipment được tham chiếu<br/>hoặc có trong hồ sơ khiếu nại?"}
    RT_BELONG -->|Không| RT_REJ["Từ chối thùng đó"]
    RT_REJ --> RT_SCAN
    RT_BELONG -->|"Có — quét xong"| RT_CONFIRM["Xác nhận phiếu hàng hoàn — Closed, không mở nhiệm vụ cất<br/>thùng Consumed → In Stock tại khu QUARANTINE<br/>tồn Quarantine, không thuộc ATP<br/>shipment giao thất bại → Returned, hồ sơ khiếu nại → Received, báo 17 hàng đã về"]
    RT_CONFIRM --> RT_WHY{"Hàng về theo luồng nào?"}
    RT_WHY -->|"Shipment giao thất bại — 10/12/2026"| RT_CASE["Chỉ nhập hàng, không động tiền, không treo đơn<br/>ca giao thất bại đã mở từ lúc Delivery Failed, Sale quyết — §3.6<br/>giao lại riêng / kèm đợt sau chỉ sau khi hàng đã nhập kho"]
    RT_WHY -->|"Thùng bị từ chối trong tiêu chí — 10/12/2026"| RT_SHORT["Chỉ nhập hàng<br/>phần thiếu do bên bán: thẻ Giao thiếu N thùng — §3.7"]
    RT_WHY -->|"Hồ sơ khiếu nại — 10/12/2026"| RT_MONEY["Chỉ nhập hàng, đơn không đổi trạng thái, không động tiền<br/>Quản lý kho kiểm từng thùng, ghi kết quả kiểm<br/>Sale giải quyết sau khi có kết quả — §3.8"]
    RT_CASE --> RT_DECIDE{"Quản lý kho quyết định<br/>từng thùng — thùng khiếu nại theo kết quả kiểm"}
    RT_SHORT --> RT_DECIDE
    RT_MONEY --> RT_DECIDE
    RT_DECIDE -->|"Dùng được / khiếu nại không thấy lỗi — gỡ cách ly"| RT_PA["Mở nhiệm vụ cất — 05<br/>tồn vẫn Quarantine tới khi cất xong"]
    RT_PA --> RT_AVAIL(["Cất lên bin → tồn Available<br/>dùng cho chính khách sở hữu SKU, FIFO<br/>kể cả giao lại, giao kèm đợt sau, giao bù của đơn<br/>thùng khiếu nại không thấy lỗi: Sale từ chối phần đó"])
    RT_DECIDE -->|"Không dùng được / lỗi khiếu nại xác nhận"| RT_WO(["Ghi giảm cả thùng bằng điều chỉnh tồn có duyệt — 20<br/>thùng hư trên đường: tham chiếu sự cố vận chuyển — 09<br/>thùng khiếu nại: tham chiếu hồ sơ khiếu nại, Sale in bù / bớt — §3.8<br/>đòi đơn vị sản xuất: ngoài hệ thống"])
```

> ✅ Đã chốt 2026-11-05: phiếu hàng hoàn lập tại **kho xuất của đơn**, đóng ngay khi xác nhận; thùng hoàn về thiếu so với shipment thì xác nhận các thùng thực có, phần thiếu xử lý ngoài hệ thống (*10/12/2026:* thùng `MISSING` ghi sự cố vận chuyển; hồ sơ khiếu nại khách gửi thiếu thì chỉ giải quyết thùng đã về — KN-8, ⚠️ [KN-15](../open-questions/README.md)); thùng đã bị mở vẫn nhận vào cách ly; thùng giữ mã LPN gốc, ngày nhập dùng cho FIFO là ngày nhập lại; gỡ cách ly mở nhiệm vụ cất, tồn vẫn `Quarantine` tới khi cất xong. Xem [open-questions](../open-questions/README.md).
>
> ✅ Chốt lại 10/12/2026 ([open-questions GT-3, GT-8, GT-9, XR-5](../open-questions/README.md) — thay D58 / D115 / D117 của 2026-12-01): hàng **xe của công ty chở về** — shipment giao thất bại hoặc thùng bị khách từ chối — luôn nhập phiếu Hàng hoàn vào `QUARANTINE`; phiếu **chỉ nhập hàng**, không treo đơn, không đóng số lượng, không hoàn tiền; hướng xử lý do Sale quyết trên **ca giao thất bại** (§3.6) hoặc thẻ **"Giao thiếu N thùng"** (§3.7). Thùng `MISSING` không có tồn để nhập (đã xuất khi bàn giao) — chỉ ghi **sự cố vận chuyển**; thùng hư ghi giảm phải tham chiếu sự cố. Chấm dứt thì hàng thành tồn tự do của SKU riêng của khách. Không còn luồng "lỗi do bên vận chuyển — tất toán ngay".

---

## 2. Luồng Fulfillment

Chi tiết: [17 · Order Management §4.2–4.6](../ecommerce/17-order-management/README.md), [07 · Picking](../warehouse/07-picking/README.md), [08 · Kiểm thùng & Dán nhãn giao hàng](../warehouse/08-packing/README.md), [09 · Shipping](../warehouse/09-shipping/README.md).

### 2.1. Flowchart tổng thể

> **Đã chốt 2026-11-05:** **mỗi đơn có đúng một kho xuất** — Sale chọn khi đơn `Confirmed` *(✅ 2026-12-06: nay hệ thống tự chọn kho dự kiến xuất của báo giá, Sale chọn khi không được)*, hệ thống gợi ý (ưu tiên kho đang có đủ hàng của các SKU trong đơn, rồi tới kho còn chỗ — ✅ C3) và hiện còn trống dự kiến của các kho. Chỉ giữ hàng có sẵn **tại kho xuất**; hàng dư ở kho khác không dùng cho đơn đó; mọi Đơn sản xuất của đơn có kho nhận = kho xuất; **không bao giờ tách giao từ hai kho**, đơn vẫn giao nhiều đợt (theo **lịch giao** của hợp đồng, hoặc giao một phần) từ cùng kho xuất ([17](../ecommerce/17-order-management/README.md) §4.2, §4.5, BR-22, BR-29, [20](../warehouse/20-inventory-control/README.md) BR-17). ✅ Đã chốt 2026-11-05: kho xuất chỉ đổi được khi đơn chưa có hàng giữ và chưa có Đơn sản xuất từ `Sent` trở đi. Xem [open-questions](../open-questions/README.md).

> **Đã chốt 2026-11-05:** dòng đơn ghi **số thùng N**; mọi thùng đúng số cái chuẩn nên giữ hàng / phân bổ = **chọn đủ N thùng LPN** của SKU tại kho xuất, theo **FIFO** (ngày nhập). Chỉ có sẵn k < N thùng thì giữ k thùng, **N − k thùng còn lại là thiếu** — Điều phối sản xuất lập Đơn sản xuất cho phần thiếu (tính theo thùng) hoặc Sale giảm số thùng với khách ([07](../warehouse/07-picking/README.md) BR-03, [17](../ecommerce/17-order-management/README.md) §4.2, BR-21, [open-questions C32](../open-questions/README.md)).

> **Đã chốt 2026-11-05:** **Quản lý kho** của kho xuất quyết định có dùng **khu chờ xuất (`STAGING`)** cho đơn. ✅ Đã chốt 2026-11-05: lấy thùng sang `STAGING` chưa trừ tồn, tồn ở đó đã gắn đơn; lấy bổ sung vào cùng task; **chuyển cả tác vụ sang khu xuất hàng** (`DISPATCH`) một lần cho cả task. Khu chờ xuất giữ thùng của đơn **chưa được phép xuất** (chưa dán nhãn, tồn chưa trừ); khu xuất hàng nhận thùng **đủ điều kiện xuất**, kiểm & dán nhãn tại chỗ, chờ xe ([06](../warehouse/06-warehouse-map-slotting/README.md) §4.5). Xem [open-questions C30, C31](../open-questions/README.md).

```mermaid
flowchart TD
    CONF(["Đơn: Confirmed<br/>hợp đồng Signed, đủ đợt ON_SIGNING"]) --> WH_SELECT["Hệ thống chọn kho dự kiến xuất của báo giá gốc — một kho cho cả đơn (✅ 2026-12-06)<br/>không được (báo giá không có kho, kho ngừng hoạt động): Sale chọn<br/>hệ thống gợi ý: ưu tiên kho đủ hàng, rồi kho còn chỗ<br/>hiện tồn khả dụng và còn trống dự kiến từng kho<br/>(✅ 2026-11-29: Sale chỉ thấy số thùng và cảnh báo thiếu chỗ, không thấy m³)"]
    WH_SELECT --> CHECK["Hệ thống kiểm tồn SKU riêng khả dụng tại kho xuất, theo số thùng<br/>hàng dư từ đơn trước, hàng hoàn đã gỡ cách ly<br/>giữ đủ N thùng của dòng, hoặc số thùng có sẵn<br/>thùng đã giữ tính cho đợt giao sớm nhất trước"]
    CHECK --> ENOUGH{"Đủ hàng tại kho xuất<br/>cho đợt giao kế tiếp?"}

    ENOUGH -->|"Thiếu thùng"| PO_SEND["Điều phối sản xuất lập Đơn sản xuất cho phần thiếu, tính theo số thùng<br/>kho nhận = kho xuất, cảnh báo nếu vượt còn trống dự kiến<br/>Điều phối sản xuất gửi, không qua duyệt — luồng §1"]
    PO_SEND --> AWAIT["Đơn: Awaiting Stock — khi Đơn sản xuất Sent<br/>trễ so với lịch giao: Sale báo khách, dời cửa sổ giao nếu khách đồng ý"]
    AWAIT --> AW_CHOICE{"Phần có sẵn<br/>xử lý thế nào?"}
    AW_CHOICE -->|"Chờ đủ hàng"| AW_BIN["Thùng nằm tại bin, đã giữ cho đơn"]
    AW_CHOICE -->|"Quản lý kho dùng khu chờ xuất: đích STAGING"| TASK
    AW_CHOICE -->|"Sale cho phép giao một phần: đích DISPATCH"| TASK
    AW_BIN -.->|"thành phẩm nhập kho xuất, cất xong — §1"| RECV["Mọi Đơn sản xuất của đơn đã Received, giữ đủ thùng<br/>báo Quản lý kho: đợt chờ xuất kho"]

    ENOUGH -->|Đủ| RELEASE["Quản lý kho của kho xuất release — nút Xuất kho chỉ hiện khi đợt đã giữ đủ thùng<br/>Đơn: Ready to Fulfill (đã xuất kho) — đợt BEFORE_DELIVERY → Due<br/>phân bổ đủ N thùng LPN cụ thể mỗi dòng — bin, lô, FIFO"]
    RELEASE --> TASK
    RECV --> HAS_TASK{"Đơn đã có task?"}
    HAS_TASK -->|Chưa| TASK["Quản lý kho tạo task, giao người<br/>chọn đích lấy hàng: DISPATCH / STAGING<br/>mỗi thùng đã phân bổ một dòng lấy hàng<br/>đơn Ready to Fulfill → Picking, đơn Awaiting Stock giữ nguyên"]
    HAS_TASK -->|Có| TOPUP["Quản lý kho phân bổ bổ sung đủ số thùng còn thiếu, FIFO<br/>thêm dòng vào cùng task, giữ đích của task — task và đơn → Picking"]
    TOPUP --> PICK
    TASK --> PICK["Picker quét LPN của thùng (không quét vị trí)<br/>đúng thùng của dòng, không nhập số lượng"]

    PICK --> SHORT{"Lấy được thùng<br/>của dòng?"}
    SHORT -->|"Không thấy / hư hỏng"| SHORT_HOLD["Báo thiếu: dòng Short, đơn On Hold INVENTORY<br/>tự mở kiểm kê mù thùng đó"]
    SHORT_HOLD --> REALLOC{"Quản lý kho phân bổ lại được đủ số thùng thiếu<br/>từ thùng khác của SKU tại kho xuất?"}
    REALLOC -->|"Được — tự gỡ treo"| PICK
    REALLOC -->|"Không"| SHORT_DECIDE(["Quản lý kho báo Sale, Sale gửi thẻ Đơn thiếu N thùng trong chat<br/>khách chọn: chờ sản xuất — Điều phối sản xuất lập Đơn sản xuất / giảm số thùng /<br/>giao một phần rồi đóng phần còn lại — Sale bấm Thực hiện<br/>(✅ 2026-11-29: không còn hướng huỷ — muốn huỷ thì gửi yêu cầu huỷ)"])
    SHORT -->|"Lấy được"| DEST{"Đích lấy hàng?"}

    DEST -->|STAGING| STAGED["Dòng Staged: thùng chuyển nguyên sang khu STAGING, sổ MOVE<br/>chưa trừ tồn, phân bổ vẫn Held, giữ riêng cho đơn<br/>Task: Staged"]
    STAGED --> READY_OUT{"Đơn sẵn sàng xuất?<br/>đủ hàng, hoặc được giao một phần"}
    READY_OUT -->|"Chưa: chờ hàng / chờ đợt BEFORE_DELIVERY"| STAGED
    STAGED -.->|"phần thiếu nhập kho xuất"| RECV
    READY_OUT -->|Rồi| TO_CHECK["Quản lý kho: chuyển cả tác vụ sang khu xuất hàng DISPATCH<br/>một lần cho cả task, đơn không treo<br/>trừ tồn, sổ PICK, thùng và phân bổ Consumed — Task: Picked"]
    DEST -->|DISPATCH| PICKED["Dòng Picked: trừ tồn ngay, sổ PICK, thùng Consumed<br/>Task: Picked"]
    TO_CHECK --> CHECK_START
    PICKED --> CHECK_START["NV kho bắt đầu phiên kiểm thùng tại khu xuất hàng DISPATCH<br/>máy chủ phát nhãn; Thử quét chỉ để thử, không ghi gì<br/>thùng hư hỏng: loại → Removed, cất lại vào QUARANTINE"]

    CHECK_START --> LABEL["Kích thước, khối lượng theo quy cách thùng của SKU<br/>web in bộ mẫu in (nhãn 100×150 + bảng In toàn bộ, một PDF; ghi người / lúc), dán lên từng thùng<br/>nhãn không khoá đơn — huỷ / đổi địa chỉ được tới khi xe đầu tiên chở hàng của đơn bàn giao"]
    LABEL --> COMPLETE{"Đã kiểm thùng (bộ mẫu in đã in, chưa cũ):<br/>đủ thùng?"}
    COMPLETE -->|Đủ| PACKED["Phiên kiểm thùng: Completed<br/>Đơn: Packed — đã kiểm đủ thùng và dán nhãn<br/>Shipment: Ready to Dispatch"]
    COMPLETE -->|"Thiếu, đơn được giao một phần"| PART["Đơn: Partially Fulfilled<br/>Shipment: Ready to Dispatch<br/>phần còn lại lấy bổ sung sau, cùng kho xuất"]
    PART -.->|"phần còn lại về kho xuất"| RECV
    PACKED --> PAY_WARN["Cảnh báo nếu đợt BEFORE_DELIVERY chưa thu<br/>không chặn kiểm thùng"]
    PART --> PAY_WARN

    PAY_WARN --> FTL["Giao nguyên chuyến — mọi đơn<br/>Load Planning 3D theo quy cách thùng — kế hoạch Confirmed<br/>tắt ghép đơn: một kế hoạch một khách, một địa chỉ<br/>mỗi xe một chuyến, hệ thống sinh mã chuyến — chuyến Planned<br/>mỗi xe một shipment: shipment nằm trên nhiều xe tách khi chốt — 11/12/2026"]
    FTL --> ASSIGN["Phân xe & tài xế — Dispatch Staff / Quản lý kho, 10/12/2026<br/>xe của công ty: đúng loại của kế hoạch, AVAILABLE, cùng kho xuất<br/>tài xế DRIVER của kho, đang làm — xe / tài xế không ở chuyến khác chưa Completed<br/>chuyến Assigned — bỏ phân xe: về Planned, có lý do"]
    ASSIGN --> PRINT["In bộ chứng từ bàn giao — một PDF:<br/>02-VT từng đơn → biên bản bàn giao, mã vạch mã chuyến → biên bản giao nhận từng shipment → sơ đồ xếp<br/>ghi người / lúc — đổi lô, địa chỉ, xe hoặc tài xế thì in lại"]
    PRINT --> TICK["Tick đủ chứng từ của lần in"]
    TICK --> GATE{"Đợt BEFORE_DELIVERY áp cho shipment đã Paid<br/>(hoặc Sale cho phép đợt giao đi trước khi trả)?<br/>đơn không treo, không thùng Cần in lại nhãn"}
    GATE -->|Chưa| BLOCK["Từ chối xác nhận bàn giao cả chuyến<br/>gỡ lô đó khỏi xe (Gỡ lô khỏi xe — tính lại sơ đồ xe, in lại bộ), lô chờ ở khu DISPATCH<br/>hoặc chờ Kế toán ghi nhận đủ tiền"]
    BLOCK -.-> GATE
    GATE -->|Rồi| HANDOVER["Xác nhận bàn giao — tất cả hoặc không, tài xế ký nhận trên giấy<br/>Shipment: Handed Over, chuyến Dispatched — tài xế bấm DEPARTED trên app"]
    HANDOVER --> SHIPPED["Đơn: Shipped, hoặc Partially Fulfilled nếu còn phần / đợt giao chưa giao<br/>khách nhận thông báo đã bàn giao: mã chuyến, biển số, tên tài xế<br/>không thu tiền khi giao"]
    SHIPPED --> ARRIVE["Tài xế tới nơi giao, bấm ARRIVED trên app<br/>khách đếm thùng, xem ngoại quan, ghi bảo lưu, ký biên bản giao nhận"]
    ARRIVE --> RESULT{"Tài xế ghi kết quả từng shipment trên app<br/>Quản lý kho xem lại, sửa khi sai"}
    RESULT -->|"Nhận đủ — POD bắt buộc 1–5 ảnh / PDF, bảo lưu nếu có"| DELIVERED["Shipment: Delivered — mọi thùng của đơn đã nhận thì Đơn: Delivered<br/>đợt AFTER_DELIVERY đến hạn — công nợ phải thu"]
    RESULT -->|"Nhận một phần — 10/12/2026"| EXC["Shipment: Delivered with Exceptions — từng thùng nhận / từ chối / thiếu, POD, ảnh<br/>từ chối trong tiêu chí: WET, TORN, CRUSHED, WRONG_ITEM — thiếu hoặc hư: sự cố vận chuyển<br/>đã giao và hoá đơn theo số thùng nhận — thùng từ chối theo xe về, phiếu Hàng hoàn §1.3"]
    EXC --> SHORTCARD(["Thẻ Giao thiếu N thùng — §3.7<br/>đến ngưỡng thiếu nhỏ — dung sai số lượng của hợp đồng: bớt — trên ngưỡng: Sale ghi theo thoả thuận với khách — giao bù kèm đợt sau / giao bù riêng / bớt, ghi rồi không sửa — 14/12/2026<br/>đợt gắn đợt giao tách đợt gốc + đợt con phần còn lại — tiền: §3.9"])
    RESULT -->|"Thất bại — tài xế đã tự gọi / chờ khách ngoài app — lý do + 1–5 ảnh"| FAILED["Shipment: Delivery Failed — đơn không treo, giữ Shipped / Partially Fulfilled<br/>ca giao thất bại mở ngay, đợt giao mang cờ Giao thất bại — chờ xử lý<br/>cờ chặn release các đợt sau của đơn"]
    FAILED -->|"Hàng theo xe về kho xuất — không giao lại tại chỗ, 11/12/2026"| RTO["Phiếu nhập Hàng hoàn vào QUARANTINE — §1.3<br/>shipment: Returned"]
    RTO --> CASE_DEC{"Ca giao thất bại — §3.6<br/>Sale ghi nhóm lỗi do khách / do bên bán và quyết định<br/>hạn khách trả lời N ngày từ ngày giao thất bại, không reset"}
    CASE_DEC -->|"Giao lại riêng / kèm đợt sau / tới địa chỉ mới<br/>lỗi do khách: phí giao lại Sale nhập, phí dịch vụ có thuế GTGT, đến hạn khi quyết"| RELEASE
    CASE_DEC -->|"Lỗi do khách: giữ hàng chờ khách nhận"| HOLDCUST(["Hàng giữ ở kho cho đơn, đợt gắn đợt giao vẫn đến hạn — tiền ứng trước<br/>chưa lập hoá đơn tới khi shipment giao lại Delivered<br/>ca Chờ khách hẹn lại — khách hẹn lại thì Sale chọn cách giao lại"])
    CASE_DEC -->|"Lỗi do khách: chấm dứt, có căn cứ"| TERMINATE(["Đóng phần chưa giao theo điều khoản huỷ, phí huỷ<br/>tiền đã thu còn thừa: khách chọn hoàn / khoản trừ — §3.9<br/>hàng thành tồn tự do của SKU khách"])
    DELIVERED -.->|"Tài xế ghi sai: Quản lý kho sửa, lý do + 1–5 file"| FAILED
    SHIPPED -.->|"Mọi shipment trên chuyến đã có kết quả"| BACK(["Tài xế bấm về kho RETURNED — chuyến Completed<br/>xe và tài xế rảnh lại"])
    DELIVERED -.->|"Lỗi bên trong thùng, trong thời hạn khiếu nại — 10/12/2026"| CLAIM(["Hồ sơ khiếu nại — §3.8<br/>đơn không đổi trạng thái"])
    DELIVERED --> AUTO["Mỗi đêm: hết thời hạn khiếu nại của lần giao cuối, mọi đợt Paid,<br/>không còn hồ sơ khiếu nại chưa đóng, mọi lần giao có hoá đơn phát hành,<br/>không còn tiền phải hoàn — Đơn: Completed"]
    AUTO --> CLOSED(["Sau 30 ngày: Closed"])
```

### 2.2. Sequence diagram (trình tự tác nhân)

```mermaid
sequenceDiagram
    autonumber
    actor SALE as Sale
    actor PC as Điều phối sản xuất
    actor WM as Quản lý kho (kho xuất)
    participant OM as Đơn hàng (17)
    participant PO as Đơn sản xuất (17)
    participant INVSYS as Tồn kho (20)
    actor PICKER as Picker
    actor CHECKER as NV kho kiểm thùng tại khu xuất hàng (08)
    actor DISP as Dispatch Staff
    participant SHIP as Giao hàng (09)
    participant PAY as Thanh toán (15)
    actor ACC as Kế toán
    actor DRV as Tài xế
    actor CUST as Khách hàng sỉ

    OM->>OM: Đơn Confirmed — chọn kho dự kiến xuất của báo giá làm kho xuất (không được thì Sale chọn, hệ thống gợi ý)
    OM->>INVSYS: Kiểm tồn SKU riêng tại kho xuất theo số thùng, giữ đủ N thùng mỗi dòng (hoặc số thùng có sẵn)
    alt Thiếu thùng
        PC->>PO: Lập Đơn sản xuất cho phần thiếu của một đợt giao (kho nhận = kho xuất) và gửi, không qua duyệt (luồng §1)
        OM->>OM: Awaiting Stock
        SALE-->>CUST: Nếu trễ so với lịch giao: báo khách, dời cửa sổ giao khi khách đồng ý
        opt Quản lý kho dùng khu chờ xuất
            WM->>PICKER: Tạo task đích STAGING cho phần có sẵn
            PICKER->>INVSYS: Lấy nguyên thùng về khu STAGING (MOVE, chưa trừ tồn) → task Staged
        end
        PO-->>OM: Thành phẩm nhập kho xuất đủ (luồng §1) → báo Quản lý kho; release → Ready to Fulfill
    else Đủ hàng
        OM->>OM: Đủ hàng → báo Quản lý kho; Quản lý kho release → Ready to Fulfill
    end
    OM->>PAY: Đợt BEFORE_DELIVERY chuyển Due
    WM->>INVSYS: Release, phân bổ đủ N thùng LPN mỗi dòng tại kho xuất (FIFO)
    alt Đơn chưa có task
        WM->>PICKER: Tạo task, chọn đích DISPATCH / STAGING, giao người → đơn Picking
    else Đơn đã có task Staged
        WM->>PICKER: Phân bổ bổ sung, thêm dòng vào cùng task → task và đơn Picking
    end
    PICKER->>INVSYS: Quét LPN của thùng (mỗi dòng một thùng, không quét vị trí)
    opt Không lấy được thùng
        PICKER-->>OM: Báo thiếu → đơn On Hold INVENTORY
        INVSYS->>INVSYS: Tự mở kiểm kê mù thùng đó
        WM->>INVSYS: Phân bổ lại đủ số thùng thiếu từ thùng khác tại kho xuất → tự gỡ treo
    end
    alt Đích DISPATCH (khu xuất hàng)
        INVSYS->>INVSYS: Trừ tồn ngay (PICK), thùng Consumed → task Picked
    else Đích STAGING
        INVSYS->>INVSYS: Chuyển thùng sang khu STAGING (MOVE), phân bổ vẫn Held → task Staged
        WM->>INVSYS: Chuyển cả tác vụ sang khu xuất hàng (DISPATCH) → trừ tồn, thùng và phân bổ Consumed → task Picked
    end
    CHECKER->>CHECKER: Bắt đầu phiên kiểm thùng tại khu xuất hàng (máy chủ phát nhãn); Thử quét chỉ để thử, không ghi gì
    CHECKER->>CHECKER: Web in bộ mẫu in (nhãn từng thùng + bảng In toàn bộ, một PDF), dán lên từng thùng (kích thước, khối lượng theo quy cách thùng)
    CHECKER-->>OM: Nhãn không khoá đơn — huỷ / đổi địa chỉ được tới khi xe đầu tiên chở hàng của đơn bàn giao
    CHECKER->>OM: Đã kiểm thùng → Packed (hoặc Partially Fulfilled), shipment Ready to Dispatch
    opt Đợt BEFORE_DELIVERY chưa thu
        PAY-->>CHECKER: Cảnh báo số tiền (không chặn kiểm thùng)
    end
    DISP->>SHIP: Load Planning 3D → kế hoạch Confirmed, mỗi xe một chuyến, hệ thống sinh mã chuyến, shipment nằm trên nhiều xe tách thành mỗi xe một shipment
    DISP->>SHIP: Phân xe & tài xế — xe của công ty đúng loại, AVAILABLE, cùng kho xuất và tài xế DRIVER của kho → chuyến Assigned (10/12/2026)
    SHIP->>SHIP: Chặn xe / tài xế đang ở chuyến khác chưa Completed
    SHIP-->>DRV: Chuyến được phân hiện trên app tài xế
    DISP->>SHIP: In bộ chứng từ bàn giao (02-VT, biên bản bàn giao có mã vạch mã chuyến, biên bản giao nhận, sơ đồ xếp), tick đủ chứng từ
    DISP->>PAY: Kiểm mọi đợt BEFORE_DELIVERY đã Paid
    opt Còn đợt BEFORE_DELIVERY chưa Paid
        PAY-->>DISP: Từ chối bàn giao (danh sách đơn, số tiền còn thiếu)
        CUST->>ACC: Chuyển khoản đợt BEFORE_DELIVERY
        ACC->>PAY: Đối chiếu sao kê, lập phiếu thu cho đợt → đợt Paid, mở chặn
    end
    DISP->>SHIP: Xác nhận bàn giao, tài xế ký nhận → shipment Handed Over, chuyến Dispatched
    DRV->>SHIP: Bấm DEPARTED — xe rời kho
    SHIP-->>OM: Shipped
    OM-->>CUST: Thông báo đã bàn giao — mã chuyến, biển số, tên tài xế, xe đã rời kho
    DRV->>SHIP: Tới nơi giao, bấm ARRIVED
    CUST->>CUST: Đếm số thùng, xem ngoại quan, ghi bảo lưu lên biên bản giao nhận rồi ký — rủi ro chuyển sang khách khi ký (10/12/2026)
    alt Giao thành công
        DRV->>SHIP: Ghi Delivered — chụp POD 1–5 ảnh / PDF, bảo lưu nếu có
        SHIP->>OM: Delivered khi mọi thùng của đơn đã nhận
        OM->>PAY: Đợt AFTER_DELIVERY đến hạn (công nợ phải thu)
        CUST->>ACC: Chuyển khoản theo kỳ hạn
        ACC->>PAY: Ghi nhận theo sao kê → đợt Paid
        OM->>OM: Hết thời hạn khiếu nại, mọi đợt Paid, không còn hồ sơ khiếu nại chưa đóng (§3.8), mọi lần giao có hoá đơn phát hành, không còn tiền phải hoàn → Completed, sau 30 ngày → Closed
    else Nhận một phần — thùng từ chối trong tiêu chí / thiếu thùng (10/12/2026)
        DRV->>SHIP: Ghi Delivered with Exceptions — từng thùng nhận / từ chối (WET, TORN, CRUSHED, WRONG_ITEM, kèm ảnh) / thiếu, bảo lưu, POD
        DRV->>SHIP: Ghi sự cố vận chuyển cho thùng MISSING / hư
        SHIP->>OM: Đã giao theo số thùng nhận — đợt gắn đợt giao tách: đợt gốc (thùng nhận) đến hạn theo ngày giao, đợt con phần còn lại chưa có hạn
        alt Số thùng thiếu không quá ngưỡng thiếu nhỏ (dung sai số lượng của hợp đồng)
            OM->>OM: Thẻ Giao thiếu N thùng chọn sẵn bớt — Sale ghi bớt, thực hiện ngay, không hỏi khách
        else Trên ngưỡng
            SALE->>CUST: Thẻ Giao thiếu N thùng trong chat chỉ để xem, không có nút — Sale gọi / Zalo khách (14/12/2026 — GT-43)
            CUST->>SALE: Trả lời ngoài app — giao bù kèm đợt sau / giao bù riêng / bớt — quá hạn N ngày thì bớt chọn sẵn, Sale được nhắc
            SALE->>OM: Ghi hướng = thực hiện ngay, không sửa / huỷ lại — giao bù: shipment giao bù của đợt cũ release cùng đợt sau hoặc release riêng, hoặc bớt: giảm số thùng của dòng và đợt (§3.7)
        end
        opt Bớt
            OM->>PAY: Giảm do bớt — giảm đợt con phần còn lại rồi các đợt chưa thu từ cuối lên, còn dư thì khách chọn hoàn / khoản trừ (§3.9)
        end
        DRV->>WM: Thùng bị từ chối theo xe về kho xuất
        WM->>INVSYS: Phiếu nhập Hàng hoàn vào QUARANTINE (§1.3), gỡ cách ly / ghi giảm có duyệt
    else Giao thất bại
        DRV-->>CUST: Khách chưa nhận được — tài xế tự gọi khách / tự chờ, ngoài app, rồi mới ghi kết quả (11/12/2026 — bỏ giao lại tại chỗ)
        DRV->>SHIP: Ghi Delivery Failed — lý do, 1–5 ảnh, ghi chú
        SHIP->>OM: Mở ca giao thất bại ngay, đợt giao mang cờ Giao thất bại — chờ xử lý (đơn không treo, giữ Shipped / Partially Fulfilled)
        DRV->>WM: Hàng theo xe về kho xuất
        WM->>INVSYS: Phiếu nhập Hàng hoàn vào QUARANTINE (§1.3) → shipment Returned
        SALE-->>CUST: Liên hệ khách (chat / điện thoại) — hạn trả lời N ngày từ ngày giao thất bại, không reset
        SALE->>OM: Ghi nhóm lỗi (do khách / do bên bán) và quyết định, phí giao thất bại Sale nhập (lỗi do bên bán: 0) — §3.6
        alt Giao lại riêng / kèm đợt sau / tới địa chỉ mới
            WM->>SHIP: Shipment mới — release, lấy hàng, kiểm thùng, kế hoạch xếp xe, phân xe, bàn giao
        else Giữ hàng chờ khách nhận (lỗi do khách)
            OM->>PAY: Đợt gắn đợt giao vẫn đến hạn từ ngày Sale quyết, tiền thu là tiền ứng trước, chưa lập hoá đơn tới khi giao lại — ca Chờ khách hẹn lại
        else Chấm dứt (lỗi do khách, có căn cứ)
            OM->>PAY: Đóng phần chưa giao theo điều khoản huỷ, phí huỷ, tiền thừa: khách chọn hoàn / khoản trừ (§3.9) — hàng thành tồn tự do của SKU khách
        end
    end
    DRV->>SHIP: Mọi shipment đã có kết quả, xe về kho — bấm RETURNED → chuyến Completed
```

### 2.3. Vòng đời Đơn sản xuất (Production Order)

Chi tiết trạng thái & điều kiện chuyển xem [17 · Order Management §5.3](../ecommerce/17-order-management/README.md). Đơn sản xuất **chỉ phát sinh từ đơn bán**: **Điều phối sản xuất lập** *(2026-11-07; trước đó Sale)* cho phần thiếu của đơn `Confirmed` sau khi đã kiểm tồn SKU riêng tại kho xuất — hoặc **Đơn sản xuất bù** khi thùng của một Đơn sản xuất bị ghi giảm vì lỗi sau nhập kho (cùng vòng đời); không có Đơn sản xuất bổ sung tồn. **Điều phối sản xuất gửi** (→ `Sent`, hệ thống kiểm file in, xuất phiếu và gửi qua kênh kết nối), không qua duyệt *(✅ Chốt lại 2026-11-20 — trước đây Sales Manager duyệt hoặc trả lại; `Pending Approval` chỉ còn trong lịch sử, [17](../ecommerce/17-order-management/README.md) BR-23)*. `Sample Pending` chỉ có khi bật cờ **cần duyệt mẫu in**; mỗi lần khách yêu cầu in lại là một **vòng mẫu** mới. `Sent` / `Accepted` → `In Production` do hệ thống chuyển khi hàng về mà Đơn sản xuất không bật cờ duyệt mẫu in ([03](../warehouse/03-receipt/README.md) BR-15). `Partially Received` / `Received` do hệ thống chuyển khi nhập kho theo thùng ([03](../warehouse/03-receipt/README.md)).

```mermaid
stateDiagram-v2
    state "Sample Pending" as SamplePending
    state "In Production" as InProduction
    state "Partially Received" as PartiallyReceived

    [*] --> Draft: Điều phối sản xuất lập cho phần thiếu / bù hàng lỗi
    Draft --> Sent: Điều phối sản xuất gửi, hệ thống gửi phiếu
    Sent --> Accepted: Đơn vị sản xuất xác nhận, ngày dự kiến
    Accepted --> SamplePending: Cần duyệt mẫu in, tải mẫu vòng 1
    SamplePending --> SamplePending: Khách gửi lại SKU, vòng mới cho các SKU đó
    SamplePending --> InProduction: Mọi SKU được duyệt mẫu
    Accepted --> InProduction: Không cần duyệt mẫu, bắt đầu sản xuất
    Sent --> InProduction: Hàng về khi không cần duyệt mẫu
    InProduction --> PartiallyReceived: Nhập kho một phần
    InProduction --> Received: Nhập kho đủ
    PartiallyReceived --> Received: Nhập nốt
    PartiallyReceived --> Closed: Đóng thiếu (lý do)
    InProduction --> Closed: Dừng sản xuất, chưa nhận gì (lý do)
    Draft --> Cancelled
    Sent --> Cancelled: Chưa in hàng loạt (lý do)
    Accepted --> Cancelled: Chưa in hàng loạt (lý do)
    SamplePending --> Cancelled: Chưa in hàng loạt (lý do)
    Received --> [*]
    Closed --> [*]
    Cancelled --> [*]
```

> **Đã chốt 2026-11-05:** Đơn sản xuất `In Production` không huỷ được; đơn vị sản xuất dừng hẳn khi chưa giao gì thì Điều phối sản xuất **đóng** (`Closed`, bắt buộc lý do). Huỷ (`Cancelled`, bắt buộc lý do) chỉ khi chưa in hàng loạt: `Draft` / `Sent` / `Accepted` / `Sample Pending` ([17](../ecommerce/17-order-management/README.md) BR-06; *✅ Chốt lại 2026-11-20: bỏ `Pending Approval`*). Phản hồi `Accepted`, tiến độ và mẫu in do Điều phối sản xuất ghi nhận tay (cập nhật 2026-11-07); kênh API là phạm vi sau.

### 2.4. Vòng đời phiên kiểm thùng & thùng giao (Outbound Check & Labeling)

Chi tiết: [08 · Kiểm thùng & Dán nhãn giao hàng §5](../warehouse/08-packing/README.md). Thùng LPN là kiện giao: kho **in bộ mẫu in, dán nhãn giao hàng**, bấm "Đã kiểm thùng" (không quét; Thử quét chỉ để thử — *✅ 04/12/2026*) và gom thùng thành shipment — làm ngay tại **khu xuất hàng (`DISPATCH`)**, không có khu kiểm thùng riêng ([06](../warehouse/06-warehouse-map-slotting/README.md) BR-22); không chọn loại kiện, không cân đo, không niêm phong. Nhãn không khoá đơn: đơn huỷ được và đổi địa chỉ giao được tới **trước khi xe đầu tiên chở hàng của đơn bàn giao** ([08](../warehouse/08-packing/README.md) BR-04).

**Phiên kiểm thùng (theo đơn):**

```mermaid
stateDiagram-v2
    state "In Progress" as InProgress
    [*] --> Pending: Tạo task lấy hàng (07)
    Pending --> InProgress: Bắt đầu (lấy hàng đã xong)
    InProgress --> InProgress: Hoàn tất một phần (đơn Partially Fulfilled) / Quản lý kho giao phiên (08 BR-12)
    InProgress --> Completed: Hoàn tất đủ (đơn Packed)
    Pending --> Cancelled: Đơn huỷ
    InProgress --> Cancelled: Đơn huỷ (trước khi xe đầu tiên chở hàng của đơn bàn giao)
    Completed --> Cancelled: Đơn huỷ (trước khi xe đầu tiên chở hàng của đơn bàn giao)
    Completed --> [*]
    Cancelled --> [*]
```

**Thùng giao (Outbound carton):**

```mermaid
stateDiagram-v2
    state "To Check" as ToCheck
    [*] --> ToCheck: Thùng đã lấy về khu xuất hàng DISPATCH
    ToCheck --> Labeled: In bộ mẫu in, dán nhãn → Đã kiểm thùng
    Labeled --> Labeled: In lại nhãn (phiên bản +1) rồi in
    ToCheck --> Removed: Loại thùng / đơn huỷ
    Labeled --> Removed: Loại thùng hư hỏng (chưa thuộc shipment)
    Labeled --> [*]: Gom vào shipment (09)
    Removed --> [*]
```

> Thùng `Removed` vào hàng chờ cất lại ([07](../warehouse/07-picking/README.md) §4.5); thùng hư hỏng được cất nguyên thùng vào khu `QUARANTINE` ([20](../warehouse/20-inventory-control/README.md) §4.8). Sau khi vào shipment, vòng đời của thùng theo shipment ở [09](../warehouse/09-shipping/README.md) §5.1.

### 2.5. Vòng đời kế hoạch chuyến xe (Load Plan — giao nguyên chuyến)

Chi tiết: [09 · Giao hàng §4.2, §5.3](../warehouse/09-shipping/README.md). Dùng cho **mọi đơn** — mọi đơn giao nguyên chuyến, không còn gửi kiện qua hãng *(✅ Đã chốt 2026-11-05)*: kế hoạch chứa nguyên shipment `Ready to Dispatch` đã kiểm thùng, thuộc **một kho** (kho xuất của các đơn); một kế hoạch / một xe chở được nhiều đơn — *(✅ Chốt lại 2026-12-01)* khi tắt **ghép đơn trên xe** (mặc định) thì chỉ đơn của cùng khách tới cùng địa chỉ ([09](../warehouse/09-shipping/README.md) BR-34). **Kiện là thùng LPN**, kích thước / khối lượng theo quy cách thùng của SKU ([09](../warehouse/09-shipping/README.md) BR-17). Khi chốt, mỗi xe là một **chuyến bàn giao** có **mã chuyến** do hệ thống sinh — vòng đời chuyến ở §2.6 *(✅ 10/12/2026 — XR-2: không còn đặt xe, giá đặt xe, mã vận đơn)*. **Khoá từ khi xe đầu tiên bàn giao** *(✅ 04/12/2026)*: chưa xe nào bàn giao thì mở lại về `Planned` hoặc huỷ kế hoạch (huỷ các chuyến, kể cả đã phân xe); đã có xe bàn giao thì không mở lại / huỷ cả kế hoạch — xe còn lại không đi được thì **bỏ phân xe**, **gỡ lô khỏi xe** đã phân (lô về `DISPATCH` chờ kế hoạch khác, chỉ xe đó tính lại sơ đồ, in lại bộ chứng từ) hoặc **bỏ xe `Planned` khỏi kế hoạch** khi mọi xe khác đã rời kho ([09](../warehouse/09-shipping/README.md) BR-14, BR-40). Không còn huỷ có kiểm soát / quét dỡ.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Planned: Tính phương án xếp
    Planned --> Planned: Chỉnh tay / lưu bản tính thử
    Planned --> Draft: Đổi kiện / loại xe / chế độ (chưa có xe)
    Planned --> Confirmed: Chốt kế hoạch
    Confirmed --> Planned: Mở lại (chưa xe nào bàn giao)
    Confirmed --> Dispatched: Mọi xe bàn giao và rời kho / bỏ xe còn lại
    Draft --> Cancelled
    Planned --> Cancelled
    Confirmed --> Cancelled: Huỷ (chưa xe nào bàn giao)
    Dispatched --> [*]
    Cancelled --> [*]
```

### 2.6. Vòng đời chuyến bàn giao & shipment *(✅ 10/12/2026 — đội xe riêng)*

Chi tiết: [09 · Giao hàng §5.1, §5.2](../warehouse/09-shipping/README.md), BR-23, BR-49 – BR-51, BR-54, BR-55; [open-questions XR-2 … XR-4, GT-3](../open-questions/README.md). Chuyến chạy bằng **xe và tài xế của công ty**: hệ thống sinh **mã chuyến** khi chốt kế hoạch (`Planned`); *(✅ 11/12/2026 — XR-7, [09](../warehouse/09-shipping/README.md) BR-56)* mỗi chuyến chở trọn các shipment của riêng nó — shipment nằm trên nhiều xe được tách khi chốt kế hoạch, shipment `Handed Over` khi xe của nó bàn giao; Dispatch Staff / Quản lý kho **phân xe & tài xế** (`Assigned`, thay `Vehicle Booked`) — không cần lịch hẹn nhận hàng (lịch hẹn làm ngoài hệ thống, *11/12/2026*); một xe / một tài xế không được phân cho chuyến khác khi đang ở chuyến `Assigned` / `Dispatched` chưa `Completed` (⚠️ giả định GT-22); bàn giao chỉ khi đã phân xe và tài xế; tài xế bấm "về kho" khi mọi shipment trên chuyến đã có kết quả → `Completed`, xe và tài xế rảnh lại. `Loading` chỉ còn dữ liệu cũ.

**Chuyến bàn giao (Load):**

```mermaid
stateDiagram-v2
    [*] --> Planned: Chốt kế hoạch, hệ thống sinh mã chuyến
    Planned --> Assigned: Phân xe & tài xế
    Assigned --> Planned: Bỏ phân xe, có lý do
    Assigned --> Dispatched: In bộ chứng từ, tick đủ, xác nhận bàn giao, tài xế ký nhận
    Dispatched --> Completed: Tài xế bấm về kho, mọi shipment đã có kết quả
    Planned --> Cancelled: Huỷ / bỏ xe khỏi kế hoạch
    Assigned --> Cancelled: Huỷ (chưa bàn giao)
    Completed --> [*]
    Cancelled --> [*]
```

**Shipment** — kết quả do **tài xế ghi trên app**, Quản lý kho xem lại và sửa khi sai (lý do + 1–5 file); mỗi shipment ghi kết quả **một lần** trên chuyến; giao thất bại thì hàng theo xe về kho xuất — không giao lại tại chỗ (GT-3, *11/12/2026*):

```mermaid
stateDiagram-v2
    state "Ready to Dispatch" as ReadyToDispatch
    state "Handed Over" as HandedOver
    state "Delivered with Exceptions" as DeliveredExc
    state "Delivery Failed" as DeliveryFailed
    [*] --> ReadyToDispatch: Hoàn tất kiểm thùng (08)
    ReadyToDispatch --> HandedOver: Xác nhận bàn giao, chuyến Dispatched
    HandedOver --> Delivered: Tài xế ghi nhận đủ, POD
    HandedOver --> DeliveredExc: Tài xế ghi từng thùng nhận / từ chối / thiếu, POD
    HandedOver --> DeliveryFailed: Tài xế ghi giao thất bại, lý do và ảnh
    DeliveryFailed --> Delivered: Quản lý kho sửa khi tài xế ghi sai
    DeliveryFailed --> Returned: Xe chở về, kho nhập phiếu Hàng hoàn
    Delivered --> DeliveryFailed: Quản lý kho sửa khi tài xế ghi sai
    Delivered --> [*]
    DeliveredExc --> [*]
    Returned --> [*]
```

> Giao thất bại **không đổi trạng thái đơn** — đơn giữ `Shipped` / `Partially Fulfilled`, đợt giao mang cờ **"Giao thất bại — chờ xử lý"** (GT-9); ca giao thất bại mở ngay khi shipment `Delivery Failed` (§3.6). `Delivered with Exceptions`: phần thiếu do bên bán qua thẻ **"Giao thiếu N thùng"** (§3.7). Mốc hành trình `DEPARTED` / `ARRIVED` / `RETURNED` do tài xế bấm, không đổi trạng thái shipment (XR-4). Sửa `Delivered` ↔ `Delivery Failed`: ⚠️ giả định [open-questions E17](../open-questions/README.md).

---

## 3. Phụ lục

### 3.1. Luồng bán sỉ theo hợp đồng (Khách tự thiết kế → Yêu cầu báo giá → Báo giá → Đơn → Hợp đồng → Đợt thanh toán → Công nợ)

Chi tiết: [12 · Thiết kế của khách](../ecommerce/12-product-design/README.md), [13 · Catalog](../ecommerce/13-catalog/README.md), [16 · Sales Chat](../ecommerce/16-sales-chat/README.md), [14 · Báo giá, Đơn hàng & Hợp đồng](../ecommerce/14-cart-and-order/README.md), [15 · Thanh toán theo hợp đồng & Công nợ](../ecommerce/15-payment/README.md). Khách **không tự đặt hàng** trên sàn: đơn do Sale tạo từ báo giá đã chấp nhận. **Sàn không hiển thị giá** *(Đã chốt 2026-11-05)*: giá chỉ có trên báo giá / đơn / hợp đồng; **đơn giá do Sale nhập**, hệ thống gợi ý từ **bảng giá riêng nội bộ** của khách, không có thì từ **giá chuẩn của quy cách** (Sales Manager khai báo, chỉ nhân viên xem — [13](../ecommerce/13-catalog/README.md) §4.2); báo giá có bậc giảm quá ngưỡng so với giá tham chiếu, hoặc không có giá tham chiếu, **chờ Quản lý kinh doanh duyệt giá** trước khi tới khách *(✅ Chốt lại 2026-11-26 — thay "Sale tự quyết giá, chỉ báo sau khi gửi" của 2026-11-25; [14](../ecommerce/14-cart-and-order/README.md) BR-10, BR-24)*. Dòng báo giá / đơn chỉ là **SKU thành phẩm riêng của khách** (không còn hàng trơn), ghi **số thùng** (kèm số cái / thùng) và **đơn giá theo cái**; MOQ và bậc giá theo số thùng; thành tiền dòng = số thùng × số cái / thùng × đơn giá / cái ([14](../ecommerce/14-cart-and-order/README.md) BR-07, BR-08). SKU **sản xuất lần đầu** có thêm **dòng phí khuôn / bản in** trên báo giá, đơn và hợp đồng — thu theo các đợt như hàng hoá ([14](../ecommerce/14-cart-and-order/README.md) BR-17, [15](../ecommerce/15-payment/README.md)); hợp đồng ghi **số lần in mẫu miễn phí** dùng khi duyệt mẫu in ([14](../ecommerce/14-cart-and-order/README.md) BR-18).

*(✅ Chủ dự án chốt 2026-12-03 — [open-questions D118 – D131](../open-questions/README.md))* Báo giá **gắn một dự án thiết kế**; yêu cầu báo giá có **địa chỉ giao** (một yêu cầu mở mỗi dự án và địa chỉ); khách **xin gộp** sản phẩm mới vào báo giá đang dở hoặc chọn báo giá riêng; Sale **thu hồi** được báo giá đã gửi; đơn đã tạo mà chưa ai ký thì thêm / bớt / đổi qua **báo giá bổ sung**, khách chấp nhận thì hệ thống áp vào đơn và đưa hợp đồng về nháp bản mới. Phí vận chuyển gợi ý theo **chính sách mốc km × m³** (khách thấy chi tiết từng đợt), thay ngân sách xe; Sale đặt được **phụ phí theo thùng** có lý do ([14](../ecommerce/14-cart-and-order/README.md) BR-42 – BR-49).

```mermaid
flowchart TD
    ENTRY(["Khách sỉ xem sản phẩm, quy cách trên sàn — sàn không hiện giá<br/>chat với Sale"]) --> PATH{"Hàng in theo<br/>mẫu mới?"}
    PATH -->|Có| DESIGN["Khách bấm Thiết kế trên quy cách Published đã có khuôn in (13)<br/>sản phẩm và quy cách ngừng xuất bản: không thiết kế mới (01)<br/>tải ảnh / logo, đặt lên khuôn 2D, thêm chữ, xem trước 3D<br/>lưu — bản thiết kế Draft trong một dự án thiết kế (12)<br/>dùng logo từ thư viện dự án"]
    DESIGN --> SUBMIT["Khách chọn bản trong dự án — từ 1 bản<br/>bấm Gửi duyệt, tất cả hoặc không<br/>có thể kèm yêu cầu báo giá dự án<br/>trình thiết kế xuất bộ file mô tả từ bố cục"]
    SUBMIT --> PREFLIGHT{"Hệ thống preflight từng bản<br/>độ phân giải ở kích thước in, phần tử nằm trong vùng in<br/>định dạng, dung lượng, quy cách đã có quy cách thùng"}
    PREFLIGHT -->|"Không đạt: báo lỗi cụ thể, vẫn Draft"| DESIGN
    PREFLIGHT -->|Đạt| PENDING["Bản thiết kế: Pending Review — khoá sửa"]
    PENDING --> REVIEW{"Điều phối sản xuất duyệt kỹ thuật<br/>và kiểm duyệt nội dung<br/>lượt duyệt dự án: xem cả bộ, quyết định từng bản"}
    REVIEW -->|"Trả lại, kèm lý do: về Draft"| DESIGN
    REVIEW -->|Duyệt| SNAP["Hệ thống chốt bộ file: file mô tả thiết kế, xem trước 2D / 3D, đặc tả<br/>chốt design snapshot bất biến, checksum<br/>sinh SKU thành phẩm riêng của khách, quy cách thùng theo quy cách — Approved"]
    SNAP --> RFQ["Khách bấm Yêu cầu báo giá: số thùng, ngày giao mong muốn, địa chỉ giao<br/>một yêu cầu mở mỗi dự án và địa chỉ; bản đã có: Đổi / Cộng / Riêng<br/>hoặc Yêu cầu báo giá cả dự án: bản chờ duyệt / bị trả lại / Approved, số thùng từng bản, một ngày giao chung<br/>Sale được báo khi mọi dòng Approved<br/>mở chat với Sale kèm thẻ yêu cầu báo giá — nhiều dòng khi cả dự án (16)"]
    PENDING -.->|"Đã gửi kèm yêu cầu báo giá:<br/>Sale nhận ngay, chỉ lập báo giá khi Approved"| RFQ
    PATH -->|"Không — SKU riêng của khách đã có"| QUOTE
    RFQ --> QUOTE["Sale lập báo giá (14) — gắn một dự án, mọi dòng thuộc dự án đó<br/>một báo giá nhiều dòng khi yêu cầu cả dự án, mọi dòng Approved<br/>số thùng khách nêu là gợi ý, ngày giao mong muốn → ngày giao khách yêu cầu<br/>dòng từ yêu cầu khoá SKU, dòng mới chỉ vào khi khách xin gộp<br/>số thùng từng dòng, giá một thùng do Sale nhập, lưu đơn giá / cái — điền sẵn từ bảng giá riêng nội bộ, không có thì giá chuẩn của quy cách<br/>một bậc từ số thùng của dòng, không MOQ, hiệu lực<br/>SKU sản xuất lần đầu: thêm dòng phí khuôn / bản in — điền sẵn từ bảng phí khuôn mặc định<br/>phụ phí theo thùng tuỳ chọn, có lý do khách xem<br/>địa chỉ giao — lấy từ yêu cầu, kho dự kiến xuất, số thùng từng đợt<br/>ước tính phí vận chuyển theo chính sách mốc km × m³ từng đợt → phụ phí / thùng từng dòng, Sale sửa không cần duyệt<br/>dòng phí vận chuyển = Σ phụ phí × số thùng, khách thấy chi tiết từng đợt"]
    QUOTE --> PRICE_CHECK{"Sale bấm Gửi — hệ thống đo từng bậc so với giá tham chiếu<br/>có bậc giảm quá ngưỡng (cấu hình, mặc định 10%)<br/>hoặc không có giá tham chiếu? (14 BR-10)"}
    PRICE_CHECK -->|Không| Q_SENT["Gửi báo giá cho khách — Sent<br/>khách thấy giá trên báo giá / thẻ báo giá trong chat"]
    PRICE_CHECK -->|Có| PRICE_REVIEW["Chờ duyệt giá — vẫn Draft, khách không thấy, khoá sửa và gửi<br/>báo Quản lý kinh doanh trong ứng dụng<br/>lưu giá tham chiếu, nguồn, mức giảm từng bậc (14 BR-24)"]
    PRICE_REVIEW -->|"Quản lý kinh doanh duyệt, khác người gửi duyệt<br/>kiểm lại như khi gửi — gửi khách ngay"| Q_SENT
    PRICE_REVIEW -.->|"Từ chối kèm lý do / Sale rút lại: về nháp"| QUOTE

    Q_SENT --> Q_RESP{"Khách phản hồi trên sàn<br/>hoặc thẻ hành động trong chat"}
    Q_RESP -->|"Yêu cầu sửa<br/>hoặc khách xin gộp: hệ thống yêu cầu sửa thay khách"| Q_REV["Changes Requested → bản sửa mới"]
    Q_REV --> QUOTE
    Q_SENT -.->|"Sale thu hồi, lý do khách đọc được<br/>Draft bản sửa mới"| QUOTE
    MERGE["Khách thêm bản Approved cùng dự án, cùng địa chỉ<br/>chọn Gộp vào QT-… hoặc Báo giá riêng (14 BR-44)"] -->|"Gộp: Sale thêm vào báo giá<br/>hoặc từ chối có lý do → yêu cầu riêng"| QUOTE
    Q_RESP -->|"Hết hiệu lực"| Q_EXP(["Báo giá: Expired"])
    Q_RESP -->|"Chấp nhận đúng số thùng Sale đã báo<br/>muốn đổi số lượng thì yêu cầu sửa"| ACCEPT["Báo giá: Accepted<br/>chốt luôn địa chỉ giao trên báo giá"]
    ACCEPT --> ORDER["Sale tạo đơn từ báo giá<br/>chốt số thùng, số cái / thùng, đơn giá / cái, dòng phí khuôn / bản in, dòng phí vận chuyển<br/>giao tới địa chỉ trên báo giá — không lấy địa chỉ mặc định<br/>Đơn: Draft — báo giá Converted"]
    ORDER -.->|"Chưa ai ký: thêm / bớt / đổi"| SUPP["Báo giá bổ sung QT-…-BS1 (14 BR-46)<br/>duyệt giá, ước tính, gửi như báo giá thường<br/>khách chấp nhận: hệ thống áp vào đơn — đơn Draft<br/>hợp đồng Sent về Draft bản +1, rút lượt chờ duyệt"]
    SUPP -.-> CONTRACT

    ORDER --> CONTRACT["Sale lập hợp đồng mua bán — Draft<br/>các bên, dòng hàng và giá, dòng phí khuôn / bản in<br/>điều khoản giao: một địa chỉ, lịch giao — các đợt giao, cửa sổ giao, số thùng từng SKU<br/>số lần in mẫu miễn phí — mặc định từ cấu hình chung<br/>lịch thanh toán: ON_SIGNING / BEFORE_DELIVERY / AFTER_DELIVERY<br/>đợt trước / sau giao gắn được một đợt giao"]
    CONTRACT --> TERMS{"Có Điều khoản khác hoặc<br/>phạt / bảo hành khác chuẩn?"}
    TERMS -->|Có| REVIEW["Quản lý kinh doanh duyệt điều khoản<br/>vẫn Draft, khoá sửa / gửi khi chờ"]
    REVIEW -->|"Từ chối có lý do / Sale rút lại"| CONTRACT
    REVIEW -->|Duyệt| CREDIT_REVIEW
    TERMS -->|Không| CREDIT_REVIEW["Kiểm công nợ trước khi gửi<br/>không đạt: chờ Kế toán duyệt"]
    CREDIT_REVIEW -->|"Đạt / Kế toán duyệt"| SEND["Gửi hợp đồng — Sent<br/>Đơn: Pending Contract<br/>hạn ký mặc định 7 ngày"]
    CREDIT_REVIEW -->|"Kế toán từ chối / Sale rút lại"| CONTRACT
    SEND --> SIGN{"Khách phản hồi trên cổng"}
    SIGN -->|"Yêu cầu chỉnh sửa, có lý do"| REVISION["Draft, bản sửa +1<br/>giữ PDF bản gửi, đơn vẫn Pending Contract"]
    REVISION --> CONTRACT
    SIGN -->|"Từ chối ký"| C_CANCEL["Sale huỷ hợp đồng, có lý do<br/>đơn về Draft để lập thay thế, hoặc huỷ đơn"]
    C_CANCEL -.-> CONTRACT
    SIGN -->|"OTP email, họ tên / chức danh, đồng ý ký điện tử; hoặc tải PDF đã ký"| CUSTOMER_SIGNED["Customer Signed — Khách đã ký, chờ công ty ký<br/>đơn vẫn Pending Contract, chưa sinh đợt thanh toán"]
    SEND -.-> DEADLINE["Quá hạn: chặn khách ký, báo Sale<br/>Sale gia hạn khi Sent, không tự huỷ"]
    CUSTOMER_SIGNED --> COMPANY_SIGN["Người được uỷ quyền, có quyền ký phía công ty<br/>khác người lập / gửi; ký trong trang quản trị bằng chứng thư TEST<br/>hoặc tải bản đã ký số bên ngoài để hệ thống kiểm tra"]
    COMPANY_SIGN --> SIGNED["Signed — hai bên đã ký<br/>PDF và trang chứng nhận, mã xác minh / QR<br/>sinh các đợt thanh toán — Not Due"]
    CUSTOMER_SIGNED -->|"Sale huỷ trước khi công ty ký, có lý do"| C_CANCEL
    SEND -->|"Sale ghi nhận file hai bên đã ký, kiểm tra file"| SIGNED
    CUSTOMER_SIGNED -->|"Sale ghi nhận file hai bên đã ký, kiểm tra file"| SIGNED

    SIGNED --> CREDIT{"Có đợt AFTER_DELIVERY và khách<br/>quá hạn / vượt hạn mức?"}
    CREDIT -->|Có| HOLD["Đơn: On Hold — tín dụng<br/>Kế toán duyệt / từ chối"]
    HOLD -->|"Từ chối"| O_CANCEL(["Đơn: Cancelled — CREDIT_REJECTED"])
    HOLD -->|Duyệt| ONSIGN
    CREDIT -->|Không| ONSIGN{"Đợt ON_SIGNING đã thu đủ<br/>hoặc không có?"}
    ONSIGN -->|Chưa| PP["Đơn: Pending Payment<br/>khách chuyển khoản, Kế toán lập phiếu thu cho đợt"]
    PP -->|"Thu đủ"| CONFIRMED
    ONSIGN -->|Rồi| CONFIRMED(["Đơn: Confirmed → kho xuất theo báo giá (không được thì Sale chọn), kiểm tồn và Fulfillment — §2"])
    CONFIRMED -.-> SCHED["Giao theo lịch giao — §2, 17 §4.5<br/>xuất kho theo đợt, ngày bắt đầu cửa sổ giao không ảnh hưởng bàn giao<br/>dời cửa sổ giao: mã lý do và bằng chứng khách đồng ý"]
    CONFIRMED -.-> AFTER["Đợt BEFORE_DELIVERY chặn bàn giao tới khi Paid — gắn đợt giao thì chỉ chặn đợt đó<br/>sau giao: đợt AFTER_DELIVERY là công nợ phải thu<br/>phí khuôn / bản in nằm trong các đợt như hàng hoá<br/>mọi đợt Paid và đơn hoàn tất → hợp đồng Completed"]
    CONFIRMED -.-> EINV["Song song: mỗi lần giao thành công — shipment Delivered<br/>hoá đơn nháp → Kế toán phát hành qua nhà cung cấp hoá đơn điện tử (21)<br/>hoá đơn theo lần giao, không theo đợt thanh toán — §3.5"]
```

> ✅ Đã chốt 2026-11-05: báo giá không bắt buộc SKU đã có giá nội bộ — chưa có thì hệ thống gợi ý từ giá chuẩn của quy cách, không có cả hai thì Sale nhập giá trực tiếp và báo giá phải qua duyệt giá (*cập nhật 2026-11-26*); số lần in mẫu miễn phí mặc định 2. ⚠️ Giả định: một dòng phí khuôn / bản in cho mỗi SKU mẫu mới, chi tiết khuôn / bản in theo kỹ thuật in là phạm vi sau (B28). Xem [open-questions](../open-questions/README.md).

**Vòng đời bản thiết kế (Design)** — chi tiết [12](../ecommerce/12-product-design/README.md) §5.1. Bản `Approved` không sửa; muốn đổi thì khách **tạo bản sửa** (bản thiết kế mới ở `Draft`, duyệt xong sinh snapshot và SKU riêng mới — 12 §4.7).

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

> ⚠️ Giả định: thẻ yêu cầu báo giá gửi kèm lúc gửi duyệt vẫn mở khi bản bị trả lại, đi tiếp theo bản đó; bản `Archived` thì thẻ đóng ([open-questions B40](../open-questions/README.md)). Ràng buộc file mặc định, file mô tả thay file in PDF/X, model 3D bắt buộc: [open-questions B34–B36](../open-questions/README.md).

**Dự án thiết kế (Design Project)** *(✅ Đã chốt 2026-11-06 — [open-questions B41](../open-questions/README.md))* — gom nhiều bản thiết kế của một bộ nhận diện; mọi bản thuộc đúng một dự án (✅ chốt lại 2026-11-25 — [12](../ecommerce/12-product-design/README.md) BR-23); không thêm trạng thái cho bản thiết kế. Vòng đời dự án: `Active` → `Archived` (khách đóng khi không còn bản `Pending Review`; không mở lại — ⚠️ giả định B42). Chi tiết [12](../ecommerce/12-product-design/README.md) §4.9–§4.11, §5.4.

```mermaid
stateDiagram-v2
    [*] --> Active: Khách tạo dự án
    Active --> Active: Thêm / chuyển bản, thư viện, gửi duyệt theo dự án, yêu cầu báo giá cả dự án
    Active --> Archived: Khách đóng dự án, không còn bản Pending Review, yêu cầu báo giá dự án đang mở chỉ còn dòng Approved
    Archived --> [*]
```

### 3.2. Vòng đời đơn hàng (Order)

Chi tiết: [17 · Order Management §5.1](../ecommerce/17-order-management/README.md). Sơ đồ vẽ theo bảng chuyển tiếp của 17 §5.1.

```mermaid
stateDiagram-v2
    state "Pending Contract" as PendingContract
    state "Pending Payment" as PendingPayment
    state "Awaiting Stock" as AwaitingStock
    state "Ready to Fulfill" as ReadyToFulfill
    state "Partially Fulfilled" as PartiallyFulfilled
    state "On Hold" as OnHold

    [*] --> Draft: Sale tạo từ báo giá
    Draft --> Draft: Áp báo giá bổ sung khách đã chấp nhận
    Draft --> PendingContract: Gửi hợp đồng
    PendingContract --> Draft: Huỷ hợp đồng để lập lại / khách chấp nhận báo giá bổ sung
    PendingContract --> PendingPayment: Ký, còn đợt ON_SIGNING
    PendingContract --> Confirmed: Ký, đủ điều kiện
    PendingContract --> OnHold: Ký, tín dụng vượt / quá hạn
    OnHold --> PendingPayment: Kế toán duyệt, còn đợt ON_SIGNING
    OnHold --> Confirmed: Kế toán duyệt / gỡ treo
    PendingPayment --> Confirmed: Thu đủ đợt ON_SIGNING
    Confirmed --> ReadyToFulfill: Có kho xuất, đủ hàng
    Confirmed --> AwaitingStock: Thiếu, Đơn sản xuất đã gửi
    AwaitingStock --> ReadyToFulfill: Nhận đủ hàng
    AwaitingStock --> PartiallyFulfilled: Giao trước phần có sẵn
    ReadyToFulfill --> Picking: Quản lý kho release, tạo task
    Picking --> Packed: Kiểm đủ thùng và dán nhãn
    Picking --> PartiallyFulfilled: Đã kiểm thùng một phần
    Packed --> PartiallyFulfilled: Bàn giao một phần
    PartiallyFulfilled --> Packed: Phần còn lại kiểm đủ, chưa bàn giao gì
    Packed --> Shipped: Bàn giao (đợt BEFORE_DELIVERY đã thu)
    PartiallyFulfilled --> Shipped
    Shipped --> PartiallyFulfilled
    Shipped --> Delivered: Mọi thùng đã nhận, hoặc phần thiếu đã bớt / giao bù xong (BR-40)
    Shipped --> Shipped: Shipment giao thất bại — không treo, đợt mang cờ, ca giao thất bại (10/12/2026)
    Shipped --> Returned: Sale chấm dứt ca giao thất bại, chưa giao được gì
    Delivered --> Shipped: Quản lý kho sửa một lần giao thành thất bại (tài xế ghi sai)
    PartiallyFulfilled --> Delivered: Mọi thùng đã nhận, hoặc phần thiếu đã xử lý
    PartiallyFulfilled --> Returned: Sale chấm dứt ca giao thất bại, chưa giao được gì
    Delivered --> Delivered: Có hồ sơ khiếu nại — đơn không đổi trạng thái (10/12/2026)
    Delivered --> Completed: Tự động hết hạn khiếu nại, mọi đợt đã thu, không còn hồ sơ khiếu nại mở, không còn tiền phải hoàn (TT-14)
    Returned --> Closed: Không còn tiền phải hoàn - đã hoàn hoặc chuyển thành khoản trừ (TT-8)
    Completed --> Closed: Sau 30 ngày
    Draft --> Cancelled
    PendingContract --> Cancelled
    PendingPayment --> Cancelled
    Confirmed --> Cancelled
    AwaitingStock --> Cancelled
    ReadyToFulfill --> Cancelled
    Picking --> Cancelled
    OnHold --> Cancelled
    Closed --> [*]
    Cancelled --> [*]
```

> **Sale** treo tay (`On Hold`) được từ `Confirmed`, `Awaiting Stock`, `Ready to Fulfill`, `Picking`, `Partially Fulfilled`, `Packed`; gỡ treo quay về đúng trạng thái trước đó ([17](../ecommerce/17-order-management/README.md) §4.9); treo do tín dụng do Kế toán duyệt. Sơ đồ chỉ vẽ nhánh treo tín dụng để dễ đọc. `Packed` = **đã kiểm đủ thùng & dán nhãn giao hàng** ([08](../warehouse/08-packing/README.md)). Mốc hết huỷ là khi **xe đầu tiên chở hàng của đơn được bàn giao** (08 BR-04, 17 BR-12): từ đó đơn không huỷ được, không đổi địa chỉ giao; nhãn không khoá. `Packed` vẫn huỷ được (thùng về kệ). `Returned` = hàng đã về kho qua phiếu nhập Hàng hoàn, nằm ở khu `QUARANTINE` (§1.3). *(✅ Chốt lại 10/12/2026 — [open-questions GT-9](../open-questions/README.md))* Giao thất bại **không treo đơn** và không đưa đơn sang `Delivery Failed`: đơn giữ `Shipped` / `Partially Fulfilled`, đợt giao mang cờ "Giao thất bại — chờ xử lý", ca giao thất bại do Sale quyết (§3.6); bỏ `On Hold` lý do `DELIVERY_FAILED`. `Returned` chỉ khi Sale chấm dứt ca mà chưa giao được gì. *(✅ 10/12/2026 — [open-questions KN-1](../open-questions/README.md))* **Bỏ `Return Requested`**: khiếu nại sau nhận là **hồ sơ khiếu nại** riêng (§3.8), **đơn không đổi trạng thái**; đơn chỉ tự `Completed` khi không còn hồ sơ chưa đóng; dữ liệu cũ mang `Return Requested` giữ chỉ đọc. *(✅ 10/12/2026 — [open-questions TT-8](../open-questions/README.md))* **Bỏ `Refunded` / `Partially Refunded`**: trạng thái đơn chỉ nói về hàng; **thông tin hoàn của đơn** (phải hoàn, đã hoàn, đã chuyển thành khoản trừ, còn phải hoàn) ở phần thanh toán ([15](../ecommerce/15-payment/README.md) §5.2, BR-39; §3.9); đơn `Returned` → `Closed` khi không còn tiền phải hoàn; dữ liệu cũ mang hai trạng thái này giữ chỉ đọc. ⚠️ Giả định: đơn chỉ tự `Completed` / `Closed` khi **không còn tiền phải hoàn** ([open-questions TT-14](../open-questions/README.md)). Không còn "hàng hoàn do bên vận chuyển — tất toán ngay" (GT-2). Kết quả giao do **tài xế ghi trên app**, Quản lý kho sửa khi sai ([09](../warehouse/09-shipping/README.md) BR-50); `Delivery Failed` của đơn chỉ còn trong dữ liệu cũ.

> ⚠️ Giả định: Quản lý kho sửa kết quả giao của shipment `Delivered` ↔ `Delivery Failed` khi đơn chưa hoàn tất (đơn `Delivered` quay về `Shipped` / `Partially Fulfilled`); đợt `AFTER_DELIVERY` tính lại theo kết quả mới ([17](../ecommerce/17-order-management/README.md) §5.1). Xem [open-questions E17](../open-questions/README.md).

### 3.3. Vòng đời hợp đồng mua bán & đợt thanh toán

Chi tiết: [14 · §5.2 Hợp đồng mua bán](../ecommerce/14-cart-and-order/README.md), [15 · §5.1 Đợt thanh toán](../ecommerce/15-payment/README.md). Số tiền các đợt chia từ **tổng giá trị hợp đồng** = dòng hàng + dòng phí khuôn / bản in (nếu có).

| Mốc đến hạn của đợt | Chuyển `Due` khi | Ảnh hưởng tới đơn |
|---------------------|------------------|-------------------|
| `ON_SIGNING` | Hợp đồng `Signed` | Chưa thu đủ → đơn `Pending Payment` |
| `BEFORE_DELIVERY` | Đơn `Ready to Fulfill` | Chưa `Paid` → chặn bàn giao vận chuyển ([09](../warehouse/09-shipping/README.md) BR-04); trừ đợt giao Sale **cho phép giao trước khi trả** — tiền vẫn là nợ ([15](../ecommerce/15-payment/README.md) §4.14, *✅ 2026-12-05*) |
| `AFTER_DELIVERY` | Đơn `Delivered` (+ N ngày là hạn trả) | Công nợ phải thu có kỳ hạn |

**Hợp đồng mua bán (Sales Contract):**

> ✅ Đã chốt 2026-11-28: khách ký trước, công ty ký sau; OTP là bằng chứng đồng ý, không phải chữ ký số. PDF thử in rõ chứng thư TEST không do tổ chức chứng thực được cấp phép cấp. File tải lên được kiểm tra, nội dung khác bản gửi ký thì từ chối; scan được nhận qua khách tải lên / Sale ghi nhận và đánh dấu "không có chữ ký số"; lựa chọn công ty tải bản đã ký số yêu cầu chữ ký số hợp lệ. Chi tiết và giới hạn pháp lý xem [14 §4.3](../ecommerce/14-cart-and-order/README.md).

```mermaid
stateDiagram-v2
    state "Customer Signed" as CustomerSigned
    [*] --> Draft: Sale lập cho đơn Draft
    Draft --> Sent: Đủ duyệt điều khoản, kiểm công nợ, gửi khách
    Sent --> Draft: Khách yêu cầu chỉnh sửa có lý do, bản sửa +1
    Sent --> Draft: Hệ thống - khách chấp nhận báo giá bổ sung, bản sửa +1
    Sent --> CustomerSigned: Khách ký OTP hoặc tải PDF đã ký
    CustomerSigned --> Signed: Công ty ký (khác người lập và gửi)
    Sent --> Signed: Sale ghi nhận file hai bên đã ký
    CustomerSigned --> Signed: Sale ghi nhận file hai bên đã ký
    Signed --> Completed: Đơn hoàn tất, mọi đợt đã thu
    Signed --> Liquidated: Không giao được hàng nào, tiền đã xử lý xong
    Draft --> Cancelled
    Sent --> Cancelled: Huỷ kèm lý do
    CustomerSigned --> Cancelled: Huỷ trước khi công ty ký, kèm lý do
    Completed --> [*]
    Liquidated --> [*]
    Cancelled --> [*]
```

**Đợt thanh toán (Payment Installment):**

```mermaid
stateDiagram-v2
    state "Not Due" as NotDue
    state "Partially Paid" as PartiallyPaid
    [*] --> NotDue: Hợp đồng Signed
    NotDue --> Due: Tới mốc (ký / sẵn sàng xuất / giao xong)
    Due --> PartiallyPaid: Phân bổ một phần
    Due --> Paid: Phân bổ đủ
    PartiallyPaid --> Paid
    NotDue --> Cancelled: Huỷ đơn
    Due --> Cancelled: Huỷ đơn
    PartiallyPaid --> Cancelled: Huỷ đơn
    Paid --> [*]
    Cancelled --> [*]
```

> ✅ Đã chốt 2026-11-05: trạng thái `Cancelled` của đợt (khi huỷ đơn) bổ sung ngoài danh sách trạng thái đã chốt; đơn huỷ sau khi hợp đồng `Signed` thì hợp đồng giữ `Signed` và chuyển `Completed` khi phí huỷ / hoàn tiền xử lý xong. **Khoản phí huỷ** dùng cùng vòng đời đợt, bắt đầu từ `Due`. Huỷ đơn trước khi có Đơn sản xuất tới `In Production` thì hoàn toàn bộ, kể cả dòng phí khuôn / bản in. Xem [open-questions](../open-questions/README.md).

### 3.4. Luồng di chuyển nguyên thùng trong một kho (Intra-warehouse)

Chi tiết: [11 · Intra-warehouse Transfer](../warehouse/11-intra-warehouse-transfer/README.md). **Di chuyển nguyên thùng LPN bằng tay nằm trong phạm vi hiện tại** *(Đã chốt 2026-11-04)*: quét thùng, quét vị trí đích, ghi ngay; không mở thùng, không di chuyển một phần thùng. Dùng cả để **dời thùng từ khu tạm `OVERFLOW` lên bin** khi kho có chỗ trở lại ([05](../warehouse/05-putaway/README.md) BR-13). **Không có chuyển kho** *(Đã chốt 2026-11-05)*: vị trí đích khác kho bị từ chối; dời / đóng kho (hiếm) xử lý bằng điều chỉnh tồn có duyệt ([20](../warehouse/20-inventory-control/README.md) §4.5 — ✅ đã chốt 2026-11-05). Tự động đưa thùng ra vùng lấy hàng, re-slotting và nhiệm vụ di chuyển là phạm vi giai đoạn sau ([C2, C24](../open-questions/README.md)). Lấy hàng về khu chờ xuất và cất lại thùng của đơn huỷ thuộc [07](../warehouse/07-picking/README.md), cách ly sang khu `QUARANTINE` thuộc [20](../warehouse/20-inventory-control/README.md) — không đi luồng này.

> ⚠️ Giả định: một lần xác nhận gồm **một hoặc nhiều thùng** tới **một vị trí đích**, mỗi thùng một dòng sổ `MOVE`; một thùng không hợp lệ thì cả lần không thực hiện. Thao tác không kiểm thể tích, tải trọng của vị trí đích. Xem [open-questions C24](../open-questions/README.md).

```mermaid
flowchart TD
    START(["NV kho / Quản lý kho quét 1..n thùng LPN<br/>rồi quét vị trí đích — kiểm cho từng thùng"]) --> INSTOCK{"Thùng tồn tại<br/>và đang chứa hàng — In Stock?"}
    INSTOCK -->|Không| REJ
    INSTOCK -->|Có| SAME{"Đích khác vị trí hiện tại của thùng, cùng kho,<br/>cả hai vị trí thuộc kho được gán?"}
    SAME -->|"Khác kho"| REJ_WH(["Từ chối — không có chuyển kho"])
    SAME -->|"Trùng vị trí / ngoài kho được gán"| REJ
    SAME -->|Có| DEST{"Vị trí đích Active<br/>và không phải khu STAGING?"}
    DEST -->|Không| REJ
    DEST -->|Có| CNT{"Vị trí nguồn / đích đang bị phiếu kiểm kê giữ<br/>cho SKU / lô của thùng?"}
    CNT -->|Có| REJ
    CNT -->|Không| HELD{"Thùng đang giữ / phân bổ cho đơn<br/>kể cả ở khu chờ xuất?"}
    HELD -->|Có| REJ(["Từ chối cả lần — không thùng nào được di chuyển<br/>báo lỗi theo từng thùng"])
    HELD -->|Không| FIT{"Đích là bin: thùng vừa bin theo từng chiều?<br/>D × R × C ≤ rộng × dài × chiều cao lọt, xoay ngang nếu được"}
    FIT -->|"Không vừa"| REJ
    FIT -->|"Vừa / đích là khu — mọi thùng hợp lệ"| MOVE["Chuyển ngay nguyên thùng<br/>giữ SKU, lô, ngày nhận, số trong thùng, trạng thái<br/>mỗi thùng một dòng sổ MOVE — tổng tồn kho không đổi"]
    MOVE --> DONE(["Xong"])
```

> Thùng không nằm ở vị trí sổ sách: không dùng thao tác này để sửa — lập phiếu kiểm kê, chênh lệch đi qua điều chỉnh tồn có duyệt ([20](../warehouse/20-inventory-control/README.md) §4.2–4.3). Thùng nghi lệch số cái chuẩn: cách ly sang khu `QUARANTINE`, không phân bổ, ghi giảm cả thùng bằng điều chỉnh có duyệt (✅ đã chốt 2026-11-05 — [open-questions C34](../open-questions/README.md)).

### 3.5. Hoá đơn điện tử (E-invoice — tích hợp nhà cung cấp hoá đơn điện tử)

Chi tiết: [21 · Hoá đơn điện tử](../ecommerce/21-e-invoice/README.md). *(✅ Đã chốt 2026-11-06)* Mỗi **shipment `Delivered`** ([09](../warehouse/09-shipping/README.md)) có đúng **một hoá đơn gốc**; hoá đơn gom theo **lần giao**, không theo đợt thanh toán, và **không ảnh hưởng** đợt thanh toán / công nợ ([15](../ecommerce/15-payment/README.md)). **Kế toán bấm phát hành**; nhà cung cấp xử lý **bất đồng bộ** và không có webhook, nên hệ thống hỏi lại kết quả theo mã theo dõi.

**Trình tự phát hành:**

```mermaid
sequenceDiagram
    autonumber
    participant SHIP as 09 · Shipping
    participant SYS as Hệ thống (21)
    actor ACC as Kế toán
    participant EINVP as Nhà cung cấp hoá đơn điện tử (ngoài hệ thống)
    actor CUS as Khách sỉ

    SHIP->>SYS: Shipment Delivered (ngày giao tài xế ghi trên app = ngày lập)
    SYS->>SYS: Tạo hoá đơn nháp — dòng hàng theo thùng đã giao,<br/>thuế suất đã chốt, bên mua từ hồ sơ khách (18)
    SYS-->>ACC: Thông báo hoá đơn nháp chờ phát hành
    ACC->>SYS: Phát hành
    SYS->>SYS: Kiểm mã số thuế, email nhận hoá đơn, lượt phát hành
    SYS->>EINVP: Tạo và phát hành (mã tham chiếu = mã hoá đơn nội bộ)
    EINVP-->>SYS: mã theo dõi — hoá đơn Submitting
    EINVP->>EINVP: Ký số, nộp cơ quan thuế
    loop Hỏi lại tới khi có kết quả
        SYS->>EINVP: Kiểm tra theo mã theo dõi
        EINVP-->>SYS: Đang xử lý / Thành công / Thất bại
    end
    alt Success
        SYS->>EINVP: Tải XML, PDF
        SYS->>SYS: Lưu số hoá đơn, ký hiệu — Issued
        SYS-->>CUS: Thông báo hoá đơn đã phát hành, tải XML / PDF trên trang đơn
        EINVP-->>CUS: Email hoá đơn (⚠️ giả định — G11)
    else Bị từ chối
        SYS-->>ACC: Rejected kèm lý do — mở lại thành nháp, sửa rồi phát hành lại cùng mã
    else Nhà cung cấp không biết giao dịch
        SYS-->>ACC: Vẫn Submitting, có cờ — không tự gửi lại, gửi như giao dịch mới khi nhà cung cấp xác nhận không giữ hoá đơn
    end
```

**Vòng đời hoá đơn** (áp dụng cho hoá đơn gốc, điều chỉnh, thay thế):

```mermaid
stateDiagram-v2
    [*] --> Draft: Shipment Delivered / lập điều chỉnh, thay thế
    Draft --> Submitting: Kế toán phát hành
    state "Voided Draft" as VoidedDraft
    Draft --> VoidedDraft: Giao bị sửa thành thất bại / huỷ nháp
    Submitting --> Issued: Phát hành thành công
    Submitting --> Rejected: Nhà cung cấp / cơ quan thuế từ chối
    Rejected --> Draft: Mở lại, sửa nguyên nhân
    Issued --> Replaced: Hoá đơn thay thế được phát hành
    Issued --> [*]
    Replaced --> [*]
    VoidedDraft --> [*]
```

> *(✅ 10/12/2026 — KN-7; chốt đợt 4 — [open-questions TT-3, TT-4](../open-questions/README.md))* Hồ sơ khiếu nại `Resolved` ([17](../ecommerce/17-order-management/README.md) BR-47) → **mỗi hồ sơ một nháp điều chỉnh giảm** do bên bán lập (NĐ 254/2026 + TT 91/2026) trên hoá đơn của shipment chứa thùng — số lượng âm = số thùng × số cái / thùng, đơn giá và thuế suất của hoá đơn gốc; với **in bù / giao bù** thêm **hoá đơn mới** cho shipment giao bù khi `Delivered` (cùng đơn giá, thuế suất ngày lập — lệch thì gắn cờ, ⚠️ TT-13), **tiền đối trừ = 0** ([21](../ecommerce/21-e-invoice/README.md) BR-18); *(✅ TT-9)* Quản lý kho sửa tay làm **tăng** số thùng nhận sau khi đã phát hành → nháp **điều chỉnh tăng** cho phần chênh ([21](../ecommerce/21-e-invoice/README.md) BR-19); Quản lý kho sửa `Delivered` → `Delivery Failed` sau khi đã phát hành → nháp **điều chỉnh giảm toàn bộ** (⚠️ giả định — [open-questions G12, G13](../open-questions/README.md)). **Ngày lập hoá đơn = ngày giao tài xế ghi trên app** (✅ đã chốt 2026-11-06 — [G8](../open-questions/README.md); cập nhật 10/12/2026 — XR-3). `Delivered with Exceptions` lên hoá đơn theo số thùng nhận; phần "bớt" chưa vào hoá đơn nên không cần hoá đơn điều chỉnh (GT-12). Dòng phí nằm ở hoá đơn đầu tiên của đơn: ⚠️ giả định ([G9](../open-questions/README.md)). *(Cập nhật 10/12/2026 — [open-questions TT-5, TT-6](../open-questions/README.md))* **Phí giao thất bại / giao lại** là **phí dịch vụ có thuế GTGT**, đến hạn khi Sale ghi quyết định, **một dòng phí đúng một lần trên hoá đơn** ([21](../ecommerce/21-e-invoice/README.md) BR-16); "giữ hàng chờ khách nhận" **chưa lập hoá đơn** tới khi shipment giao lại `Delivered`. **Phiếu thu đối trừ** (§3.9) không đổi hoá đơn.

### 3.6. Ca giao thất bại *(✅ Đã chốt 2026-12-01; làm lại 10/12/2026 — [open-questions GT-1 … GT-9](../open-questions/README.md))*

Chi tiết: [17 · Order Management §4.15, §5.7](../ecommerce/17-order-management/README.md), BR-42, BR-43; [09](../warehouse/09-shipping/README.md) BR-54. Ca mở **ngay khi tài xế ghi shipment `Delivery Failed`** (không chờ hàng về)~~, hoặc cho các thùng khách từ chối ngoài tiêu chí (⚠️ GT-15)~~ *(bỏ 11/12/2026 — GT-15: không còn `CUSTOMER_OTHER`; khách muốn trả thùng ngoài tiêu chí thì nhận rồi khiếu nại, hoặc không nhận cả shipment — `REFUSED`)*; đợt giao mang cờ **"Giao thất bại — chờ xử lý"**, chặn release các đợt sau (trừ giao kèm đợt sau do chính ca quyết); **đơn không treo**. Hàng theo xe về kho xuất — **không giao lại tại chỗ** *(11/12/2026; thay "xe chờ giao lại tại chỗ 1–2 ngày hay chở về do Quản lý kho quyết với tài xế qua điện thoại; giao lại tại chỗ thành công thì ca tự đóng")*. **Sale ghi nhóm lỗi** — **do khách** / **do bên bán** (gồm xe & tài xế công ty), kèm căn cứ — và một quyết định: **(1) giao lại riêng** (shipment mới cùng đơn, cùng đợt, đi lại đủ bước release → lấy hàng → kiểm thùng → kế hoạch xếp xe → phân xe → bàn giao, chỉ sau khi hàng hoàn đã nhập kho); **(2) giao kèm đợt sau** (chỉ cần cùng kho xuất, cùng địa chỉ; không bắt cùng xe); **(3) giao tới địa chỉ mới** qua phụ lục đổi địa chỉ rồi (1) / (2); **(4) giữ hàng chờ khách nhận** (chỉ lỗi do khách) — đợt thanh toán gắn đợt giao vẫn đến hạn từ ngày Sale quyết, ca "Chờ khách hẹn lại" không hạn; **(5) chấm dứt** phần chưa giao theo điều khoản huỷ, có phí huỷ (chỉ lỗi do khách, cần thoả thuận hoặc đã quá hạn), hàng thành tồn tự do của SKU khách. Lỗi do bên bán chỉ (1) – (3), phí 0. Lỗi do khách: **phí giao thất bại / giao lại** Sale nhập (chưa thuế, ≤ chi phí phát sinh — hướng dẫn nội bộ), đến hạn khi Sale ghi quyết định, không gợi ý; là **phí dịch vụ có thuế GTGT**, không phải bồi thường (*✅ 10/12/2026 — TT-5*); giao lại thất bại lần nữa quay lại chính ca, phí giao lại mới là khoản phí mới (GT-30). Hạn khách trả lời **N ngày** (mặc định 7) **từ ngày giao thất bại lần đầu, không reset**; quá hạn nhắc Sale.

```mermaid
stateDiagram-v2
    state "Chờ khách hẹn lại" as AwaitingCustomer
    [*] --> Open: Tài xế ghi shipment Delivery Failed, đợt giao mang cờ
    Open --> Open: Hàng chở về nhập phiếu Hàng hoàn / quá N ngày, nhắc Sale
    Open --> Redelivery: Sale ghi nhóm lỗi, giao lại riêng / kèm đợt sau / địa chỉ mới
    Open --> AwaitingCustomer: Lỗi do khách, giữ hàng chờ khách nhận
    AwaitingCustomer --> Redelivery: Khách hẹn lại, Sale chọn cách giao lại
    Redelivery --> Open: Shipment giao lại thất bại lần nữa / Sale rút quyết định trước khi release (huỷ phí giao lại — GT-44)
    Open --> Cancelled: Lỗi do khách, chấm dứt có căn cứ, phí huỷ, tiền thừa hoàn hoặc khoản trừ
    AwaitingCustomer --> Cancelled: Chấm dứt có căn cứ
    Redelivery --> Redelivered: Shipment giao lại Delivered / Delivered with Exceptions
    Redelivery --> Cancelled: Lỗi do khách, chấm dứt trước khi bàn giao
    Redelivered --> [*]
    Cancelled --> [*]
```

> `Open` = Chờ Sale quyết định · `Awaiting Customer` = Chờ khách hẹn lại · `Redelivery` = Đang giao lại · `Redelivered` = Đã giao lại · `Cancelled` = Đã chấm dứt. *(✅ 14/12/2026 — [open-questions GT-44, GT-46](../open-questions/README.md))* `Redelivery` → `Open` do Sale rút quyết định trước khi release: khoản phí giao lại của quyết định đó **bị huỷ**, đã thu thì thành số tiền phải trả khách (§3.9); khách không nhận giao lại → chấm dứt, phí huỷ theo điều khoản. Chấm dứt khi đơn `On Hold` vì lý do khác → Sale gỡ treo trước. Tên mã trạng thái mới theo [17](../ecommerce/17-order-management/README.md) §5.7. Bỏ so với 2026-12-01: treo đơn `DELIVERY_FAILED`, mở ca khi "bên vận chuyển báo hoàn hàng", luồng riêng cho `LOST` / `DAMAGED`, điều kiện "đợt sau release được ngay, trên một xe chở đợt đó", phí đến hạn khi chuyến `Delivered` ([open-questions D58](../open-questions/README.md) lỗi thời). Hoá đơn của phí và của giữ hàng chờ khách: *(✅ 10/12/2026 — TT-5, TT-6; thay ⚠️ GT-17)* phí là phí dịch vụ có thuế GTGT, một dòng trên hoá đơn; giữ hàng chờ khách: đợt đến hạn, tiền thu là tiền ứng trước, chưa lập hoá đơn tới khi giao lại `Delivered`; chấm dứt: tiền thừa sau phí huỷ → hoàn / khoản trừ (§3.9).

### 3.7. Giao thiếu — thẻ "Giao thiếu N thùng" *(✅ 10/12/2026 — [open-questions GT-11 … GT-14](../open-questions/README.md); ✅ 11/12/2026 — GT-18 … GT-20; ✅ 14/12/2026 — GT-43)*

Chi tiết: [17 · Order Management](../ecommerce/17-order-management/README.md) BR-40, BR-41; [15](../ecommerce/15-payment/README.md) BR-34; [14](../ecommerce/14-cart-and-order/README.md) BR-50. Áp cho phần **thiếu do bên bán** sau một lần giao `Delivered with Exceptions` — thùng bị từ chối trong tiêu chí (`WET` / `TORN` / `CRUSHED` / `WRONG_ITEM`) hoặc `MISSING`; bên bán chịu mọi chi phí. Khác thẻ "Đơn thiếu N thùng" (thiếu trước bàn giao — §2.1). *(✅ 11/12/2026 — GT-18, GT-19)* Ngưỡng thiếu nhỏ = ô **"Dung sai số lượng (%)"** Sale nhập trên hợp đồng (0–10%, in trên điều khoản giao nhận), tính theo % số thùng của shipment, làm tròn xuống; hạn chọn N ngày từ ngày giao, Sale nhập từng hợp đồng (mặc định 7); hợp đồng ký trước 10/12/2026 không áp ngưỡng (GT-27). *(✅ 11/12/2026 — GT-20; thay "không còn đợt sau → Sale xử lý ngoài luồng")* Trên ngưỡng ~~khách chọn~~ *(thay 14/12/2026 — [open-questions GT-43](../open-questions/README.md): **Sale ghi** sau khi thoả thuận với khách ngoài app; ghi là thực hiện ngay, không sửa, không huỷ — bỏ huỷ bớt; khách chỉ xem thẻ; hạn chọn là hạn khách trả lời Sale)* **giao bù kèm đợt sau** (khi còn đợt sau chưa release, cùng kho xuất, cùng địa chỉ), **giao bù riêng** (luôn có) hoặc **bớt**. Đợt sau đã release trước khi ~~khách chọn~~ Sale ghi thì hướng kèm đợt sau chuyển sang đợt kế tiếp nếu còn, không còn thì ẩn — giao bù riêng và bớt vẫn còn. Tiền *(✅ 10/12/2026 — [open-questions TT-2, TT-10, TT-1](../open-questions/README.md); thay ⚠️ GT-21)*: đợt gắn đợt giao tách **đợt gốc** (thùng nhận, đến hạn theo ngày giao) và **đợt con "phần còn lại"** (chưa có hạn); bớt ghi **giảm do bớt**, giảm đợt con trước rồi các đợt chưa thu từ cuối lên; còn dư thì khách chọn hoàn hoặc khoản trừ (§3.9). *(✅ 12/12/2026 — [open-questions GT-36 … GT-41, TT-21](../open-questions/README.md))* ~~Khách đã chọn kèm đợt N mà đợt N release trước khi Sale thực hiện → chuyển sang đợt chưa release kế tiếp, hết đợt thì **thành giao bù riêng** (Sale vẫn thực hiện được);~~ *(lỗi thời 14/12/2026 — GT-43: chọn = thực hiện)* giao bù kèm đợt sau chưa giữ đủ hàng lúc đợt đó release → đợt vẫn đi, giao bù đi riêng khi giữ đủ; giao bù đã thực hiện **không huỷ được**, sửa kết quả giao làm trả lại các thùng đó bị từ chối; ~~Sale huỷ bớt mà không có sửa kết quả giao theo sau → không có thẻ mới;~~ *(lỗi thời 14/12/2026 — GT-43: không còn huỷ bớt; sửa kết quả giao làm trả lại thùng đã bớt cũng bị từ chối)* thiếu tồn → Đơn sản xuất bù nguồn = thẻ, không cần phiếu ghi giảm; đóng phần còn lại / chấm dứt khi giao bù chưa bàn giao → huỷ giao bù, số thùng thành bớt. Đơn thành `Delivered` nhờ bớt / giao bù → đợt `AFTER_DELIVERY` tính theo đơn chạy từ ngày đó.

```mermaid
flowchart TD
    EXC(["Tài xế ghi Delivered with Exceptions<br/>thùng từ chối trong tiêu chí WET / TORN / CRUSHED / WRONG_ITEM, hoặc MISSING"]) --> INC["Sự cố vận chuyển cho thùng MISSING / hư — 09<br/>thùng từ chối theo xe về, phiếu Hàng hoàn — §1.3"]
    INC --> CARD["Hệ thống lập thẻ Giao thiếu N thùng — bên bán chịu mọi chi phí<br/>đợt gắn đợt giao tách: đợt gốc theo giá trị thùng nhận, đến hạn theo ngày giao<br/>+ đợt con phần còn lại, chưa có hạn"]
    CARD --> TH{"Số thùng thiếu không quá<br/>ngưỡng thiếu nhỏ của hợp đồng?"}
    TH -->|Có| CUT["Hướng chọn sẵn: bớt — không hỏi khách"]
    TH -->|Không| ASK["Thẻ trong chat và trang đơn — khách chỉ xem, không có nút — 14/12/2026<br/>Sale thoả thuận hướng với khách ngoài app, điện thoại / Zalo, trong N ngày từ ngày giao<br/>kèm đợt sau chỉ khi còn đợt sau chưa release, cùng kho xuất, cùng địa chỉ"]
    ASK -->|"Thoả thuận bớt / quá hạn — Sale được nhắc"| CUT
    ASK -->|"Sale ghi giao bù kèm đợt sau"| MAKEUP["Ghi = thực hiện ngay, không sửa lại: shipment giao bù của đợt cũ<br/>release cùng đợt sau — chưa giữ đủ hàng lúc release: đi riêng — 12/12/2026<br/>thiếu tồn: Đơn sản xuất bù nguồn = thẻ — 17 §4.13"]
    ASK -->|"Sale ghi giao bù riêng — 11/12/2026"| MAKEUP_SEP["Ghi = thực hiện ngay, không sửa lại: shipment giao bù của đợt cũ<br/>release riêng ngay khi đủ hàng, đi lại đủ bước từ release<br/>thiếu tồn: Đơn sản xuất bù nguồn = thẻ — 17 §4.13"]
    CUT --> DOCUT["Sale ghi bớt = thực hiện ngay, không huỷ lại: giảm số thùng của dòng và của đợt<br/>giảm do bớt: giảm đợt con phần còn lại, rồi các đợt chưa thu từ cuối lên<br/>thùng thiếu chưa vào hoá đơn — không cần hoá đơn điều chỉnh"]
    MAKEUP --> DONE_MU(["Đợt Đã giao khi shipment giao bù Delivered<br/>đợt con phần còn lại đến hạn khi đó, cùng kỳ hạn của đợt gốc"])
    MAKEUP_SEP --> DONE_MU
    DOCUT --> REMAIN{"Còn dư sau khi giảm<br/>các đợt chưa thu?"}
    REMAIN -->|"Không"| DONE_CUT(["Đợt Đã giao — đợt con phần còn lại giảm / huỷ"])
    REMAIN -->|"Có — mọi đợt liên quan đã thu"| REFUND_OR_CREDIT(["Số tiền phải trả khách — khách chọn hoàn / khoản trừ, §3.9"])
```

### 3.8. Khiếu nại sau nhận & trả hàng — hồ sơ khiếu nại *(✅ 10/12/2026 — [open-questions §N](../open-questions/README.md) KN-1 … KN-11)*

Chi tiết: [17 · Order Management](../ecommerce/17-order-management/README.md) §4.10, §5.9, BR-44 … BR-47; [14](../ecommerce/14-cart-and-order/README.md) BR-51 (điều khoản khiếu nại trên hợp đồng); [16](../ecommerce/16-sales-chat/README.md) BR-25 (thẻ "Khiếu nại"); [03](../warehouse/03-receipt/README.md) §4.2, BR-14 (phiếu Hàng hoàn, kiểm thùng); [20](../warehouse/20-inventory-control/README.md) §4.4, BR-21 (ghi giảm / gỡ cách ly). Thay luồng "yêu cầu trả hàng → `Return Requested` → RMA → `Returned` → hoàn tiền". **Hồ sơ khiếu nại** gắn **một shipment đã giao**, SKU và **danh sách thùng** khách đã nhận; một đơn có nhiều hồ sơ, song song; **đơn không đổi trạng thái** (chỉ không tự hoàn tất khi còn hồ sơ chưa đóng). **Thời hạn**: một mức trên hợp đồng, mặc định 7 ngày từ ngày giao của shipment (⚠️ KN-12), quá hạn chặn gửi. **Sale tự quyết** mọi hồ sơ, Sale nào cũng làm được ("làm hộ" khi không phụ trách khách), chỉ thẩm định qua ảnh / video, không ngưỡng lỗi. **Luôn thu hồi, theo nguyên thùng**; giải quyết **chỉ sau khi hàng về** và Quản lý kho xác nhận lỗi. Không truy xuất / khoá lô (KN-10); đòi đơn vị sản xuất ngoài hệ thống (KN-11).

```mermaid
flowchart TD
    START(["Khách phát hiện lỗi bên trong thùng sau khi nhận<br/>shipment Delivered / thùng RECEIVED của Delivered with Exceptions"]) --> SUBMIT["Khách gửi hồ sơ khiếu nại trên cổng — trang đơn / lối từ chat<br/>hoặc Sale gửi thay từ chat, điện thoại — ghi làm hộ<br/>thùng lỗi, loại lỗi, số cái lỗi ước tính, 1–10 ảnh / video"]
    SUBMIT --> INTIME{"Trong thời hạn khiếu nại của shipment<br/>và đơn chưa Completed / Closed?"}
    INTIME -->|Không| OUTOFTIME(["Hệ thống chặn gửi hồ sơ"])
    INTIME -->|Có| SUBMITTED["Hồ sơ Submitted — đơn không đổi trạng thái<br/>báo Sale phụ trách khách và Quản lý kinh doanh<br/>thẻ Khiếu nại trong chat"]
    SUBMITTED --> REVIEW{"Sale xem xét qua ảnh / video<br/>trong phạm vi khiếu nại?"}
    REVIEW -->|"Thiếu chứng cứ"| INFO["Info Requested — Sale yêu cầu bổ sung<br/>thời gian bổ sung không tính vào hạn khiếu nại"]
    INFO -->|"Khách bổ sung"| SUBMITTED
    REVIEW -->|"Ngoài phạm vi"| REJECT(["Rejected — Sale từ chối, lý do gửi khách"])
    REVIEW -->|"Chấp nhận"| PROPOSE["Proposed — Sale gửi đề xuất trên thẻ Khiếu nại<br/>hướng in bù / giao bù hoặc bớt + số thùng<br/>có thể hỏi Quản lý kinh doanh bằng câu hỏi nội bộ"]
    PROPOSE -->|"Khách Không đồng ý"| SUBMITTED
    PROPOSE -->|"Khách Đồng ý"| RMA["Awaiting Return — hệ thống cấp mã RMA<br/>khách tự gửi các thùng lỗi về kho xuất của đơn, hình thức người nhận trả cước<br/>ghi mã RMA trên thùng / phiếu gửi — kho trả cước ngoài hệ thống, bên bán chịu"]
    RMA --> RECEIPT["Kho lập phiếu Hàng hoàn tham chiếu hồ sơ — 03<br/>quét LPN, chỉ nhận thùng trong hồ sơ, vào QUARANTINE<br/>xác nhận phiếu → hồ sơ Received"]
    RECEIPT --> CHECK{"Quản lý kho kiểm từng thùng<br/>ghi kết quả kiểm"}
    CHECK -->|"Lỗi xác nhận"| WO["Ghi giảm cả thùng có duyệt<br/>tham chiếu hồ sơ khiếu nại — 20"]
    CHECK -->|"Không thấy lỗi"| REL["Gỡ cách ly, cất lại — 05<br/>tồn SKU riêng của chính khách"]
    WO --> RESOLVE{"Sale thực hiện hướng đã thống nhất<br/>cho thùng lỗi đã xác nhận"}
    REL --> PARTREJ["Sale từ chối phần thùng không lỗi, có lý do"]
    PARTREJ --> RESOLVED
    RESOLVE -->|"In bù / giao bù"| MAKEUP["Còn tồn SKU tại kho xuất: giao theo luồng thường<br/>thiếu: Đơn sản xuất bù tham chiếu hồ sơ — 17 §4.13<br/>kèm đợt sau nếu còn, không thì shipment giao bù riêng"]
    RESOLVE -->|"Bớt"| DEDUCT["Trừ số thùng khỏi phần đã giao của đơn<br/>giảm do bớt: giảm đợt chưa thu, còn dư thì khách chọn hoàn / khoản trừ — §3.9"]
    MAKEUP --> RESOLVED(["Resolved"])
    DEDUCT --> RESOLVED
    RESOLVED --> INV_DEC["Có thùng lỗi được in bù / bớt: nháp hoá đơn điều chỉnh giảm<br/>mỗi hồ sơ một nháp, trên hoá đơn của shipment chứa thùng<br/>Kế toán phát hành — §3.5"]
    MAKEUP -.->|"Shipment giao bù Delivered"| INV_NEW["Hoá đơn mới cho shipment giao bù<br/>tiền đối trừ = 0: không sinh khoản phải thu / phải trả khách"]
    SUBMITTED -.->|"Khách rút — cả khi Info Requested, Proposed, Awaiting Return"| WITHDRAWN(["Withdrawn"])
```

```mermaid
sequenceDiagram
    autonumber
    actor CUST as Khách hàng sỉ
    actor SALE as Sale (bất kỳ — làm hộ nếu không phụ trách)
    actor SM as Quản lý kinh doanh
    participant CL as Hồ sơ khiếu nại (17)
    participant CHAT as Thẻ Khiếu nại (16)
    actor WM as Quản lý kho (kho xuất)
    participant RCV as Phiếu Hàng hoàn (03)
    participant INV as Tồn kho (20)
    alt Khách tự gửi
        CUST->>CL: Gửi hồ sơ — shipment, thùng lỗi, loại lỗi, 1–10 ảnh / video
    else Sale gửi thay (chat, điện thoại)
        SALE->>CL: Gửi hồ sơ thay khách — ghi làm hộ
    end
    CL->>CL: Kiểm thời hạn khiếu nại của shipment, đơn chưa Completed / Closed — quá hạn thì chặn
    CL-->>SALE: Báo Sale phụ trách khách (Submitted)
    CL-->>SM: Báo Quản lý kinh doanh
    CL->>CHAT: Đăng thẻ Khiếu nại vào hội thoại về đơn
    opt Thiếu chứng cứ
        SALE->>CL: Yêu cầu bổ sung → Info Requested
        CUST->>CL: Bổ sung ảnh / video → Submitted
    end
    alt Ngoài phạm vi khiếu nại
        SALE->>CL: Từ chối kèm lý do → Rejected
        CL-->>CUST: Báo kết quả, lý do
    else Chấp nhận
        opt Cần ý kiến
            SALE->>SM: Câu hỏi nội bộ (16)
            SM-->>SALE: Trả lời
        end
        SALE->>CHAT: Gửi đề xuất — in bù / giao bù hoặc bớt + số thùng → Proposed
        alt Khách Không đồng ý
            CUST->>CHAT: Không đồng ý → hồ sơ về Submitted, Sale đề xuất lại
        else Khách Đồng ý
            CUST->>CHAT: Đồng ý
            CHAT->>CL: Cấp mã RMA → Awaiting Return
            CL-->>CUST: Mã RMA, địa chỉ kho xuất để gửi thùng lỗi
            CUST->>WM: Tự gửi các thùng lỗi về kho xuất, ghi mã RMA, hình thức người nhận trả cước (kho trả ngoài hệ thống, bên bán chịu)
            WM->>RCV: Phiếu Hàng hoàn tham chiếu hồ sơ — quét LPN, chỉ thùng trong hồ sơ, vào QUARANTINE
            RCV->>CL: Xác nhận phiếu → Received
            WM->>INV: Kiểm từng thùng, ghi kết quả kiểm
            alt Lỗi xác nhận
                WM->>INV: Đề nghị ghi giảm có duyệt, tham chiếu hồ sơ
            else Không thấy lỗi
                WM->>INV: Gỡ cách ly, cất lại — tồn SKU của chính khách
            end
            INV-->>SALE: Báo đã có kết quả kiểm
            SALE->>CL: Thực hiện hướng đã thống nhất cho thùng lỗi đã xác nhận, từ chối thùng không lỗi → Resolved
            CL->>CL: Nháp hoá đơn điều chỉnh giảm cho thùng lỗi (mỗi hồ sơ một nháp, Kế toán phát hành)
            alt Bớt
                CL->>CL: Giảm do bớt — giảm đợt chưa thu, còn dư thì khách chọn hoàn / khoản trừ (§3.9)
            else In bù / giao bù
                CL->>CL: Shipment giao bù Delivered → hoá đơn mới, tiền đối trừ = 0
            end
            CL-->>CUST: Báo kết quả giải quyết
        end
    end
```

**Vòng đời hồ sơ khiếu nại** ([17](../ecommerce/17-order-management/README.md) §5.9):

```mermaid
stateDiagram-v2
    state "Info Requested" as InfoRequested
    state "Awaiting Return" as AwaitingReturn
    [*] --> Submitted: Khách gửi / Sale gửi thay, trong thời hạn khiếu nại
    Submitted --> InfoRequested: Sale yêu cầu bổ sung ảnh / video
    InfoRequested --> Submitted: Khách bổ sung
    Submitted --> Rejected: Sale từ chối, có lý do
    Submitted --> Proposed: Sale chấp nhận, gửi đề xuất in bù / bớt và số thùng
    Proposed --> AwaitingReturn: Khách Đồng ý, hệ thống cấp mã RMA
    Proposed --> Submitted: Khách Không đồng ý
    AwaitingReturn --> Received: Kho xác nhận phiếu Hàng hoàn, Quản lý kho kiểm từng thùng
    Received --> Resolved: Sale in bù / bớt thùng lỗi đã xác nhận, từ chối thùng không lỗi
    Submitted --> Withdrawn: Khách rút
    InfoRequested --> Withdrawn: Khách rút
    Proposed --> Withdrawn: Khách rút
    AwaitingReturn --> Withdrawn: Khách rút
    Rejected --> [*]
    Resolved --> [*]
    Withdrawn --> [*]
```

> `Submitted` = Chờ Sale xem xét · `Info Requested` = Chờ khách bổ sung · `Proposed` = Chờ khách đồng ý đề xuất · `Awaiting Return` = Chờ khách gửi hàng về · `Received` = Hàng đã về, đang kiểm · `Resolved` = Đã giải quyết · `Rejected` = Bị từ chối · `Withdrawn` = Khách đã rút. Ai: **khách** gửi, bổ sung, đồng ý / không đồng ý, rút; **Sale** yêu cầu bổ sung, từ chối, đề xuất, thực hiện; **Quản lý kho** nhận hàng, kiểm. *(✅ 10/12/2026 — [open-questions TT-1 … TT-4, TT-7, TT-8](../open-questions/README.md); thay ⚠️ KN-14, KN-17, KN-18)* Cước gửi trả: "người nhận trả cước", kho trả ngoài hệ thống, bên bán chịu, không thu lại; tiền & hoá đơn: như sơ đồ trên và §3.5, §3.9; không còn trạng thái đơn `Refunded` / `Partially Refunded`. ⚠️ Giả định: từ chối bắt buộc lý do gửi khách (KN-13); khách gửi thiếu / không gửi — chỉ giải quyết thùng đã về, `Awaiting Return` không hạn (KN-15); nội dung khách thấy (KN-16); hồ sơ trên thùng của shipment giao bù / giao lại (KN-19); hồ sơ gửi đúng ngày hết hạn (KN-20). Xem [open-questions §N](../open-questions/README.md).

### 3.9. Tiền phải trả khách — hoàn hoặc khoản trừ *(✅ 10/12/2026 — [open-questions §O](../open-questions/README.md) TT-1, TT-2, TT-8)*

Chi tiết: [15 · Payment](../ecommerce/15-payment/README.md) §4.2 (phiếu thu đối trừ), §4.5, §5.2, §5.6, BR-36, BR-37, BR-39; [17](../ecommerce/17-order-management/README.md) BR-41, BR-47; [16](../ecommerce/16-sales-chat/README.md) BR-24, BR-25; [18](../ecommerce/18-customer-information/README.md) (hồ sơ khách hiện khoản trừ còn lại). **Bớt** làm giảm phải thu không cần phụ lục — hệ thống ghi **"giảm do bớt"** (nguồn, người thực hiện, số thùng × đơn giá có thuế), giảm đợt **chưa thu** gắn đợt giao có thùng bị bớt (đợt con "phần còn lại") rồi các đợt chưa thu **từ cuối lên**; đợt đã thu không đổi. Phần còn dư, cùng tiền thừa khi chấm dứt ca giao thất bại / huỷ đơn / đóng phần còn lại, là **số tiền phải trả khách**: **khách chọn hoàn hoặc giữ làm khoản trừ**. Trạng thái đơn không đổi vì tiền — bỏ `Refunded` / `Partially Refunded` (§3.2).

```mermaid
flowchart TD
    BOT(["Sale thực hiện bớt<br/>thẻ Giao thiếu N thùng / hồ sơ khiếu nại Resolved"]) --> WD["Giảm do bớt: số thùng × đơn giá có thuế<br/>không cần phụ lục, PDF hợp đồng không in lại"]
    WD --> DEC["Giảm đợt chưa thu gắn đợt giao có thùng bị bớt — đợt con phần còn lại<br/>rồi các đợt chưa thu từ cuối lên — đợt đã thu không đổi"]
    DEC --> REM{"Còn dư sau khi giảm?"}
    REM -->|"Không"| NOMONEY(["Không phát sinh tiền trả khách"])
    REM -->|"Có — mọi đợt liên quan đã thu"| SRC
    OTHER(["Chấm dứt ca giao thất bại / huỷ đơn / đóng phần còn lại<br/>tiền đã thu trừ phí huỷ còn thừa"]) --> SRC
    SRC["Số tiền phải trả khách"] --> CHOICE{"Khách chọn trên thẻ hoặc báo Sale<br/>Sale ghi trên đơn — chưa chọn thì mặc định hoàn, giả định TT-11"}
    CHOICE -->|"Hoàn"| DUE["Thông tin hoàn của đơn — 15 §5.2<br/>phải hoàn, đã hoàn, đã chuyển thành khoản trừ, còn phải hoàn"]
    DUE --> PAYOUT["Kế toán chuyển khoản ngoài hệ thống<br/>ghi nhận đã hoàn: số tiền, ngày, mã sao kê"]
    CHOICE -->|"Giữ làm khoản trừ"| CREDIT["Khoản trừ của khách — Open<br/>nguồn, số tiền, đã dùng, còn lại<br/>không hết hạn, mọi đơn của cùng khách — giả định TT-15"]
    CREDIT --> USE{"Đơn khác của cùng khách<br/>có đợt hoặc khoản phí còn phải thu? — TT-22"}
    USE -->|"Chưa có"| CREDIT
    USE -->|"Có"| OFFSET["Kế toán lập phiếu thu đối trừ<br/>số tiền ≤ còn lại của khoản trừ và ≤ còn phải thu của đợt / khoản phí<br/>không có tiền ngân hàng, không tự đối trừ, không đổi hoá đơn<br/>không vào Sổ dòng tiền — giả định TT-16"]
    OFFSET --> LEFT{"Khoản trừ còn lại = 0?"}
    LEFT -->|"Có"| USED(["Khoản trừ Used"])
    LEFT -->|"Chưa"| CREDIT
    CREDIT -->|"Khách đổi ý — chỉ qua Sale, TT-11"| CONVERT["Sale ghi phần còn lại thành phải hoàn<br/>khoản trừ Refunded"]
    CONVERT --> DUE
    PAYOUT --> CLOSE(["Đơn không còn tiền phải hoàn<br/>được tự Completed / Closed — giả định TT-14"])
    CREDIT -.->|"Đã chuyển thành khoản trừ"| CLOSE
```

> Khoản trừ **không** tự giảm dư nợ / hạn mức; báo cáo công nợ hiện cột "khoản trừ còn lại" (✅ [open-questions TT-12](../open-questions/README.md)). Vòng đời khoản trừ `Open` → `Used` (dùng hết bằng phiếu thu đối trừ) / `Refunded` (phần còn lại chuyển thành phải hoàn): [15](../ecommerce/15-payment/README.md) §5.6. Phiếu thu đối trừ dùng vòng đời `Recorded` / `Voided` của phiếu thu; huỷ thì số đã dùng trả lại khoản trừ. Hoá đơn của bớt / in bù theo khiếu nại: §3.5, §3.8.

---

## 4. Ghi chú về sơ đồ

- Các trạng thái viết hoa kiểu `Confirmed`, `Sample Pending`… là trạng thái chứng từ / nhiệm vụ, khớp với bảng vòng đời trong từng module; khi lệch, **bảng vòng đời trong module là chuẩn**. Trong `stateDiagram-v2`, trạng thái nhiều từ được khai báo bằng mã không dấu cách kèm nhãn hiển thị (ví dụ `state "Pending Contract" as PendingContract`).
- Sơ đồ mô tả **happy path + các nhánh ngoại lệ chính**; edge case chi tiết xem phần "Ràng buộc nghiệp vụ & Edge case" của module tương ứng.
- **Sản xuất nằm ngoài hệ thống** *(Đã chốt 2026-11-04)*: bước của **đơn vị sản xuất** (xưởng của công ty hoặc đối tác ngoài) vẽ dạng khối "ngoài hệ thống"; hệ thống chỉ quản lý **Đơn sản xuất** ([17](../ecommerce/17-order-management/README.md) §4.3, §5.3) và **nhập kho thành phẩm** ([03](../warehouse/03-receipt/README.md)). Kho không kiểm tra chất lượng khi nhập.
- **Vai trò** *(Đã chốt 2026-11-05; cập nhật 2026-11-07)*: việc phía khách là của **Sale**; Đơn sản xuất do **Điều phối sản xuất** lập, gửi và theo dõi, **Sales Manager** được báo khi gửi *(✅ Chốt lại 2026-11-20; trước đây Sales Manager duyệt và gửi)*; việc trong kho xuất (release, task, khu chờ xuất, phân xe & tài xế, xem lại / sửa kết quả giao) là của **Quản lý kho**; **Tài xế** (role `DRIVER`) ghi mốc và kết quả giao trên app *(✅ 10/12/2026)*.
- **Thùng LPN** *(Đã chốt 2026-11-04)*: mọi tồn nằm trong thùng do đơn vị sản xuất đóng sẵn; nhập, cất, di chuyển, lấy và kiểm kê đều **nguyên thùng**, xác nhận bằng quét LPN. Thùng LPN là **kiện giao** — "kiện" trong các sơ đồ giao hàng là thùng LPN, kích thước / khối lượng theo quy cách thùng của SKU ([01](../warehouse/01-product-creation/README.md), [08](../warehouse/08-packing/README.md) BR-02, BR-07).
- **Số thùng** *(Đã chốt 2026-11-05)*: "số lượng" của dòng báo giá, đơn, Đơn sản xuất, phiếu nhập trong các sơ đồ là **số thùng**; mọi thùng đúng số cái chuẩn của SKU (không có thùng lẻ), giá vẫn theo cái; phân bổ = chọn đủ N thùng theo **FIFO** (ngày nhập) ([01](../warehouse/01-product-creation/README.md) BR-11, [07](../warehouse/07-picking/README.md) BR-03).
- **Một kho xuất** *(Đã chốt 2026-11-05)*: mọi bước giữ hàng, lấy hàng, kiểm thùng, giao hàng của một đơn diễn ra tại kho xuất của đơn; Đơn sản xuất giao về kho đó. Không có chuyển kho.
- **Đội xe riêng** *(✅ 10/12/2026 — [open-questions XR-0 … XR-6](../open-questions/README.md); thay "đơn vị vận chuyển ngoài hệ thống")*: mọi đơn **giao nguyên chuyến** bằng **xe và tài xế của công ty**, không thu tiền khi giao; Dispatch Staff / Quản lý kho **phân xe & tài xế** cho chuyến; **mã chuyến** là mã duy nhất (in mã vạch trên biên bản bàn giao); tài xế bấm **mốc hành trình** và ghi **kết quả giao** trên app di động; khách chưa nhận được thì tài xế tự gọi / chờ ngoài app rồi mới ghi kết quả, mỗi shipment một lần — không giao lại tại chỗ, giao thất bại thì hàng theo xe về kho xuất (*11/12/2026*). Hệ thống không tính chi phí chuyến xe, không gọi API bên ngoài cho vận chuyển ([09](../warehouse/09-shipping/README.md)).
- **Nhà cung cấp hoá đơn điện tử** nằm ngoài hệ thống *(✅ Đã chốt 2026-11-06)*: ký số, nộp cơ quan thuế, cấp số hoá đơn; hệ thống gọi API của nhà cung cấp và tự hỏi lại kết quả ([21](../ecommerce/21-e-invoice/README.md), §3.5).
- Mũi tên **nét đứt** là nhánh phụ / sự kiện chờ (ví dụ đơn vị sản xuất phản hồi, hàng nhập kho về sau).
