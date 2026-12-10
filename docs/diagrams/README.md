# Sơ đồ luồng dữ liệu & trạng thái (Flow & State Diagrams)

Tất cả sơ đồ vẽ bằng **Mermaid**. Trên GitHub/GitLab và hầu hết trình xem Markdown, các khối ```mermaid``` được render tự động. Nếu trình xem không hỗ trợ, dán nội dung vào <https://mermaid.live>.

> **Đã chốt 2026-11-04:** kho chỉ là **kho thành phẩm**; **sản xuất nằm ngoài hệ thống** — hệ thống chỉ gửi **Đơn sản xuất (Production Order)** ([17](../ecommerce/17-order-management/README.md)) và **nhập kho thành phẩm** ([03](../warehouse/03-receipt/README.md)); kho không kiểm tra chất lượng khi nhập, chỉ đếm đủ / thiếu / thừa. Mỗi đơn có một **hợp đồng mua bán**, khách thanh toán theo **các đợt của hợp đồng** ([14](../ecommerce/14-cart-and-order/README.md), [15](../ecommerce/15-payment/README.md)).
>
> **Đã chốt 2026-11-04 (bổ sung):** **không còn hàng trơn** — mọi dòng đơn là **SKU thành phẩm riêng của khách**; **Đơn sản xuất chỉ phát sinh từ đơn bán** (lập cho phần thiếu). Thành phẩm về kho đã được **đơn vị sản xuất** **đóng thùng sẵn (LPN)**: kho nhập, cất, di chuyển, lấy và xuất **nguyên thùng**, không mở thùng, không lấy lẻ. **Thùng LPN chính là kiện giao**: khâu đóng gói thay bằng **Kiểm thùng & Dán nhãn giao hàng** ([08](../warehouse/08-packing/README.md)) — không chọn loại kiện, không cân đo, không niêm phong.
>
> **Đã chốt 2026-11-05:** khách sỉ **đặt theo số thùng** (báo giá, đơn, hợp đồng, Đơn sản xuất ghi **số thùng**, kèm số cái); **giá vẫn theo cái**, MOQ và bậc giá theo số thùng ([01](../warehouse/01-product-creation/README.md) BR-11, [14](../ecommerce/14-cart-and-order/README.md) BR-08). **Mọi thùng đúng số cái chuẩn** của SKU: kho đếm số thùng, **thùng lệch số chuẩn không nhận** ([03](../warehouse/03-receipt/README.md) BR-13); không còn thùng lẻ. Giữ hàng / phân bổ một dòng = **chọn đủ N thùng** theo **FIFO** (ngày nhập); thiếu thùng thì phần thiếu (tính theo thùng) đi Đơn sản xuất ([07](../warehouse/07-picking/README.md) BR-03).
>
> **Đã chốt 2026-11-05 (bổ sung):**
> - **Vai trò:** **Nhân viên Sale** chọn kho xuất *(✅ 2026-12-06: khi hệ thống không tự chọn được kho của báo giá; đổi khi còn đổi được)*, treo / gỡ treo đơn, cho phép giao một phần, nhắc khách duyệt mẫu in (thẻ do hệ thống tự đăng) và báo tiến độ cho khách. *(✅ Cập nhật 2026-11-07:)* **Điều phối sản xuất** lập và theo dõi Đơn sản xuất (ghi nhận `Accepted`, tiến độ, mẫu in, đóng thiếu / huỷ, Đơn sản xuất bù). **Quản lý kinh doanh (Sales Manager)** duyệt và gửi Đơn sản xuất *(✅ Chốt lại 2026-11-20: Điều phối sản xuất gửi, không duyệt; Sales Manager được báo khi Đơn sản xuất được gửi)*. **Quản lý kho** của kho xuất release đơn, tạo task và giao người, quyết định khu chờ xuất, chuyển task sang khu xuất hàng (`DISPATCH`), ghi nhận kết quả giao. Không còn role Điều phối đơn hàng hay Inventory Planner.
> - **Đơn sản xuất** (tên cũ "Yêu cầu sản xuất") là **một chứng từ chung** cho xưởng của công ty và đối tác ngoài, gửi qua **kênh kết nối** của đơn vị sản xuất; Đơn sản xuất bật cờ **cần duyệt mẫu in** phải được khách duyệt mẫu trước khi in hàng loạt ([17](../ecommerce/17-order-management/README.md) §4.3).
> - **Mỗi đơn bán có đúng một kho xuất**; mọi Đơn sản xuất của đơn có kho nhận = kho xuất; không tách giao từ hai kho, **không có chuyển kho** (module chuyển kho giữa các kho đã bỏ) ([17](../ecommerce/17-order-management/README.md) BR-22, [20](../warehouse/20-inventory-control/README.md) BR-17).
> - Ly / bao bì **không có hạn dùng**: không FEFO, không cảnh báo cận hạn; **lô bắt buộc** — hệ thống tự gán lô = mã Đơn sản xuất khi nhập kho, hàng hoàn giữ lô gốc.
> - **Sức chứa kho** đo bằng thể tích (m³) kèm tải trọng — thể tích vị trí **hệ thống tự tính** (bin: kích thước × chiều cao lọt của tầng; khu vực không có sức chứa — chốt lại 2026-11-13); **Bảng sức chứa kho** (có %, xem theo zone / kệ / khu, nhân hệ số sử dụng của kho) cảnh báo (không chặn) khi lập Đơn sản xuất / chọn kho xuất; kho đầy thì hàng về được cất vào khu tạm `OVERFLOW` ([06](../warehouse/06-warehouse-map-slotting/README.md) §4.6).
> - **Sàn không hiển thị giá**; Sale lập báo giá theo **giá gợi ý** từ bảng giá riêng nội bộ (*✅ 2026-11-26:* không có thì giá chuẩn của quy cách; giảm quá ngưỡng thì Quản lý kinh doanh duyệt giá — §3.1); mẫu mới có **dòng phí khuôn / bản in**, hợp đồng ghi **số lần in mẫu miễn phí** ([13](../ecommerce/13-catalog/README.md), [14](../ecommerce/14-cart-and-order/README.md)).
> - **Hàng hoàn** (RTO, hàng khách trả) nhập lại qua **phiếu nhập loại Hàng hoàn** vào khu `QUARANTINE` ([03](../warehouse/03-receipt/README.md)).
> - **Không còn khu kiểm thùng riêng:** kiểm thùng & dán nhãn giao hàng làm tại **khu xuất hàng (`DISPATCH`)** — thùng lấy xong đưa thẳng về đây, kiểm, dán nhãn tại chỗ, gom shipment, chờ xe. Đích lấy hàng là `DISPATCH` (mặc định) hoặc `STAGING` ([06](../warehouse/06-warehouse-map-slotting/README.md) BR-22, [07](../warehouse/07-picking/README.md)).
>
> **Đã chốt 2026-11-05 (khách tự thiết kế):** **chỉ khách tự thiết kế** trên app — trên **khuôn 2D** của quy cách (cấu hình in do Quản lý kinh doanh khai báo — [01](../warehouse/01-product-creation/README.md) §4.10), có **xem trước 3D**; bỏ luồng khách đưa mẫu cho Sale, nhân viên thiết kế hộ *(✅ Chốt lại 2026-11-30: bỏ việc Sale thiết kế hộ khách - chỉ khách tự thiết kế (thay phần tương ứng của quyết định 2026-11-29))*. Gửi duyệt → hệ thống **preflight** → **Quản lý kinh doanh** *(✅ Chốt lại 2026-11-20: nay Điều phối sản xuất)* duyệt kỹ thuật & kiểm duyệt nội dung → hệ thống **xuất file in PDF/X** *(✅ Chốt lại 2026-12-01: nay chốt **file mô tả thiết kế** do trình thiết kế xuất khi gửi duyệt; đơn vị sản xuất tự dựng bản in)*, chốt snapshot, sinh SKU riêng. Vòng đời bản thiết kế `Draft` / `Pending Review` / `Approved` / `Archived`. Đặt hàng từ bản thiết kế = **yêu cầu báo giá** gửi Sale ([12](../ecommerce/12-product-design/README.md), §3.1).
>
> **✅ Đã chốt 2026-11-05 (giao hàng):** **bỏ gửi kiện qua hãng** — **mọi đơn giao nguyên chuyến**, đi qua kế hoạch xếp hàng 3D; bỏ bước Sale chọn cách giao. Mỗi xe / chuyến có **mã chuyến nội bộ** (gửi bên vận chuyển khi đặt xe) và **mã vận đơn** (**bắt buộc có trước khi xác nhận bàn giao**; *từ 04/12/2026 do hệ thống sinh khi đặt xe, không nhập tay / từ file*). **Mốc hành trình** và kết quả giao do **Quản lý kho ghi tay** khi bên vận chuyển báo lại; bên vận chuyển báo sai thì Quản lý kho sửa tay kèm lý do ([09](../warehouse/09-shipping/README.md) §4.1, §4.4, §4.5). Hệ thống không gọi API bên vận chuyển, không nhận webhook *(Quyết định 02/12/2026)*.
>
> ~~**✅ Đã chốt 2026-11-06 (đặt xe qua API bên vận chuyển):** thêm kiểu kết nối **tích hợp API đặt xe** cho đơn vị vận chuyển xe tải / van nội thành. Ghi nhận đặt xe → **hệ thống tạo đơn ở bên vận chuyển**: mỗi chuyến một đơn, điểm 0 là kho xuất, **mỗi shipment một điểm giao**; mã đơn ở bên vận chuyển là mã vận đơn của chuyến; kết quả giao về **theo từng điểm giao** qua webhook (xác thực bằng header). Hãng khác giữ cách cũ ([09](../warehouse/09-shipping/README.md) §4.1, §4.2 bước 6, §4.5, BR-29; §2.2).~~ *(Bỏ — Quyết định 02/12/2026: không còn đặt xe qua API bên vận chuyển.)*
>
> **Quyết định 02/12/2026 (giao hàng khai báo tay — [open-questions E28](../open-questions/README.md)):** kho đặt xe ngoài hệ thống rồi khai báo tay hãng, **giá đã thoả thuận** (bắt buộc), biển số, tài xế, mã vận đơn; hệ thống không gọi API bên vận chuyển, không nhận webhook. Mốc hành trình và kết quả giao do Quản lý kho ghi. Bỏ ngân sách chuyến, duyệt vượt ngân sách và báo cáo lãi lỗ vận chuyển; bỏ gợi ý phí giao lại (báo giá **giữ** ước tính ngân sách vận chuyển với giá thuê xe và % dự phòng, và gợi ý địa chỉ Goong — [open-questions E29](../open-questions/README.md)) ([09](../warehouse/09-shipping/README.md), [14](../ecommerce/14-cart-and-order/README.md) BR-34).
>
> **✅ Quyết định 04/12/2026 (đặt xe không chọn hãng — [open-questions §K](../open-questions/README.md)):** ghi nhận đặt xe **không chọn hãng** (biển số, tài xế, giá đã thoả thuận chưa VAT bắt buộc, ghi chú; form hiện chỉ đọc loại xe, kích thước thùng xe, tải trọng); **mã vận đơn do hệ thống sinh khi đặt xe** ([09 §4.4](../warehouse/09-shipping/README.md)); khách chỉ thấy biển số, mã vận đơn, mốc hành trình.
>
> **✅ Đã chốt 2026-11-06 (hoá đơn điện tử):** hệ thống **tự phát hành hoá đơn VAT điện tử** qua **API của nhà cung cấp hoá đơn điện tử** ([21](../ecommerce/21-e-invoice/README.md)): mỗi **shipment `Delivered`** sinh một hoá đơn nháp, **Kế toán bấm phát hành**, hệ thống **hỏi lại kết quả** (nhà cung cấp không có webhook); hoá đơn đã phát hành chỉ thay đổi bằng **điều chỉnh / thay thế**. Hoá đơn **không theo đợt thanh toán** (§3.1, §3.5).

