# 00 — Tổng quan hệ thống (System Overview)

> **Đã chốt 2026-11-04 (review nghiệp vụ — thu hẹp phạm vi):** kho chỉ là **kho thành phẩm**; **sản xuất nằm ngoài hệ thống** (hệ thống chỉ gửi **Đơn sản xuất** và nhập kho thành phẩm khi sản xuất xong); kho **không kiểm tra chất lượng (QC)** — chỉ đếm nhận đủ / thiếu / thừa; không còn mua hàng từ nhà cung cấp (bỏ PO, hoá đơn NCC); **sàn bán hàng** chỉ để khách xem hàng, xem mẫu thiết kế, chat và chốt đơn với Sale; mỗi đơn có một **hợp đồng mua bán**, khách **thanh toán theo đợt của hợp đồng** (chuyển khoản, không có cổng thanh toán online; *cập nhật 2026-11-15:* thẻ chuyển khoản có mã VietQR, chỉ để khách chuyển khoản — [15](../ecommerce/15-payment/README.md)). Đã xoá các module 02 · Purchase Order, 04 · Invoice, 19 · Production.
>
> **Đã chốt 2026-11-04 (bổ sung):** **không còn hàng trơn** — kho chỉ chứa thành phẩm in theo mẫu của khách, do đơn vị sản xuất **đóng thùng sẵn** rồi nhập vào; Đơn sản xuất chỉ phát sinh từ đơn hàng; kho **chỉ xuất nguyên thùng** và không đóng lại hàng (08 thu gọn thành kiểm thùng & dán nhãn giao hàng).
>
> **Đã chốt 2026-11-05:** khách sỉ **đặt theo số thùng**, không đặt lẻ; giá vẫn theo cái; mọi thùng đúng số cái chuẩn của SKU (thùng lệch không nhận).
>
> **Đã chốt 2026-11-05 (bổ sung):** bỏ role **Inventory Planner** và **Điều phối đơn hàng** (việc chuyển cho Sale và Quản lý kho); đổi **Quản trị bán hàng (E-commerce Admin)** thành **Quản lý kinh doanh (Sales Manager)**; "Yêu cầu sản xuất" đổi thành **Đơn sản xuất (Production Order)** — một chứng từ chung cho xưởng của công ty và đối tác, Sale lập, Sales Manager duyệt và gửi *(✅ Chốt lại 2026-11-20: Điều phối sản xuất lập và gửi, không duyệt)*, có bước **khách duyệt mẫu in**; **bỏ module 10 · chuyển kho** — mỗi đơn xuất từ một kho, Đơn sản xuất giao thẳng về kho xuất, kho theo dõi **sức chứa (m³)** gồm hàng đang có và hàng sắp về; **bỏ hạn dùng** (ly và bao bì không có hạn dùng); sàn **ẩn giá**, bảng giá chỉ dùng nội bộ; thêm luồng **nhập hàng hoàn** vào khu cách ly.
>
> **✅ Đã chốt 2026-11-05 (phí vận chuyển, thuế & hoá đơn):** **phí vận chuyển** thu của khách là **một dòng phí** ~~Sale nhập~~ trên báo giá / đơn / hợp đồng (~~hệ thống không tự tính,~~ module giao hàng không tính phí — *chốt lại 2026-12-01: tổng phụ phí theo thùng, hệ thống gợi ý từ ngân sách xe, xem mốc 2026-12-01 bên dưới*); báo giá / đơn / hợp đồng ghi **thuế VAT theo từng dòng** (theo nhóm thuế của sản phẩm) và **tổng có thuế**, lịch thanh toán chia trên tổng có thuế ([14](../ecommerce/14-cart-and-order/README.md), [15](../ecommerce/15-payment/README.md)). ~~Hoá đơn điện tử nằm ngoài phạm vi hệ thống~~ — thay bằng quyết định 2026-11-06 dưới đây.
>
> **✅ Đã chốt 2026-11-06 (hoá đơn điện tử):** hệ thống **tự phát hành hoá đơn VAT điện tử** qua **API của nhà cung cấp hoá đơn điện tử** (module mới [21 · E-invoice](../ecommerce/21-e-invoice/README.md)): mỗi **lần giao thành công** (shipment `Delivered`) sinh một **hoá đơn nháp**, **Kế toán bấm phát hành**; hoá đơn đã phát hành không sửa / xoá, thay đổi bằng **hoá đơn điều chỉnh / thay thế**; khách xem và tải **XML / PDF** trên trang đơn. Hoá đơn **không theo đợt thanh toán** và không ảnh hưởng thanh toán, công nợ ([15](../ecommerce/15-payment/README.md)).
>
> **✅ Đã chốt 2026-11-05 (khách tự thiết kế):** **chỉ khách tự thiết kế trên app** — bỏ luồng khách đưa mẫu cho Sale / nhân viên thiết kế hộ. Quản lý kinh doanh khai báo **cấu hình in** (model 3D, khoảng không in, ràng buộc file; khuôn 2D và vùng in hệ thống dựng) cho từng quy cách ([01](../warehouse/01-product-creation/README.md)); khách bấm **"Thiết kế"** trên quy cách, tải ảnh / logo lên khuôn, xem trước 3D, **gửi duyệt**; hệ thống **tự kiểm (preflight)** rồi **Quản lý kinh doanh duyệt** kỹ thuật và nội dung *(✅ Chốt lại 2026-11-20: nay Điều phối sản xuất)*; duyệt xong hệ thống **tự xuất file in PDF/X** *(✅ Chốt lại 2026-12-01: nay chốt **file mô tả thiết kế** — hình nằm ở đâu trên sản phẩm; đơn vị sản xuất tự dựng bản in)*, chốt design snapshot và sinh SKU riêng ([12](../ecommerce/12-product-design/README.md)). **Đặt hàng từ bản thiết kế = yêu cầu báo giá** gửi Sale ([13](../ecommerce/13-catalog/README.md), [16](../ecommerce/16-sales-chat/README.md)); khách vẫn không tự đặt hàng, sàn vẫn ẩn giá.
>
> **✅ Đã chốt 2026-11-05 (giao hàng):** *(Phần bên vận chuyển, mã vận đơn, mốc hành trình do Quản lý kho ghi: lỗi thời 10/12/2026 — thay bởi XR-0 … XR-6, xem mốc 10/12/2026 bên dưới.)* **bỏ hình thức gửi kiện qua hãng** — **mọi đơn giao nguyên chuyến** (thuê nguyên xe tải / container của bên vận chuyển), đi qua **kế hoạch xếp hàng 3D**; bỏ bước Sale chọn cách giao. Mỗi xe / chuyến có **mã vận đơn**, bắt buộc có trước khi xác nhận bàn giao (*từ 04/12/2026 do hệ thống sinh khi đặt xe, không nhập tay / từ file*). ~~Hãng có webhook thì **mốc hành trình** và kết quả giao tự cập nhật;~~ **Mốc hành trình** và kết quả giao (`Delivered` / `Delivery Failed` / `Returned`) do Quản lý kho ghi / sửa tay kèm lý do *(Quyết định 02/12/2026)*. Khách xem **biển số, mã vận đơn, các mốc hành trình** trên trang đơn ([09](../warehouse/09-shipping/README.md), [17](../ecommerce/17-order-management/README.md)). ~~Hệ thống **chủ động gọi API** hãng (đặt xe, hỏi trạng thái) vẫn là phạm vi sau. *(✅ Cập nhật 2026-11-06:)* ngoại lệ là đơn vị vận chuyển **tích hợp API đặt xe** — hệ thống **tạo / huỷ đơn đặt xe qua API** ([09](../warehouse/09-shipping/README.md) BR-29). *(✅ Cập nhật 2026-12-01:)* trước khi tạo đơn, hệ thống **hỏi giá tham khảo** của bên vận chuyển ([09](../warehouse/09-shipping/README.md) BR-35).~~ *(Bỏ — Quyết định 02/12/2026: không tích hợp bên vận chuyển, xem mốc cuối.)*
>
> **✅ Đã chốt 2026-11-07 (role Điều phối sản xuất):** thêm role **Điều phối sản xuất (Production Coordinator)** — nhóm kho vận, phạm vi mọi kho — thay một phần quyết định 2026-11-05 (việc sản xuất trước đây giao cho Sale). Điều phối sản xuất **lập & gửi duyệt Đơn sản xuất**, ghi nhận đơn vị sản xuất nhận đơn, tiến độ, **vòng mẫu in** (tải mẫu, mở vòng in lại, phân loại lý do), **đóng thiếu / huỷ** Đơn sản xuất, quản lý **danh mục đơn vị sản xuất** và **thời gian sản xuất chuẩn**, lập **Đơn sản xuất bù** khi hàng lỗi phát hiện sau nhập kho. **Sale** giữ việc với khách (kho xuất, treo đơn, giao một phần, đổi SKU dòng đơn, dời cửa sổ giao, nhắc khách duyệt mẫu in và báo tiến độ cho khách; thẻ duyệt mẫu in do hệ thống tự đăng); **Sales Manager** vẫn duyệt và gửi Đơn sản xuất *(chốt lại 2026-11-20: bỏ bước duyệt, Điều phối sản xuất gửi — xem đoạn dưới)*. Còn **8 role hệ thống** (§2.5.3) ([17](../ecommerce/17-order-management/README.md)).
>
> **✅ Chốt lại 2026-11-20 (Điều phối sản xuất làm chủ khâu sản xuất):** Điều phối sản xuất **gửi thẳng** Đơn sản xuất cho đơn vị sản xuất — **bỏ bước duyệt** và quyền "Duyệt Đơn sản xuất" ([17](../ecommerce/17-order-management/README.md) BR-23); **Sales Manager được báo** mỗi lần một Đơn sản xuất được gửi (§6) và xem mọi Đơn sản xuất. Điều phối sản xuất **duyệt kỹ thuật và kiểm duyệt nội dung bản thiết kế** của khách thay Quản lý kinh doanh ([12](../ecommerce/12-product-design/README.md) §1 bước 3). Xem [open-questions B46](../open-questions/README.md).
>
> **✅ Đã chốt 2026-11-26 (giá chuẩn & duyệt giá báo giá):** mỗi **quy cách** có thể có **giá chuẩn nội bộ** (Quản lý kinh doanh khai báo, Sale xem, không hiện trên sàn — [13](../ecommerce/13-catalog/README.md) §4.2). Báo giá có bậc giảm quá ngưỡng (mặc định 10%) so với **giá tham chiếu** (bảng giá riêng của khách → giá chuẩn của quy cách) hoặc không có giá tham chiếu phải được **Quản lý kinh doanh duyệt giá** trước khi tới khách — thay quyết định 2026-11-25 chỉ báo sau khi gửi ([14](../ecommerce/14-cart-and-order/README.md) BR-10, BR-24; §2.3, §6). Xem [open-questions D40](../open-questions/README.md).
>
> **✅ Đã chốt 2026-11-28 (Sale phụ trách khách — chế độ chặt):** mỗi khách có **một Sale phụ trách** lưu trên hồ sơ, kèm lịch sử; chỉ **Sales Manager / System Admin** giao hoặc đổi, luôn kèm lý do; **người thay** khi Sale nghỉ phép (tối đa 60 ngày, không đổi người phụ trách); khoá tài khoản Sale thì khách của họ sang **"Cần giao người phụ trách"**; Manager **chuyển khách hàng loạt** ([18](../ecommerce/18-customer-information/README.md) §4.5). **Một quy tắc chung** chọn người lo việc của một khách cho chat và mọi thông báo: người phụ trách → người thay → Sales Manager (nhãn "cần phân công"), **không còn báo cho mọi Sale** (§6). Mọi Sale vẫn **xem** mọi khách, nhưng chỉ người phụ trách, người thay, Sales Manager, System Admin được lập / gửi báo giá, hợp đồng và chủ động chat với khách đã có chủ ([14](../ecommerce/14-cart-and-order/README.md) BR-25, [16](../ecommerce/16-sales-chat/README.md) BR-12); việc vận hành sau khi ký ai cũng làm được nhưng ghi "làm hộ" và báo người phụ trách ([17](../ecommerce/17-order-management/README.md) BR-32). Thêm form **"Yêu cầu mở tài khoản doanh nghiệp"** trên website tạo **khách tiềm năng** cho Sales Manager giao (vẫn không mở đăng ký tự do), **mã số thuế bắt buộc** khi tạo khách, và khách **yêu cầu đổi Sale** do Sales Manager quyết ([18](../ecommerce/18-customer-information/README.md) §4.6, §4.7). Thay định nghĩa "Sale phụ trách một chứng từ là người gửi nó" của 2026-11-25.
>
> **✅ Đã chốt 2026-11-29 (back office theo vai trò, quyền, vận chuyển):**
> - **Màn hình theo vai trò** — Nhân viên Sale, Quản lý kinh doanh, Kế toán mỗi người có **menu riêng** và trang đầu **"Việc của bạn"**; Sale theo dõi sản xuất trên màn **"Tiến độ đơn của khách"** (chỉ đọc) thay cho màn lịch sản xuất của Điều phối sản xuất (§2.6, [17](../ecommerce/17-order-management/README.md) §4.12).
> - **Quyền** — Quản lý kinh doanh **không** tạo / sửa thiết kế, **không** đóng yêu cầu báo giá từ thiết kế, **không** lập / ghi ý kiến đề nghị cấp hạn mức; thương hiệu, danh mục, slug / SEO chỉ Quản lý kinh doanh (và System Admin) sửa ([01](../warehouse/01-product-creation/README.md) BR-22); Kế toán **chỉ đọc** thông tin pháp lý của khách; lịch thanh toán mặc định: **Sale đặt**, Kế toán duyệt phần trả sau, Kế toán tự sửa là đã duyệt, Quản lý kinh doanh chỉ xem ([18](../ecommerce/18-customer-information/README.md) BR-27); Sale xem **hoá đơn điện tử** của khách mình phụ trách / đang lo thay / chưa có người phụ trách ([21](../ecommerce/21-e-invoice/README.md) BR-13).
> - **Chat** — Sale chỉ **đọc** hội thoại của khách mình phụ trách, đang lo thay, hội thoại mình đang được giao (khi còn mở), hoặc của khách chưa có người phụ trách; người giám sát chat (Sales Manager) và System Admin đọc mọi hội thoại ([16](../ecommerce/16-sales-chat/README.md) BR-16). Khách, báo giá, đơn vẫn mọi Sale xem.
> - **Kho xuất & xe** — Sale **vẫn chọn kho xuất** bằng hộp chọn gọn *(chốt lại 2026-12-06 — [D149](../open-questions/README.md): hệ thống tự chọn kho dự kiến xuất của báo giá khi đơn `Confirmed`; Sale chọn khi không được, vẫn đổi được)*; **ước tính tải** theo đơn / theo đợt giao chuyển cho **Quản lý kho của kho xuất**; Sale không còn ước tính thử hay bảng sức chứa kho; đổi kho xuất làm ước tính cũ hết hiệu lực ([17](../ecommerce/17-order-management/README.md) BR-35, [09](../warehouse/09-shipping/README.md) BR-30).
> - **Báo giá & hợp đồng** — ~~phí vận chuyển vẫn là một dòng Sale nhập~~; báo giá thêm **số đợt giao dự kiến**, ~~**tỉnh / thành giao** và ô **"Ước lượng vận chuyển"** nội bộ cho Sale~~ *(chốt lại 2026-12-01 — mốc dưới đây)*; hợp đồng có **ba điều khoản vận chuyển & lưu kho**; **đổi địa chỉ sau khi ký** bằng phụ lục kèm phụ phí thu riêng ([14](../ecommerce/14-cart-and-order/README.md) BR-33 – BR-36, [15](../ecommerce/15-payment/README.md) BR-24).
> - **Đợt giao & đợt thanh toán** hiện theo việc của khách, Sale, Kế toán ([15](../ecommerce/15-payment/README.md) §4.8, [17](../ecommerce/17-order-management/README.md) BR-37).
>
> ✅ Chốt lại 2026-11-30: bỏ việc Sale thiết kế hộ khách - chỉ khách tự thiết kế (thay phần tương ứng của quyết định 2026-11-29): nhân viên, kể cả Sale phụ trách khách, **không tạo, không sửa** bản thiết kế của khách ([12](../ecommerce/12-product-design/README.md) BR-01); không có phiên làm hộ thiết kế (§2.5.1 bước 8 bỏ).
>
> **✅ Chốt lại 2026-12-01 (phí vận chuyển theo ngân sách xe — [open-questions D59–D63](../open-questions/README.md)):** dòng phí vận chuyển vẫn là **một dòng riêng**, nay bằng **tổng phụ phí theo thùng** Sale đặt trên từng dòng; hệ thống gợi ý phụ phí từ **ngân sách vận chuyển** (số xe từng đợt × giá xe chưa VAT — bảng giá thuê xe, có ghi nguồn giá (*Quyết định 02/12/2026: bỏ giá bên vận chuyển ước tính*) — × (1 + % dự phòng)) chia theo thể tích; Sale sửa không cần duyệt, chênh lệch được lưu ([14](../ecommerce/14-cart-and-order/README.md) BR-20, BR-34). Báo giá có **địa chỉ giao**, **kho dự kiến xuất**, **số thùng từng đợt**; khách chấp nhận là chốt địa chỉ, đơn giao tới đúng địa chỉ đó, bỏ việc tự lấy địa chỉ mặc định ([14](../ecommerce/14-cart-and-order/README.md) BR-33, BR-38). Đặt xe **lưu giá đặt** *(bỏ 10/12/2026 — XR-6)* ~~và so với **ngân sách chuyến**; vượt từ ngưỡng (mặc định 10%) thì **Quản lý kinh doanh duyệt**~~ *(gạch bỏ — Quyết định 02/12/2026)*; **công tắc ghép đơn** (Admin, mặc định tắt: một kế hoạch một khách, một địa chỉ); ~~**báo cáo lãi lỗ vận chuyển**~~ ([09](../warehouse/09-shipping/README.md) BR-32, BR-34). **% dự phòng** do Quản lý kinh doanh giữ ([14](../ecommerce/14-cart-and-order/README.md) BR-39); duyệt giá báo giá (D40) giữ nguyên (§2.3, §6). Khách **không chọn số lượng**: chấp nhận đúng số thùng Sale đã báo, muốn đổi thì yêu cầu sửa ([14](../ecommerce/14-cart-and-order/README.md) BR-40, [open-questions D64](../open-questions/README.md)).
>
> **Quyết định 02/12/2026 (chủ dự án — giao hàng khai báo tay, [open-questions E28](../open-questions/README.md)):** *(Lỗi thời 10/12/2026 — thay bởi XR-0 … XR-6: đội xe riêng, không còn bên vận chuyển, giá đặt xe, mã vận đơn; mốc hành trình chuyển cho tài xế. Xem mốc 10/12/2026 bên dưới.)* hệ thống **không tích hợp bên vận chuyển** — không gọi API bên vận chuyển (đặt xe, huỷ đơn, ước tính giá của bên vận chuyển, hỏi trạng thái), không nhận webhook, không nhập kết quả giao từ file. Kho đặt xe ngoài hệ thống rồi khai báo tay: hãng, **giá đã thoả thuận chưa VAT (bắt buộc)**, biển số, tài xế, mã vận đơn (vẫn bắt buộc trước khi xác nhận bàn giao). Danh mục hãng chỉ còn mã, tên, người liên hệ, điện thoại, trạng thái. **Mốc hành trình** giữ, do **Quản lý kho ghi tay**; kết quả giao do Quản lý kho ghi từng shipment. Bỏ: ngân sách chuyến và duyệt vượt ngân sách (kể cả ngưỡng), màn **báo cáo lãi lỗ vận chuyển** (giá đặt xe vẫn xem ở trang chuyến và trang đơn), gợi ý phí giao lại, giá bên vận chuyển ước tính làm nguồn giá của ước tính ngân sách vận chuyển. **Giữ** (chủ dự án chốt lại cùng ngày — [open-questions E29](../open-questions/README.md)): **ước tính ngân sách vận chuyển trên báo giá** (lõi xếp xe + giá thuê xe + % dự phòng) và gợi ý địa chỉ **Goong** cùng toạ độ. Bỏ các mã quyền `fulfillment-carrier-events:READ` / `:UPDATE`, `fulfillment-freight-overruns:READ` / `:APPROVE`, `fulfillment-delivery-outcome-imports:READ` / `:CREATE`, `reporting-freight-pnl:VIEW_PAGE` / `:READ`, thêm `fulfillment-tracking-milestones:UPDATE` (Quản lý kho, System Admin). Thẻ tham số ngân sách trong "Thiết lập vận chuyển" **giữ % dự phòng** (bỏ ngưỡng duyệt vượt ngân sách), cạnh công tắc ghép đơn. Bỏ hai thông báo về duyệt vượt ngân sách. Giữ ước tính tải, ước tính thử, danh mục loại xe, công tắc ghép đơn ([09](../warehouse/09-shipping/README.md), [14](../ecommerce/14-cart-and-order/README.md) BR-34).
>
> **✅ Quyết định 04/12/2026 (chủ dự án — đặt xe không chọn hãng, [open-questions §K](../open-questions/README.md), NC-1 … NC-10):** *(Lỗi thời 10/12/2026 — thay bởi XR-0 … XR-6: bỏ đặt xe, giá đã thoả thuận, file nhập thông tin xe; mã vận đơn thành **mã chuyến** cùng định dạng, sinh khi chốt kế hoạch. Biên bản bàn giao vận chuyển, mã vạch, 02-VT giữ. Xem mốc 10/12/2026 bên dưới.)* form ghi nhận đặt xe **không có ô hãng**; **xoá hẳn khái niệm hãng** (bảng hãng, cột hãng trên chuyến / shipment / đơn giao, quyền `fulfillment-carriers:*`, API / trang / menu danh mục hãng — chuyến cũ mất tên hãng). Ô nhập: biển số, tên và điện thoại tài xế, **giá đã thoả thuận chưa VAT (bắt buộc)**, ghi chú; form hiện chỉ đọc loại xe, kích thước thùng xe và tải trọng từ kế hoạch xếp xe. **Mã vận đơn vẫn bắt buộc trước khi xác nhận bàn giao nhưng do hệ thống sinh khi ghi nhận đặt xe**, dạng `<mã công ty>-<mã kho>-<YYMMDD>-<số thứ tự 3 chữ số>-<chữ số kiểm tra>`, ví dụ `SFC-HN-261204-007-4` (duy nhất toàn hệ thống, không nhập / sửa tay, in mã vạch trên biên bản bàn giao). Phiếu xuất kho 02-VT: bộ phận = "Xe <biển số>"; biên bản bàn giao đổi tên **"BIÊN BẢN BÀN GIAO VẬN CHUYỂN"**, ký Kho + Tài xế; lời văn "bên vận chuyển" thay "hãng"; khách chỉ thấy biển số, mã vận đơn, mốc hành trình ([09](../warehouse/09-shipping/README.md) §4.2, §4.4, BR-23, BR-42).
>
> ✅ **Đã chốt 10/12/2026 (chủ dự án — đội xe riêng & giao thất bại, đợt 1b và 2 làm lại giao / giao lại / trả hàng; [open-questions §M](../open-questions/README.md) XR-0 … XR-6, GT-1 … GT-14):**
> 1. **Đội xe riêng** (XR-0, XR-1): chỉ xe và tài xế **của công ty**, không thuê ngoài — bỏ khái niệm bên vận chuyển / Carrier / 3PL, đặt xe, giá đặt xe, mã vận đơn, đối soát cước. Module 09 đổi tên **"09 — Giao hàng (Shipping)"**. Thêm danh mục **xe** (biển số, loại xe, kho, trạng thái) và role mới **Tài xế (Driver, `DRIVER`)** dùng app di động, chỉ thấy chuyến được phân cho mình (§2.1, [09](../warehouse/09-shipping/README.md) BR-48).
> 2. **Phân xe & tài xế** thay đặt xe (XR-2): chuyến `Planned` → **`Assigned`** → `Dispatched` → **`Completed`** (đã về kho); chặn trùng xe / tài xế; **một mã chuyến** (định dạng cũ của mã vận đơn, sinh khi chốt kế hoạch, mã vạch trên biên bản bàn giao); khách thấy **mã chuyến, biển số, tên tài xế** và mốc ([09](../warehouse/09-shipping/README.md) BR-23, BR-24, BR-49, BR-55).
> 3. **Tài xế ghi trên app** (XR-3, XR-4, XR-5): mốc hành trình (rời kho, tới nơi, về kho), kết quả giao từng shipment kèm POD, **từng thùng** nhận / từ chối (tiêu chí `WET` / `TORN` / `CRUSHED` / `WRONG_ITEM`) / thiếu, giao thất bại kèm lý do và ảnh, **sự cố vận chuyển**; Quản lý kho xem lại, sửa, nhập thay ([09](../warehouse/09-shipping/README.md) BR-50 … BR-53). Không tính chi phí chuyến (XR-6).
> 4. **Giao thất bại** (GT-1 … GT-9): xe chờ giao lại tại chỗ hoặc chở về kho xuất (Quản lý kho quyết với tài xế ngoài app); **không treo đơn** `DELIVERY_FAILED` — đợt có cờ "Giao thất bại — chờ xử lý"; **ca giao thất bại** mở ngay, **Sale** ghi **nhóm lỗi** (do khách / do bên bán), quyết định và **phí giao thất bại** (Sale nhập; 0 khi lỗi bên bán), hạn N ngày từ ngày giao thất bại; hàng chở về nhập phiếu Hàng hoàn vào `QUARANTINE` ([17](../ecommerce/17-order-management/README.md) BR-42, BR-43; [03](../warehouse/03-receipt/README.md) BR-14).
> 5. **Giao thiếu do bên bán** (GT-10 … GT-14): thẻ **"Giao thiếu N thùng"** trong chat — dưới ngưỡng nhỏ của hợp đồng thì bớt; trên ngưỡng khách chọn **giao bù kèm đợt sau** hoặc **bớt**, quá hạn mặc định bớt; đợt `AFTER_DELIVERY` tách theo giá trị ([17](../ecommerce/17-order-management/README.md) BR-41, [15](../ecommerce/15-payment/README.md) BR-34). Bỏ luật "tất toán ngay" cho hàng mất / hư.

## 1. Mục tiêu hệ thống (Goals)

StockFlowCommerce hướng đến việc **loại bỏ khoảng cách giữa vận hành kho thành phẩm và bán hàng sỉ** cho doanh nghiệp chuyên cung cấp **ly và bao bì dùng một lần cho ngành đồ uống** (ly nhựa, ly giấy, bao bì mang đi), **in logo theo mẫu của khách** (không bán hàng trơn), và **chỉ bán sỉ (B2B)** cho khách đã liên hệ từ trước — chủ yếu là quán / chuỗi đồ uống:

| # | Mục tiêu | Diễn giải |
|---|----------|-----------|
| G1 | **Một nguồn dữ liệu sản phẩm duy nhất (single source of truth)** | Sản phẩm khai báo một lần ở back-office, dùng chung cho kho thành phẩm và sàn bán hàng. Mỗi mẫu đã chốt của khách là một **SKU thành phẩm riêng** của khách đó — loại hàng duy nhất có tồn trong kho. |
| G2 | **Tồn kho thành phẩm thời gian thực (real-time inventory)** | Mọi nghiệp vụ nhập – xuất – điều chỉnh cập nhật tồn ngay; khi nhận đơn, hệ thống cho biết đủ hàng hay phải gửi Đơn sản xuất, và kho nhận còn đủ chỗ (m³) hay không. |
| G3 | **Truy vết đầu-cuối (end-to-end traceability)** | Từ Đơn sản xuất → lô hàng nhập kho → vị trí lưu kho → đơn hàng & hợp đồng → kiện hàng giao đi → đợt thanh toán, tất cả liên kết bằng chứng từ. |
| G4 | **Tối ưu thao tác kho** | Kho Map 2D/3D + gợi ý vị trí (slotting) + khu chờ xuất (Staging) giúp giảm quãng đường di chuyển và sai sót. |
| G5 | **Khách tự thiết kế trên app** | Khách tự thiết kế trên khuôn in của quy cách (xem trước 3D) → hệ thống tự kiểm → Điều phối sản xuất duyệt → hệ thống chốt **file mô tả thiết kế** (hình nằm ở đâu trên sản phẩm); mẫu đã chốt sinh SKU thành phẩm, khách yêu cầu báo giá từ đó, và file mô tả đi kèm Đơn sản xuất gửi đơn vị sản xuất — đơn vị sản xuất tự dựng bản in. Mọi bản thuộc một **dự án thiết kế** (gom các bản của một bộ nhận diện): dùng chung logo / ảnh, gửi duyệt theo dự án từ 1 bản — cách gửi duyệt duy nhất (có thể kèm yêu cầu báo giá), yêu cầu báo giá cả dự án ([12](../ecommerce/12-product-design/README.md)). |
| G6 | **Kết nối Sale – Khách hàng** | Kênh chat trên sàn, gắn ngữ cảnh đơn hàng / mẫu thiết kế / báo giá, để tư vấn và chốt đơn ([16](../ecommerce/16-sales-chat/README.md)). |
| G7 | **Bán sỉ theo hợp đồng, kiểm soát công nợ** | Giá do Sale thoả thuận trên báo giá (sàn không hiện giá; bảng giá riêng của khách và giá chuẩn của quy cách chỉ dùng nội bộ làm giá gợi ý; báo giá giảm quá ngưỡng so với giá tham chiếu thì Quản lý kinh doanh duyệt — *✅ 2026-11-26*); mỗi đơn có hợp đồng mua bán với lịch thanh toán theo đợt; theo dõi công nợ phải thu có hạn mức & kỳ hạn. |

---

## 2. Vai trò & đối tượng người dùng (Role Registry)

Đây là **sổ đăng ký vai trò chuẩn** — nguồn tham chiếu duy nhất về tên vai trò trong toàn bộ tài liệu. Mọi module chỉ dùng tên trong danh sách này.

> ✅ Đã chốt 2026-11-04: bỏ ba role **Nhân viên mua hàng (Procurement Staff)**, **Nhân viên sản xuất (Production Staff)** và **Nhân viên QC (QC Staff)**. Việc duyệt kỹ thuật bộ file thiết kế chuyển cho **Quản lý kinh doanh** ([12](../ecommerce/12-product-design/README.md)) *(✅ Chốt lại 2026-11-20: nay Điều phối sản xuất)*.
>
> ✅ Đã chốt 2026-11-05: bỏ thêm hai role **Nhân viên kế hoạch tồn kho (Inventory Planner)** và **Điều phối đơn hàng (Order Coordinator)**. Việc phía khách và sản xuất (kho xuất, Đơn sản xuất, treo đơn, yêu cầu huỷ) chuyển cho **Sale**; việc trong kho (release, task lấy hàng, khu chờ xuất, kết quả giao, kiểm kê) chuyển cho **Quản lý kho**. Role "Quản trị bán hàng (E-commerce Admin)" đổi tên thành **Quản lý kinh doanh (Sales Manager)**.
>
> ✅ Đã chốt 2026-11-07: thêm role **Điều phối sản xuất (Production Coordinator)** — thay phần "sản xuất" của quyết định trên. Việc với Đơn sản xuất (lập, ghi nhận tiến độ, mẫu in, đóng thiếu / huỷ, danh mục đơn vị sản xuất, Đơn sản xuất bù) chuyển từ **Sale** sang **Điều phối sản xuất**; Sale giữ việc với khách. Không khôi phục role Điều phối đơn hàng.

### 2.1. Vai trò nội bộ (role đăng nhập)

#### Nhóm kho vận (back-office)