Mục lục:

1. [Luồng nhập kho thành phẩm: Đơn sản xuất (gửi, duyệt mẫu in) → Nhập kho theo thùng LPN → Putaway](#1-luồng-nhập-kho-thành-phẩm) — kèm nhập hàng hoàn vào khu `QUARANTINE` (§1.3)
2. [Luồng Fulfillment: Order → chọn kho xuất, kiểm tồn (Đơn sản xuất) → Picking nguyên thùng → (Khu chờ xuất) → Kiểm thùng & Dán nhãn giao hàng → Shipping](#2-luồng-fulfillment) — kèm vòng đời Đơn sản xuất (§2.3), phiên kiểm thùng & thùng giao (§2.4) và kế hoạch chuyến xe (§2.5)
3. [Phụ lục: Luồng bán sỉ theo hợp đồng, vòng đời đơn hàng, hợp đồng & đợt thanh toán, di chuyển nguyên thùng trong một kho, hoá đơn điện tử (§3.5), ca giao thất bại — hàng hoàn không do lỗi bên vận chuyển (§3.6)](#3-phụ-lục)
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

Chi tiết: [03 · Nhập kho §4.2](../warehouse/03-receipt/README.md), [09 · Shipping §4.3](../warehouse/09-shipping/README.md), [17 · Order Management §4.10](../ecommerce/17-order-management/README.md), [20 · Inventory Control §4.4, §4.8](../warehouse/20-inventory-control/README.md). *(Đã chốt 2026-11-05)* Hàng bên vận chuyển hoàn về (RTO) và hàng khách trả theo yêu cầu trả hàng đã duyệt (RMA) **luôn** nhập lại kho qua phiếu loại **Hàng hoàn** (`RETURN`), vào thẳng khu `QUARANTINE` — không qua `RECEIVING`, không cộng thẳng vào tồn khả dụng ([03](../warehouse/03-receipt/README.md) BR-14, [20](../warehouse/20-inventory-control/README.md) BR-15).

```mermaid
flowchart TD
    RTO(["Shipment Delivery Failed, bên vận chuyển hoàn kiện về kho xuất<br/>shipment Returned: Quản lý kho ghi tay — 09"]) --> RT_CREATE
    RMA(["Khách trả hàng, Sale duyệt yêu cầu trả<br/>phát hành RMA, khách gửi hàng về kho xuất — 17"]) --> RT_CREATE
    RT_CREATE["NV kho tạo phiếu nhập Hàng hoàn — Draft<br/>tham chiếu một shipment hoàn về hoặc một RMA<br/>chọn khu QUARANTINE của kho"] --> RT_SCAN["Quét LPN từng thùng hoàn về<br/>giữ nguyên mã LPN, SKU, lô, số cái chuẩn / thùng<br/>ghi chú tình trạng bên ngoài nếu có"]
    RT_SCAN --> RT_BELONG{"Thùng thuộc shipment / đơn<br/>được tham chiếu?"}
    RT_BELONG -->|Không| RT_REJ["Từ chối thùng đó"]
    RT_REJ --> RT_SCAN
    RT_BELONG -->|"Có — quét xong"| RT_CONFIRM["Xác nhận phiếu hàng hoàn — Closed, không mở nhiệm vụ cất<br/>thùng Consumed → In Stock tại khu QUARANTINE<br/>tồn Quarantine, không thuộc ATP<br/>báo 17 hàng đã về"]
    RT_CONFIRM --> RT_WHY{"Shipment hoàn về do ai?"}
    RT_WHY -->|"Do bên vận chuyển: LOST, DAMAGED / khách trả theo RMA / đơn có RMA còn mở"| RT_MONEY["Căn cứ đơn Returned và hoàn tiền — 15"]
    RT_WHY -->|"Mọi lý do khác, kể cả OTHER và không lý do — 2026-12-01"| RT_HOLD["Chỉ nhập hàng, không động tiền<br/>đơn treo DELIVERY_FAILED tới khi Sale quyết định ca — 17 §4.15<br/>treo khác tạm dừng"]
    RT_WHY -->|"Sale đã chấm dứt ca trước khi hàng về — 2026-12-01"| RT_BOOK["Chỉ nhập hàng<br/>không treo đơn, không ca mới, không phí lần hai"]
    RT_MONEY --> RT_DECIDE{"Quản lý kho quyết định<br/>từng thùng"}
    RT_HOLD --> RT_DECIDE
    RT_BOOK --> RT_DECIDE
    RT_DECIDE -->|"Dùng được — gỡ cách ly"| RT_PA["Mở nhiệm vụ cất — 05<br/>tồn vẫn Quarantine tới khi cất xong"]
    RT_PA --> RT_AVAIL(["Cất lên bin → tồn Available<br/>dùng cho đơn sau của chính khách sở hữu SKU, FIFO<br/>ca còn mở: giữ theo SKU cho chuyến giao lại của đơn,<br/>chỉ sau khi thùng của chính ca cất xong, đúng số đã về"])
    RT_DECIDE -->|"Không dùng được"| RT_WO(["Ghi giảm cả thùng bằng điều chỉnh tồn có duyệt — 20<br/>lỗi sản xuất đổi trả với đơn vị sản xuất ngoài hệ thống"])
```

> ✅ Đã chốt 2026-11-05: phiếu hàng hoàn lập tại **kho xuất của đơn**, đóng ngay khi xác nhận; thùng hoàn về thiếu so với shipment / RMA thì xác nhận các thùng thực có, phần thiếu xử lý ngoài hệ thống; thùng đã bị mở vẫn nhận vào cách ly; thùng giữ mã LPN gốc, ngày nhập dùng cho FIFO là ngày nhập lại; gỡ cách ly mở nhiệm vụ cất, tồn vẫn `Quarantine` tới khi cất xong. Xem [open-questions](../open-questions/README.md).
>
> ✅ Chốt lại 2026-12-01 (hàng hoàn không do lỗi bên vận chuyển — [open-questions D58](../open-questions/README.md)): shipment hoàn về **không do lỗi bên vận chuyển** thì phiếu hàng hoàn **chỉ nhập hàng** (không đóng số lượng, không hoàn tiền), hàng giữ (theo SKU) cho chuyến giao lại trong lúc ca còn mở, đơn treo `DELIVERY_FAILED` chờ Sale quyết định (sau chấm dứt, thùng là tồn tự do của SKU riêng của khách) — §3.6, [17](../ecommerce/17-order-management/README.md) §4.15. Lỗi do bên vận chuyển giữ luật cũ. *(✅ 2026-12-01 theo backend)* Ca đã chấm dứt trước khi hàng về → phiếu chỉ nhập hàng; đơn có yêu cầu trả hàng còn mở → vẫn tất toán như luật cũ.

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
    WH_SELECT --> CHECK["Hệ thống kiểm tồn SKU riêng khả dụng tại kho xuất, theo số thùng<br/>hàng dư từ đơn trước, hàng trả đã gỡ cách ly<br/>giữ đủ N thùng của dòng, hoặc số thùng có sẵn<br/>thùng đã giữ tính cho đợt giao sớm nhất trước"]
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

    PAY_WARN --> FTL["Giao nguyên chuyến — mọi đơn<br/>Load Planning 3D theo quy cách thùng — kế hoạch Confirmed<br/>tắt ghép đơn: một kế hoạch một khách, một địa chỉ<br/>mỗi xe một chuyến, sinh mã chuyến nội bộ"]
    FTL --> APPT{"Mọi shipment trên xe đã có lịch hẹn nhận hàng?<br/>Quản lý kinh doanh ghi, 10/12/2026"}
    APPT -->|"Chưa — chặn ghi nhận đặt xe"| APPT_IN["Quản lý kinh doanh hẹn với khách, ghi lịch hẹn:<br/>ngày, khung giờ, người nhận, kênh xác nhận"]
    APPT_IN --> APPT
    APPT -->|Có| BOOK["Đặt xe với bên vận chuyển ngoài hệ thống theo lịch hẹn, gửi họ mã chuyến nội bộ<br/>ghi nhận đặt xe (không chọn hãng): giá đã thoả thuận chưa VAT bắt buộc,<br/>biển số, tài xế, ghi chú; hệ thống sinh mã vận đơn — chuyến Vehicle Booked"]
    BOOK --> WAYBILL{"Chuyến đã có mã vận đơn,<br/>tài xế, biển số?"}
    WAYBILL -->|"Chưa — chặn xác nhận bàn giao"| WB_IN["Điền biển số, tài xế (mã vận đơn do hệ thống sinh):<br/>nhập tay / nhập hàng loạt từ file"]
    WB_IN --> WAYBILL
    WAYBILL -->|Có| PRINT["In bộ chứng từ bàn giao — một PDF:<br/>02-VT từng đơn → biên bản bàn giao → biên bản giao nhận từng shipment → sơ đồ xếp<br/>ghi người / lúc; đổi lô, địa chỉ, tài xế, biển số, mã vận đơn → in lại"]
    PRINT --> TICK["Tick đủ chứng từ của lần in"]
    TICK --> GATE{"Đợt BEFORE_DELIVERY áp cho shipment đã Paid<br/>(hoặc Sale cho phép đợt giao đi trước khi trả)?<br/>đơn không treo, không thùng Cần in lại nhãn"}
    GATE -->|Chưa| BLOCK["Từ chối xác nhận bàn giao cả chuyến<br/>gỡ lô đó khỏi xe (Gỡ lô khỏi xe — tính lại sơ đồ xe, in lại bộ), lô chờ ở khu DISPATCH<br/>hoặc chờ Kế toán ghi nhận đủ tiền"]
    BLOCK -.-> GATE
    GATE -->|Rồi| HANDOVER["Xác nhận bàn giao — tất cả hoặc không, ký trên giấy<br/>Shipment: Handed Over, chuyến Dispatched"]
    HANDOVER --> SHIPPED["Đơn: Shipped, hoặc Partially Fulfilled nếu còn phần / đợt giao chưa giao<br/>khách nhận thông báo đã bàn giao: biển số, mã vận đơn<br/>không thu tiền khi giao"]

    SHIPPED --> MANUAL["Bên vận chuyển báo lại ngoài hệ thống, Quản lý kho ghi tay<br/>đã lấy hàng / đang giao: ghi mốc hành trình theo chuyến, không đổi trạng thái"]
    MANUAL --> RESULT{"Kết quả giao"}
    RESULT -->|"Thành công, kèm POD bắt buộc (1–5 file)<br/>chép bảo lưu của khách nếu có"| DELIVERED["Đơn: Delivered<br/>đợt AFTER_DELIVERY đến hạn — công nợ phải thu"]
    RESULT -->|"Nhận một phần: biên bản ghi từ chối / thiếu thùng, 10/12/2026"| EXC["Shipment: Delivered with Exceptions — ghi từng thùng nhận / từ chối / thiếu, kèm POD<br/>đã giao và hoá đơn theo số thùng nhận; thùng từ chối theo xe về, nhập phiếu Hàng hoàn<br/>phần từ chối / thiếu bên bán còn nợ — đợt giao còn Đang giao (xử lý chốt ở đợt 2)"]
    RESULT -->|"Thất bại, có lý do"| FAILED["Đơn: Delivery Failed"]
    FAILED -->|"Bên vận chuyển giao lại thành công, Quản lý kho ghi"| DELIVERED
    DELIVERED -.->|"Bên vận chuyển báo sai: Quản lý kho sửa tay, có lý do"| FAILED
    FAILED -->|"Hàng hoàn về kho xuất — lỗi do bên vận chuyển"| RTO(["Đơn: Returned — nhập lại qua phiếu Hàng hoàn vào QUARANTINE, §1.3<br/>xử lý hoàn tiền"])
    FAILED -->|"Bên vận chuyển báo hoàn hàng — không do lỗi bên vận chuyển, 2026-12-01"| RTO_HOLD["Ca giao thất bại chờ Sale quyết định, §3.6<br/>mở khi bên vận chuyển báo, hàng đang trên đường về; đợt sau không release<br/>kho nhận hàng, phiếu chỉ nhập hàng, §1.3 → Đơn: On Hold, lý do DELIVERY_FAILED"]
    RTO_HOLD --> RTO_DEC{"Sale ghi quyết định"}
    RTO_DEC -->|"Giao lại riêng / giao kèm đợt sau, chỉ sau khi kho nhận hàng<br/>nhập phí giao lại, 0 được; rút lại được trước release"| REDELIVER["Shipment mới cùng đơn, cùng đợt<br/>kèm đợt sau: đợt đó release được ngay, cùng kho<br/>hàng hoàn đi trên một xe chở đợt đó<br/>release, lấy hàng, kiểm thùng, xếp xe, bàn giao"]
    REDELIVER --> SHIPPED
    RTO_DEC -->|"Chấm dứt — từ lúc bên vận chuyển báo, thoả thuận hoặc thông báo"| TERMINATE(["Đóng phần chưa giao, kể cả hàng còn trên đường về<br/>phí huỷ theo điều khoản huỷ, thừa hoàn, thiếu thành công nợ"])
    DELIVERED --> AUTO["Mỗi đêm: sau 7 ngày, mọi đợt Paid,<br/>không có yêu cầu trả hàng, mọi lần giao có hoá đơn phát hành — Đơn: Completed"]
    AUTO --> CLOSED(["Sau 30 ngày: Closed"])
```

### 2.2. Sequence diagram (trình tự tác nhân)

```mermaid
sequenceDiagram
    autonumber
    actor SALE as Sale
    actor SM as Quản lý kinh doanh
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
    participant CARRIER as Bên vận chuyển (ngoài hệ thống)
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
    DISP->>SHIP: Load Planning 3D → kế hoạch Confirmed, mỗi xe một chuyến (mã chuyến nội bộ)
    SM->>SHIP: Ghi lịch hẹn nhận hàng đã xác nhận với khách cho từng shipment (10/12/2026) — thiếu thì không ghi nhận đặt xe được
    DISP->>CARRIER: Đặt xe (ngoài hệ thống) theo lịch hẹn, gửi bên vận chuyển mã chuyến nội bộ
    DISP->>SHIP: Ghi nhận đặt xe (không chọn hãng): giá đã thoả thuận chưa VAT (bắt buộc), biển số, tài xế, ghi chú → chuyến Vehicle Booked, hệ thống sinh mã vận đơn
    DISP->>SHIP: Nhập biển số, tài xế nếu chưa có (hàng loạt từ file hoặc nhập tay)
    DISP->>SHIP: In bộ chứng từ bàn giao (02-VT, biên bản bàn giao, biên bản giao nhận, sơ đồ xếp), tick đủ chứng từ
    SHIP->>SHIP: Kiểm chuyến đã có mã vận đơn, tài xế, biển số (chưa có → chặn in / xác nhận bàn giao)
    DISP->>PAY: Kiểm mọi đợt BEFORE_DELIVERY đã Paid
    opt Còn đợt BEFORE_DELIVERY chưa Paid
        PAY-->>DISP: Từ chối bàn giao (danh sách đơn, số tiền còn thiếu)
        CUST->>ACC: Chuyển khoản đợt BEFORE_DELIVERY
        ACC->>PAY: Đối chiếu sao kê, lập phiếu thu cho đợt → đợt Paid, mở chặn
    end
    DISP->>CARRIER: Xác nhận bàn giao → shipment Handed Over, chuyến Dispatched
    SHIP-->>OM: Shipped
    OM-->>CUST: Thông báo đã bàn giao vận chuyển (biển số, mã vận đơn theo từng xe)
    CARRIER-->>CUST: Giao hàng (ngoài hệ thống, không thu tiền)
    CUST->>CUST: Đếm số thùng, xem ngoại quan, ghi bảo lưu lên biên bản giao nhận rồi ký — rủi ro chuyển sang khách khi ký (10/12/2026)
    opt Bên vận chuyển báo mốc hành trình (ngoài hệ thống)
        CARRIER-->>WM: Đã lấy hàng, đang giao
        WM->>SHIP: Ghi mốc hành trình theo chuyến (mỗi mốc một lần), không đổi trạng thái đơn
    end
    alt Giao thành công
        CARRIER-->>WM: Báo đã giao (ngoài hệ thống)
        WM->>SHIP: Ghi tay giao thành công (ngày giao, POD bắt buộc 1–5 file, chép bảo lưu nếu có)
        SHIP->>OM: Delivered
        OM->>PAY: Đợt AFTER_DELIVERY đến hạn (công nợ phải thu)
        CUST->>ACC: Chuyển khoản theo kỳ hạn
        ACC->>PAY: Ghi nhận theo sao kê → đợt Paid
        OM->>OM: Sau 7 ngày, mọi đợt Paid, mọi lần giao có hoá đơn phát hành → Completed, sau 30 ngày → Closed
    else Nhận một phần — biên bản ghi từ chối / thiếu thùng (10/12/2026)
        CARRIER-->>WM: Báo đã giao, gửi biên bản đã ký (ngoài hệ thống)
        WM->>SHIP: Ghi Delivered with Exceptions: từng thùng nhận / từ chối / thiếu, bảo lưu, POD
        SHIP->>OM: Đã giao theo số thùng nhận — phần từ chối / thiếu còn nợ khách — xử lý chốt ở đợt 2
        CARRIER->>DISP: Thùng bị từ chối theo xe về kho xuất, nhập qua phiếu Hàng hoàn
    else Giao thất bại
        CARRIER-->>WM: Báo giao thất bại (ngoài hệ thống)
        WM->>SHIP: Ghi tay giao thất bại kèm lý do
        SHIP->>OM: Delivery Failed (kèm lý do)
        CARRIER->>DISP: Hoàn hàng về kho xuất (RTO)
        SHIP->>OM: Returned (Quản lý kho ghi khi bên vận chuyển báo hoàn hàng) — nhập lại qua phiếu Hàng hoàn vào QUARANTINE (§1.3)
        alt Lỗi do bên vận chuyển (LOST, DAMAGED)
            OM->>PAY: Đơn Returned, xử lý hoàn tiền (15) — luật cũ
        else Không do lỗi bên vận chuyển (mọi lý do trừ thất lạc, hư hỏng) — 2026-12-01
            OM->>OM: Mở ca giao thất bại chờ Sale ngay khi bên vận chuyển báo hoàn hàng, đợt sau không release — kho xác nhận phiếu Hàng hoàn (chỉ nhập hàng, không động tiền) thì đơn On Hold, lý do DELIVERY_FAILED, treo khác tạm dừng
            SALE-->>CUST: Liên hệ khách (ngoài hệ thống / chat) — hệ thống chỉ đăng thẻ Giao không thành công vào chat
            alt Giao lại riêng / giao kèm đợt sau (chỉ sau khi kho nhận hàng)
                SALE->>OM: Ghi nguyên nhân thực tế, quyết định, phí giao lại (chưa thuế, 0 được, Sale tự nhập) — rút lại được trước release
                WM->>SHIP: Release shipment mới chở hàng hoàn (cùng đơn, cùng đợt — kèm đợt sau thì đợt đó release được ngay, cùng kho, cùng lúc, hàng hoàn trên một xe chở đợt đó), giao như thường
                SHIP->>PAY: Chuyến Delivered (hoàn về lần nữa thì theo nguyên nhân Sale ghi trên ca mới) — phí giao lại > 0 thành khoản phí có thuế GTGT, vào dư nợ (thất lạc, hư hỏng, đơn đã chấm dứt, nguyên nhân khác thì bỏ phí)
            else Chấm dứt (từ lúc bên vận chuyển báo hoàn hàng)
                SALE->>OM: Ghi chấm dứt, căn cứ thoả thuận hoặc thông báo, nhập phí huỷ theo điều khoản huỷ (0 được)
                OM->>PAY: Đóng phần chưa giao, kể cả hàng còn trên đường về, chỉ huỷ việc hàng chưa rời kho — phí huỷ trừ tiền đã thu, thừa hoàn, thiếu thành khoản phí huỷ
            end
        end
    end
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

Chi tiết: [09 · Shipping §4.2, §5.3](../warehouse/09-shipping/README.md#42-giao-nguyên-chuyến--lập-kế-hoạch-xếp-hàng-3d-load-planning). Dùng cho **mọi đơn** — mọi đơn giao nguyên chuyến, không còn gửi kiện qua hãng *(✅ Đã chốt 2026-11-05)*: kế hoạch chứa nguyên shipment `Ready to Dispatch` đã kiểm thùng, thuộc **một kho** (kho xuất của các đơn); một kế hoạch / một xe chở được nhiều đơn — *(✅ Chốt lại 2026-12-01)* khi tắt **ghép đơn trên xe** (mặc định) thì chỉ đơn của cùng khách tới cùng địa chỉ ([09](../warehouse/09-shipping/README.md) BR-34). Đặt xe lưu **giá đặt** đã thoả thuận *(không còn ngân sách chuyến và duyệt vượt — Quyết định 02/12/2026)* ([09](../warehouse/09-shipping/README.md) BR-32, §5.4). **Kiện là thùng LPN**, kích thước / khối lượng theo quy cách thùng của SKU ([09](../warehouse/09-shipping/README.md) BR-17). Khi chốt, mỗi xe là một chuyến bàn giao có **mã chuyến nội bộ** (`Planned` → `Vehicle Booked` → `Dispatched` — không còn `Loading`, *✅ 04/12/2026* — [09](../warehouse/09-shipping/README.md) §5.2); chuyến phải có **mã vận đơn** (file / nhập tay) trước khi xác nhận bàn giao ([09](../warehouse/09-shipping/README.md) BR-23). **Khoá từ khi xe đầu tiên bàn giao** *(✅ 04/12/2026)*: chưa xe nào bàn giao thì mở lại về `Planned` hoặc huỷ kế hoạch (huỷ các chuyến, kể cả đã đặt xe); đã có xe bàn giao thì không mở lại / huỷ cả kế hoạch — xe còn lại không đi được thì **huỷ đặt xe**, **gỡ lô khỏi xe** đã đặt (lô về `DISPATCH` chờ kế hoạch khác, chỉ xe đó tính lại sơ đồ, in lại bộ chứng từ) hoặc **bỏ xe `Planned` khỏi kế hoạch** khi mọi xe khác đã rời kho ([09](../warehouse/09-shipping/README.md) BR-14, BR-40). Không còn huỷ có kiểm soát / quét dỡ.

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
    state "Delivery Failed" as DeliveryFailed
    state "Return Requested" as ReturnRequested
    state "Partially Refunded" as PartiallyRefunded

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
    Shipped --> Delivered: Mọi thùng khách đã nhận (lần giao có thùng từ chối / thiếu giữ đơn ở Shipped)
    Shipped --> DeliveryFailed
    PartiallyFulfilled --> Delivered
    PartiallyFulfilled --> DeliveryFailed
    DeliveryFailed --> Delivered: Giao lại thành công / sửa tay
    Delivered --> DeliveryFailed: Quản lý kho sửa tay (bên vận chuyển báo sai, có lý do)
    DeliveryFailed --> PartiallyFulfilled
    DeliveryFailed --> Returned: Hàng hoàn do bên vận chuyển nhập lại qua 03
    PartiallyFulfilled --> Returned
    PartiallyFulfilled --> PartiallyRefunded: Hoàn tiền shipment hoàn về do bên vận chuyển, các shipment khác đã giao
    DeliveryFailed --> OnHold: Kho nhận hàng hoàn không do lỗi bên vận chuyển, treo DELIVERY_FAILED
    PartiallyFulfilled --> OnHold: Kho nhận hàng hoàn của một shipment, không do lỗi bên vận chuyển
    OnHold --> PartiallyFulfilled: Sale quyết giao lại / chấm dứt khi đã giao một phần
    OnHold --> Returned: Sale chấm dứt, chưa giao được gì
    Delivered --> Completed: Tự động sau 7 ngày, mọi đợt đã thu
    Delivered --> ReturnRequested
    ReturnRequested --> Delivered: Từ chối
    ReturnRequested --> Returned
    Returned --> Refunded
    Returned --> PartiallyRefunded
    Completed --> Closed: Sau 30 ngày
    Refunded --> Closed: Sau 30 ngày
    PartiallyRefunded --> Closed: Sau 30 ngày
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

> **Sale** treo tay (`On Hold`) được từ `Confirmed`, `Awaiting Stock`, `Ready to Fulfill`, `Picking`, `Partially Fulfilled`, `Packed`; gỡ treo quay về đúng trạng thái trước đó ([17](../ecommerce/17-order-management/README.md) §4.9); treo do tín dụng do Kế toán duyệt. Sơ đồ chỉ vẽ nhánh treo tín dụng để dễ đọc. `Packed` = **đã kiểm đủ thùng & dán nhãn giao hàng** ([08](../warehouse/08-packing/README.md)). Mốc hết huỷ là khi **xe đầu tiên chở hàng của đơn được bàn giao** (08 BR-04, 17 BR-12): từ đó đơn không huỷ được, không đổi địa chỉ giao; nhãn không khoá. `Packed` vẫn huỷ được (thùng về kệ). `Returned` = hàng đã về kho qua phiếu nhập Hàng hoàn, nằm ở khu `QUARANTINE` (§1.3). *(✅ Chốt lại 2026-12-01)* Hàng hoàn **không do lỗi bên vận chuyển** không đưa đơn tới `Returned` khi nhận hàng mà treo `DELIVERY_FAILED` chờ Sale quyết định (§3.6); `Returned` sau đó chỉ khi Sale chấm dứt mà chưa giao được gì (⚠️ [open-questions D58](../open-questions/README.md) điểm D). `Shipped` / `Delivered` / `Delivery Failed` / `Returned` do **Quản lý kho ghi tay** khi bên vận chuyển báo lại ([09](../warehouse/09-shipping/README.md) §4.3) *(Quyết định 02/12/2026)*. `Delivered` → `Delivery Failed` chỉ khi Quản lý kho **sửa tay** kèm lý do vì bên vận chuyển báo sai, đơn chưa hoàn tất.

> ⚠️ Giả định: sửa tay `Delivered` ↔ `Delivery Failed` khi đơn chưa hoàn tất; đợt `AFTER_DELIVERY` tính lại theo kết quả mới ([17](../ecommerce/17-order-management/README.md) §5.1). Xem [open-questions E17](../open-questions/README.md).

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

    SHIP->>SYS: Shipment Delivered (ngày giao Quản lý kho ghi = ngày lập)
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

> Trả hàng được duyệt hoàn tiền ([17](../ecommerce/17-order-management/README.md) §4.10) → nháp **điều chỉnh giảm**; Quản lý kho sửa `Delivered` → `Delivery Failed` sau khi đã phát hành → nháp **điều chỉnh giảm toàn bộ** (⚠️ giả định — [open-questions G12, G13](../open-questions/README.md)). **Ngày lập hoá đơn = ngày giao Quản lý kho ghi** theo bên vận chuyển báo lại (✅ đã chốt 2026-11-06 — [G8](../open-questions/README.md); cập nhật Quyết định 02/12/2026). Dòng phí nằm ở hoá đơn đầu tiên của đơn: ⚠️ giả định ([G9](../open-questions/README.md)). *(✅ 2026-12-01)* **Phí giao lại** của hàng hoàn không do lỗi bên vận chuyển là dòng phí trên hoá đơn của **shipment chở hàng hoàn** ([21](../ecommerce/21-e-invoice/README.md) BR-16).

### 3.6. Ca giao thất bại — hàng hoàn không do lỗi bên vận chuyển *(✅ Đã chốt 2026-12-01)*

Chi tiết: [17 · Order Management §4.15, §5.7](../ecommerce/17-order-management/README.md), [open-questions D58](../open-questions/README.md). Ca mở khi bên vận chuyển báo hoàn hàng **không do lỗi bên vận chuyển** (mọi lý do trừ `LOST`, `DAMAGED` — kể cả `OTHER` và không có lý do) — Sale thấy ca trong lúc hàng đang trên đường về: đợt sau không release; kho xác nhận phiếu nhập hàng hoàn thì đơn treo `DELIVERY_FAILED` (treo khác tạm dừng) tới khi ca đang mở cuối cùng được quyết. *(✅ Chốt chi tiết 2026-12-01 theo backend)* Giao lại chỉ **sau khi kho nhận hàng** (riêng; hoặc kèm một đợt sau **release được ngay**, **cùng kho** — release cùng lúc, hàng hoàn đi trong kế hoạch xếp xe của đợt, trên **một xe chở đợt đó** — đợt dùng được nhiều xe, đi riêng chỉ khi cho giao một phần; nhiều shipment hoàn về đi kèm được cùng một đợt), đi bằng **shipment mới** của cùng đơn, cùng đợt; rút lại được **trước release** (nhả hàng giữ thừa, N ngày vẫn tính từ ngày hàng về). Sale **bắt buộc nhập phí giao lại** (chưa thuế, 0 được, hệ thống không gợi ý — Quyết định 02/12/2026; > 0 chỉ khi lỗi của khách) cho cả hai; khoản phí theo **nguyên nhân Sale ghi trên ca** (đến hạn khi chuyến `Delivered`; chuyến hoàn về lần nữa thì theo ca mới), bị bỏ khi chuyến thất lạc, hư hỏng, đơn đã chấm dứt, nguyên nhân không phải của khách, hoặc lần giao bị sửa thành thất bại không do khách. Chấm dứt được **từ lúc bên vận chuyển báo hoàn hàng**, căn cứ **thoả thuận** hoặc **thông báo** (thông báo chỉ khi hàng đã về và đã qua N ngày); chuyến giao lại đã lấy hàng chưa bàn giao vẫn chấm dứt được; chấm dứt chỉ huỷ việc mà hàng chưa rời kho. Đợt chỉ "Đã giao" khi chuyến giao lại `Delivered`. Không giao lại một phần. Hàng hoàn ở đợt cuối thì không có giao kèm đợt sau. Khách không trả lời: nhắc Sale sau N ngày kể từ khi hàng về kho (mặc định 7), không tự chấm dứt. Lỗi do bên vận chuyển không qua ca này (luật cũ).

```mermaid
stateDiagram-v2
    [*] --> Open: Bên vận chuyển báo hoàn hàng, không do lỗi bên vận chuyển
    Open --> Open: Kho nhận hàng hoàn, đơn treo DELIVERY_FAILED
    Open --> Open: Quá N ngày từ khi hàng về kho, nhắc Sale
    Open --> Redelivery: Hàng đã về kho, Sale ghi giao lại riêng / giao kèm đợt sau, nhập phí giao lại
    Redelivery --> Open: Sale rút quyết định trước khi release, đơn treo lại
    Open --> Cancelled: Sale ghi chấm dứt, thoả thuận hoặc thông báo, nhập phí huỷ
    Redelivery --> Redelivered: Shipment chở hàng hoàn bàn giao
    Redelivery --> Cancelled: Chấm dứt trước khi bàn giao, hàng đã lấy cất lại
    Redelivered --> [*]
    Cancelled --> [*]
```

> `Open` = Chờ Sale quyết định · `Redelivery` = Đang giao lại · `Redelivered` = Đã giao lại · `Cancelled` = Đã chấm dứt. Quyết định giao lại rút lại trước release, hoặc chấm dứt trước khi bàn giao, thì không có phí giao lại; ở `Redelivered`, khoản phí đến hạn khi chuyến `Delivered` (hoàn về lần nữa thì theo nguyên nhân Sale ghi trên ca mới), bị bỏ nếu thất lạc, hư hỏng, đơn đã chấm dứt, nguyên nhân khác hoặc lần giao bị sửa thành thất bại không do khách; chuyến giao lại thất bại lần nữa thì mở **ca mới** ([open-questions D58](../open-questions/README.md)).

---

## 4. Ghi chú về sơ đồ

- Các trạng thái viết hoa kiểu `Confirmed`, `Sample Pending`… là trạng thái chứng từ / nhiệm vụ, khớp với bảng vòng đời trong từng module; khi lệch, **bảng vòng đời trong module là chuẩn**. Trong `stateDiagram-v2`, trạng thái nhiều từ được khai báo bằng mã không dấu cách kèm nhãn hiển thị (ví dụ `state "Pending Contract" as PendingContract`).
- Sơ đồ mô tả **happy path + các nhánh ngoại lệ chính**; edge case chi tiết xem phần "Ràng buộc nghiệp vụ & Edge case" của module tương ứng.
- **Sản xuất nằm ngoài hệ thống** *(Đã chốt 2026-11-04)*: bước của **đơn vị sản xuất** (xưởng của công ty hoặc đối tác ngoài) vẽ dạng khối "ngoài hệ thống"; hệ thống chỉ quản lý **Đơn sản xuất** ([17](../ecommerce/17-order-management/README.md) §4.3, §5.3) và **nhập kho thành phẩm** ([03](../warehouse/03-receipt/README.md)). Kho không kiểm tra chất lượng khi nhập.
- **Vai trò** *(Đã chốt 2026-11-05; cập nhật 2026-11-07)*: việc phía khách là của **Sale**; Đơn sản xuất do **Điều phối sản xuất** lập, gửi và theo dõi, **Sales Manager** được báo khi gửi *(✅ Chốt lại 2026-11-20; trước đây Sales Manager duyệt và gửi)*; việc trong kho xuất (release, task, khu chờ xuất, kết quả giao) là của **Quản lý kho**.
- **Thùng LPN** *(Đã chốt 2026-11-04)*: mọi tồn nằm trong thùng do đơn vị sản xuất đóng sẵn; nhập, cất, di chuyển, lấy và kiểm kê đều **nguyên thùng**, xác nhận bằng quét LPN. Thùng LPN là **kiện giao** — "kiện" trong các sơ đồ giao hàng là thùng LPN, kích thước / khối lượng theo quy cách thùng của SKU ([01](../warehouse/01-product-creation/README.md), [08](../warehouse/08-packing/README.md) BR-02, BR-07).
- **Số thùng** *(Đã chốt 2026-11-05)*: "số lượng" của dòng báo giá, đơn, Đơn sản xuất, phiếu nhập trong các sơ đồ là **số thùng**; mọi thùng đúng số cái chuẩn của SKU (không có thùng lẻ), giá vẫn theo cái; phân bổ = chọn đủ N thùng theo **FIFO** (ngày nhập) ([01](../warehouse/01-product-creation/README.md) BR-11, [07](../warehouse/07-picking/README.md) BR-03).
- **Một kho xuất** *(Đã chốt 2026-11-05)*: mọi bước giữ hàng, lấy hàng, kiểm thùng, giao hàng của một đơn diễn ra tại kho xuất của đơn; Đơn sản xuất giao về kho đó. Không có chuyển kho.
- **Đơn vị vận chuyển** cũng nằm ngoài hệ thống, không thu tiền khi giao *(✅ cập nhật 2026-11-05)*: mọi đơn **giao nguyên chuyến**; kho đặt xe ngoài hệ thống rồi khai báo tay giá đã thoả thuận, biển số, tài xế (không chọn hãng — *✅ 04/12/2026*; **mã vận đơn do hệ thống sinh** khi đặt xe); bên vận chuyển báo lại **mốc hành trình** và kết quả giao, **Quản lý kho** ghi tay. Hệ thống **không gọi API** bên vận chuyển, **không nhận webhook** *(Quyết định 02/12/2026)* ([09](../warehouse/09-shipping/README.md)).
- **Nhà cung cấp hoá đơn điện tử** nằm ngoài hệ thống *(✅ Đã chốt 2026-11-06)*: ký số, nộp cơ quan thuế, cấp số hoá đơn; hệ thống gọi API của nhà cung cấp và tự hỏi lại kết quả ([21](../ecommerce/21-e-invoice/README.md), §3.5).
- Mũi tên **nét đứt** là nhánh phụ / sự kiện chờ (ví dụ đơn vị sản xuất phản hồi, hàng nhập kho về sau).