| Role | Trách nhiệm chính | Quyền hạn tiêu biểu |
|------|-------------------|---------------------|
| **Quản trị hệ thống (System Admin)** | Cấu hình toàn hệ thống, khai báo kho & khu vực, phân quyền, xem **nhật ký hệ thống** (§2.5.4), quản lý dữ liệu gốc sản phẩm; mọi quyền như Quản lý kinh doanh trên sản phẩm, quy cách, SKU riêng — **xuất bản / ngừng xuất bản / ngừng kinh doanh sản phẩm** ([01](../warehouse/01-product-creation/README.md)) *(✅ Chốt lại 2026-12-04 — vòng đời mới)* | Toàn quyền; cấu hình quy tắc slotting, quy tắc gợi ý; **duyệt điều khoản hợp đồng khác chuẩn**, **ký hợp đồng phía công ty** khi được uỷ quyền, tuân thủ bốn mắt (§2.3; ✅ 2026-11-28); *(✅ 2026-12-01)* bật / tắt **công tắc ghép đơn trên xe** ([09](../warehouse/09-shipping/README.md) BR-34) |
| **Nhân viên kho (Warehouse Staff)** | Nhập kho thành phẩm theo thùng, kiểm đếm, cất hàng (putaway), lấy hàng nguyên thùng (picking), đưa hàng về khu chờ xuất, kiểm thùng & dán nhãn giao hàng, bàn giao cho tài xế của công ty (shipping), nhập hàng hoàn, đếm kiểm kê | Thao tác trên phiếu được phân công; ghi nhận số lượng thực tế |
| **Quản lý kho (Warehouse Manager)** | Quản lý **các kho được gán** (một hoặc nhiều kho). **Thiết lập:** kho, bản đồ, vị trí (thể tích m³, tải trọng), danh mục loại xe (không còn danh mục hãng vận chuyển — *✅ 04/12/2026*), *(✅ 10/12/2026 — XR-1)* **danh mục xe** và **hồ sơ tài xế** của kho mình ([09](../warehouse/09-shipping/README.md) BR-48), quy cách thùng; theo dõi **bảng sức chứa kho** ([06](../warehouse/06-warehouse-map-slotting/README.md)). **Nhập kho:** xử lý nhận thiếu / thừa / thùng lệch số chuẩn; quyết định hàng hoàn trong khu cách ly ([03](../warehouse/03-receipt/README.md)). **Xuất kho:** **ước tính tải** (tham khảo) cho đơn hoặc từng đợt giao của đơn có kho xuất là kho mình (*✅ 2026-11-29* — [09](../warehouse/09-shipping/README.md) BR-30), release đơn, tạo task lấy hàng & giao người, khu chờ xuất, chuyển task sang khu xuất hàng, *(✅ 2026-12-02)* **giao phiên kiểm thùng** cho nhân viên kho khác ([08](../warehouse/08-packing/README.md) BR-12), huỷ chuyến bàn giao, *(✅ 10/12/2026 — XR-2 … XR-5)* **phân xe & tài xế** cho chuyến ([09](../warehouse/09-shipping/README.md) BR-49), xem lại kết quả giao do tài xế ghi, **sửa / nhập thay** (kèm lý do và file — BR-50), ghi **sự cố vận chuyển** (BR-53), quyết với tài xế chờ giao lại hay chở về qua điện thoại, ngoài app (BR-54); không còn nhập giá đặt xe, không ghi mốc hành trình ([07](../warehouse/07-picking/README.md), [09](../warehouse/09-shipping/README.md)). **Kiểm soát tồn:** lập kiểm kê, **duyệt điều chỉnh tồn**, cách ly / gỡ cách ly, **báo cáo xuất – nhập – tồn** ([20](../warehouse/20-inventory-control/README.md)) *(✅ 2026-12-03)* Trả lời **câu hỏi nội bộ** Sale gửi đích danh trong chat — chỉ thấy câu hỏi, không đọc hội thoại ([16](../ecommerce/16-sales-chat/README.md) BR-17). | Duyệt / từ chối điều chỉnh tồn (người duyệt khác người gửi; kho chỉ có một quản lý thì System Admin duyệt); ghi đè gợi ý slotting; có đủ quyền thao tác như nhân viên kho — đó là quyền, không phải việc chính |
| **Tài xế (Driver, `DRIVER`)** *(✅ Đã chốt 10/12/2026 — XR-1, XR-3 … XR-5)* | Lái **xe của công ty**, thuộc một kho (hồ sơ tài xế do Quản lý kho khai báo); dùng **app di động**. Ký nhận hàng khi bàn giao tại kho; bấm **mốc hành trình** (rời kho, tới nơi giao, về kho); tại điểm giao ghi **kết quả giao từng shipment**: chụp biên bản giao nhận đã ký (POD), **từng thùng** nhận / từ chối (lý do theo tiêu chí + ảnh) / thiếu, nội dung bảo lưu; giao thất bại thì chọn lý do + ảnh bằng chứng; **giao lại tại chỗ** khi xe chờ được; ghi **sự cố vận chuyển** (mất, hư); chở thùng bị từ chối / hàng giao thất bại về kho xuất ([09](../warehouse/09-shipping/README.md) BR-50 … BR-55) | Chỉ xem và thao tác **chuyến được phân cho mình**; không thấy giá, đơn khác, tồn kho |
| **Điều phối sản xuất (Production Coordinator)** *(thêm 2026-11-07)* | Phạm vi **mọi kho**. **Duyệt kỹ thuật và kiểm duyệt nội dung** bản thiết kế khách tự làm ([12](../ecommerce/12-product-design/README.md)) *(✅ Chốt lại 2026-11-20)*. **Lập & gửi Đơn sản xuất** cho phần thiếu của từng đợt giao — gửi thẳng cho đơn vị sản xuất, không qua duyệt *(✅ Chốt lại 2026-11-20)*; chọn đơn vị sản xuất, ngày cần hàng, cờ duyệt mẫu in; ghi nhận đơn vị sản xuất **nhận đơn** (`Accepted`, ngày hoàn thành dự kiến, ghi chú tuỳ chọn), **tiến độ**, chuyển `In Production`; **vòng mẫu in** — tải ảnh / video mẫu (mỗi tệp gắn SKU), ghi ngày gửi mẫu vật, mở vòng in lại cho các SKU khách gửi lại và phân loại lý do `PRINT_DEFECT` / `CUSTOMER_CHANGE`, làm việc từ **hàng đợi việc mẫu** (*✅ 2026-12-03*); **đóng thiếu / huỷ** Đơn sản xuất; theo dõi **lịch sản xuất**, xử lý **cảnh báo trễ** với đơn vị sản xuất; khai báo **danh mục đơn vị sản xuất** và **thời gian sản xuất chuẩn**; lập **Đơn sản xuất bù** khi hàng lỗi phát hiện sau nhập kho ([17](../ecommerce/17-order-management/README.md), [20](../warehouse/20-inventory-control/README.md)) *(✅ 2026-12-03)* Trả lời **câu hỏi nội bộ** Sale gửi đích danh trong chat — chỉ thấy câu hỏi, không đọc hội thoại ([16](../ecommerce/16-sales-chat/README.md) BR-17). | Lập và gửi Đơn sản xuất (kể cả đơn mình lập); ghi nhận tiến độ sản xuất; duyệt / trả lại bản thiết kế của khách; không chat với khách |
| **Kế toán (Accountant)** | **Lập phiếu thu** (đối chiếu sao kê) cho các **đợt thanh toán của hợp đồng**, huỷ phiếu thu ghi sai, **công nợ phải thu của khách sỉ** (báo cáo công nợ theo khách & tuổi nợ; xuất Excel phiếu thu để nhập phần mềm kế toán — [15](../ecommerce/15-payment/README.md) §4.7), **Sổ dòng tiền** của tài khoản nhận và số dư đầu ngày (*✅ 2026-12-05* — [15](../ecommerce/15-payment/README.md) §4.11), **Tổng quan tài chính** — màn tài chính duy nhất (*✅ 2026-12-05* — [15](../ecommerce/15-payment/README.md) §4.15), ghi nhận đã hoàn tiền; **duyệt / từ chối đơn bị treo do công nợ** và **duyệt hạn mức, kỳ hạn công nợ, lịch thanh toán mặc định của khách** ([15](../ecommerce/15-payment/README.md)) — sửa hạn mức & kỳ hạn trên **trang khách** ([18](../ecommerce/18-customer-information/README.md)); **phát hành hoá đơn điện tử** theo từng lần giao qua nhà cung cấp hoá đơn điện tử, lập hoá đơn điều chỉnh / thay thế ([21](../ecommerce/21-e-invoice/README.md)) *(✅ 2026-12-03)* Trả lời **câu hỏi nội bộ** Sale gửi đích danh trong chat — chỉ thấy câu hỏi, không đọc hội thoại ([16](../ecommerce/16-sales-chat/README.md) BR-17). | Lập / huỷ phiếu thu, ghi nhận đã hoàn; duyệt tín dụng & hạn mức; chạy đối soát; **xem chi tiết & lịch sử đơn, hợp đồng (chỉ đọc)** *(Quyết định 21/10/2026)*; **xem hồ sơ khách (chỉ đọc)** *(✅ Đã chốt 2026-11-25)*, kể cả **thông tin pháp lý — không sửa** *(✅ 2026-11-29)*; **duyệt lịch thanh toán mặc định** có đợt trả sau, tự sửa thì coi như đã duyệt *(✅ 2026-11-29)* |

#### Nhóm bán hàng sỉ (sales)

| Role | Trách nhiệm chính | Quyền hạn tiêu biểu |
|------|-------------------|---------------------|
| **Quản lý kinh doanh (Sales Manager)** | Quản lý **dữ liệu sản phẩm** — tạo, sửa, **xuất bản / ngừng xuất bản / ngừng kinh doanh** sản phẩm và từng quy cách, khoá / ngừng dùng SKU riêng, đăng ảnh (người đăng ≠ người tải), danh mục, thương hiệu, thuộc tính ([01](../warehouse/01-product-creation/README.md)) *(✅ Chốt lại 2026-12-04 — vòng đời mới)*; quản lý nội dung trên sàn bán hàng (**slug / SEO** — danh mục, thương hiệu, slug / SEO chỉ Manager và System Admin sửa, *✅ 2026-11-29*), **bảng giá nội bộ** theo khách và **giá chuẩn của quy cách** (giá gợi ý cho Sale, không hiện trên sàn — [13](../ecommerce/13-catalog/README.md) §4.2); khai báo **cấu hình in** cho quy cách — model 3D, khoảng không in, ràng buộc file ([01](../warehouse/01-product-creation/README.md)); **đổi trạng thái khách** và quản lý **nhóm khách** ([18](../ecommerce/18-customer-information/README.md)); **nhận thông báo khi Đơn sản xuất được gửi** và xem mọi Đơn sản xuất ([17](../ecommerce/17-order-management/README.md)); **duyệt giá báo giá** có bậc giảm quá ngưỡng so với giá tham chiếu (mặc định 10%) hoặc không có giá tham chiếu ([14](../ecommerce/14-cart-and-order/README.md) BR-10, BR-24) *(✅ Chốt lại 2026-11-26: thay "nhận thông báo báo giá thấp hơn giá gợi ý quá ngưỡng" của 2026-11-25)* *(✅ Chốt lại 2026-11-20: bỏ duyệt bản thiết kế và duyệt / gửi Đơn sản xuất — chuyển cho Điều phối sản xuất)*. *(✅ 2026-11-28)* **Phân công khách**: giao / đổi **Sale phụ trách** khách (kèm lý do), **chuyển khách hàng loạt** khi Sale nghỉ (kể cả chuyển tạm và trả lại), lập **lịch người thay** cho Sale vắng, theo dõi **bảng tải** từng Sale (tạm dừng nhận khách, sức chứa); nhận việc của khách **chưa có người phụ trách** (hàng chờ chat, thông báo dự phòng — §6); **giao khách tiềm năng** cho Sale; **quyết yêu cầu đổi Sale** của khách; duyệt **ngoại lệ mã số thuế** ([18](../ecommerce/18-customer-information/README.md) §4.5–§4.7). Manager **chỉ điều phối, không giữ khách để tự lập báo giá**: không bao giờ được giao làm người phụ trách hay người thay — hai vai trò này luôn là Nhân viên Sale đang làm (✅ Đã chốt 2026-11-28 — [open-questions D42](../open-questions/README.md)). *(✅ 2026-11-29)* Đọc mọi hội thoại chat (giám sát chat); **không** tạo / sửa bản thiết kế, **không** đóng yêu cầu báo giá từ thiết kế, **không** lập / ghi ý kiến đề nghị cấp hạn mức; **xem** lịch thanh toán mặc định của khách, không sửa | Xuất bản / ngừng xuất bản / ngừng kinh doanh sản phẩm, xuất bản / ngừng xuất bản quy cách (không còn duyệt sản phẩm — *(✅ Chốt lại 2026-12-04 — vòng đời mới)*); khai báo cấu hình in và **giá chuẩn** của quy cách; **duyệt / từ chối giá báo giá**; chặn / gỡ chặn / đóng / mở lại khách; **xem báo giá, đơn (chỉ đọc, ngoài duyệt giá báo giá)** *(✅ Đã chốt 2026-11-25; cập nhật 2026-11-26)*; **giao / đổi / chuyển người phụ trách khách** (`customer-sales-owners:UPDATE`) *(✅ 2026-11-28)*; luật chế độ chặt không bao giờ chặn người giữ quyền này, nhưng ma trận quyền của role vẫn chặn: **ma trận quyền về báo giá, đơn của Quản lý kinh doanh không đổi**, vẫn chỉ đọc báo giá, đơn *(✅ Đã chốt 2026-11-28 — [open-questions D42](../open-questions/README.md))*; **duyệt điều khoản hợp đồng khác chuẩn**; **ký phía công ty theo uỷ quyền**, khác người lập / gửi (§2.3; ✅ 2026-11-28); *(✅ 2026-12-01)* giữ **% dự phòng** (có nhật ký — [14](../ecommerce/14-cart-and-order/README.md) BR-39) *(Quyết định 02/12/2026: bỏ ngưỡng duyệt vượt ngân sách, duyệt giá đặt xe vượt ngân sách chuyến, báo cáo lãi lỗ vận chuyển)*; *(✅ 2026-12-05)* **xem Tổng quan tài chính** (chỉ đọc — [15](../ecommerce/15-payment/README.md) §4.15) *(✅ 10/12/2026)* Ghi **lịch hẹn nhận hàng** với khách trước khi kho phân xe & tài xế ([09](../warehouse/09-shipping/README.md) BR-43). |
| **Nhân viên Sale (Sales Staff)** | Tạo hồ sơ khách sỉ, nhận **yêu cầu báo giá từ bản thiết kế** của khách ([16](../ecommerce/16-sales-chat/README.md)), lập **báo giá** (gửi duyệt giá khi giảm quá ngưỡng so với giá tham chiếu — [14](../ecommerce/14-cart-and-order/README.md) BR-10), tạo **đơn hàng** từ báo giá đã chấp nhận, lập & gửi **hợp đồng mua bán**, tải bản hợp đồng đã ký ([14](../ecommerce/14-cart-and-order/README.md)), **chat với khách** ([16](../ecommerce/16-sales-chat/README.md)); với đơn đã `Confirmed`: **chọn kho xuất** khi hệ thống không tự chọn được theo báo giá, **đổi kho xuất** (*2026-12-06*), **treo / gỡ treo đơn**, **duyệt / từ chối yêu cầu huỷ**, **quyết định cho phép giao một phần**, **đổi SKU dòng đơn**, **dời cửa sổ giao**; nhắc khách duyệt mẫu in (thẻ do hệ thống tự đăng) và báo tiến độ sản xuất cho khách trong chat (Đơn sản xuất do Điều phối sản xuất lập — *2026-11-07*) ([17](../ecommerce/17-order-management/README.md)), xử lý khiếu nại. *(✅ 2026-11-28)* Là **Sale phụ trách** của các khách mình tạo, được giao, hoặc nhận từ hàng chờ chat; lập **lịch người thay** khi mình nghỉ phép và **lo thay** khách của Sale khác trong lịch; liên hệ và **chuyển thành khách** các khách tiềm năng được giao ([18](../ecommerce/18-customer-information/README.md) §4.5, §4.6). *(✅ 2026-11-29)* **Đặt lịch thanh toán mặc định** của khách; nhập **số đợt giao dự kiến** ~~, **tỉnh / thành giao** và tham khảo ô **ước lượng vận chuyển**~~ khi báo giá (*✅ chốt lại 2026-12-01:* chọn / thêm **địa chỉ giao**, chọn **kho dự kiến xuất**, ước tính **ngân sách vận chuyển**, đặt **phụ phí vận chuyển / thùng** từng dòng không cần duyệt; xem % dự phòng — [14](../ecommerce/14-cart-and-order/README.md) BR-20, BR-34, BR-38); lập **phụ lục đổi địa chỉ** sau khi ký; theo dõi sản xuất trên màn **"Tiến độ đơn của khách"**; *(✅ 10/12/2026 — GT-1, GT-5 … GT-7, GT-11)* xử lý **ca giao thất bại**: ghi **nhóm lỗi** (do khách / do bên bán) kèm căn cứ, quyết định (giao lại riêng, giao kèm đợt sau, giao tới địa chỉ mới, giữ hàng chờ khách nhận, chấm dứt) và **phí giao thất bại** (tự nhập; 0 khi lỗi do bên bán); bấm **Thực hiện** hướng khách chọn trên thẻ **"Giao thiếu N thùng"** ([17](../ecommerce/17-order-management/README.md) BR-41, BR-43) | **Chỉ xem** sản phẩm, quy cách, SKU riêng — không tạo, sửa, tải ảnh, đổi trạng thái ([01](../warehouse/01-product-creation/README.md) BR-14) *(✅ Chốt lại 2026-12-04 — vòng đời mới)*; không quản lý danh mục, thương hiệu, không sửa slug / SEO (*✅ 2026-11-29*); **xem mọi** khách và đơn (phạm vi `ALL`, §2.5.3), lọc "Khách của tôi"; *(✅ 2026-11-29)* **đọc** hội thoại chat, **xem** hoá đơn điện tử chỉ với khách mình phụ trách / đang lo thay hoặc khách chưa có người phụ trách (chat: thêm hội thoại mình đang được giao); **không** tạo / sửa bản thiết kế của khách (*✅ Chốt lại 2026-11-30*); **không** ước tính tải, không xem bảng sức chứa kho; **lập, sửa, gửi, huỷ báo giá, hợp đồng** và **chủ động chat** chỉ với khách **mình phụ trách / đang lo thay** hoặc khách **chưa có người phụ trách** (chế độ chặt — [14](../ecommerce/14-cart-and-order/README.md) BR-25, [16](../ecommerce/16-sales-chat/README.md) BR-12); việc vận hành sau khi ký làm được cho mọi đơn, làm hộ thì ghi vết và báo người phụ trách ([17](../ecommerce/17-order-management/README.md) BR-32); **không đổi được người phụ trách** khách *(✅ Chốt lại 2026-11-28 — thay "xem & thao tác mọi khách; Sale phụ trách một chứng từ là người gửi nó" của 2026-11-25)*; tạo báo giá, đơn, hợp đồng; xem ~~Đơn sản xuất & lịch sản xuất~~ tóm tắt tiến độ Đơn sản xuất trên màn "Tiến độ đơn của khách" *(✅ Chốt lại 2026-11-29)*; huỷ đơn / đóng phần còn lại; **bật / tắt cờ cho phép giao một phần** của đơn *(Quyết định 21/10/2026)* |

### 2.2. Vai thao tác (operational hat — không phải role riêng)

Warehouse Staff được gọi theo công đoạn được phân công. Đây chỉ là **cách gọi theo ngữ cảnh**, không phải role đăng nhập riêng:

| Vai thao tác | Công đoạn | Module |
|--------------|-----------|--------|
| Receiver | Nhập kho thành phẩm theo Đơn sản xuất, nhập hàng hoàn vào khu cách ly, kiểm đếm số thùng | [03](../warehouse/03-receipt/README.md) |
| Putaway Operator | Cất hàng vào vị trí — từng thùng, hoặc **theo lượt**: quét thùng lên xe, hệ thống gán bin cho cả xe, giữ chỗ và sắp lộ trình (*✅ 2026-11-08*) | [05](../warehouse/05-putaway/README.md) |
| Picker | Lấy nguyên thùng theo task được giao (mỗi đơn một task), đưa về khu chờ xuất hoặc khu xuất hàng, báo thiếu, cất lại hàng của đơn huỷ | [07](../warehouse/07-picking/README.md) |
| Packer | Quét kiểm đủ thùng cho đơn, dán nhãn giao hàng, gom thùng thành shipment (không đóng lại hàng) | [08](../warehouse/08-packing/README.md) |
| Dispatch Staff | Lập kế hoạch xếp hàng lên xe (Load Planning) cho mọi đơn (giao nguyên chuyến); *(✅ 10/12/2026 — XR-2)* **phân xe & tài xế** của công ty cho chuyến (xe `AVAILABLE` đúng loại của kế hoạch, cùng kho; tài xế đang làm của kho), bỏ phân xe kèm lý do — không còn đặt xe, giá đã thoả thuận, file nhập thông tin xe, mã vận đơn; **in bộ chứng từ bàn giao** (biên bản bàn giao vận chuyển mang **mã chuyến** và mã vạch; Phiếu xuất kho 02-VT từng đơn; Kế toán và Sale chưa có quyền xem 02-VT) rồi **xác nhận bàn giao** (không quét — *✅ 04/12/2026*; tài xế ký nhận), **gỡ lô khỏi xe** đã phân; **Thử quét** chỉ để thử | [09](../warehouse/09-shipping/README.md) |

### 2.3. Quyền theo ngữ cảnh (permission — không phải role)

Một số chức năng là **quyền** gán cho role qua cấu hình RBAC, không phải chức danh riêng. Trong tài liệu, "Người duyệt (Approver)" là cách gọi tắt của *người giữ quyền phê duyệt tương ứng*.

> **Quyết định 22/10/2026:** mọi kiểm tra truy cập trong hệ thống đi qua **mã quyền**, không chức năng nào bị khoá cứng theo tên vai trò. Cột "Gán mặc định cho" dưới đây (và "Quyền hạn tiêu biểu" ở §2.1) chỉ là cấu hình ban đầu: System Admin cấp một quyền cho vai trò khác trên màn phân quyền thì chức năng đó mở cho vai trò ấy, không cần sửa mã. Phạm vi dữ liệu (theo kho, đơn của chính khách) vẫn là điều kiện riêng, không phải kiểm tra vai trò.

| Quyền | Nội dung | Gán mặc định cho |
|-------|----------|------------------|
| Duyệt điều khoản hợp đồng khác chuẩn | Duyệt / từ chối nháp có Điều khoản khác hoặc mức phạt / bảo hành khác mặc định; duyệt điều khoản trước khi kiểm công nợ và gửi khách ([14](../ecommerce/14-cart-and-order/README.md) BR-28) *(✅ Đã chốt 2026-11-28)* | Quản lý kinh doanh, System Admin |
| Ký hợp đồng phía công ty | Người được uỷ quyền ký trong trang quản trị hoặc tải PDF đã ký số bên ngoài lên từ `Customer Signed`; **khác người lập và người gửi**, kể cả System Admin; quyền hệ thống không thay giấy uỷ quyền ([14](../ecommerce/14-cart-and-order/README.md) BR-30, BR-31) *(✅ Đã chốt 2026-11-28)* | Quản lý kinh doanh, System Admin |
| Quyết định giao một phần | Bật / tắt cờ cho phép giao một phần của đơn ([17](../ecommerce/17-order-management/README.md) §4.2) *(Quyết định 21/10/2026)* | Sales Staff, System Admin |
| Ghi lịch hẹn nhận hàng *(✅ 10/12/2026 — GN-5)* | Ghi / sửa **lịch hẹn nhận hàng** đã xác nhận với khách cho từng shipment — điều kiện để phân xe & tài xế ([09](../warehouse/09-shipping/README.md) BR-43; *✅ 10/12/2026 — XR-2*) | Quản lý kinh doanh, System Admin |
| Duyệt kỹ thuật thiết kế | Duyệt kỹ thuật và kiểm duyệt nội dung (bản quyền, nội dung không phù hợp) bản thiết kế khách gửi duyệt đã qua tự kiểm: **duyệt** → hệ thống chốt file mô tả thiết kế, sinh SKU riêng; **trả lại** kèm lý do. Người tạo là khách, người duyệt luôn là nhân viên Điều phối sản xuất ([12](../ecommerce/12-product-design/README.md)) *(Đã chốt 2026-11-04; cập nhật 2026-11-05; ✅ Chốt lại 2026-11-20: chuyển từ Quản lý kinh doanh)* | Điều phối sản xuất |
| Lập Đơn sản xuất | Lập / sửa / **gửi** (không qua duyệt — *✅ Chốt lại 2026-11-20*) / huỷ Đơn sản xuất (kể cả Đơn sản xuất bù); khai báo danh mục đơn vị sản xuất và thời gian sản xuất chuẩn ([17](../ecommerce/17-order-management/README.md) §4.3) *(✅ Đã chốt 2026-11-07)* | Điều phối sản xuất |
| Ghi nhận tiến độ sản xuất | Ghi nhận đơn vị sản xuất nhận đơn, ngày hoàn thành dự kiến, chuyển `In Production`; tải mẫu in, mở vòng in lại, phân loại lý do in lại; đóng thiếu Đơn sản xuất ([17](../ecommerce/17-order-management/README.md) §4.3) *(✅ Đã chốt 2026-11-07)* | Điều phối sản xuất |
| Nhận thông báo Đơn sản xuất được gửi | Được báo (trong app) mỗi khi một Đơn sản xuất được gửi cho đơn vị sản xuất — giám sát sau khi gửi, thay cho quyền "Duyệt Đơn sản xuất" đã bỏ ([17](../ecommerce/17-order-management/README.md) BR-23) *(✅ Chốt lại 2026-11-20)* | Quản lý kinh doanh, System Admin |
| Duyệt giá báo giá (`sales-quote-price-approvals:APPROVE`) | Duyệt / từ chối báo giá **chờ duyệt giá** — có bậc giảm quá ngưỡng so với giá tham chiếu (mặc định 10%) hoặc không có giá tham chiếu; duyệt thì báo giá gửi khách ngay, từ chối bắt buộc lý do; người duyệt khác người gửi duyệt ([14](../ecommerce/14-cart-and-order/README.md) BR-10, BR-24) *(✅ Đã chốt 2026-11-26)* | Quản lý kinh doanh, System Admin |
| Giá chuẩn của quy cách (`catalog-standard-prices`) | Khai báo / sửa / xoá **giá chuẩn** của quy cách (1–20 bậc theo số thùng, đơn giá / cái); xem giá chuẩn ([13](../ecommerce/13-catalog/README.md) §4.2) *(✅ Đã chốt 2026-11-26)* | Sửa: Quản lý kinh doanh, System Admin; xem: Sales Staff |
| Bỏ xe khỏi kế hoạch *(trước đây "Huỷ có kiểm soát kế hoạch xe")* | Bỏ xe `Planned` khỏi kế hoạch khi mọi xe khác đã rời kho; bắt buộc mã lý do + ghi chú ([09](../warehouse/09-shipping/README.md) BR-14) *(Quyết định 02/11/2026)*. *(✅ 04/12/2026: **không còn huỷ có kiểm soát** kế hoạch / xe đã xếp — bỏ bước "Bắt đầu xếp xe"; quyền này chỉ còn bảo vệ "bỏ xe khỏi kế hoạch". "Gỡ lô khỏi xe" dùng quyền dispatch như bàn giao, không thêm quyền mới.)* | Quản lý kho, System Admin |
| Tham số ngân sách vận chuyển (`sales-freight-budget-settings:READ` / `:UPDATE`) *(✅ Đã chốt 2026-12-01)* | Xem; sửa **% dự phòng** — mỗi lần sửa ghi nhật ký (giá trị cũ, mới, người, thời điểm, ghi chú) ([14](../ecommerce/14-cart-and-order/README.md) BR-39). *(Quyết định 02/12/2026: bỏ ngưỡng duyệt vượt ngân sách.)* | Sửa: Quản lý kinh doanh, System Admin; xem: thêm Sales Staff |
| Công tắc ghép đơn trên xe (`fulfillment-consolidation-settings:READ` / `:UPDATE`) *(✅ Đã chốt 2026-12-01)* | Xem; bật / tắt cho hàng của khách hoặc địa chỉ khác đi chung một kế hoạch xe, có nhật ký; chỉ áp cho kế hoạch lập mới ([09](../warehouse/09-shipping/README.md) BR-34) | Bật / tắt: System Admin; xem: mọi vai trò giữ quyền lập / sửa kế hoạch xe, Quản lý kinh doanh |
| ~~Duyệt vượt ngân sách chuyến (`fulfillment-freight-overruns:READ` / `:APPROVE`)~~ | *(Bỏ — Quyết định 02/12/2026: không còn ngân sách chuyến và duyệt vượt.)* | — |
| ~~Báo cáo lãi lỗ vận chuyển (`reporting-freight-pnl:VIEW_PAGE` / `:READ`)~~ | *(Bỏ — Quyết định 02/12/2026: bỏ màn báo cáo; giá đặt xe xem ở trang chuyến và trang đơn — [09](../warehouse/09-shipping/README.md) BR-32. Từ 10/12/2026 giá đặt xe cũng bỏ — XR-6.)* | — |
| Bấm mốc hành trình (`fulfillment-tracking-milestones:UPDATE`) *(Quyết định 02/12/2026; ✅ chốt lại 10/12/2026 — XR-4: chuyển từ Quản lý kho sang tài xế)* | Trên app: `DEPARTED` (rời kho — theo chuyến, sau xác nhận bàn giao), `ARRIVED` (tới nơi giao — theo shipment; giao lại tại chỗ thì bấm thêm lần nữa), `RETURNED` (về kho — chuyến `Completed`); không GPS; mỗi mốc một lần, không sửa / xoá ([09](../warehouse/09-shipping/README.md) BR-51, BR-55). Quản lý kho **không còn** quyền này | Tài xế (chuyến được phân cho mình), System Admin |
| Danh mục xe & hồ sơ tài xế *(✅ Đã chốt 10/12/2026 — XR-1)* | Khai báo / sửa **xe** (biển số duy nhất, loại xe, kho trực thuộc, trạng thái `AVAILABLE` / `MAINTENANCE` / `INACTIVE`) và **hồ sơ tài xế** (tài khoản `DRIVER`, kho, hạng bằng lái, điện thoại, Đang làm / Ngưng) của kho mình; tài khoản tài xế tạo theo quy trình tạo người dùng chung (§2.5.1) ([09](../warehouse/09-shipping/README.md) BR-48) | Quản lý kho (kho được gán), System Admin |
| Phân xe & tài xế *(✅ Đã chốt 10/12/2026 — XR-2; thay "ghi nhận đặt xe")* | Chọn xe và tài xế cho chuyến `Planned` → `Assigned`; bỏ phân xe → `Planned` (lý do bắt buộc); chặn một xe / một tài xế trên hai chuyến chưa `Completed` (⚠️ [open-questions GT-22](../open-questions/README.md)) ([09](../warehouse/09-shipping/README.md) BR-49) | Nhân viên kho (vai Dispatch Staff), Quản lý kho, System Admin |
| Xem chuyến được phân *(✅ Đã chốt 10/12/2026 — XR-1)* | App tài xế: chỉ chuyến được phân cho mình — điểm giao, lịch hẹn, người nhận, danh sách thùng, chứng từ; không thấy giá, đơn khác, tồn kho ([09](../warehouse/09-shipping/README.md) BR-48) | Tài xế |
| Ghi kết quả giao & thùng *(✅ Đã chốt 10/12/2026 — XR-3, GT-3, GT-10)* | Theo từng shipment: POD 1–5 ảnh / PDF (bắt buộc khi có thùng nhận), **từng thùng** nhận / từ chối (lý do + ảnh) / thiếu, nội dung bảo lưu; giao thất bại: lý do + 1–5 ảnh (ghi chú bắt buộc với `OTHER`); lần giao mới trên cùng shipment khi chuyến chưa `Completed` ([09](../warehouse/09-shipping/README.md) BR-50, BR-52, BR-54) | Tài xế (chuyến của mình) |
| Sửa / nhập thay kết quả giao *(✅ Đã chốt 10/12/2026 — XR-3)* | Sửa kết quả tài xế ghi (lý do + 1–5 file); **nhập thay** từ biên bản giấy / ảnh tài xế gửi khi tài xế không dùng được app, hệ thống ghi "nhập thay" (⚠️ [open-questions GT-16](../open-questions/README.md)) ([09](../warehouse/09-shipping/README.md) BR-50) | Quản lý kho, System Admin |
| Ghi sự cố vận chuyển *(✅ Đã chốt 10/12/2026 — XR-5)* | Ghi `TransportIncident` của chuyến: xe, tài xế, shipment, thùng, loại `LOST` / `DAMAGED` / `OTHER`, nguyên nhân, ảnh; bắt buộc khi có thùng thiếu hoặc bị từ chối do hư — trước khi ghi giảm các thùng đó ([09](../warehouse/09-shipping/README.md) BR-53, [20](../warehouse/20-inventory-control/README.md) BR-23) | Tài xế (chuyến của mình), Quản lý kho, System Admin |
| Quyết định ca giao thất bại *(✅ Đã chốt 10/12/2026 — GT-1, GT-4 … GT-7)* | Ghi **nhóm lỗi** (do khách / do bên bán) kèm ghi chú căn cứ, một quyết định (giao lại riêng / kèm đợt sau / tới địa chỉ mới / giữ hàng chờ khách nhận / chấm dứt — hai hướng cuối chỉ khi lỗi do khách) và **phí giao thất bại** (VND chưa thuế, ≥ 0; > 0 chỉ khi lỗi do khách và hợp đồng có điều khoản; hệ thống không gợi ý số); thực hiện thẻ "Giao thiếu N thùng" ([17](../ecommerce/17-order-management/README.md) BR-41, BR-43) | Sales Staff, System Admin |
| Duyệt điều chỉnh tồn | Duyệt / từ chối điều chỉnh tồn; người duyệt khác người gửi ([20](../warehouse/20-inventory-control/README.md)) | Quản lý kho (System Admin khi kho chỉ có một quản lý) |
| Duyệt tín dụng & lịch thanh toán | Duyệt / từ chối đơn bị treo do công nợ (vượt hạn mức, khách quá hạn); duyệt hạn mức, kỳ hạn công nợ, lịch thanh toán mặc định của khách (lịch có đợt trả sau giao; Kế toán tự sửa lịch thì coi như đã duyệt — *✅ 2026-11-29*) | Kế toán |
| Lịch thanh toán mặc định (`customer-payment-schedules`) *(✅ Đã chốt 2026-11-29)* | Xem; đặt / sửa lịch (lịch có đợt trả sau chờ duyệt); duyệt (dòng trên) ([18](../ecommerce/18-customer-information/README.md) BR-27) | Đặt / sửa: Sales Staff, Kế toán; duyệt: Kế toán; xem: thêm Quản lý kinh doanh |
| Đề nghị cấp hạn mức (`customer-credit-requests`) *(✅ Đã chốt 2026-11-29)* | Tạo thay khách, ghi ý kiến, rút đề nghị mình tạo; Kế toán quyết ([15](../ecommerce/15-payment/README.md) BR-21) | Tạo / ghi ý kiến: Sales Staff; quyết: Kế toán; Quản lý kinh doanh chỉ xem |
| Danh mục, thương hiệu, slug / SEO *(✅ Đã chốt 2026-11-29)* | Tạo / sửa danh mục, thương hiệu, nội dung sàn (slug / SEO) — quyền ghi riêng, tách khỏi quyền tạo / sửa sản phẩm; từ điển thuộc tính vốn đã có quyền riêng, giữ như cũ ([01](../warehouse/01-product-creation/README.md) BR-22, [13](../ecommerce/13-catalog/README.md) BR-18) | Quản lý kinh doanh, System Admin |
| Ước tính tải (`fulfillment-load-estimates`) *(✅ Chốt lại 2026-11-29)* | Ước tính tải cho đơn / đợt giao, ước tính thử từ file Excel; theo phạm vi kho được gán ([09](../warehouse/09-shipping/README.md) BR-30) | Quản lý kho, System Admin (bỏ Sales Staff) |
| Giao phiên kiểm thùng (`fulfillment-packing-assignment:UPDATE`) *(✅ Đã chốt 2026-12-02)* | Giao phiên kiểm thùng đang `In Progress` cho nhân viên kho khác của kho xuất; có nhật ký ai giao, giao cho ai, lúc nào; theo phạm vi kho được gán ([08](../warehouse/08-packing/README.md) BR-12) | Quản lý kho, System Admin |
| Xem hoá đơn điện tử *(✅ Đã chốt 2026-11-29)* | Xem danh sách, chi tiết, file hoá đơn; Sale chỉ của khách mình phụ trách / đang lo thay / chưa có người phụ trách; nhật ký gọi nhà cung cấp chỉ Kế toán ([21](../ecommerce/21-e-invoice/README.md) BR-13) | Mọi khách: Kế toán, Quản lý kinh doanh, System Admin; khách mình: Sales Staff |
| Gửi lại email hoá đơn (`einvoice-mails:UPDATE`) *(✅ Đã chốt 2026-11-29)* | Gửi lại email hoá đơn đã phát hành; nhận thông báo "hoá đơn chưa gửi được email" — quyền riêng, tách khỏi quyền sửa thông tin pháp lý của khách ([21](../ecommerce/21-e-invoice/README.md) BR-14) | Các vai trò gửi lại được trước khi tách quyền, gồm Kế toán |
| Hoàn tiền | Ghi nhận đã hoàn (số tiền, ngày, mã sao kê) cho số tiền phải hoàn do hệ thống tính khi huỷ / đóng phần còn lại / trả hàng ([15](../ecommerce/15-payment/README.md) §4.5) *(✅ 2026-11-06)* | Kế toán (System Admin có toàn quyền) |
| Phát hành hoá đơn điện tử | Phát hành / phát hành lại / tra lại hoá đơn qua nhà cung cấp hoá đơn điện tử; lập hoá đơn điều chỉnh / thay thế; huỷ nháp ([21](../ecommerce/21-e-invoice/README.md)) *(✅ Đã chốt 2026-11-06)* | Kế toán |
| Cấu hình kết nối hoá đơn điện tử | Môi trường của nhà cung cấp hoá đơn điện tử, thông tin xác thực, mẫu số, ký hiệu hoá đơn, ngưỡng cảnh báo lượt phát hành ([21](../ecommerce/21-e-invoice/README.md)) | System Admin |
| Xem nhật ký hệ thống | Tra cứu nhật ký hệ thống, chỉ đọc (§2.5.4) *(✅ Đã chốt 2026-11-15)* | System Admin |
| Giám sát chat (Chat Supervision) | Phân công hội thoại, giám sát SLA, nhận hội thoại **chuyển quản lý cho chính mình** (*✅ 2026-12-03*); ⚠️ trả lời khách khi hội thoại chuyển cho mình hoặc chưa có agent, còn lại **Tiếp quản** trước ([open-questions D93](../open-questions/README.md)); gộp hội thoại; **đọc mọi hội thoại** — người không giữ quyền này chỉ đọc hội thoại của khách mình phụ trách / đang lo thay, hội thoại mình đang được giao (khi còn mở), hoặc của khách chưa có người phụ trách ([16](../ecommerce/16-sales-chat/README.md) BR-16, *✅ 2026-11-29*) | Quản lý kinh doanh hoặc Sales Staff được chỉ định |
| Câu hỏi nội bộ chat (`chat-internal-requests:VIEW_PAGE` / `:READ` / `:UPDATE`) *(✅ Đã chốt 2026-12-03)* | Nhận và trả lời **câu hỏi nội bộ** Sale gửi đích danh từ một hội thoại; trang câu hỏi chỉ hiện câu hỏi, người hỏi, khách và chứng từ liên quan, **không** mở hội thoại; chỉ người giữ quyền này mới được chọn làm người được hỏi ([16](../ecommerce/16-sales-chat/README.md) BR-17) | Sales Staff, Quản lý kinh doanh, System Admin, Kế toán, Quản lý kho, Điều phối sản xuất (Nhân viên kho, Khách hàng: không) |
| Giao Sale phụ trách khách (`customer-sales-owners:UPDATE`) | Giao / đổi người phụ trách khách (lý do bắt buộc), chuyển khách hàng loạt, trả lại lô chuyển tạm, đặt tạm dừng / sức chứa nhận khách của từng Sale; luật chế độ chặt không chặn người giữ quyền này khi lập / gửi báo giá, hợp đồng cho khách của người khác ([18](../ecommerce/18-customer-information/README.md) BR-15, BR-21) *(✅ Đã chốt 2026-11-28)* | Quản lý kinh doanh, System Admin |
| Xem Sale phụ trách khách (`customer-sales-owners:READ`) | Xem người phụ trách, người thay, lịch sử phụ trách của khách *(✅ Đã chốt 2026-11-28)* | Sales Staff, Quản lý kinh doanh, Kế toán, System Admin |
| Lịch người thay (`staff-covers`) | Xem, lập, huỷ lịch "B lo thay A" — Sales Staff chỉ cho lần vắng của chính mình, Quản lý kinh doanh cho bất kỳ ai ([18](../ecommerce/18-customer-information/README.md) BR-17) *(✅ Đã chốt 2026-11-28)* | Sales Staff, Quản lý kinh doanh, System Admin |
| Khách tiềm năng (`sales-leads`) | Xem và xử lý khách tiềm năng — Sales Staff: lead được giao cho mình (liên hệ, chuyển thành khách, loại); Quản lý kinh doanh: mọi lead, giao, loại ([18](../ecommerce/18-customer-information/README.md) §4.6) *(✅ Đã chốt 2026-11-28)* | Sales Staff, Quản lý kinh doanh, System Admin |
| Xem bảng tải Sale (`sales-workload:READ`) | Màn "Phân công khách": số khách, đơn, báo giá, hội thoại, doanh số 30 ngày, nghỉ phép, tạm dừng, sức chứa của từng Sale ([18](../ecommerce/18-customer-information/README.md) §4.5 bước 22) *(✅ Đã chốt 2026-11-28)* | Quản lý kinh doanh, System Admin |
| Quyết yêu cầu đổi Sale (`sales-owner-change-requests:APPROVE`) | Chấp nhận (đổi người phụ trách) / từ chối (lý do bắt buộc) yêu cầu đổi Sale của khách ([18](../ecommerce/18-customer-information/README.md) §4.7) *(✅ Đã chốt 2026-11-28)* | Quản lý kinh doanh, System Admin |

Phân bổ trên là cấu hình mặc định khi cài đặt; người có quyền duyệt phân quyền sửa được ma trận quyền của từng role (§2.5.3).

### 2.4. Đối tác ngoài & actor hệ thống

| Actor | Vai trò |
|-------|---------|
| **Khách hàng sỉ (B2B Customer)** | Doanh nghiệp đã liên hệ trước, được Sale tạo tài khoản — Sale tự tìm khách, hoặc doanh nghiệp gửi **"Yêu cầu mở tài khoản doanh nghiệp"** trên website rồi Sales Manager giao Sale liên hệ (*✅ 2026-11-28*, [18](../ecommerce/18-customer-information/README.md) §4.6). Có **một Sale phụ trách**, xem được tên người đó trên trang tài khoản và **yêu cầu đổi người hỗ trợ** (Sales Manager quyết). Trên sàn bán hàng: xem hàng (**sàn không hiện giá**), **tự thiết kế** trên khuôn in của quy cách (tải ảnh / logo, xem trước 3D), **gửi duyệt**, xem lại, **tạo bản sửa**, **yêu cầu báo giá** từ bản thiết kế đã duyệt ([12](../ecommerce/12-product-design/README.md), [13](../ecommerce/13-catalog/README.md)), **duyệt / yêu cầu in lại mẫu in**, **chat với Sale**, chấp nhận báo giá, xem đơn, hợp đồng, đợt thanh toán & công nợ, **trạng thái từng đợt giao kèm các đợt thanh toán gắn đợt đó** (*✅ 2026-11-29*); yêu cầu chỉnh sửa hợp đồng khi `Sent`, ký OTP trên cổng hoặc tải PDF đã ký lên ([14](../ecommerce/14-cart-and-order/README.md)). **Không tự đặt hàng** trên sàn — đơn do Sale chốt. **Không có khách vãng lai (guest).** |
| **Đơn vị sản xuất (ngoài hệ thống)** | Xưởng của công ty **hoặc** đối tác bên ngoài — hệ thống xử lý như nhau, chỉ khác **kênh kết nối** khai báo trong danh mục Đơn vị sản xuất. Nhận **Đơn sản xuất** (kèm file mô tả thiết kế đã chốt), tự dựng bản in từ file mô tả, xác nhận nhận đơn, in **mẫu thử** khi đơn yêu cầu duyệt mẫu in, sản xuất và tự kiểm tra chất lượng, đóng thùng đúng số chuẩn, giao về **đúng kho nhận**. Hệ thống không quản lý quá trình sản xuất; **Điều phối sản xuất** ghi nhận phản hồi và tiến độ ([17](../ecommerce/17-order-management/README.md)) |
| **Dịch vụ bản đồ Goong (Address suggestion provider)** *(✅ 2026-12-01; giữ lại 02/12/2026)* | Bên thứ ba **ngoài hệ thống**: gợi ý địa chỉ khi người dùng gõ và trả **toạ độ** của gợi ý được chọn ([18](../ecommerce/18-customer-information/README.md) BR-29). Hệ thống gọi qua máy chủ của mình (khoá không lộ ra trình duyệt); dịch vụ lỗi thì người dùng gõ tay như thường |
| **Nhà cung cấp hoá đơn điện tử (E-invoice provider)** | Bên thứ ba **ngoài hệ thống**: nhận dữ liệu hoá đơn qua API, **ký số**, nộp cơ quan thuế, cấp số hoá đơn, trả file XML / PDF; gửi email hoá đơn cho bên mua (⚠️ giả định). Không đẩy kết quả về — hệ thống tự hỏi lại kết quả ([21](../ecommerce/21-e-invoice/README.md)) *(✅ Đã chốt 2026-11-06)* |

> *(✅ 10/12/2026 — XR-0)* Bỏ actor **Đơn vị vận chuyển (Carrier / 3PL)**: mọi chuyến do xe và **tài xế của công ty** chở (role `DRIVER` — §2.1).

Ngoài ra, nhiều module liệt kê **actor hệ thống** — các engine tự động (gợi ý bin khi cất hàng, lộ trình lấy hàng trên bản đồ kho (✅ 2026-11-29, [07](../warehouse/07-picking/README.md)), Wave Planner (phạm vi giai đoạn sau — [open-questions C17](../open-questions/README.md)), Load Planner, Payment Service, Notification (hộp thông báo — §6)…). Đây không phải người dùng; chúng thực thi quy tắc do các role trên cấu hình.

Một tài khoản có thể mang nhiều role (ví dụ Warehouse Staff kiêm Warehouse Manager ở kho nhỏ): quyền là hợp các role, phạm vi dữ liệu là phạm vi rộng nhất. Chi tiết tài khoản và phân quyền ở §2.5.

### 2.5. Tài khoản & phân quyền (Accounts & RBAC)

#### 2.5.1. Tài khoản nhân viên

| Trường | Ghi chú |
|--------|---------|
| Tên đăng nhập | Không đổi được |
| Email, họ tên | Sửa được |
| Role | Một hoặc nhiều role (§2.1) |
| Kho được gán | Một hoặc nhiều kho; quyết định phạm vi dữ liệu với role theo kho (§2.5.3) |
| Trạng thái | `Active` / `Locked` / `Disabled` |

1. **Tạo tài khoản** — người quản trị nhập thông tin, role, kho. Không nhập mật khẩu thì hệ thống sinh **mật khẩu tạm 16 ký tự**, hiện **một lần**; tài khoản bị đánh dấu **phải đổi mật khẩu**.
2. **Mật khẩu** — 10–72 ký tự, có ít nhất một chữ hoa, một chữ thường, một chữ số.
   - Người dùng tự đổi mật khẩu (phải nhập đúng mật khẩu cũ, mật khẩu mới khác mật khẩu cũ); tuỳ chọn đăng xuất các thiết bị khác.
   - Người quản trị đặt lại mật khẩu (nhập hoặc sinh mật khẩu tạm) → mọi phiên của tài khoản bị huỷ, phải đổi mật khẩu.
3. **Đăng nhập** — sai mật khẩu **5 lần liên tiếp** → **tự khoá 15 phút**, hết hạn tự mở; trong lúc khoá, hệ thống trả lời giống hệt sai mật khẩu. Mỗi địa chỉ IP tối đa 5 lần đăng nhập / phút.
4. **Phiên đăng nhập** — mỗi lần đăng nhập là một phiên, hiệu lực **8 giờ** (không có làm mới phiên); hệ thống kiểm phiên ở mọi thao tác. Người dùng xem được các phiên của mình, đăng xuất, đăng xuất các thiết bị khác.
5. **Phiên bị huỷ ngay** khi: đổi role của tài khoản, khoá, vô hiệu hoá, người quản trị đặt lại mật khẩu, hoặc người dùng đổi mật khẩu và chọn đăng xuất thiết bị khác.
6. **Đổi kho được gán** — có hiệu lực từ thao tác kế tiếp, không cần đăng nhập lại.
7. **Khoá / vô hiệu hoá tài khoản Sale** *(✅ 2026-11-28)* — làm được **ngay** (vì an ninh, không bắt giao khách trước). Hộp xác nhận ghi rõ người đó đang phụ trách bao nhiêu khách, bao nhiêu hội thoại mở và khách tiềm năng, kèm đường tới màn phân công. Sau khi khoá: khách của người đó sang **"Cần giao người phụ trách"**, hội thoại đang mở về hàng chờ, lịch thay mà người đó là người thay bị huỷ, khách tiềm năng đang mở của người đó về hàng chờ của Sales Manager, Sales Manager được báo ([18](../ecommerce/18-customer-information/README.md) BR-18). **Mở lại / kích hoạt lại** tài khoản không tự trả khách về.
8. ~~**Phiên làm hộ thiết kế**~~ *(bỏ 2026-11-30)* — ✅ Chốt lại 2026-11-30: bỏ việc Sale thiết kế hộ khách - chỉ khách tự thiết kế (thay phần tương ứng của quyết định 2026-11-29). Không có phiên nào cho nhân viên làm việc trên thiết kế của khách ([12](../ecommerce/12-product-design/README.md) §4.12).

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Active` | Đăng nhập được (trừ khi đang tự khoá 15 phút do sai mật khẩu) | → `Locked` (khoá), → `Disabled` (vô hiệu hoá) | Người quản trị tài khoản |
| `Locked` | Bị người quản trị khoá; chỉ **mở khoá** mới hết | → `Active` (mở khoá — cũng xoá khoá tự động), → `Disabled` | Người quản trị tài khoản |
| `Disabled` | Ngừng dùng; tài khoản được giữ để tra lịch sử | → `Active` (kích hoạt lại) | Người quản trị tài khoản |

```mermaid
stateDiagram-v2
    [*] --> Active: Tạo tài khoản
    Active --> Locked: Khoá
    Locked --> Active: Mở khoá
    Active --> Disabled: Vô hiệu hoá
    Locked --> Disabled: Vô hiệu hoá
    Disabled --> Active: Kích hoạt lại
```

**Ràng buộc với người quản trị tài khoản:**

- Chỉ **cấp được** quyền, role (hoặc bản sao role) mà **chính mình đang có đủ**.
- Chỉ **quản lý được** tài khoản không có quyền nào vượt mình — vì vậy chỉ System Admin cấp được role System Admin.
- **Không tự quản lý tài khoản của mình** (khoá, đổi role… cho chính mình).
- Luôn giữ **ít nhất một System Admin đang hoạt động**: không khoá, vô hiệu hoá hay thu role của System Admin cuối cùng.
- Luôn có **ít nhất một role giữ quyền sửa phân quyền**.
- Role khách hàng (`CUSTOMER`) không gán cho tài khoản nhân viên; tài khoản khách không mang role khác.

> ⚠️ Giả định: **quên mật khẩu tự phục vụ qua email**, **xác thực hai lớp (2FA)** và **làm mới phiên** thuộc phạm vi giai đoạn sau. Hiện người quên mật khẩu nhờ người quản trị đặt lại. Xem [open-questions A10](../open-questions/README.md).

#### 2.5.2. Tài khoản khách hàng sỉ

1. Khách **không tự đăng ký**. Sale tạo hồ sơ khách ([18](../ecommerce/18-customer-information/README.md)) → hệ thống tạo tài khoản cho người liên hệ (chưa có mật khẩu) và gửi **email mời**. Doanh nghiệp chưa có tài khoản chỉ gửi được **yêu cầu mở tài khoản** trên website (không cần đăng nhập) — thành khách tiềm năng, Sale liên hệ, xác minh rồi mới tạo hồ sơ ([18](../ecommerce/18-customer-information/README.md) §4.6) *(✅ 2026-11-28)*.
2. Link mời hiệu lực **72 giờ**; Sale gửi lại được sau tối thiểu 1 phút.
3. Người liên hệ mở link, **đặt mật khẩu** → kích hoạt. Tên đăng nhập là **email**.
4. Trạng thái hồ sơ khách quyết định đăng nhập: `Active` / `Pending Activation` đăng nhập được; `Blocked` / `Inactive` → tài khoản bị vô hiệu hoá, mọi phiên bị huỷ ([18](../ecommerce/18-customer-information/README.md)).

#### 2.5.3. Role, quyền và phạm vi dữ liệu

1. **Quyền** = **tài nguyên × hành động**, ví dụ `sales-contracts:APPROVE`. Hành động gồm: xem trang (`VIEW_PAGE`), đọc (`READ`), tạo (`CREATE`), sửa (`UPDATE`), xoá (`DELETE`), duyệt (`APPROVE`), xuất dữ liệu (`EXPORT`). Ba hành động cuối là **nhạy cảm**.
2. **Role** là tập quyền kèm **phạm vi dữ liệu**:

   | Phạm vi | Ý nghĩa | Role mặc định |
   |---------|---------|---------------|
   | `WAREHOUSE` | Chỉ dữ liệu của **các kho được gán** cho tài khoản; không được gán kho thì không thấy gì | Warehouse Staff, Warehouse Manager; *(✅ 10/12/2026)* Tài xế (kho trên hồ sơ tài xế, và chỉ chuyến được phân cho mình — XR-1) |
   | `ALL` | Toàn hệ thống | Mọi role nhân viên khác |
   | `OWN` | Chỉ dữ liệu của chính mình | Dùng cho các chức năng của khách trên cổng (đơn, công nợ, báo giá của chính khách) |

   Phạm vi theo nhóm (`TEAM`) chưa dùng. *(✅ 2026-11-28)* Sales Staff giữ phạm vi `ALL` để **xem**; quyền **làm** trên khách của Sale khác (lập / gửi báo giá, hợp đồng, chủ động chat) được kiểm thêm theo **Sale phụ trách khách** trong nghiệp vụ, không qua phạm vi dữ liệu ([18](../ecommerce/18-customer-information/README.md) BR-21). *(✅ Chốt lại 2026-11-29)* Hai thứ Sale **chỉ xem với khách mình phụ trách hoặc đang lo thay**, cũng kiểm theo Sale phụ trách khách chứ không qua phạm vi dữ liệu: **đọc hội thoại chat** (thêm hội thoại mình đang được giao khi còn mở, và hội thoại của khách chưa có người phụ trách — [16](../ecommerce/16-sales-chat/README.md) BR-16) và **xem hoá đơn điện tử** (thêm khách chưa có người phụ trách — [21](../ecommerce/21-e-invoice/README.md) BR-13). Quản lý kho chỉ ước tính tải cho đơn của kho được gán ([09](../warehouse/09-shipping/README.md) BR-30).
3. **9 role hệ thống**: 8 role nhân viên ở §2.1 và role **Khách hàng** (`CUSTOMER`) *(cập nhật 2026-11-07: thêm Điều phối sản xuất; ✅ 10/12/2026: thêm Tài xế `DRIVER` — XR-1)*. Role hệ thống không xoá, không đổi tên.
4. **Role tự tạo** — người có quyền tạo role tạo được role mới (tuỳ chọn sao chép từ role khác), đổi tên, đổi phạm vi; xoá được khi không còn ai mang role đó.
5. **Sửa ma trận quyền** của role (thay cả ma trận, hoặc cấp / thu từng quyền) cần quyền **duyệt phân quyền**. Ma trận của `CUSTOMER` và `SYSTEM_ADMIN` cố định. Thay đổi có hiệu lực từ thao tác kế tiếp của người mang role, không cần đăng nhập lại.
6. **Nhiều role** — một tài khoản mang nhiều role thì quyền là **hợp** các role, phạm vi là phạm vi **rộng nhất**.
7. **Ai quản trị tài khoản & phân quyền** — chỉ **System Admin**: tạo / sửa / khoá tài khoản nhân viên, tạo / sửa / xoá role, sửa ma trận quyền. *(✅ Đã chốt 2026-11-07: bỏ quyền quản trị tài khoản & phân quyền của Quản lý kinh doanh, cho khớp phiếu đăng ký đồ án.)*

#### 2.5.4. Nhật ký hệ thống (Audit log)

> ✅ Đã chốt 2026-11-15: có **màn nhật ký hệ thống** cho **System Admin**, chỉ đọc.

1. Hệ thống ghi **nhật ký** cho các thao tác quan trọng: **người thực hiện**, **thời điểm**, **hành động** (tạo, sửa, xoá, duyệt, từ chối, chuyển trạng thái, xuất dữ liệu, đăng nhập / đăng xuất, cấp / thu quyền), **loại và mã đối tượng**, **kết quả** (thành công / thất bại), **mã tương quan (correlation id)** của yêu cầu, địa chỉ máy, nội dung; dòng **liên quan an ninh** (đăng nhập / đăng xuất, cấp / thu quyền, xuất dữ liệu, xoá) được đánh dấu.
2. **Màn nhật ký** — chỉ **System Admin** xem (quyền xem nhật ký hệ thống). Tìm theo **người thực hiện**, **loại đối tượng**, **mã đối tượng**, **hành động**, **kết quả**, **khoảng thời gian**, **mã tương quan**, **chỉ dòng liên quan an ninh**; **mới nhất trước**; mở xem chi tiết từng dòng. Màn **chỉ đọc**: không sửa, không xoá nhật ký.
3. **Ghi rõ nội dung thay đổi** ở ba chỗ tài liệu yêu cầu ghi "gì": **giá nội bộ của khách** ([13](../ecommerce/13-catalog/README.md) §4.2) — SKU và các bậc giá mới; **giá chuẩn của quy cách** ([13](../ecommerce/13-catalog/README.md) §4.2, *✅ 2026-11-26*) — quy cách và các bậc giá mới (hoặc đã xoá); **bản đồ kho** ([06](../warehouse/06-warehouse-map-slotting/README.md) §4.1) — mã vị trí / mã đối tượng và các trường sau khi sửa. Nhật ký ghi giá trị **sau khi sửa**, không ghi cặp trước / sau cho mọi trường.
4. Nhật ký được giữ **180 ngày**; dòng liên quan an ninh giữ **730 ngày**.

### 2.6. Back office theo vai trò *(✅ Đã chốt 2026-11-29)*

> ✅ Đã chốt 2026-11-29: mỗi người mở back office là thấy **việc mình cần làm**, thông tin để quyết định và bước tiếp theo. Màn hình dùng chung được giữ, nhưng thứ tự menu, cột, bộ lọc, tab và nút thao tác bày theo công việc của từng vai trò.

1. **Nhân viên Sale**, **Quản lý kinh doanh**, **Kế toán** mỗi vai trò có **menu riêng**, sắp theo việc làm thường xuyên, và trang đầu **"Việc của bạn"** — các hàng việc đang chờ chính người đó xử lý. Các vai trò khác giữ menu hiện có.
2. Menu và trang đầu **chỉ là cách trình bày**: mọi màn đích và mọi thao tác vẫn kiểm theo **mã quyền** (§2.3) và phạm vi dữ liệu (§2.5.3). Bỏ một mục khỏi menu không có nghĩa thu quyền đọc dữ liệu đó (vẫn mở được từ đơn, từ hồ sơ khách). Thao tác không thuộc việc của vai trò thì ẩn; thao tác thuộc việc nhưng chưa đủ điều kiện thì nêu điều kiện. Tài khoản nhiều role giữ **hợp quyền** và chọn ngữ cảnh công việc.
3. **"Việc của bạn"** — hàng việc chính của từng vai trò:

   | Vai trò | Hàng việc chính | Không có ở vai trò này |
   |---------|-----------------|----------------------|
   | **Nhân viên Sale** | Khách đang chờ trả lời (hội thoại của mình / đang lo thay); lead cần liên hệ; yêu cầu báo giá sẵn sàng lập báo giá; báo giá cần tiếp tục (khách yêu cầu sửa, đã chấp nhận chưa chuyển đơn, sắp hết hạn); hợp đồng cần theo dõi (bị trả lại, chờ khách ký, chờ công ty ký); vòng mẫu chờ khách duyệt và đơn có cảnh báo trễ; việc sau bán (yêu cầu huỷ, giao thất bại chưa quyết, thẻ "Giao thiếu N thùng" chờ thực hiện — *✅ 10/12/2026*, trả hàng); đợt cần nhắc thu và hồ sơ cần bổ sung để phát hành hoá đơn | Sức chứa kho, ước tính thử, quản trị thương hiệu / danh mục / từ điển thuộc tính, lịch sản xuất của Điều phối sản xuất (thay bằng **"Tiến độ đơn của khách"** — [17](../ecommerce/17-order-management/README.md) §4.12 bước 47a) |
   | **Quản lý kinh doanh** | Báo giá chờ duyệt giá; hợp đồng chờ duyệt điều khoản và chờ công ty ký (hai hàng riêng); khách và lead cần giao người; yêu cầu đổi Sale; hội thoại quá SLA / chưa có người nhận / escalate; đơn có rủi ro sản xuất / giao; kết quả kinh doanh | Thao tác lập / sửa của Sale: đóng yêu cầu báo giá, lập / ghi ý kiến đề nghị cấp hạn mức, sửa lịch thanh toán mặc định |
   | **Kế toán** | Tiền về chưa gán; đợt cần thu (quá hạn là hàng riêng); hợp đồng chờ duyệt công nợ và đơn treo tín dụng; đề nghị cấp hạn mức và lịch thanh toán mặc định chờ duyệt; hoá đơn cần xử lý; hoàn tiền còn lại; trả hàng chờ quyết phần tiền | Màn vận hành kho; phiếu nhận, phiếu nhập hàng hoàn, điều chỉnh tồn chỉ còn tra cứu, chỉ đọc. Sửa thông tin pháp lý của khách |

   *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D113](../open-questions/README.md))* **Điều phối sản xuất** có hàng việc **"Cần lập đơn sản xuất"** (đợt giao còn thiếu; đơn chưa có kho xuất xếp riêng nhóm "Chờ Sale chọn kho xuất") và lối lập Đơn sản xuất từ trang đơn ([17](../ecommerce/17-order-management/README.md) §4.2, §4.3). *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D137](../open-questions/README.md))* Thêm **hàng đợi việc mẫu**: Đơn sản xuất cần tải vòng 1, đang chờ khách (kèm số ngày chờ), khách gửi lại SKU cần mở vòng mới ([17](../ecommerce/17-order-management/README.md) §4.3 bước 9a).
4. Số trên mỗi hàng việc tính **trên toàn bộ dữ liệu**, theo đúng bộ lọc của màn đích — gồm cả việc của khách đang lo thay — không đếm theo trang đang xem. **"Của tôi"** trong các ô việc và bộ lọc là khách mình **đang phụ trách hoặc đang lo thay hôm nay**, không phải Sale phụ trách lúc lập chứng từ (trường đó vẫn giữ trên chứng từ để truy vết và tính doanh số — [14](../ecommerce/14-cart-and-order/README.md) BR-26).
5. Menu theo vai trò dựa trên **quyền**, không đọc tên vai trò. Tài khoản nhiều vai trò thấy đủ mọi mục và chuyển được bố cục giữa các vai trò. Hàng rỗng ghi "Không có việc cần xử lý"; tải lỗi thì báo lỗi và cho thử lại, không hiện số 0.

---

## 3. Bản đồ module & mối liên kết (Module Map)

Theo năm nhóm chức năng đã chốt 2026-11-04:

| Nhóm chức năng | Module |
|----------------|--------|
| **Quản lý thiết kế** (khách tự thiết kế) | [12](../ecommerce/12-product-design/README.md) |
| **Bán hàng** — sàn bán hàng, bảng giá nội bộ, báo giá, đơn hàng theo số lượng, hợp đồng từng đơn, chat, khách hàng | [13](../ecommerce/13-catalog/README.md), [14](../ecommerce/14-cart-and-order/README.md), [16](../ecommerce/16-sales-chat/README.md), [17](../ecommerce/17-order-management/README.md), [18](../ecommerce/18-customer-information/README.md) |
| **Quản lý thanh toán** — theo hợp đồng, công nợ; hoá đơn điện tử theo lần giao *(bổ sung 2026-11-06)* | [15](../ecommerce/15-payment/README.md), [21](../ecommerce/21-e-invoice/README.md) |
| **Quản lý kho** — dữ liệu sản phẩm, nhập kho thành phẩm, vận hành kho, xuất kho, kiểm soát tồn | [01](../warehouse/01-product-creation/README.md), [03](../warehouse/03-receipt/README.md), [05](../warehouse/05-putaway/README.md)–[08](../warehouse/08-packing/README.md), [11](../warehouse/11-intra-warehouse-transfer/README.md), [20](../warehouse/20-inventory-control/README.md) |
| **Quản lý giao hàng** — đội xe & tài xế của công ty *(✅ 10/12/2026)* | [09 — Giao hàng (Shipping)](../warehouse/09-shipping/README.md) |

```mermaid
flowchart TB
    subgraph MASTER["Master Data"]
        PC[01 · Product Creation]
    end

    subgraph WH["Mảng A — Kho thành phẩm (Warehouse / Back-office)"]
        direction TB
        RC[03 · Nhập kho thành phẩm]
        PA[05 · Putaway]
        MAP[06 · Warehouse Map & Slotting]
        PICK[07 · Picking]
        PACK[08 · Kiểm thùng & Dán nhãn]
        SHIP["09 — Giao hàng (Shipping)"]
        INTRA[11 · Intra-warehouse Transfer]
        CTRL[20 · Inventory Control]
    end

    subgraph EC["Mảng B — Bán hàng sỉ (B2B Sales / Sàn bán hàng)"]
        direction TB
        DSN[12 · Mẫu & Thiết kế]
        CAT[13 · Catalog]
        CO[14 · Báo giá, Đơn hàng & Hợp đồng]
        PAY[15 · Thanh toán theo hợp đồng]
        CHAT[16 · Sales Chat]
        OM[17 · Order Management]
        CIM[18 · Customer Information]
        EINV[21 · Hoá đơn điện tử]
    end

    PRODEXT[[Đơn vị sản xuất\n— ngoài hệ thống]]
    EINVP[[Nhà cung cấp hoá đơn điện tử\n— ngoài hệ thống]]
    INVENTORY[(Tồn kho thành phẩm\n— theo Inventory Item & vị trí,\ntổng hợp theo kho)]

    DSN -- mẫu đã chốt sinh SKU --> PC
    PC --> CAT
    CAT --> CO
    DSN --> CO
    CHAT -. hỗ trợ .-> CO
    CHAT -. hỗ trợ .-> OM
    CIM --> CO
    CIM --> CHAT
    CO -- hợp đồng & đợt thanh toán --> PAY
    CO --> OM
    PAY -. đủ điều kiện theo hợp đồng .-> OM

    OM -- Đơn sản xuất --> PRODEXT
    PRODEXT -- thành phẩm --> RC
    RC --> PA
    PA --> MAP
    MAP -. gợi ý vị trí .-> PA
    PA --> INVENTORY
    MAP -. sức chứa kho m³ .-> OM

    OM --> PICK
    INVENTORY --> PICK
    PICK -- khu chờ xuất / khu xuất hàng --> PACK
    PACK --> SHIP
    PAY -. chặn bàn giao nếu đợt trước giao chưa thu .-> SHIP
    SHIP --> OM
    SHIP -- giao thành công sinh hoá đơn nháp --> EINV
    CO -. dòng đơn & thuế suất .-> EINV
    CIM -. thông tin bên mua .-> EINV
    EINV -- phát hành qua API --> EINVP

    INTRA <--> INVENTORY
    CTRL <-->|kiểm kê, điều chỉnh, cách ly| INVENTORY
    MAP -. gợi ý vị trí .-> INTRA
```

---

## 4. Sơ đồ luồng tổng thể end-to-end (Mẫu → Giao hàng → Công nợ)

Luồng "hạnh phúc" (happy path) từ lúc khách tự thiết kế trên app đến lúc giao hàng và thu đủ tiền:

```mermaid
flowchart LR
    A[Khách tự thiết kế\ntrên app · gửi duyệt] --> A1[Hệ thống tự kiểm\nĐiều phối sản xuất duyệt]
    A1 --> A2[Chốt file mô tả thiết kế\nsinh SKU thành phẩm của khách]
    A2 --> B[Yêu cầu báo giá\nBáo giá]
    I[Sàn bán hàng\nxem hàng · chat với Sale] --> B
    B --> C[Đơn hàng\ntheo số lượng]
    C --> D[Hợp đồng mua bán\nký & tải lên]
    D --> D1{Đợt thu khi ký\nđã thu?}
    D1 -- Có / không có đợt này --> E[Đơn xác nhận\nConfirmed]
    E --> F{Đủ tồn\nthành phẩm?}
    F -- Thiếu --> G[Đơn sản xuất\nĐiều phối sản xuất lập & gửi]
    G --> G1{Cần duyệt\nmẫu in?}
    G1 -- Có --> G2[Khách duyệt\nmẫu in]
    G2 --> G3[Sản xuất\nhàng loạt]
    G1 -- Không --> G3
    G3 --> H[Nhập kho thành phẩm\nđã đóng thùng · đếm đủ / thiếu]
    H --> H1[Cất hàng\nPutaway]
    H1 --> F
    F -- Đủ --> K[Lấy nguyên thùng\nPicking]
    K --> K1[Khu chờ xuất\nnếu cần giữ hàng]
    K1 --> L[Kiểm thùng & dán nhãn\ntại khu xuất hàng]
    K --> L
    L --> M0[Kế hoạch xếp xe · lịch hẹn\nphân xe & tài xế của công ty]
    M0 --> M[Bàn giao cho tài xế\nShipping]
    M --> M1[Tài xế giao · ghi trên app\nmốc hành trình · POD · từng thùng]
    M1 --> N[Giao thành công\nDelivered]
    M1 -- Có thùng từ chối / thiếu --> X1[Đã giao có ngoại lệ\nthẻ Giao thiếu N thùng\ngiao bù kèm đợt sau hoặc bớt]
    M1 -- Giao thất bại --> X2[Giao lại tại chỗ\nhoặc xe chở về kho · nhập Hàng hoàn]
    X2 --> X3[Ca giao thất bại · đơn không treo\nSale ghi nhóm lỗi · quyết định · phí]
    X3 -- Giao lại / kèm đợt sau --> K
    X1 --> N1
    N --> N1[Hoá đơn điện tử\nKế toán phát hành qua nhà cung cấp hoá đơn điện tử]
    N1 --> O[Công nợ phải thu\nthu các đợt còn lại]
    O --> P[Đóng đơn\nOrder Closed]
```

**Diễn giải theo từng chặng:**

| Chặng | Bắt đầu bằng | Kết thúc bằng | Module chịu trách nhiệm |
|-------|--------------|---------------|-------------------------|
| **1. Mẫu & thiết kế** | Khách tự thiết kế trên app, trên quy cách đã có khuôn in (cấu hình in ở 01); mọi bản thuộc một **dự án thiết kế**, gửi duyệt qua dự án (từ 1 bản) | Điều phối sản xuất duyệt bản thiết kế; file mô tả thiết kế được chốt và SKU thành phẩm của khách được tạo | 01 (cấu hình in) → 13 → 12 → 01 (SKU riêng) |
| **2. Bán hàng & hợp đồng** | Khách yêu cầu báo giá từ bản thiết kế hoặc cả dự án thiết kế / xem hàng / chat với Sale | Hợp đồng đã ký (kèm **lịch giao** các đợt và lịch thanh toán), đơn `Confirmed` | 13 → 14 → 15 (hỗ trợ: 16, 18) |
| **3. Đáp ứng tồn (Đơn sản xuất & nhập kho)** | Đợt giao của đơn thiếu tồn thành phẩm tại kho xuất (SKU riêng của khách) — Điều phối sản xuất lập Đơn sản xuất theo từng đợt giao, theo dõi trên **lịch sản xuất** kèm **cảnh báo trễ** | Thành phẩm nằm ở vị trí kho xuất, sẵn cho đơn | 17 (Đơn sản xuất, duyệt mẫu in) → (đơn vị sản xuất, ngoài hệ thống) → 03 → 05 → 06 |
| **4. Xuất kho & giao hàng (Fulfillment)** | Đơn release cho kho — theo từng đợt giao; bàn giao không phụ thuộc ngày bắt đầu cửa sổ giao | Kiện hàng đã giao cho khách (mọi đợt giao); *(✅ 10/12/2026)* giao thất bại / giao thiếu đã xử lý xong (ca giao thất bại, thẻ "Giao thiếu N thùng") | 17 → 07 → 08 → 09 (→ 17 khi giao thất bại / thiếu) |
| **5. Thanh toán, hoá đơn & công nợ** | Hợp đồng đã ký | Mọi đợt thanh toán đã thu, mọi lần giao đã có hoá đơn, đơn đóng | 15 (liên quan 14, 17, 18); 21 (hoá đơn theo lần giao, liên quan 09) |
| **6. Kiểm soát tồn kho (Inventory ops)** | Chênh lệch / tối ưu vị trí; theo dõi sức chứa kho; hàng hoàn | Số tồn khớp thực tế, kho đủ chỗ cho hàng sắp về | 11, 06, 20, 03 |

---

## 5. Các luồng nghiệp vụ chính (Core Business Flows)

| Luồng | Chuỗi module | Chứng từ xuyên suốt | Sơ đồ chi tiết |
|-------|--------------|---------------------|----------------|
| **Nhập kho thành phẩm** | Đơn sản xuất → (đơn vị sản xuất) → Nhập kho (WH/Input) → Putaway (WH/Stock) | Số Đơn sản xuất liên kết phiếu nhập kho, lô hàng & nhiệm vụ cất hàng | [diagrams §1](../diagrams/README.md#1-luồng-nhập-kho-thành-phẩm) |
| **Fulfillment** | Order → kiểm tồn (thiếu → Đơn sản xuất) → Picking nguyên thùng → (khu chờ xuất) → Kiểm thùng (in bộ mẫu in, dán nhãn, "Đã kiểm thùng" — không quét, *✅ 04/12/2026*) → Shipping (giao nguyên chuyến: lập kế hoạch xếp hàng 3D, **lịch hẹn nhận hàng** do Quản lý kinh doanh ghi — *✅ 10/12/2026*, **phân xe & tài xế** của công ty — *✅ 10/12/2026, XR-2*, **in bộ chứng từ bàn giao**, xác nhận bàn giao — không quét, *✅ 04/12/2026*) → tài xế bấm mốc hành trình → khách kiểm đếm thùng, ghi bảo lưu, ký biên bản (rủi ro chuyển sang khách) → **tài xế ghi kết quả giao trên app**: thành công / **đã giao, có ngoại lệ** theo từng thùng / thất bại, kèm POD và ảnh; Quản lý kho xem lại, sửa / nhập thay (*✅ 10/12/2026 — XR-3, XR-4*) → giao có ngoại lệ: thẻ **"Giao thiếu N thùng"** (giao bù kèm đợt sau / bớt); giao thất bại: giao lại tại chỗ hoặc xe chở về, **ca giao thất bại** do Sale quyết, đơn không treo (*✅ 10/12/2026 — GT-1 … GT-14*) | Order number liên kết Đơn sản xuất, pick task, thùng LPN (kiện giao), Shipment, Load Plan, chuyến xe ↔ **mã chuyến** (hệ thống sinh khi chốt kế hoạch), xe, tài xế; sự cố vận chuyển; ca giao thất bại ↔ shipment giao lại | [diagrams §2](../diagrams/README.md#2-luồng-fulfillment) |
| **Nhập hàng hoàn** | Xe công ty chở về (shipment giao thất bại, thùng khách từ chối) / khách trả theo RMA → Phiếu nhập loại Hàng hoàn → khu `QUARANTINE` → gỡ cách ly về bin hoặc ghi giảm có duyệt (thùng hư do vận chuyển tham chiếu **sự cố vận chuyển**). *(✅ 10/12/2026 — GT-8, GT-9)* Phiếu của shipment chỉ nhập hàng, shipment `Delivery Failed` → `Returned`; ca giao thất bại mở từ lúc giao thất bại, **không treo đơn**; Sale quyết theo nhóm lỗi: giao lại riêng / kèm đợt sau / tới địa chỉ mới / giữ hàng chờ khách nhận / chấm dứt | Shipment / yêu cầu trả liên kết phiếu nhập hàng hoàn; shipment giao thất bại ↔ ca giao thất bại ↔ shipment giao lại; sự cố vận chuyển ↔ điều chỉnh ghi giảm | [diagrams §1.3, §3.6](../diagrams/README.md#1-luồng-nhập-kho-thành-phẩm), [03](../warehouse/03-receipt/README.md), [17](../ecommerce/17-order-management/README.md), [20](../warehouse/20-inventory-control/README.md) |
| **Bán sỉ theo hợp đồng** | Khách tự thiết kế → Yêu cầu báo giá → Báo giá (Quản lý kinh doanh duyệt giá khi giảm quá ngưỡng — *✅ 2026-11-26*) → Order → Hợp đồng mua bán (duyệt điều khoản khác chuẩn → khách ký OTP / tải PDF → `Customer Signed` → công ty ký → `Signed`) → Đợt thanh toán → Công nợ; song song: mỗi lần giao thành công → Hoá đơn điện tử. *(✅ 2026-12-03 — [open-questions D118 – D124](../open-questions/README.md))* Báo giá gắn một **dự án thiết kế**; trước khi ai ký, thay đổi đi qua **xin gộp**, **thu hồi** hoặc **báo giá bổ sung** (áp vào đơn, hợp đồng về nháp bản mới) | Design snapshot → Design project → Quote number (→ supplementary quote `-BS<n>`) → Order number ↔ Contract number → Delivery batch (đợt giao) / Payment installment → Payment transaction; Shipment (thuộc một đợt giao) → E-invoice (mã hoá đơn nội bộ ↔ số hoá đơn của nhà cung cấp) | [diagrams §3.1, §3.5](../diagrams/README.md#3-phụ-lục) |

---

## 6. Nguyên tắc dữ liệu xuyên suốt (Cross-cutting Data Principles)

1. **SKU là đơn vị định danh hàng hoá nhỏ nhất** để quản lý tồn (mỗi biến thể sản phẩm = 1 SKU). Mỗi SKU có **đúng một Inventory Item** (hồ sơ hàng vật lý, quan hệ 1:1) — đối tượng được theo dõi tồn; nội dung bán hàng thuộc Product/Variant, không thuộc Inventory Item. Xem [01 · Product Creation](../warehouse/01-product-creation/README.md) và [Glossary](../glossary/README.md).
2. **Tồn kho luôn gắn với vị trí (location-based inventory)**: một số lượng SKU luôn thuộc về một vị trí cụ thể — **bin** trên tầng kệ, hoặc **khu vực chứa hàng (Area)** thuộc một trong 5 loại: khu nhận (`RECEIVING`), khu cách ly (`QUARANTINE`), khu tạm (`OVERFLOW`), khu chờ xuất (`STAGING`), khu xuất hàng (`DISPATCH` — nơi kiểm thùng & dán nhãn giao hàng, gom shipment, chờ xe). Khu `NON_STORAGE` chỉ vẽ trên bản đồ, không chứa hàng. Xem [06](../warehouse/06-warehouse-map-slotting/README.md). Tồn **theo kho** (Inventory Level) và tồn toàn hệ thống là số **tổng hợp** từ tồn theo vị trí, không phải nguồn dữ liệu riêng.
3. **Mọi thay đổi tồn kho phải có chứng từ nguồn (source document)**: phiếu nhập kho thành phẩm hoặc hàng hoàn (Receipt), Pick, Adjustment… Không có nghiệp vụ nào sửa tồn "trần" mà không để lại vết.
4. **Trạng thái chứng từ chỉ tiến, không lùi tự do**: chuyển trạng thái theo sơ đồ vòng đời của từng module; huỷ/hoàn phải là hành động có kiểm soát và ghi log.
5. **Hàng in theo mẫu của khách là SKU thành phẩm riêng**: khi Điều phối sản xuất duyệt bản thiết kế khách tự làm, hệ thống chốt file mô tả thiết kế và sinh một SKU gắn với khách và bản thiết kế đã chốt (design snapshot, bất biến). Tồn, nhập, xuất đều theo SKU này; snapshot (kèm file mô tả thiết kế) được đính kèm Đơn sản xuất gửi đơn vị sản xuất, đơn vị sản xuất tự dựng bản in ([12](../ecommerce/12-product-design/README.md), [17](../ecommerce/17-order-management/README.md)).
6. **Phạm vi tổ chức**: hệ thống phục vụ **một pháp nhân duy nhất** (một công ty, một mã số thuế, một sổ cái) sở hữu **nhiều kho vật lý (multi-warehouse)**. *(Đã chốt 2026-11-05)* **Mỗi đơn bán xuất từ đúng một kho** (~~Sale chọn khi đơn `Confirmed`~~ *chốt lại 2026-12-06 — D149: hệ thống tự chọn kho dự kiến xuất của báo giá khi đơn `Confirmed`, không được thì Sale chọn*); mọi Đơn sản xuất của đơn ghi **kho nhận = kho xuất**, nên **không có chuyển hàng giữa các kho** (đã bỏ module 10). Đơn vẫn giao nhiều đợt từ cùng kho xuất. Đơn giao nhiều đợt theo **lịch giao** của hợp đồng (*cập nhật 2026-11-07* — [14](../ecommerce/14-cart-and-order/README.md) BR-23, [17](../ecommerce/17-order-management/README.md) §4.5). Dời / đóng kho (hiếm) xử lý bằng điều chỉnh tồn có duyệt. Hệ thống **không** hỗ trợ đa công ty / đa pháp nhân (multi-entity).
7. **Công thức số lượng tồn thống nhất**: **ATP = Tồn khả dụng (`Available`) − Phần đang giữ hàng (reservation)**. Tồn khả dụng chỉ gồm hàng `Available` **không bị giữ** (không có khoản phân bổ cho đơn — kể cả hàng đang giữ ở khu chờ xuất). Hàng `Inbound`, `Allocated`, `Quarantine` không thuộc tồn khả dụng. Chi tiết: [20 · Inventory Control BR-01](../warehouse/20-inventory-control/README.md). Định nghĩa On-hand, Inventory Level, Available, ATP xem [Glossary](../glossary/README.md).
8. **Bán, nhập và xuất theo thùng; giá theo cái** *(Đã chốt 2026-11-05)*: khách sỉ đặt theo **số thùng** (không đặt lẻ); mỗi SKU riêng có **số cái chuẩn / thùng** cố định và mọi thùng nhập về phải đúng số chuẩn. Báo giá, đơn, hợp đồng, Đơn sản xuất, phiếu nhập, phân bổ, kiểm kê đều tính theo số thùng; **đơn giá ghi theo cái**, thành tiền = số thùng × số cái / thùng × đơn giá cái. Nội bộ tồn vẫn quy ra đơn vị cơ sở (cái) để truy vết. Xem [01 · Product Creation](../warehouse/01-product-creation/README.md).
9. **Tiền tố kho (warehouse prefix)**: mỗi kho có một prefix duy nhất, không sửa được sau khi tạo, dùng cho **mã vị trí** (bin: prefix + mã kệ + tầng + mã bin, ví dụ `HN-A01-2-03`; khu vực: prefix + mã khu vực, ví dụ `HN-RCV01`) và **mã chứng từ phát sinh tại kho** (ví dụ `HN-RC-000123`). Xem [06](../warehouse/06-warehouse-map-slotting/README.md).


### Thông báo trong ứng dụng (In-app notifications)

1. Mỗi tài khoản (nhân viên và khách) có **hộp thông báo** riêng. Mỗi thông báo có nhóm, **mức độ** (`INFO` / `WARN` / `CRITICAL`), tiêu đề, nội dung, đường dẫn tới màn hình liên quan, trạng thái đã đọc.
2. Người nhận được xác định **theo role** (và theo kho, nếu có) **tại lúc gửi**; mỗi người một bản. Cùng một sự việc không tạo thông báo trùng cho cùng người. Thông báo **về một khách** dành cho Sale đi theo **quy tắc chung** "ai lo khách này hôm nay" ([18](../ecommerce/18-customer-information/README.md) §4.5 bước 15): **Sale phụ trách khách** → **người thay** (khi người phụ trách đang trong lịch nghỉ phép) → khi khách không có người phụ trách đang làm: các **Sales Manager đang làm** (không còn ai thì **System Admin**), kèm nhãn **"cần phân công"**. **Không thông báo nào gửi cho mọi Sale** *(✅ Đã chốt 2026-11-28)*. Bảng dưới ghi tắt là "**Sale phụ trách khách (quy tắc chung)**".
3. Người dùng xem danh sách (lọc chưa đọc), số chưa đọc, đánh dấu đã đọc từng cái hoặc tất cả. Màn hình **tự hỏi lại số chưa đọc** theo chu kỳ (chưa đẩy thời gian thực).
4. **Thông báo đã đọc tự xoá sau 90 ngày**; thông báo chưa đọc được giữ.

| Sự việc | Mức độ | Người nhận | Kèm email |
|---------|--------|------------|-----------|
| Khách **chấp nhận / yêu cầu sửa** báo giá ([14](../ecommerce/14-cart-and-order/README.md)) | `INFO` | Sale phụ trách khách (quy tắc chung) *(✅ Chốt lại 2026-11-28 — thay "người gửi báo giá; ngừng hoạt động thì mọi Sale")* | Có |
| Khách gửi **yêu cầu báo giá** từ bản thiết kế / cả dự án; yêu cầu cả dự án **đủ điều kiện báo giá** ([13](../ecommerce/13-catalog/README.md), [16](../ecommerce/16-sales-chat/README.md)) *(✅ 2026-11-28)* | `INFO` | Sale phụ trách khách (quy tắc chung); khách chưa có người phụ trách thì chỉ Sales Manager (hàng chờ — Manager giao Sale rồi Sale mới lập báo giá) | Không |
| **Đơn sản xuất được gửi** về kho (số thùng, thể tích, ngày cần hàng) ([17](../ecommerce/17-order-management/README.md) §4.3) *(Đã chốt 2026-11-05)* | `INFO` | Quản lý kho của kho nhận | Không |
| **Đơn sản xuất được gửi** cho đơn vị sản xuất (mã, số thùng, ngày cần hàng) — giám sát sau khi gửi, vì không còn bước duyệt ([17](../ecommerce/17-order-management/README.md) BR-23) *(✅ Chốt lại 2026-11-20)* | `INFO` | Quản lý kinh doanh, System Admin (quyền "Nhận thông báo Đơn sản xuất được gửi", §2.3) | Không |
| **Còn trống dự kiến** của kho chuyển sang **âm** do một Đơn sản xuất được gửi ([06](../warehouse/06-warehouse-map-slotting/README.md) §4.6) *(Đã chốt 2026-11-05)* | `WARN` | Quản lý kho của kho nhận | Không |
| **Cảnh báo trễ** `AT_RISK` / `PRODUCTION_LATE` / `PO_NEEDED` ([17](../ecommerce/17-order-management/README.md) §4.12) *(✅ Đã chốt 2026-11-07)* | `WARN` | Điều phối sản xuất, Sale phụ trách khách của đơn (quy tắc chung), Sales Manager | Không |
| **Cảnh báo trễ** `DELIVERY_LATE` — đợt giao quá cửa sổ giao ([17](../ecommerce/17-order-management/README.md) §4.12) | `WARN` | Sale phụ trách khách của đơn (quy tắc chung), Sales Manager, Quản lý kho của kho xuất | Không |
| **Thùng lỗi bị ghi giảm** (điều chỉnh `DAMAGED` đã duyệt) thuộc lô của một Đơn sản xuất ([20](../warehouse/20-inventory-control/README.md) §4.8) *(✅ Đã chốt 2026-11-07 — ⚠️ cách báo là giả định, [open-questions B45](../open-questions/README.md))* | `WARN` | Điều phối sản xuất | Không |
| **Đơn đã bàn giao vận chuyển** — theo từng chuyến: **mã chuyến, biển số, tên tài xế** ([17](../ecommerce/17-order-management/README.md) §5.2, [09](../warehouse/09-shipping/README.md) BR-24) *(✅ Đã chốt 2026-11-05; ✅ 10/12/2026 — XR-2: thay mã vận đơn)*; các mốc "xe đã rời kho", "đã tới nơi" và kết quả giao khách xem trên trang đơn (BR-51) | `INFO` | Tài khoản khách của đơn | Không |
| **Hoá đơn nháp chờ phát hành** (khi shipment `Delivered`; nhắc lại sau 1 ngày nếu chưa phát hành) ([21](../ecommerce/21-e-invoice/README.md)) *(✅ Đã chốt 2026-11-06)* | `INFO` | Kế toán | Không |
| **Đơn hoàn tất kiểm thùng còn đợt `BEFORE_DELIVERY` chưa thu** ([08](../warehouse/08-packing/README.md) §4.4 bước 9) *(✅ Đã chốt 2026-11-19)* | `WARN` | Quản lý kho của kho xuất, Sale phụ trách khách (quy tắc chung) | Không |
| **Phát hành hoá đơn lỗi / chưa xác nhận**, **sắp hết / hết lượt phát hành** ([21](../ecommerce/21-e-invoice/README.md)) | `WARN` | Kế toán | Không |
| **Hoá đơn đã phát hành** (số, ký hiệu, link tải XML / PDF) ([21](../ecommerce/21-e-invoice/README.md)) | `INFO` | Tài khoản khách của đơn | Không (email hoá đơn do nhà cung cấp gửi — ⚠️ [open-questions G11](../open-questions/README.md)) |
| **Báo giá chờ duyệt giá** — có bậc giảm quá ngưỡng so với giá tham chiếu (mặc định 10%, theo cấu hình) hoặc không có giá tham chiếu; báo giá chưa tới khách cho tới khi được duyệt ([14](../ecommerce/14-cart-and-order/README.md) BR-10, BR-24) *(✅ Chốt lại 2026-11-26: thay thông báo hậu kiểm "báo giá gửi có dòng thấp hơn giá gợi ý quá ngưỡng" của 2026-11-25)* | `WARN` | Người giữ quyền duyệt giá báo giá (mặc định Quản lý kinh doanh, System Admin — §2.3) | Không |
| **Báo giá bị từ chối duyệt giá** — kèm lý do ([14](../ecommerce/14-cart-and-order/README.md) BR-24) *(✅ Đã chốt 2026-11-26)* | `WARN` | Sale đã gửi duyệt; và Sale phụ trách khách (quy tắc chung) nếu là người khác (ví dụ khách vừa được chuyển) *(✅ 2026-11-28)* | Không |
| **Giá báo giá đã được duyệt** — báo giá đã gửi khách, kèm ghi chú của người duyệt nếu có ([14](../ecommerce/14-cart-and-order/README.md) BR-24) *(✅ Đã chốt 2026-11-26)* | `INFO` | Sale đã gửi duyệt; và Sale phụ trách khách (quy tắc chung) nếu là người khác *(✅ 2026-11-28)* | Không |
| **Đơn bị treo vì tín dụng** — một lần cho mỗi lần treo; Kế toán còn thấy ô "Đơn chờ duyệt tín dụng" trên dashboard ([15](../ecommerce/15-payment/README.md) §4.3) *(✅ Đã chốt 2026-11-25)* | `WARN` | Người giữ quyền duyệt đơn treo tín dụng (Kế toán) | Không |
| **Kế toán duyệt / từ chối đơn treo tín dụng** — gửi ngay khi quyết định ([15](../ecommerce/15-payment/README.md) §4.3) *(✅ Đã chốt 2026-11-25)* | `INFO` (duyệt) / `WARN` (từ chối) | Sale phụ trách khách (quy tắc chung) | Không |
| **Đơn `Confirmed` chưa chọn kho xuất** ([17](../ecommerce/17-order-management/README.md)) *(✅ Đã chốt 2026-11-25)* — *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D113](../open-questions/README.md))* gửi **ngay** khi đơn chuyển `Confirmed` *(từ 2026-12-06 chỉ khi hệ thống không tự chọn được kho của báo giá — [D149](../open-questions/README.md))*; lượt quét mỗi giờ giữ làm lưới an toàn | `INFO` | Sale phụ trách khách (quy tắc chung) | Không |
| **Đợt giao còn thiếu, cần lập Đơn sản xuất** — khi kho xuất được chọn (hệ thống theo báo giá hoặc Sale) mà đợt còn thiếu thùng ([17](../ecommerce/17-order-management/README.md) §4.2) *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D113](../open-questions/README.md))* | `INFO` | Người giữ quyền lập Đơn sản xuất (Điều phối sản xuất) | Không |
| **Đợt giao đủ hàng, chờ xuất kho** — đợt kế tiếp vừa giữ đủ thùng ([17](../ecommerce/17-order-management/README.md) §4.2, BR-03) *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D113](../open-questions/README.md))* | `INFO` | Quản lý kho của kho xuất | Không |
| **Đơn bị treo vì thanh toán** (phiếu thu bị huỷ làm đợt khi ký thiếu tiền) ([15](../ecommerce/15-payment/README.md) §4.4) *(✅ Đã chốt 2026-11-25)* | `WARN` | Sale phụ trách khách (quy tắc chung) | Không |
| **Đơn treo vì thanh toán đã đủ tiền lại** — hệ thống không tự gỡ treo ([15](../ecommerce/15-payment/README.md) §4.4) *(✅ Đã chốt 2026-11-25)* | `INFO` | Sale phụ trách khách (quy tắc chung) | Không |
| **Hợp đồng quá hạn ký** — hạn mặc định 7 ngày từ khi gửi, Sale gia hạn khi `Sent`; quét đêm báo một lần, không tự huỷ ([14](../ecommerce/14-cart-and-order/README.md) BR-29) *(✅ Chốt lại 2026-11-28 — thay nhắc "đã gửi quá 3 ngày chưa ký")* | `WARN` | Sale phụ trách khách (quy tắc chung) | Không |
| **Hợp đồng đã ký quá 3 ngày chưa thu đủ đợt khi ký** ([15](../ecommerce/15-payment/README.md)) | `WARN` | Sale phụ trách khách (quy tắc chung) | Không |
| **Đợt thanh toán vừa quá hạn** (job đêm — [15](../ecommerce/15-payment/README.md) §4.1) *(✅ Chốt lại 2026-11-28)* | `WARN` | Sale phụ trách khách (quy tắc chung) | Không |
| **Nhắc thanh toán** — có đợt thanh toán mới, còn 3 ngày, hôm nay đến hạn, trễ 1 ngày, trễ 7 ngày; hàng đã kiểm thùng mà đợt `BEFORE_DELIVERY` còn nợ ([15](../ecommerce/15-payment/README.md) §4.12) *(✅ 2026-12-05)* | `WARN` | Khách (trừ đơn treo vì tín dụng); trễ 1 / 7 ngày: thêm Sale phụ trách khách (quy tắc chung) | Có (cho khách) |
| **Giao dịch ngân hàng vào hàng chờ** ([15](../ecommerce/15-payment/README.md) §4.2 bước 6, §4.12) *(✅ 2026-12-05)* | `WARN` | Người xử lý được hàng chờ giao dịch (Kế toán) | Không |
| Khách gửi **yêu cầu huỷ đơn** ([17](../ecommerce/17-order-management/README.md) §4.8) *(✅ 2026-11-28)* | `INFO` | Sale phụ trách khách (quy tắc chung) | Không |
| Khách gửi **yêu cầu trả hàng** ([17](../ecommerce/17-order-management/README.md) §4.10) *(✅ 2026-11-28)* | `INFO` | Sale phụ trách khách (quy tắc chung) | Không |
| Khách gửi **đề nghị cấp hạn mức** — chờ Sale ghi ý kiến ([15](../ecommerce/15-payment/README.md) §4.3 bước 11a) *(✅ Chốt lại 2026-11-28)* | `INFO` | Sale phụ trách khách (quy tắc chung) | Không |
| Khách **chọn hướng xử lý thiếu thùng** trên thẻ "Đơn thiếu N thùng" ([17](../ecommerce/17-order-management/README.md) §4.14) *(✅ 2026-11-28)* | `INFO` | Sale phụ trách khách (quy tắc chung) | Không |
| Sale **thực hiện hướng xử lý thiếu thùng** khách đã chọn ([17](../ecommerce/17-order-management/README.md) §4.14) *(✅ 2026-11-28)* | `INFO` | Quản lý kho của kho xuất; thêm **Điều phối sản xuất** khi hướng là chờ sản xuất (cần lập Đơn sản xuất cho đợt) | Không |
| Đơn khách chọn **giao một phần rồi đóng phần còn lại** đã hoàn tất kiểm thùng một phần — chờ Sale **đóng phần còn lại** ([17](../ecommerce/17-order-management/README.md) §4.14 bước 58) *(✅ 2026-11-28)* | `INFO` | Sale phụ trách khách (quy tắc chung) | Không |
| **Giao thất bại** — tài xế ghi shipment `Delivery Failed`: ca giao thất bại mở ngay, chờ Sale ghi nhóm lỗi và quyết định; đợt có cờ "Giao thất bại — chờ xử lý", chặn release đợt sau; **đơn không treo**; hệ thống không tự nhắn khách ngoài **thẻ "Giao không thành công"** trong chat (*✅ 2026-12-03* — [16](../ecommerce/16-sales-chat/README.md) §4.6 bước 15) ([17](../ecommerce/17-order-management/README.md) BR-42, BR-43) *(✅ 10/12/2026 — GT-9; thay "bên vận chuyển báo hoàn hàng" và treo `DELIVERY_FAILED` của 2026-12-01)* | `WARN` | Sale phụ trách khách (quy tắc chung) | Không |
| **Ca giao thất bại chờ quá N ngày** kể từ **ngày giao thất bại** lần đầu, không tính lại (N in trên hợp đồng, mặc định 7 — *✅ 10/12/2026, GT-4*) — nhắc Sale; Sale xử lý theo hợp đồng (giữ hàng chờ khách nhận hoặc chấm dứt); hệ thống không tự chấm dứt ([17](../ecommerce/17-order-management/README.md) BR-43) | `WARN` | Sale phụ trách khách (quy tắc chung) | Không |
| **Đã giao, có ngoại lệ — thẻ "Giao thiếu N thùng"**: khách chọn giao bù / bớt, hoặc quá hạn chọn (mặc định bớt), chờ Sale bấm Thực hiện ([17](../ecommerce/17-order-management/README.md) BR-41) *(✅ 10/12/2026 — GT-11 … GT-14)* | `INFO` | Sale phụ trách khách (quy tắc chung) | Không |
| **Việc vận hành làm hộ** — một nhân viên khác người phụ trách / người thay chọn kho, treo / gỡ treo, duyệt huỷ, cho giao một phần, quyết định giao thất bại, đổi địa chỉ giao (phụ lục) của đơn ([17](../ecommerce/17-order-management/README.md) BR-32) *(✅ 2026-11-28)* | `INFO` | Người phụ trách khách (hoặc người thay) | Không |
| **Hội thoại vào hàng chờ** — khách chưa có người phụ trách nhắn tới ([16](../ecommerce/16-sales-chat/README.md) §4.1) *(✅ 2026-11-28)* | `INFO` | Sales Manager đang làm (không còn ai thì System Admin) | Không |
| **Sale nhận khách từ hàng chờ chat** và thành người phụ trách ([16](../ecommerce/16-sales-chat/README.md) BR-13) *(✅ 2026-11-28)* | `INFO` | Sales Manager đang làm | Không |
| **Chat — việc của agent** ([16](../ecommerce/16-sales-chat/README.md) BR-20) *(✅ 2026-12-03)*: hội thoại được giao cho mình; khách vừa nhắn khi mình không trực tuyến (⚠️ [open-questions D99](../open-questions/README.md)); quản lý xử lý xong hội thoại chuyển quản lý; câu hỏi nội bộ của mình được trả lời; được nhắc tên trong ghi chú nội bộ; đến giờ nhắc; hội thoại của mình bị gộp; khách mở lại. Nội dung chỉ có mã khách | `INFO` | Agent đang được giao / người hỏi / người được nhắc / người hẹn | Không |
| **Chat — quá hạn trả lời đầu / quá hạn giải quyết** ([16](../ecommerce/16-sales-chat/README.md) BR-09) *(✅ Chốt lại 2026-12-03: thêm agent)* | `WARN` | Người giữ quyền giám sát chat **và agent đang được giao** | Không |
| **Chat — hội thoại chuyển quản lý cho mình** ([16](../ecommerce/16-sales-chat/README.md) §4.6 bước 17) *(✅ 2026-12-03)* | `WARN` | Người giám sát chat được chọn | Không |
| **Câu hỏi nội bộ** mới / bị rút ([16](../ecommerce/16-sales-chat/README.md) BR-17) *(✅ 2026-12-03)* | `INFO` | Người được hỏi (kể cả Kế toán, Quản lý kho, Điều phối sản xuất) | Không |
| **Tài khoản Sale bị khoá / vô hiệu hoá** — số khách cần giao người phụ trách, số hội thoại về hàng chờ, khách tiềm năng về hàng chờ ([18](../ecommerce/18-customer-information/README.md) BR-18) *(✅ 2026-11-28)* | `WARN` | Sales Manager đang làm (không còn ai thì System Admin) | Không |
| **Khách tiềm năng mới** từ website ([18](../ecommerce/18-customer-information/README.md) §4.6) *(✅ 2026-11-28)* | `INFO` | Sales Manager đang làm | Không |
| **Khách tiềm năng được giao** cho mình ([18](../ecommerce/18-customer-information/README.md) §4.6) *(✅ 2026-11-28)* | `INFO` | Sale được giao | Không |
| **Yêu cầu mở tài khoản mang mã số thuế của khách đã có** — không tạo lead ([18](../ecommerce/18-customer-information/README.md) §4.6 bước 27) *(✅ 2026-11-28)* | `INFO` | Sale phụ trách khách (quy tắc chung) của khách đó | Không |
| Khách gửi **yêu cầu đổi Sale** ([18](../ecommerce/18-customer-information/README.md) §4.7) *(✅ 2026-11-28)* | `INFO` | Sales Manager đang làm — **không** báo Sale đang phụ trách | Không |
| **Kết quả yêu cầu đổi Sale** ([18](../ecommerce/18-customer-information/README.md) §4.7) *(✅ 2026-11-28)* | `INFO` | Tài khoản khách; chấp nhận thì thêm Sale cũ và Sale mới | Không |

> ✅ Chốt lại 2026-11-28 *(thay "Sale phụ trách một chứng từ là người gửi nó — báo giá: người gửi báo giá; hợp đồng / đơn: người gửi hợp đồng; người đó ngừng hoạt động thì báo mọi Sale" của 2026-11-25)*: **"Sale phụ trách"** là **Sale phụ trách khách**, lưu trên hồ sơ khách ([18](../ecommerce/18-customer-information/README.md) §4.5), áp cho mọi báo giá, hợp đồng, đơn của khách đó — một đơn không còn hai "Sale phụ trách" khác nhau. Chứng từ vẫn ghi **người gửi** (truy vết) và **Sale phụ trách lúc lập** (doanh số — [14](../ecommerce/14-cart-and-order/README.md) BR-26); hai trường này không đổi khi khách được chuyển, và không dùng để chọn người nhận thông báo. Các thông báo theo dõi đơn ở trên (trừ thông báo duyệt / từ chối tín dụng, gửi ngay) do một **job quét trạng thái mỗi giờ** tạo; mỗi sự việc báo một lần cho mỗi người nhận. Không gửi email.

Email ngoài hộp thông báo: **email mời** người liên hệ của khách (§2.5.2).

**Ký hợp đồng** *(✅ Đã chốt 2026-11-28)*: gửi **OTP qua email** cho khách để xác nhận ký; khách yêu cầu chỉnh sửa thì báo Sale phụ trách khách theo quy tắc chung; khách ký → `Customer Signed` thì báo Sale phụ trách khách và người giữ quyền ký phía công ty. Hợp đồng chỉ `Signed` khi công ty đã ký hoặc Sale ghi nhận file hai bên đã ký, lúc đó mới sinh đợt thanh toán và xét xác nhận đơn ([14](../ecommerce/14-cart-and-order/README.md) §4.3). OTP ký hợp đồng thuộc phạm vi hiện tại, không nằm trong giả định email thông báo cho khách ở giai đoạn sau dưới đây.

> ⚠️ Giả định: thông báo **"đã bàn giao vận chuyển"** cho khách chỉ gửi vào **hộp thông báo**, không gửi email. Xem [open-questions E23](../open-questions/README.md).

> ⚠️ Giả định: các **thông báo khác cho khách** (đơn đã tạo, hợp đồng chờ ký, đợt thanh toán đến hạn, đã giao), và **email cho khách** (kể cả thông báo đã bàn giao) thuộc phạm vi giai đoạn sau — hiện hệ thống chỉ ghi nhật ký, không gửi. *(Cập nhật 2026-11-28: thông báo **yêu cầu huỷ mới** cho nhân viên đã có trong bảng trên, gửi Sale phụ trách khách theo quy tắc chung.)* *(Cập nhật 2026-12-05: thông báo **đợt thanh toán đến hạn** và **nhắc thanh toán** đã gửi cho khách, trong hộp thông báo và qua email — bảng trên, [15](../ecommerce/15-payment/README.md) §4.12; khách cũng xem **chuyển khoản của mình** đã thành phiếu thu — [15](../ecommerce/15-payment/README.md) §4.13.)* Xem [open-questions A10](../open-questions/README.md).

---

## 7. Liên kết

- Chi tiết từng module: xem thư mục [warehouse/](../warehouse/) và [ecommerce/](../ecommerce/)
- Sơ đồ Mermaid đầy đủ: [diagrams/](../diagrams/README.md)
- Thuật ngữ: [glossary/](../glossary/README.md)
