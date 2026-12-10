# 09 — Giao hàng cho đơn vị vận chuyển (Shipping)

## 1. Mục đích (Purpose)

Bàn giao các **shipment** đã [kiểm thùng & dán nhãn giao hàng](../08-packing/README.md) cho **đơn vị vận chuyển ngoài (external carrier / 3PL)** bằng **giao nguyên chuyến (Full Truckload – FTL)**: thuê nguyên xe tải hoặc container của bên vận chuyển. Mọi đơn đều đi qua **kế hoạch xếp hàng 3D (Load Planning)** để biết cần loại xe nào, bao nhiêu chiếc, mỗi kiện đặt ở đâu; mỗi xe là một **chuyến bàn giao (Load)** có **mã chuyến nội bộ** và **mã vận đơn do hệ thống sinh khi đặt xe**; bàn giao bằng **in bộ chứng từ** rồi **xác nhận bàn giao** (không quét — *✅ 04/12/2026*). Sau đó **Quản lý kho** ghi **mốc hành trình** và **kết quả giao** (thành công / thất bại / hoàn về kho) khi bên vận chuyển báo lại *(Quyết định 02/12/2026)*.

**Kiện (package)** trong module này là **thùng thành phẩm LPN** do đơn vị sản xuất đóng sẵn ([08](../08-packing/README.md) BR-02): mỗi thùng có **mã nhãn vận chuyển** riêng (`<mã đơn>-C<n>-V<v>`, [08](../08-packing/README.md) BR-13) *(✅ Đã chốt 02/12/2026 — LC-MA)*; mã LPN chỉ in chữ nhỏ trên nhãn; từ 04/12/2026 xếp xe và bàn giao **không quét**, chỉ có **Thử quét** (không ghi gì); kích thước, khối lượng, cờ cho phép xoay lấy từ **quy cách thùng** của SKU ([01](../01-product-creation/README.md)). Kho không đóng lại hàng.

**Đơn vị vận chuyển là bên thứ ba và nằm ngoài hệ thống.** Kho **đặt xe với bên vận chuyển ngoài hệ thống**, rồi **khai báo tay** trong hệ thống: biển số, tài xế (tên, điện thoại), **giá đã thoả thuận** và ghi chú — **không chọn hãng** (hệ thống không có danh mục hãng); **mã vận đơn do hệ thống tự sinh** khi ghi nhận đặt xe *(✅ 04/12/2026)*. Hệ thống **không gọi API của bên vận chuyển** và **không nhận webhook** của bên vận chuyển; mốc hành trình và kết quả giao do Quản lý kho ghi khi bên vận chuyển báo lại (điện thoại, tin nhắn… ngoài hệ thống) *(Quyết định 02/12/2026)*. Từ lúc bàn giao tới lúc có kết quả giao, kiện do bên vận chuyển chịu trách nhiệm.

> ✅ Đã chốt 2026-11-05: chỉ còn **giao nguyên chuyến** (bỏ hình thức gửi kiện qua hãng); thêm **cấu hình kết nối hãng**, **mã chuyến nội bộ**, **mã vận đơn theo chuyến**, **nhận trạng thái giao qua webhook** và **mốc hành trình**. Thay quyết định cũ "không tích hợp API bên vận chuyển, không lấy mã vận đơn, không theo dõi hành trình" ([open-questions](../../open-questions/README.md) E1, E4). *(Phần cấu hình kết nối hãng và webhook bỏ — Quyết định 02/12/2026, xem mốc cuối.)*
>
> ✅ Đã chốt 2026-11-06: thêm kiểu kết nối **tích hợp API đặt xe** cho bên vận chuyển thuê xe theo chuyến có API (ví dụ đơn vị vận chuyển xe tải / van nội thành, một xe chạy nhiều điểm giao). **Mỗi chuyến = một đơn đặt xe ở bên vận chuyển**: điểm lấy hàng là kho xuất, mỗi **điểm giao là một shipment**; mã đơn ở bên vận chuyển là **mã vận đơn của chuyến**; kết quả giao về **theo từng điểm giao**. Hệ thống tạo đơn ở bên vận chuyển khi **ghi nhận đặt xe**, huỷ đơn khi huỷ đặt xe. Các hãng khác (nguyên chuyến liên tỉnh, container) giữ cách kết nối cũ, chạy song song ([open-questions](../../open-questions/README.md) E1, E24–E26). *(Bỏ cả kiểu kết nối này — Quyết định 02/12/2026, xem mốc cuối.)*
>
> ✅ Chốt lại 2026-11-29 (ước tính tải thuộc kho — thay "Sale / Quản lý kho ước tính tải" của §4.0): **ước tính tải theo đơn** do **Quản lý kho của kho xuất** làm, cho **cả đơn** hoặc **từng đợt giao**; Sale **không còn** ước tính, ước tính thử hay xem ước tính — Sale vẫn **chọn kho xuất** ở [17](../../ecommerce/17-order-management/README.md). Sale đổi kho xuất thì ước tính hiện hành **hết hiệu lực**, phải ước tính lại (§4.0, BR-30). Báo giá có ô **"Ước lượng vận chuyển"** nội bộ cho Sale dùng chung **lõi xếp xe** của module này, nhưng không tạo ước tính tải hay kế hoạch xe ~~và không tính phí~~ ([14](../../ecommerce/14-cart-and-order/README.md) BR-34). ~~Phí vận chuyển vẫn do Sale nhập (BR-07).~~ *(✅ Chốt lại 2026-12-01: ô này thành **ước tính ngân sách vận chuyển**, gợi ý phụ phí theo thùng — xem mốc 2026-12-01 bên dưới.)*
>
> ✅ Chốt lại 2026-12-01 (chủ dự án — hàng hoàn không do lỗi bên vận chuyển, [open-questions D58](../../open-questions/README.md)) — thay "Sau hoàn hàng" của 2026-11-19 (§4.3 bước 4) **cho mọi hàng hoàn không do lỗi bên vận chuyển** (mọi lý do trừ `LOST`, `DAMAGED` — kể cả `OTHER` và không có lý do): bên vận chuyển báo hoàn hàng thì đợt sau của đơn không release; hàng hoàn nhập lại qua phiếu Hàng hoàn như cũ nhưng **phiếu chỉ nhập hàng** — không động tới tiền, không đóng số lượng trên đơn; xác nhận phiếu → **đơn treo `DELIVERY_FAILED`**; Sale quyết định **giao lại riêng** (shipment mới cùng đơn, cùng đợt), **giao kèm đợt sau** (đợt sau release được ngay, xuất từ kho đang giữ hàng hoàn; release cùng lúc; hàng hoàn đi trong kế hoạch xếp xe của đợt đó, trên **một xe chở đợt đó** — đợt dùng được nhiều xe; đi riêng chỉ khi Sale cho giao một phần) — cả hai chỉ sau khi kho nhận hàng, bắt buộc nhập **phí giao lại** (0 được) — hoặc **chấm dứt** ([17](../../ecommerce/17-order-management/README.md) §4.15). Lỗi do bên vận chuyển (`LOST`, `DAMAGED`) giữ luật cũ (BR-31). *Trạng thái triển khai: backend đã làm (PR #540, #541 của repo backend, đã merge vào develop ngày 01/12/2026).*
>
> ✅ Đã chốt 2026-12-01 (chủ dự án — phí vận chuyển theo ngân sách xe, [open-questions D59–D63](../../open-questions/README.md)): **ước tính ngân sách vận chuyển** của báo giá chạy lõi xếp xe của module này theo từng đợt và lấy giá thuê xe trong danh mục loại xe ([14](../../ecommerce/14-cart-and-order/README.md) BR-34; *Quyết định 02/12/2026: bỏ giá Ahamove*); ngân sách / thùng theo thể tích chỉ lưu trên dòng báo giá. Khi đặt xe, hệ thống **lưu giá đặt** (hãng tích hợp API: giá bên vận chuyển ước tính lúc đặt; hãng khác: Dispatch Staff nhập giá đã thoả thuận, chưa VAT) và so với **ngân sách chuyến** — phần ngân sách của số hàng trên xe, chia theo thể tích (BR-32); giá vượt ngân sách chuyến **từ ngưỡng trở lên** (mặc định 10%) thì **chặn đặt xe** tới khi **Quản lý kinh doanh** duyệt (BR-33). **Công tắc "cho ghép đơn trên xe"** do Admin bật tắt, **mặc định tắt**: khi tắt, một kế hoạch chỉ gồm hàng của **một khách tới một địa chỉ** (BR-34). Có **báo cáo lãi lỗ vận chuyển**: phí thu khách so với cước đã đặt (BR-07). *(Quyết định 02/12/2026: bỏ ngân sách chuyến, duyệt vượt ngân sách và báo cáo lãi lỗ vận chuyển; giữ ước tính ngân sách vận chuyển trên báo giá, giá đặt xe do kho nhập và công tắc ghép đơn — xem mốc cuối.)*
>
> **Quyết định 02/12/2026 (chủ dự án — giao hàng khai báo tay):** hệ thống **không tích hợp bên vận chuyển** — không gọi API bên vận chuyển (đặt xe, huỷ đơn, ước tính giá, hỏi trạng thái), không nhận webhook, không nhập kết quả giao từ file. Kho đặt xe ngoài hệ thống rồi ghi nhận tay: hãng, **giá đã thoả thuận chưa VAT (bắt buộc)**, biển số, tài xế, mã vận đơn (nhập tay hoặc từ file mẫu; **vẫn bắt buộc trước khi xác nhận bàn giao**). Danh mục hãng chỉ còn mã, tên, người liên hệ, điện thoại, trạng thái; hãng Ahamove trở thành một hãng như mọi hãng. **Mốc hành trình** giữ, do **Quản lý kho** ghi tay (§4.5); **kết quả giao** do Quản lý kho ghi tay từng shipment (§4.3). Bỏ ngân sách chuyến và duyệt vượt ngân sách (kể cả ngưỡng), bỏ màn **báo cáo lãi lỗ vận chuyển** — giá đặt xe vẫn lưu theo chuyến, xem ở trang chuyến và trang đơn. Bỏ gợi ý phí giao lại từ giá thuê: giao lại là đặt một xe mới, giá là giá đặt xe đó. Ước tính tải, ước tính thử và danh mục loại xe **giữ** để kho biết cần thuê xe gì; **ước tính ngân sách vận chuyển trên báo giá** (lõi xếp xe + giá thuê xe + % dự phòng) cũng **giữ**, chỉ bỏ giá bên vận chuyển ước tính làm nguồn giá ([open-questions E28, E29](../../open-questions/README.md)). *(✅ 04/12/2026: không chọn hãng khi đặt xe; mã vận đơn do hệ thống sinh — xem mốc ngay dưới.)*
>
> ✅ **Đã chốt 04/12/2026 (chủ dự án — in thay quét, [open-questions §J](../../open-questions/README.md)):** (1) **quét chỉ để thử** — **"Thử quét"** ở chuyến (web, mobile) cho biết một mã là gì (nhãn nào, đơn nào, xe này hay xe khác, nhãn cũ / mới) và **không ghi gì**; không bước nào bắt quét. (2) **Bỏ bước "Bắt đầu xếp xe"**: đặt xe xong → **in bộ chứng từ bàn giao** → tick đủ chứng từ → **"Xác nhận bàn giao"**; ký trên giấy; bỏ ô người đại diện hãng, "đã ký", mã biên bản, "Người ký là tài xế". (3) **Bộ chứng từ** gồm Phiếu xuất kho 02-VT từng đơn, biên bản bàn giao, biên bản giao nhận từng shipment, sơ đồ xếp (BR-37, BR-38); biên bản bàn giao có thêm **Excel** (BR-39). (4) **Bỏ huỷ có kiểm soát, quét dỡ, "chờ dỡ"** (xe không còn trạng thái xếp để huỷ); thay bằng **"Gỡ lô khỏi xe"** cho xe đã đặt (BR-40) cùng huỷ đặt xe / mở lại kế hoạch / bỏ xe khỏi kế hoạch. (5) **Kế hoạch khoá từ khi xe đầu tiên bàn giao**; đơn huỷ / đổi địa chỉ được tới khi xe đầu tiên chở hàng của đơn bàn giao ([08](../08-packing/README.md) BR-04). Thay *LC-XEPXE*, *LC-REPRINT-XE*, *LC-Q3-0212*, *LC-DOXE-0212* và các quyết định huỷ có kiểm soát / quét dỡ (29/10, 02/11, 05/11/2026).
>
> ✅ **Đã chốt 04/12/2026 (chủ dự án — đặt xe không chọn hãng, [open-questions §K](../../open-questions/README.md), NC-1 … NC-10):** (1) **Form ghi nhận đặt xe không có ô hãng**, hệ thống không còn danh mục hãng vận chuyển. Ô nhập: **biển số, tên tài xế, điện thoại tài xế, giá đã thoả thuận chưa VAT (bắt buộc), ghi chú**. Form **hiện chỉ đọc loại xe, kích thước thùng xe (dài × rộng × cao, mm) và tải trọng** của xe theo kế hoạch xếp xe; muốn đổi loại xe thì dùng **"Đổi loại xe / chế độ"** trong kế hoạch (BR-41). (2) **Mã vận đơn vẫn bắt buộc trước khi xác nhận bàn giao nhưng do hệ thống sinh khi ghi nhận đặt xe**, dạng `<mã công ty>-<mã kho>-<YYMMDD>-<số thứ tự 3 chữ số>-<chữ số kiểm tra>`, ví dụ `SFC-HN-261204-007-4` (§4.4, BR-23): mã công ty cấu hình được (mặc định `SFC`), số thứ tự đếm **theo từng kho trong từng ngày**, kết thúc bằng **chữ số kiểm tra Luhn**; **duy nhất toàn hệ thống, không nhập tay, không sửa**, in **mã vạch** trên biên bản bàn giao; mã gõ hoặc quét vào hệ thống được **kiểm chữ số kiểm tra**; chuyến cũ giữ mã vận đơn đã có. (3) **Xoá hẳn khái niệm hãng** khỏi dữ liệu và chức năng: bảng hãng, `carrier_id` trên chuyến / shipment, tên hãng trên đơn giao, quyền `fulfillment-carriers:*`, API / trang / menu danh mục hãng; chuyến cũ **mất tên hãng** (chấp nhận). (4) Phiếu xuất kho 02-VT: **bộ phận = "Xe <biển số>"** (BR-38). (5) Biên bản bàn giao đổi tên **"BIÊN BẢN BÀN GIAO VẬN CHUYỂN"**, ô ký chỉ **Kho** và **Tài xế** (BR-39). (6) Lời văn "hãng báo lại", "lỗi do hãng" đổi thành **"bên vận chuyển báo lại", "lỗi do bên vận chuyển"**; nhóm lý do `LOST`, `DAMAGED` giữ nguyên nghĩa (BR-31). (7) Khách (cổng, thông báo, email, chat) chỉ thấy **biển số, mã vận đơn, mốc hành trình** (BR-05). Thay các mốc cũ về chọn hãng (BR-16), danh mục hãng (§4.1 cũ) và mã vận đơn nhập tay / từ file, không trùng trong cùng hãng (BR-23, BR-24, E19) — kể cả "mã vận đơn vẫn bắt buộc" của 02/12/2026 (CAR-Q11): vẫn bắt buộc, chỉ đổi cách có mã.

> ✅ **Đã chốt 10/12/2026 (chủ dự án — giao nhận tại điểm giao, đợt 1 làm lại giao / giao lại / trả hàng theo nghiệp vụ B2B thực tế; [open-questions §L](../../open-questions/README.md), GN-1 … GN-7):**
> 1. **Chuyển rủi ro tại địa chỉ giao** (GN-1): công ty thuê xe, phí vận chuyển trọn gói tới địa chỉ giao (Luật Thương mại 2005 Điều 57), nên rủi ro mất mát, hư hỏng của hàng **chuyển sang khách khi người nhận của khách ký biên bản giao nhận tại địa chỉ giao**. Hàng mất / hư trên đường là rủi ro của bên bán: bên bán vẫn nợ khách phần hàng đó và tự đòi bên vận chuyển ngoài hệ thống (BR-44). Cách bên bán trả phần nợ đó (giao bù hay thoả thuận bớt) chốt ở đợt 2 (⚠️ GN-8).
> 2. **Kiểm hàng khi nhận** (GN-2): người nhận **đếm số thùng theo biên bản và xem ngoại quan** (móp, ướt, rách, băng niêm phong), không mở thùng; thấy bất thường thì **ghi bảo lưu** lên biên bản giao nhận, có chữ ký tài xế. Không ghi gì thì coi là **đã nhận đủ số thùng, nguyên vẹn bên ngoài**. Lỗi bên trong thùng (in sai, lỗi sản xuất, thiếu cái) khiếu nại trong thời hạn khiếu nại ([17](../../ecommerce/17-order-management/README.md) §4.10) (BR-45).
> 3. **Đã giao, có ngoại lệ** (GN-3): kết quả giao thứ ba của shipment, bên cạnh `Delivered` và `Delivery Failed` — khách nhận phần lớn nhưng **từ chối** một số thùng (kèm lý do) hoặc **thiếu** thùng so với biên bản. Quản lý kho ghi **theo từng thùng** từ biên bản đã ký: nhận / từ chối / thiếu. Shipment tính **đã giao theo số thùng thực nhận**; thùng bị từ chối theo xe về kho xuất; hoá đơn theo số thực nhận. Khách từ chối **mọi** thùng thì vẫn là `Delivery Failed` (§4.3, BR-46).
> 4. **Không dung sai số lượng với khách** (GN-4): giao **đúng số thùng** của đợt giao trên hợp đồng; hợp đồng không còn ô dung sai số lượng. Lệch số lượng chỉ xử lý ở khâu đơn vị sản xuất giao vào kho ([03](../03-receipt/README.md) BR-02 — không nhận vượt); thiếu đi luồng "Đơn thiếu N thùng" ([17](../../ecommerce/17-order-management/README.md) §4.14) (BR-47).
> 5. **Lịch hẹn nhận hàng bắt buộc trước khi đặt xe** (GN-5): **Quản lý kinh doanh** ghi lịch hẹn đã xác nhận với khách (ngày, khung giờ, người nhận xác nhận, kênh xác nhận); chuyến chỉ được ghi nhận đặt xe khi mọi shipment trên xe đã có lịch hẹn. Đã hẹn mà khách vắng / từ chối thì lỗi thuộc khách (§4.2 bước 6, BR-43).
> 6. **Thời gian chờ, dỡ hàng tại nơi giao** (GN-6): **ngoài phạm vi** — hệ thống không quy định thời gian xe chờ, không tính phí chờ.
> 7. **Ghi nhận kết quả** (GN-7): giữ **Quản lý kho** ghi tay kèm **POD bắt buộc**; thêm ghi **số thùng thực nhận theo từng thùng** và **nội dung bảo lưu** của khách chép từ biên bản đã ký (§4.3 bước 2, BR-02). Khách không xác nhận nhận hàng trên cổng.

Đây là **bước cuối của luồng Fulfillment trong phạm vi kho**. Sau khi giao thành công, [Order Management](../../ecommerce/17-order-management/README.md) tự hoàn tất đơn.

**Ai giao, giao thế nào** *(Đã chốt 2026-11-04; vai trò cập nhật 2026-11-05 — chỉ giao nguyên chuyến; cập nhật 02/12/2026 — kết quả giao do Quản lý kho ghi tay)*:

| Bước | Ai làm | Làm thế nào |
|------|--------|-------------|
| Lập kế hoạch xếp xe | **Dispatch Staff** / Quản lý kho | Lập kế hoạch xếp hàng 3D từ các shipment ở khu xuất hàng, chốt kế hoạch; mỗi xe sinh một chuyến bàn giao có **mã chuyến nội bộ** (§4.2); *(✅ 2026-12-01)* công tắc ghép đơn tắt thì một kế hoạch chỉ gồm hàng của một khách tới một địa chỉ (BR-34) |
| Hẹn lịch nhận hàng *(✅ 10/12/2026 — GN-5)* | **Quản lý kinh doanh** | Liên hệ khách, ghi **lịch hẹn nhận hàng** đã xác nhận cho từng shipment: ngày, khung giờ, người nhận xác nhận (tên, điện thoại), kênh xác nhận (gọi / chat / email), người ghi (BR-43). Chưa có lịch hẹn thì chuyến chở shipment không đặt xe được |
| Đặt xe | **Dispatch Staff** / Quản lý kho | Đặt xe với bên vận chuyển theo kế hoạch đã chốt và **lịch hẹn nhận hàng** của các shipment trên xe (**ngoài hệ thống**), **gửi họ mã chuyến nội bộ** (in trên phiếu đặt xe), ghi nhận đặt xe trong hệ thống kèm **giá đã thoả thuận**, biển số, tài xế — không chọn hãng; hệ thống sinh **mã vận đơn** (§4.1, §4.2) *(Quyết định 02/12/2026; ✅ 04/12/2026)* |
| Có mã vận đơn | **Hệ thống** | **Tự sinh khi ghi nhận đặt xe** (§4.4); không ai nhập tay. Biển số, tài xế nhập khi đặt xe hoặc sau đó (tay hoặc từ file — §4.4) *(✅ 04/12/2026)* |
| Bàn giao tại kho | **Dispatch Staff** ↔ tài xế | **In bộ chứng từ bàn giao** (§4.2 bước 8), tick đủ chứng từ, **xác nhận bàn giao**; ký trên giấy. **Bị chặn nếu chuyến chưa có mã vận đơn** (BR-23) hoặc **đợt thanh toán `BEFORE_DELIVERY` của hợp đồng chưa thu** (BR-04) |
| Vận chuyển & giao cho khách | **Đơn vị vận chuyển** (ngoài hệ thống) | Chở tới địa chỉ giao trên đơn theo lịch hẹn, giao cho người nhận của khách; không thu tiền của khách. Bên vận chuyển báo lại mốc hành trình & kết quả giao cho kho (ngoài hệ thống) |
| Nhận hàng *(✅ 10/12/2026 — GN-2)* | **Người nhận của khách** ↔ tài xế | Đếm số thùng theo biên bản giao nhận, xem ngoại quan; ghi **bảo lưu** (thùng thiếu, thùng móp / ướt / rách, thùng từ chối kèm lý do) lên biên bản; ký biên bản — **rủi ro chuyển sang khách từ lúc ký** (BR-44, BR-45) |
| Ghi nhận kết quả | **Quản lý kho** (của kho xuất) | Ghi **mốc hành trình** (§4.5) và ghi tay giao thành công / **đã giao, có ngoại lệ** (theo từng thùng) / thất bại / hoàn hàng khi bên vận chuyển báo lại, kèm POD và nội dung bảo lưu chép từ biên bản; sửa tay kèm lý do khi bên vận chuyển báo sai (§4.3) *(Quyết định 02/12/2026; ✅ 10/12/2026 — GN-3, GN-7)*; hàng hoàn và thùng bị từ chối nhập lại kho qua [03](../03-receipt/README.md) (phiếu loại **Hàng hoàn**) |

Doanh nghiệp **không có đội xe riêng**: mọi lần giao đều do đơn vị vận chuyển thuê ngoài thực hiện. Khách thanh toán theo các **đợt của hợp đồng mua bán** bằng chuyển khoản ([15](../../ecommerce/15-payment/README.md)); không có thu hộ khi giao.

> ✅ Đã chốt 2026-11-05: **Module 09 không tính phí vận chuyển thu của khách**: phí này là **dòng phí vận chuyển** trên báo giá / đơn / hợp đồng mua bán (*chốt lại 2026-12-01:* tổng phụ phí theo thùng Sale đặt — [14](../../ecommerce/14-cart-and-order/README.md) BR-20; gợi ý từ ngân sách xe bỏ cùng ước tính trên báo giá — Quyết định 02/12/2026), cộng vào tổng tiền và thu theo các đợt thanh toán ([14](../../ecommerce/14-cart-and-order/README.md) BR-20, [15](../../ecommerce/15-payment/README.md)). Ước tính tải và kế hoạch xếp xe ở đây không sinh ra phí cho khách.

---

## 2. Actor liên quan

| Actor | Vai trò |
|-------|---------|
| **Nhân viên kho / Dispatch Staff** | Lập kế hoạch chuyến xe, xem / chỉnh tay 3D, xác nhận để lại kiện không xếp được, chốt kế hoạch. **Ghi nhận đặt xe** (gửi bên vận chuyển mã chuyến nội bộ, in phiếu đặt xe, nhập **giá đã thoả thuận chưa VAT** — bắt buộc, BR-32 — biển số, tài xế, ghi chú; **không chọn hãng**). Nhập / sửa **biển số, tài xế** (tay hoặc từ file); đính kèm **file vận đơn**. **Không nhập mã vận đơn** — hệ thống sinh khi đặt xe (§4.4). **In bộ chứng từ bàn giao**, tick chứng từ và **xác nhận bàn giao**, **Thử quét**, **gỡ lô khỏi xe** đã đặt (BR-40). *(Quyết định 02/12/2026; cập nhật 04/12/2026)* Không còn đặt xe qua API bên vận chuyển hay gửi yêu cầu duyệt vượt ngân sách. |
| **Quản lý kho (Warehouse Manager)** — của kho xuất | Tất cả việc của Dispatch Staff. Thêm: khai báo **danh mục loại xe** (hệ thống không có danh mục hãng vận chuyển — ✅ 04/12/2026); **ước tính tải** cho đơn hoặc từng đợt giao của đơn có kho xuất là kho mình (kể cả ước tính thử từ file Excel — §4.0 bước 6; *✅ Chốt lại 2026-11-29: chỉ Quản lý kho, BR-30*); **bỏ xe khỏi kế hoạch** (quyền riêng, mặc định gán Quản lý kho và System Admin — BR-14; *04/12/2026: không còn huỷ có kiểm soát*); **ghi mốc hành trình** (§4.5) và **ghi tay** giao thành công / giao thất bại / hàng hoàn về (`Returned`) khi bên vận chuyển báo lại; **sửa tay kết quả giao** kèm lý do khi bên vận chuyển báo sai *(Quyết định 02/12/2026)*; quyết định hàng hoàn trong khu cách ly ([20](../20-inventory-control/README.md) §4.8). |
| **Hệ thống (Load Planner)** | Tính phương án xếp kiện lên xe / container: số xe từng loại, vị trí & hướng đặt từng kiện, % lấp đầy; dựng mô hình 3D. Ước tính tải và đối chiếu kế hoạch với ước tính. |
| **Đơn vị vận chuyển (Carrier / 3PL)** | Cung cấp xe tải / container theo kế hoạch đã chốt; nhận kiện, vận chuyển, giao cho khách, hoàn hàng về kho — **hoạt động ngoài hệ thống**; không thu tiền của khách. Nhận đặt xe và mã chuyến nội bộ từ kho; báo lại thông tin xe (biển số, tài xế), mốc hành trình, kết quả giao cho kho (ngoài hệ thống), kho ghi vào hệ thống; **không có danh mục hãng** trong hệ thống (✅ 04/12/2026) *(Quyết định 02/12/2026)*. |
| **Kế toán (Accountant)** | Ghi nhận tiền khách chuyển khoản vào đợt `BEFORE_DELIVERY` của hợp đồng — điều kiện mở chặn bàn giao ([15](../../ecommerce/15-payment/README.md)) |
| **Quản trị hệ thống (System Admin)** *(✅ 2026-12-01)* | Bật / tắt **công tắc ghép đơn trên xe** (BR-34) |
| **Nhân viên Sale (Sales Staff)** | ~~Xem **ước tính tải** để tham khảo số xe dự kiến~~ *(✅ Chốt lại 2026-11-29: Sale không ước tính, không xem ước tính tải — BR-30; Sale chọn kho xuất ở [17](../../ecommerce/17-order-management/README.md))*; treo / gỡ treo đơn (ví dụ lý do `ADDRESS`); xử lý khiếu nại giao hàng (CSKH), liên hệ khách khi giao thất bại; *(✅ 2026-12-01)* hàng hoàn không do lỗi bên vận chuyển: **ghi quyết định cho ca giao thất bại** — giao lại riêng / giao kèm đợt sau (kèm phí giao lại) / chấm dứt ([17](../../ecommerce/17-order-management/README.md) §4.15); gửi khách file vận đơn / POD khi khách xin qua chat ([16](../../ecommerce/16-sales-chat/README.md)) |
| **Quản lý kinh doanh (Sales Manager)** *(✅ 10/12/2026 — GN-5)* | Ghi / sửa **lịch hẹn nhận hàng** đã xác nhận với khách cho từng shipment trước khi đặt xe (BR-43) |
| **Khách hàng** | Xác nhận lịch hẹn nhận hàng; nhận hàng (hoặc từ chối nhận cả shipment, hoặc từ chối từng thùng); khi nhận **đếm thùng, xem ngoại quan, ghi bảo lưu** lên biên bản giao nhận (BR-45). Xem trên trang đơn, theo từng xe, chỉ **biển số, mã vận đơn và các mốc hành trình** ([17](../../ecommerce/17-order-management/README.md)); không xem file vận đơn / POD |

---

## 3. Input / Output

### Input

| Trường | Mô tả | Bắt buộc |
|--------|-------|----------|
| Shipment `Ready to Dispatch` | Sinh khi hoàn tất kiểm thùng ([08](../08-packing/README.md)); gồm các thùng LPN đã kiểm & dán nhãn giao (mã LPN, **mã nhãn vận chuyển bản mới nhất**, khối lượng, kích thước, cờ xoay theo quy cách thùng) | Có |
| Tình trạng đợt `BEFORE_DELIVERY` | Các đợt thanh toán mốc `BEFORE_DELIVERY` trong hợp đồng mua bán của đơn và trạng thái thu (`Paid` hay chưa) ([15](../../ecommerce/15-payment/README.md)) | Có (khi bàn giao) |
| **Loại xe của chuyến** *(✅ 04/12/2026)* | **Chỉ xem** trên form ghi nhận đặt xe, lấy từ kế hoạch xếp xe của chuyến: **loại xe**, **kích thước thùng xe** (dài × rộng × cao, mm), **tải trọng**. Không có ô chọn hãng. Đổi chỉ bằng **"Đổi loại xe / chế độ"** trong kế hoạch (BR-41) | Có sẵn (không nhập) |
| **Giá đặt xe** *(✅ 2026-12-01; cập nhật 02/12/2026)* | Theo từng chuyến: **giá đã thoả thuận với bên vận chuyển, chưa VAT** — Dispatch Staff / Quản lý kho nhập khi ghi nhận đặt xe (BR-32) | Có (khi đặt xe) |
| **Ghi chú đặt xe** *(✅ 04/12/2026)* | Văn bản tự do của người ghi nhận đặt xe | Không |
| **Công tắc ghép đơn trên xe** *(✅ 2026-12-01)* | Cấu hình chung, System Admin bật / tắt, **mặc định tắt**; mỗi kế hoạch chụp giá trị lúc lập (BR-34) | Có (cấu hình) |
| Địa chỉ giao & người nhận | Từ đơn hàng | Có |
| **Lịch hẹn nhận hàng** *(✅ 10/12/2026 — GN-5)* | Theo shipment: ngày hẹn, khung giờ, người nhận xác nhận (tên, điện thoại), kênh xác nhận, ghi chú; Quản lý kinh doanh ghi (BR-43) | Có (trước khi ghi nhận đặt xe) |
| **Kết quả nhận theo từng thùng & bảo lưu** *(✅ 10/12/2026 — GN-3, GN-7)* | Chép từ biên bản giao nhận đã ký: mỗi thùng **nhận / từ chối (kèm lý do) / thiếu**; nội dung bảo lưu khách ghi | Có (khi ghi `Delivered with Exceptions`) |
| Địa chỉ gửi & địa chỉ hoàn hàng | Địa chỉ kho xuất, cũng dùng làm địa chỉ hoàn hàng trên nhãn. ⚠️ Địa chỉ hoàn hàng riêng khai báo ở [06](../06-warehouse-map-slotting/README.md) chưa được dùng | Có |
| **Thông tin xe** | Theo từng chuyến: biển số, tên tài xế, điện thoại tài xế. Nhập tay (khi đặt xe hoặc sau đó) hoặc từ **file nhập theo mẫu** (§4.4) | Tên tài xế, biển số: Có (trước khi in bộ chứng từ / xác nhận bàn giao) |
| **Mã vận đơn** *(✅ 04/12/2026)* | **Hệ thống sinh** khi ghi nhận đặt xe, dạng `<mã công ty>-<mã kho>-<YYMMDD>-<số thứ tự 3 chữ số>-<chữ số kiểm tra>`, ví dụ `SFC-HN-261204-007-4`; duy nhất toàn hệ thống; **không nhập, không sửa tay** (§4.4) | Có (tự có; bắt buộc trước khi xác nhận bàn giao) |
| File nhập thông tin xe | File theo **mẫu của hệ thống** (§4.4) — biển số, tên và điện thoại tài xế; không còn cột mã vận đơn (⚠️ [open-questions NC-11](../../open-questions/README.md)) | Không |
| **File vận đơn** | PDF / ảnh / Excel của bên vận chuyển, đính kèm chuyến | Không |
| Thông tin bàn giao *(cập nhật 04/12/2026)* | **Tên tài xế**, biển số xe, mã vận đơn, điện thoại tài xế (tuỳ chọn); **bộ chứng từ đã in** và các chứng từ đã **tick** (§4.2 bước 8). Bỏ người đại diện hãng, "đã ký", mã biên bản | Có (khi bàn giao) |
| **Mốc hành trình** *(Quyết định 02/12/2026)* | Quản lý kho ghi khi hãng báo lại, **theo chuyến**: **đã lấy hàng** (`PICKED_UP`) hoặc **đang giao** (`IN_TRANSIT`), kèm thời điểm hãng báo (§4.5) | Không |
| **Biên bản giao nhận (Proof of Delivery – POD)** | Ảnh / file biên bản giao nhận khi giao thành công — thường là bản chụp / scan **biên bản giao nhận** hệ thống in cho shipment (§4.2 bước 8), có chữ ký bên nhận; Quản lý kho tải lên khi ghi kết quả. **1–5 file, PDF hoặc ảnh**, tải lên trước khi xác nhận (§4.3 bước 2) *(✅ Chốt lại 2026-12-04 — thay giả định E16 "POD tuỳ chọn")* | ~~Không~~ **Có** (khi ghi `Delivered`, kể cả sửa tay thành `Delivered`) |
| **File chứng cứ sửa kết quả giao** *(✅ Chốt lại 2026-12-04)* | **1–5 file, PDF hoặc ảnh**, Quản lý kho tải lên khi sửa tay kết quả giao (§4.3 bước 5), cả khi shipment đã có POD. Sửa thành `Delivered`: lưu làm **POD** của shipment, gắn với lần sửa đó; sửa thành `Delivery Failed`: lưu cùng **bản ghi sửa** | Có (khi sửa tay) |

**Input cho kế hoạch xếp hàng (Load Planning):**

| Trường | Mô tả | Bắt buộc |
|--------|-------|----------|
| **Danh sách kiện cần xếp** | Các shipment `Ready to Dispatch`, **nguyên shipment** (không lấy một phần), cùng một kho. Danh sách kiện trong **file Excel theo mẫu** chỉ dùng để **ước tính thử** ([§4.0](#40-ước-tính-tải-trước-khi-kiểm-thùng), bước 6), **không** dùng để tạo kế hoạch *(Quyết định 02/11/2026, LP2-9)*. | Có |
| **Danh mục loại xe (Vehicle Type)** | Mã, tên, loại (container / xe tải / bán tải), kích thước lòng thùng (mm), phần gia cố góc, kích thước cửa, tải trọng tối đa, **số chiếc sẵn có**, giá thuê (*chốt lại 2026-12-01:* **chưa VAT**; là giá của ước tính ngân sách vận chuyển trên báo giá — [14](../../ecommerce/14-cart-and-order/README.md) BR-34 — và để kho tham khảo khi đặt xe), trạng thái. Cài sẵn container **20DC, 40DC, 40HC, 45HC**. | Có (cấu hình) |
| **Chế độ chọn xe** | Một trong các chế độ ở [§4.2](#42-giao-nguyên-chuyến--lập-kế-hoạch-xếp-hàng-3d-load-planning) | Có (mặc định: *Một loại*) |
| Phân nhóm kiện chính / phụ | Chỉ dùng với chế độ *Ưu tiên + hàng chèn*; đánh dấu hàng chèn **theo từng dòng hàng của đơn** khi tạo kế hoạch (Dispatch Staff hoặc Quản lý kho), mặc định là hàng chính *(✅ Đã chốt 2026-11-19)* | Không |

### Output

| Kết quả | Dùng bởi |
|---------|----------|
| **Chuyến bàn giao (Load)** — một xe của kế hoạch; **mã chuyến nội bộ**; danh sách shipment; mã vận đơn, biển số, tài xế; trạng thái (§5.2) | Dispatch Staff, Quản lý kho |
| **Phiếu đặt xe** — mã chuyến nội bộ, loại xe, kho xuất, sơ đồ xếp (PDF) của xe | Gửi bên vận chuyển khi đặt xe |
| **Biên bản bàn giao vận chuyển (Manifest)** *(cập nhật 04/12/2026)* — tiêu đề **"BIÊN BẢN BÀN GIAO VẬN CHUYỂN"**; danh sách kiện của chuyến **nhóm theo đơn**; mã chuyến, **mã vận đơn (in kèm mã vạch)**; biển số, tài xế; ô ký trên giấy **Kho** và **Tài xế** (không còn ô đại diện hãng). Xuất **PDF** và **Excel** (BR-39) | Đối soát với tài xế / bên vận chuyển |
| **Phiếu xuất kho 02-VT** *(✅ 04/12/2026)* — mỗi đơn trên xe một phiếu, mẫu 02-VT theo Thông tư 99/2025/TT-BTC, cùng cách trình bày với phiếu 01-VT đã có của hệ thống (BR-38) | Tài xế (nhận hàng), kho; không hiện ở chứng từ giao hàng của đơn cho Sale |
| **Bộ chứng từ bàn giao** *(✅ 04/12/2026)* — một PDF: 02-VT từng đơn → biên bản bàn giao → biên bản giao nhận từng shipment → sơ đồ xếp; 1 bản mỗi tờ; ghi người in, lúc in (BR-37) | Dispatch Staff (in, tick, xác nhận bàn giao) |
| **Biên bản giao nhận (Delivery note)** *(✅ 2026-11-15)* — in theo **từng shipment** (PDF): mã shipment (kèm mã vạch và QR), mã đơn, số hợp đồng & đợt giao; kho xuất là **bên giao**; khách, địa chỉ giao, người nhận; xe (mã chuyến, biển số, tài xế, mã vận đơn); từng **SKU kèm tên sản phẩm** với số thùng, số cái, mã LPN; tổng cộng; *(✅ 10/12/2026 — GN-2, GN-3)* **lịch hẹn nhận hàng**; cột ghi tay **thực nhận / từ chối / thiếu** theo SKU, ô **bảo lưu** của bên nhận, và câu in sẵn "Không ghi bảo lưu là bên nhận đã nhận đủ số thùng, nguyên vẹn bên ngoài; rủi ro chuyển sang bên nhận từ khi ký"; ô ký **BÊN GIAO (KHO) / TÀI XẾ / BÊN NHẬN** (§4.2 bước 8). Bản đã ký tải lên làm **POD** | Dispatch Staff, Quản lý kho (in, đi theo hàng); tài xế; khách (bên nhận ký) |
| **Cập nhật trạng thái đơn**: `Shipped` → `Delivered` / *(✅ 10/12/2026)* shipment `Delivered with Exceptions` (đơn tính đã giao theo số thùng thực nhận, phần từ chối / thiếu còn nợ khách — [17](../../ecommerce/17-order-management/README.md) §4.6) / `Delivery Failed` / `Returned` (hàng hoàn do bên vận chuyển) / `On Hold` lý do `DELIVERY_FAILED` (hàng hoàn không do lỗi bên vận chuyển — *✅ 2026-12-01*) | 17 Order Management, 15 Payment (mốc giao hàng của đợt `AFTER_DELIVERY`), [21 E-invoice](../../ecommerce/21-e-invoice/README.md) (shipment `Delivered` sinh hoá đơn nháp; **ngày giao Quản lý kho ghi** theo bên vận chuyển báo lại là ngày lập hoá đơn — cập nhật 02/12/2026) |
| **Thông tin vận chuyển cho khách** — biển số, mã vận đơn, **mốc hành trình** (đã lấy hàng, đang giao) kèm thời điểm, theo từng xe; kết quả giao của từng shipment | 17 Order Management (trang đơn ở cổng khách), thông báo "đã bàn giao vận chuyển" |
| **Mốc hành trình** — theo chuyến: đã lấy hàng / đang giao, thời điểm bên vận chuyển báo, người ghi, thời điểm ghi; Quản lý kho ghi (§4.5) | 17 Order Management, Quản lý kho |
| **Kết quả nhập file mã vận đơn** — từng dòng hợp lệ / lỗi kèm lý do / "sẽ ghi đè"; file lưu làm file vận đơn của các chuyến được áp dụng | Dispatch Staff, Quản lý kho |
| **Sự kiện hoàn hàng (RTO – Return To Origin)** kèm lý do thất bại của shipment | 17 Order Management (không do lỗi bên vận chuyển: treo đơn, mở **ca giao thất bại** — §4.15 của 17, *✅ 2026-12-01*); nhập lại kho qua [03](../03-receipt/README.md) phiếu loại **Hàng hoàn**, vào khu `QUARANTINE` ([20](../20-inventory-control/README.md)) |
| **Ước tính tải** — của cả đơn hoặc một đợt giao: số thùng, thể tích, khối lượng, số xe dự kiến; dòng thiếu quy cách thùng; người và thời điểm ước tính; cờ **hết hiệu lực** khi kho xuất đã đổi | Quản lý kho của kho xuất (tham khảo trước khi kiểm thùng / release) *(✅ Chốt lại 2026-11-29: bỏ Sale)* |
| **Kế hoạch chuyến xe (Load Plan)** — số xe từng loại; toạ độ (x, y, z) & hướng đặt từng kiện; % lấp đầy thể tích & tải trọng từng xe; kiện không xếp được kèm lý do | Dispatch Staff, Quản lý kho |
| **Giá đặt xe** *(✅ 2026-12-01; cập nhật 02/12/2026)* — theo chuyến: giá đã thoả thuận chưa VAT, người nhập, thời điểm (BR-32) | Dispatch Staff, Quản lý kho (trang chuyến); nhân viên xem đơn (trang đơn, theo từng xe chở đơn) |
| **Đối chiếu kế hoạch với ước tính** (số kiện, thể tích, khối lượng, số xe) | Dispatch Staff, Quản lý kho |
| **Mô hình 3D** của từng xe (xem & chỉnh tay được) và **sơ đồ xếp xuất PDF** | Dispatch Staff, tài xế / bốc xếp |

### Dữ liệu tối thiểu cần lưu

| Thực thể | Trường chính |
|----------|--------------|
| `VehicleType` | `id`, `code`, `name`, `kind`, `inner_length`, `inner_width`, `inner_height`, `gusset`, `door_width?`, `door_height?`, `max_payload`, `available_count`, `rental_price?`, `status` |
| `LoadPlan` | `id`, `code`, `warehouse_id`, `selection_mode`, `status`, `confirmed_at?`, `dispatched_at?`, `consolidation_allowed` (chụp công tắc ghép đơn lúc lập — BR-34) |
| `LoadPlanVehicle` | `id`, `load_plan_id`, `vehicle_type_id`, `seq`, `volume_fill_pct`, `weight_fill_pct`, `needs_recalculation` |
| `LoadPlacement` | `load_plan_vehicle_id`, `lpn_id` (kiện = thùng LPN), `x`, `y`, `z`, `orientation` |
| `LoadPlanUnplaced` | `load_plan_id`, `lpn_id`, `reason`, `acknowledged` |
| `Load` | `id`, `code` (mã chuyến nội bộ), `warehouse_id`, `load_plan_vehicle_id`, `status`, `waybill_no?` (mã vận đơn — null tới khi ghi nhận đặt xe, sau đó hệ thống sinh, duy nhất toàn hệ thống, chỉ đọc; chuyến cũ giữ giá trị đã có), `vehicle_plate?`, `driver_name?`, `driver_phone?`, `booking_note?`, `waybill_files[]`, `dispatched_at?` *(04/12/2026: bỏ `carrier_representative` bắt buộc khi bàn giao — không còn ô người đại diện hãng; ✅ 04/12/2026: bỏ `carrier_id` — không còn hãng)*; *(✅ 2026-12-01; cập nhật 02/12/2026)* `booked_price?` (giá đã thoả thuận chưa VAT), `booked_price_at?` (BR-32) |
| `LoadDocumentPrint` *(✅ 04/12/2026)* | `id`, `load_id`, `printed_at`, `printed_by`, `load_status`, dấu nội dung (lô, kiện trên xe, địa chỉ giao, tài xế, biển số, mã vận đơn), danh sách chứng từ của lần in (khoá, loại, mã); chỉ ghi thêm (BR-37) |
| `LoadDocumentConfirmation` *(✅ 04/12/2026)* | `print_id`, khoá chứng từ, `confirmed_by`, `confirmed_at`; chỉ ghi thêm — mỗi chứng từ đã tick một dòng (BR-18) |
| `ConsolidationSetting` *(✅ 2026-12-01)* | `consolidation_allowed`, `updated_by`, `updated_at`; nhật ký thay đổi (trước, sau, người, thời điểm, ghi chú) (BR-34) |
| `WaybillImport` *(tên cũ; nay chỉ nhập biển số / tài xế — ⚠️ NC-11)* | `id`, `warehouse_id`, `file`, `uploaded_by`, `uploaded_at`, `rows_total`, `rows_applied`, `rows_rejected` |
| `ShipmentDelivery` | `shipment_id`, `status`, `failure_reason?`, `failure_note?`, `pod_files[]`, `updated_by`, `updated_at`, `correction_reason?`, `receipt_reservation?` (nội dung bảo lưu chép từ biên bản — *✅ 10/12/2026, GN-7*) |
| `ShipmentCartonOutcome` *(✅ 10/12/2026 — GN-3)* | `shipment_id`, `lpn_id`, `outcome` (`RECEIVED` / `REFUSED` / `MISSING`), `refusal_reason?`, `note?`, `recorded_by`, `recorded_at`; mỗi thùng của shipment một dòng khi ghi `Delivered with Exceptions` |
| `DeliveryAppointment` *(✅ 10/12/2026 — GN-5)* | `shipment_id`, `date`, `time_from`, `time_to`, `receiver_name`, `receiver_phone`, `channel` (`PHONE` / `CHAT` / `EMAIL`), `note?`, `recorded_by`, `recorded_at`; sửa thì lưu lịch sử (trước, sau, người, thời điểm) |
| `TrackingMilestone` | `load_id`, `milestone` (`PICKED_UP` / `IN_TRANSIT`), `reported_at` (thời điểm bên vận chuyển báo), `recorded_by`, `recorded_at`; mỗi loại mốc tối đa một lần mỗi chuyến *(Quyết định 02/12/2026)* |

---

## 4. Luồng nghiệp vụ từng bước (Step-by-step)

### 4.0. Ước tính tải (trước khi kiểm thùng)

1. ~~Sale / Quản lý kho~~ **Quản lý kho của kho xuất** *(✅ Chốt lại 2026-11-29)* **ước tính tải** cho **một đơn** hoặc **một đợt giao** của đơn, từ `Confirmed` tới khi kiểm thùng xong; đơn phải đã có **kho xuất** (kho của báo giá, hệ thống chọn khi `Confirmed`; không được thì Sale chọn — [17](../../ecommerce/17-order-management/README.md) BR-22). Quản lý kho của kho khác không ước tính được đơn đó; Sale không ước tính (BR-30).
2. Hệ thống quy từng dòng thành **thùng**:
   - dòng **đã phân bổ**: dùng đúng các thùng LPN đã phân bổ ([07](../07-picking/README.md) BR-03);
   - dòng **chưa phân bổ**: lấy đúng **số thùng** của dòng (dòng đơn ghi số lượng theo số thùng — [01](../01-product-creation/README.md) BR-11);
   - ước tính **theo đợt giao** *(✅ 2026-11-29)*: chỉ lấy các thùng của đợt đó theo lịch giao ([14](../../ecommerce/14-cart-and-order/README.md) BR-23) — thùng đã phân bổ cho đợt, phần còn lại theo số thùng của đợt.

   Kích thước & khối lượng mỗi thùng theo quy cách thùng, giống nhau cho mọi thùng của SKU ([08](../08-packing/README.md) BR-07). Rồi chạy thử xếp xe để ra **số xe dự kiến**.
3. Dòng có SKU thiếu quy cách thùng được **liệt kê** và ước tính bị đánh dấu **chưa đủ**. Không dòng nào quy được thì báo lỗi.
4. Ước tính mới **thay thế** ước tính cũ của cùng chứng từ (cùng đơn; với ước tính theo đợt — cùng đợt giao). Tối đa 3.000 thùng mỗi lần ước tính. Màn hiện **người và thời điểm** ước tính để biết ước tính còn hợp với đơn hay không.
   - *(✅ 2026-11-29)* Sale **đổi kho xuất** (khi còn được đổi — [17](../../ecommerce/17-order-management/README.md) §4.2) thì mọi ước tính hiện hành của đơn **hết hiệu lực**: không còn hiện như ước tính của đơn, màn đơn ghi "ước tính cũ theo kho X, cần ước tính lại"; Quản lý kho của kho mới ước tính lại. Ước tính có kho khác kho xuất hiện tại luôn coi là hết hiệu lực — chuyển sang "đã bị thay", không thêm trạng thái mới; đổi kho đúng lúc đang ước tính thì bản đó không thành ước tính hiện hành; bước **đối chiếu kế hoạch với ước tính** (§4.2 bước 4) không dùng ước tính đã hết hiệu lực; Quản lý kho của kho mới không bị từ chối vì ước tính của kho cũ (BR-30).
5. Ước tính **chỉ để tham khảo** (dự kiến loại xe, số xe); không bao giờ chốt kế hoạch.
6. **Ước tính thử từ file Excel** *(Quyết định 02/11/2026, LP2-9)*: màn hình "Ước tính thử" đọc danh sách kiện từ **file Excel theo mẫu** (đọc ngay trên trình duyệt), gồm cả **cột khối lượng** của kiện (cùng kích thước) để tính tải trọng; chọn loại xe và **một trong 6 chế độ chọn xe** ở §4.2, rồi chạy thử xếp xe để xem số xe dự kiến và sơ đồ 3D (ghi rõ "Chạy thử — không lưu").
   - **Không lưu gì**: không tạo ước tính, không gắn với đơn nào, không tạo kế hoạch chuyến xe.
   - Dùng quyền tạo ước tính tải hiện có; cùng giới hạn tối đa 3.000 thùng. *(✅ Chốt lại 2026-11-29)* Chỉ Quản lý kho dùng; Sale không còn màn này.
7. **Ước tính ngân sách vận chuyển trên báo giá** *(✅ 2026-11-29; chốt lại 2026-12-01 — thay "ô ước lượng vận chuyển"; giữ lại 02/12/2026)* — Sale bấm trên báo giá ([14](../../ecommerce/14-cart-and-order/README.md) BR-34): hệ thống chạy **cùng lõi xếp xe** với số thùng **từng đợt** của báo giá và quy cách thùng của SKU, trước khi có đơn và kho xuất (kho dự kiến xuất của báo giá là điểm đi; *từ 2026-12-06 thành kho xuất khi đơn `Confirmed` — [17](../../ecommerce/17-order-management/README.md) BR-22*), rồi lấy giá một xe từ **bảng giá thuê xe** (không hỏi hãng nào). Đây **không phải** ước tính tải: không lưu ở module này, không gắn đơn, không tạo kế hoạch xe, không cần quyền ước tính tải hay danh mục loại xe.

### 4.1. Mã chuyến nội bộ

1. **Không có danh mục hãng** *(✅ 04/12/2026 — thay "Khai báo hãng")* — hệ thống không còn danh mục hãng vận chuyển (mã, tên, người liên hệ, điện thoại, trạng thái). Bên vận chuyển là bên ngoài; kho đặt xe với họ ngoài hệ thống và chỉ ghi nhận **biển số, tài xế, giá đã thoả thuận, ghi chú** (§4.2 bước 6).
2. **Không có cấu hình kết nối** *(Quyết định 02/12/2026)* — hệ thống không có kiểu kết nối, khoá bí mật / khoá API, mã dịch vụ theo loại xe, điểm lấy hàng theo kho hay bảng ánh xạ lý do thất bại. Hãng trước đây kết nối API (Ahamove) nay cũng chỉ là một bên vận chuyển ngoài hệ thống như mọi bên khác.
3. **Mã chuyến nội bộ** — khi chốt kế hoạch, hệ thống sinh cho mỗi chuyến (mỗi xe) một **mã chuyến nội bộ** duy nhất. Khi đặt xe (§4.2 bước 6), Dispatch Staff **gửi bên vận chuyển mã chuyến** (in trên **phiếu đặt xe**) để hai bên nói cùng một chuyến.
   - Huỷ đặt xe giữ nguyên mã chuyến; chuyến bị huỷ khi mở lại / huỷ kế hoạch giữ mã cũ, chuyến mới sinh ra (chốt lại kế hoạch) có **mã mới**, phải gửi lại bên vận chuyển khi đặt xe.
4. **Không tích hợp hãng** *(Quyết định 02/12/2026 — thay "phạm vi sau: gọi API hỏi trạng thái, đặt xe qua API với các hãng khác")*: hệ thống không gọi API của bên vận chuyển, không nhận webhook; file của bên vận chuyển chỉ nhập được theo **mẫu của hệ thống** (§4.4).

### 4.2. Giao nguyên chuyến — Lập kế hoạch xếp hàng 3D (Load Planning)

Mục đích: từ danh sách kiện cần giao, hệ thống tính **cần loại xe nào, bao nhiêu chiếc**, và **mỗi kiện đặt ở vị trí nào trong thùng xe**. Kết quả hiển thị 3D để kiểm tra trước khi thuê xe. **Mọi shipment đều đi qua kế hoạch xếp xe**; một kế hoạch / một xe chở được **nhiều đơn** của cùng một kho — *(✅ Chốt lại 2026-12-01)* khi **công tắc ghép đơn tắt** (mặc định), các đơn đó phải **cùng khách, cùng địa chỉ giao**; đơn của khách hoặc địa chỉ khác chỉ đi chung xe khi Admin bật công tắc (BR-34).

1. **Tạo kế hoạch chuyến xe (`Draft`)** — Dispatch Staff chọn **nguyên shipment** ở khu `DISPATCH` (kế hoạch luôn lập từ shipment trong hệ thống; file Excel không tạo được kế hoạch — chỉ dùng để ước tính thử ở §4.0 bước 6), chọn các loại xe được dùng và **chế độ chọn xe**.
   - Kế hoạch chỉ chứa shipment đã kiểm thùng, thuộc **một kho** (kho xuất của các đơn).
   - *(✅ 2026-12-01)* Kế hoạch **chụp công tắc ghép đơn** lúc lập. Công tắc tắt: kế hoạch chỉ gồm shipment của **một khách tới một địa chỉ giao** — đã chọn một shipment thì màn chỉ còn shipment cùng khách, cùng địa chỉ; hệ thống từ chối kế hoạch lẫn khách hoặc địa chỉ, kể cả khi sửa danh sách kiện (BR-34).
2. **Tính phương án xếp** — Load Planner xếp kiện theo **quy tắc xếp** (BR-10) và chế độ đã chọn → kế hoạch `Planned`. Hệ thống trả về:
   - số xe từng loại;
   - toạ độ & hướng đặt từng kiện;
   - % lấp đầy thể tích & tải trọng từng xe;
   - **kiện không xếp được kèm lý do**: quá khổ, quá nặng, hết xe sẵn có, hết chỗ, hết thời gian tìm, hoặc để ra ngoài bằng tay.

   *(✅ 04/12/2026 — XEP-THU)* Kế hoạch **đã có xe** thì "Tính xếp xe", "Tính lại xe", "Đưa lại vào xe" và đổi lô / loại xe / chế độ ("Đổi loại xe / chế độ") chỉ tạo **bản tính thử, chưa lưu**: màn so bản đang lưu với bản thử (số xe, số xe từng loại, kiện đã xếp, kiện chưa xếp, % lấp đầy thể tích; với một xe: số kiện, % thể tích, % tải trọng của xe đó), có biểu ngữ ngắn "Kết quả chưa lưu" và hai nút **"Lưu kết quả này"** (nút chính, nổi bật) / **"Bỏ, giữ bản cũ"**. Tên các nút tính giữ nguyên. Lần tính đầu (kế hoạch chưa có xe nào) lưu ngay. Bố cục chỉnh tay trên 3D vẫn lưu bằng **"Lưu bố cục"** (BR-41).
3. **Kiểm tra trên mô hình 3D & chỉnh tay** — Dispatch Staff xem từng xe; có thể **kéo thả kiện** rồi **tính lại riêng xe đó** (kế hoạch đã có xe: bản tính thử như bước 2). Còn kiện không xếp được thì:
   - thêm xe / đổi loại xe / đổi chế độ rồi **tính thử**; lưu bản thử thì đầu vào mới và sơ đồ mới được lưu cùng lúc, kế hoạch vẫn `Planned` (kế hoạch chưa có xe nào thì đổi đầu vào về `Draft` rồi tính như cũ) *(✅ 04/12/2026 — XEP-THU)*; hoặc
   - **xác nhận để lại** các kiện đó. Không được để lại phần của đơn **không cho giao một phần**.
4. **Đối chiếu với ước tính** — xem số kiện (đưa vào = đã xếp + không xếp), thể tích, khối lượng, số xe so với ước tính của đơn. Hệ thống gắn cờ:
   - chưa có ước tính / ước tính chưa đủ / ước tính có thùng không xếp được;
   - nhiều / ít xe hơn, nhiều / ít kiện hơn;
   - thể tích hoặc khối lượng **vượt ước tính trên 10%**.
   - Kế hoạch gồm **nhiều đơn**: không so trực tiếp số xe (mỗi ước tính chỉ tính cho một đơn) và không gắn cờ nhiều / ít xe; màn đối chiếu hiện **số xe ước tính của từng đơn** và dòng tổng "chở riêng N xe — kế hoạch gộp M xe" *(Quyết định 25/11/2026, WF4-K3)*.
5. **Chốt kế hoạch (`Confirmed`)** — cần:
   - ít nhất một kiện đã xếp;
   - không xe nào đang chờ tính lại;
   - sơ đồ hợp lệ (BR-10);
   - kiện không xếp được đã được xác nhận để lại.

   Khi chốt, hệ thống:
   - khoá danh sách kiện & sơ đồ xếp; xuất **PDF sơ đồ xếp** cho từng xe;
   - tạo **một chuyến bàn giao `Planned` cho mỗi xe**, mỗi chuyến một **mã chuyến nội bộ** (§4.1 bước 3);
   - trả các kiện để lại về khu `DISPATCH`.
6. **Đặt xe** *(cập nhật 02/12/2026 — chỉ còn khai báo tay; ✅ 04/12/2026 — không chọn hãng)* — Dispatch Staff đặt xe với bên vận chuyển (**ngoài hệ thống**), **gửi họ mã chuyến nội bộ** (phiếu đặt xe), rồi **ghi nhận đặt xe** cho từng chuyến trên form đặt xe:
   - *(✅ 10/12/2026 — GN-5)* **Chỉ ghi nhận đặt xe được khi mọi shipment trên chuyến đã có lịch hẹn nhận hàng** do Quản lý kinh doanh ghi (BR-43); form hiện lịch hẹn (ngày, khung giờ, người nhận) của từng shipment để đặt xe đúng ngày giờ. Lịch hẹn đổi sau khi đã đặt xe thì hệ thống báo Dispatch Staff / Quản lý kho của kho xuất để đặt lại xe nếu cần.
   - **Form không có ô hãng.** Ô nhập: **giá đã thoả thuận chưa VAT** (bắt buộc — BR-32), **biển số**, **tên tài xế**, **điện thoại tài xế**, **ghi chú**; biển số / tài xế có thể điền sau → `Vehicle Booked`.
   - Form **hiện chỉ đọc** loại xe, **kích thước thùng xe** (dài × rộng × cao, mm) và **tải trọng** của xe theo kế hoạch xếp xe của chuyến, để người đặt xe biết thuê loại xe nào. Muốn đổi loại xe: dùng **"Đổi loại xe / chế độ"** trong kế hoạch (BR-41), không đổi ngay trên form.
   - **Mã vận đơn do hệ thống sinh lúc ghi nhận đặt xe** (§4.4) và hiện ngay trên chuyến; người dùng không nhập.
   - Đặt lại trước khi bàn giao thì thay thông tin cũ, kể cả giá.
   - **Huỷ đặt xe** (bắt buộc lý do) → chuyến về `Planned`, chỉ khi chưa bàn giao; thông tin đặt xe (giá, biển số, tài xế, ghi chú) bị xoá khỏi chuyến, vẫn lưu trong lịch sử; mã vận đơn xử lý theo §4.4 (⚠️ giả định).
   - **Biển số, tài xế** có thể nhập / sửa sau đó: tay hoặc từ file (§4.4).
   - **Giá đặt xe** lưu theo chuyến, xem ở trang chuyến và trang đơn (theo từng xe chở đơn); không so với ngân sách nào, không cần duyệt *(Quyết định 02/12/2026 — bỏ ngân sách chuyến, duyệt vượt ngân sách và nhánh đặt xe qua API bên vận chuyển)*.

7. **Bắt đầu xếp xe** — *(Bỏ — Quyết định 04/12/2026, XUAT4-XEP: không còn trạng thái xếp xe; đặt xe xong thì in bộ chứng từ và xác nhận bàn giao, bước 8.)* Các việc của bước này chuyển sang **lúc xác nhận bàn giao** (bước 8): kiểm **đơn không cho giao một phần phải có đủ phần còn lại trong kế hoạch** (BR-18), tách kiện bị để lại sang shipment mới (bên dưới). **Cảnh báo đơn còn đợt `BEFORE_DELIVERY` chưa thu** hiện ngay trên chuyến đã đặt xe (không chặn; việc chặn nằm ở xác nhận bàn giao — BR-04). Ngày bắt đầu cửa sổ giao của đợt giao không được kiểm.
   - Kiện bị để lại được **tách sang shipment mới** `Ready to Dispatch` để đi chuyến sau, **tại lần xác nhận bàn giao đầu tiên của kế hoạch** (nhãn giao hàng không ghi mã shipment nên không phải in lại). Biên bản giao nhận của shipment chỉ liệt kê các kiện kế hoạch đã xếp lên xe.
8. **Bàn giao từng xe — in bộ chứng từ, tick, xác nhận** *(✅ Đã chốt 04/12/2026 — thay "Quét & bàn giao"; không quét)*. Chuyến `Vehicle Booked`:
   1. **Đủ thông tin xe:** tên tài xế, biển số — nhập khi đặt xe, khi nhập thông tin xe (§4.4) hoặc ngay trong hộp thoại; **mã vận đơn** đã có từ lúc đặt xe. Thiếu thì chặn in với dòng "Thiếu tên tài xế" / "Thiếu biển số" (và "Thiếu mã vận đơn" chỉ còn với chuyến đã đặt xe từ trước ngày áp dụng mà chưa có mã — ⚠️ NC-12). **Tên tài xế do nhân viên nhập tay** *(✅ Đã chốt 2026-11-12)*, hệ thống không tự điền.
   2. **"In bộ chứng từ bàn giao"** (BR-37): một PDF theo thứ tự — **Phiếu xuất kho 02-VT** từng đơn trên xe → **biên bản bàn giao** → **biên bản giao nhận** từng shipment → **sơ đồ xếp**; mỗi tờ **một bản**; hệ thống ghi người in, lúc in. Chặn khi còn thùng "Cần in lại nhãn" ([08](../08-packing/README.md) BR-08).
   3. **Tick đủ chứng từ** của lần in đó (mỗi chứng từ một ô: "Phiếu xuất kho …", "Biên bản bàn giao", "Biên bản giao nhận …", "Sơ đồ xếp xe"), có thể ghi chú, rồi bấm **"Xác nhận bàn giao"** → chuyến `Dispatched`. **Ký trên giấy** (**Kho** và **Tài xế**); hệ thống **không** có ô người đại diện hãng, "đã ký", mã biên bản hay "Người ký là tài xế" (bỏ — 04/12/2026).

   **Thử quét** *(✅ 04/12/2026)*: ở trang chuyến (web, mobile) quét hoặc nhập một mã để biết: nhãn thùng nào, đơn nào, "xe này" hay "kiện xe khác ({mã chuyến})", "nhãn cũ v{x}, mới nhất v{y}", "đây là LPN", "không nhận ra mã". **Không ghi gì**, không là điều kiện của bước nào.

   **Điều kiện xác nhận bàn giao** (BR-18):
   - chuyến **đã có mã vận đơn** (BR-23), tên tài xế, biển số;
   - **bộ chứng từ đã in cho đúng nội dung hiện tại** của chuyến và **đã tick đủ chứng từ của lần in đó** (đổi lô / kiện, địa chỉ giao, tài xế, biển số, mã vận đơn sau khi in → phải in lại — BR-37);
   - không còn thùng "Cần in lại nhãn" trên xe;
   - mọi shipment trên xe được phép đi: đơn không đang treo (kể cả treo do huỷ phiếu thu `ON_SIGNING` — [15](../../ecommerce/15-payment/README.md) BR-13), đơn không cho giao một phần thì có đủ phần còn lại trong kế hoạch. **Đợt `BEFORE_DELIVERY` chưa thu** áp cho shipment đó (BR-04) thì không được xác nhận; lý do chặn hiện số tiền đợt còn thiếu kèm liên kết tới màn hình đợt thanh toán của đơn. Ngày bắt đầu cửa sổ giao của đợt giao không phải điều kiện (BR-04).

   Bàn giao là **tất cả hoặc không**: chỉ một shipment không được phép đi thì **cả xe bị từ chối**, kèm danh sách đơn và lý do (đơn đang treo, thiếu kiện). Muốn cho xe đi mà không có shipment đó thì **gỡ lô khỏi xe** (bước 9, BR-40).

   Xác nhận xong → chuyến `Dispatched`.
   - Shipment chuyển `Handed Over` ở **xe cuối cùng chở nó**. Đơn chuyển `Shipped` (hoặc `Partially Fulfilled` nếu còn phần chưa giao).
   - Gửi khách thông báo **"đã bàn giao vận chuyển"** kèm **biển số, mã vận đơn** của xe ([17](../../ecommerce/17-order-management/README.md) BR-27); đơn đi nhiều xe thì báo theo từng xe.

     > ⚠️ Giả định: thông báo này chỉ gửi vào **hộp thông báo** của khách, **không gửi email** ([00 §6](../../00-system-overview/README.md)). Xem [open-questions E23](../../open-questions/README.md).
   - Mọi xe đã bàn giao → kế hoạch `Dispatched`.
   - Chuyến còn ở `Loading` từ trước ngày triển khai (chỉ còn lại ở lịch sử và các chuyến đang dở lúc triển khai) vẫn in bộ chứng từ rồi xác nhận được như chuyến `Vehicle Booked`.

   **Biên bản giao nhận** *(✅ Đã chốt 2026-11-15)* — là một chứng từ **trong bộ chứng từ bàn giao** và cũng in riêng được. Dispatch Staff / Quản lý kho của kho xuất in cho **mỗi shipment** một biên bản giao nhận (PDF), đi theo hàng tới khách:
   - **mã shipment** (in cả mã vạch Code 128 và QR), mã đơn, số hợp đồng và **đợt giao**;
   - **bên giao** là kho xuất (tên, địa chỉ); **bên nhận** là khách (tên công ty theo thông tin pháp lý), địa chỉ giao và người nhận của đơn;
   - mỗi **xe** chở shipment: mã chuyến, biển số, tài xế, điện thoại, mã vận đơn; thời điểm bàn giao;
   - hàng giao theo **từng SKU kèm tên sản phẩm**: số thùng, số cái, danh sách mã LPN; dòng **tổng cộng**; dòng ghi tình trạng hàng khi nhận;
   - ô ký **BÊN GIAO (KHO)**, **TÀI XẾ**, **BÊN NHẬN**.

   In riêng được trước hoặc sau khi đặt xe / bàn giao: thông tin chưa có (chưa đặt xe, chưa có tài xế, chưa bàn giao) in thành **dòng chấm để ghi tay**. Shipment `Cancelled` không in được.

   **Phiếu xuất kho 02-VT** *(✅ 04/12/2026, BR-38)* — mỗi **đơn** trên xe một phiếu, in trong bộ chứng từ; xem được ở trang chuyến, không hiện ở chứng từ giao hàng của đơn cho Sale; Kế toán chưa có quyền.

   **Biên bản bàn giao vận chuyển (manifest)** *(✅ 04/12/2026, BR-39)* — tiêu đề **"BIÊN BẢN BÀN GIAO VẬN CHUYỂN"**; PDF của chuyến, kiện **nhóm theo đơn** (mỗi đơn: lô giao, người nhận, địa chỉ giao; mỗi kiện: mã nhãn, LPN, SKU, số cái, cân nặng, kích thước), tổng số lô / kiện / cân nặng; **mã vận đơn in kèm mã vạch**; ô ký **Kho** và **Tài xế** (không còn ô đại diện hãng). Màn biên bản có **"Tải PDF"** và **"Xuất Excel"** (xem được cả khi chưa bàn giao, không cần quét đủ). **Chỉ biên bản bàn giao có Excel.** Khi giao, bên nhận ký; bản đã ký được chụp / scan và **tải lên làm POD** của shipment (§4.3 bước 2).
9. **Huỷ đơn, gỡ lô khỏi kế hoạch** — đơn **huỷ được và đổi địa chỉ giao được tới khi xe đầu tiên chở hàng của đơn được bàn giao** ([08](../08-packing/README.md) BR-04, *✅ 04/12/2026 — thay mốc "bắt đầu xếp xe" của LC-HUY-0212*; nhãn không khoá đơn). Kế hoạch **khoá từ khi xe đầu tiên bàn giao** (BR-14).
   - **Huỷ đơn khi hàng đã vào kế hoạch** → shipment `Ready to Dispatch` bị huỷ, thùng `Removed`, nhãn vô hiệu, cất lại và bóc nhãn. **Kế hoạch đã chốt, chưa xe nào bàn giao** → **mở lại cả kế hoạch** về `Planned` và huỷ mọi chuyến (kể cả chuyến đã đặt xe, đã in bộ chứng từ) — *giữ như hiện tại*. **Đã có xe bàn giao** → lô **rời kế hoạch và chuyến ngay**, không "chờ dỡ" (nhân viên tự bỏ thùng khỏi xe); các chuyến còn lại phải **in lại bộ chứng từ**; chuyến hết hàng tự huỷ.
   - **Đổi địa chỉ khi đơn đã trên chuyến** → thùng "Cần in lại nhãn" ([08](../08-packing/README.md) BR-04) **và** bộ chứng từ của chuyến phải in lại (BR-37).
   - **Cần bỏ lô khỏi kế hoạch** (thùng hư hỏng, đơn chưa thu đợt `BEFORE_DELIVERY`, đơn đang treo):
     - chưa xe nào bàn giao → mở lại kế hoạch về `Planned` (BR-14), gỡ lô, các xe bị ảnh hưởng **chờ tính lại**;
     - lô đã nằm trên **xe đã đặt** → **"Gỡ lô khỏi xe"** (BR-40) *(✅ 04/12/2026, XUAT5-GOLO)*: lô rời xe và kế hoạch (lý do `REMOVED_FROM_VEHICLE`), kiện về khu `DISPATCH` chờ kế hoạch khác; **chỉ xe đó được tính lại sơ đồ** (xuất lại PDF sơ đồ xếp), **giữ đặt xe**, bộ chứng từ phải in lại;
     - xe không đi được hẳn → **huỷ đặt xe** (chuyến về `Planned`, đặt xe khác), hoặc **bỏ xe khỏi kế hoạch** khi mọi xe khác đã rời kho (BR-14).
10. **Theo dõi & kết quả giao** — sau khi xe rời kho, **Quản lý kho** ghi mốc hành trình (§4.5) và kết quả giao (§4.3) khi bên vận chuyển báo lại *(Quyết định 02/12/2026)*.

**Chế độ chọn xe:**

| Chế độ | Cách chọn xe & xếp kiện |
|--------|-------------------------|
| **Một loại** | Chọn loại xe xếp tốt nhất, rồi dùng nhiều chiếc cùng loại đó |
| **Ít xe nhất** | Trộn nhiều loại xe để tổng số xe ít nhất |
| **Giữ nguyên dòng** | Các kiện cùng một dòng hàng đi chung một xe |
| **Ưu tiên + hàng chèn** | Hàng chính quyết định cần bao nhiêu xe; hàng phụ chỉ chèn vào chỗ trống còn lại. Hàng chèn đánh dấu **theo từng dòng hàng của đơn** khi tạo kế hoạch (Dispatch Staff hoặc Quản lý kho); mặc định là hàng chính |
| **Vượt sức chứa** | Xếp tối đa những kiện vừa với số xe sẵn có và báo phần phải bỏ lại |
| **Chỉnh tay** | Kéo thả kiện trên mô hình 3D, rồi tính lại một xe |

**Cách tính phương án (tóm tắt):** đặt kiện vào **góc trống sâu nhất** (gần vách đầu thùng xe nhất) mà còn có kiện vừa và được đỡ chắc; nếu nhiều chỗ cùng độ sâu thì chọn chỗ **thấp nhất**, rồi chỗ **bên trái nhất**. Hàng được xếp thành từng lớp từ vách đầu thùng ra phía cửa *(Quyết định 02/11/2026)*. Hệ thống thử nhiều thứ tự xếp ngẫu nhiên trong một khoảng thời gian giới hạn và giữ phương án tốt nhất. Thời gian tìm có **hai giới hạn** *(Quyết định 02/11/2026)*: ngân sách tìm kiếm mặc định **5 giây**, và một **giới hạn cứng theo thời gian thực khoảng 12 giây**; hết giới hạn cứng thì trả về **phương án tốt nhất tìm được tới lúc đó** (kiện chưa kịp xếp báo lý do hết thời gian tìm). Phương án được đánh giá theo thứ tự:

1. Ít kiện bị bỏ lại nhất;
2. Ít xe nhất;
3. Ít khoảng trống thừa nhất.

**Giới hạn phạm vi hiện tại** (chưa hỗ trợ — xem [open-questions](../../open-questions/README.md)):

- Chưa tính **chi phí thuê xe** khi chọn xe: xe được chọn theo số xe và độ lấp đầy, không theo giá. *(✅ Chốt lại 2026-12-01)* Giá thuê trong danh mục loại xe (coi là **chưa VAT**) là giá của ước tính ngân sách vận chuyển trên báo giá ([14](../../ecommerce/14-cart-and-order/README.md) BR-34); giá thật của chuyến là **giá đã thoả thuận** kho nhập khi đặt xe (BR-32).
- Chưa tính **phân bố trọng tâm**, **hàng dễ vỡ** hay **giới hạn chồng tầng**.
- Chưa sắp xếp theo **thứ tự điểm giao**: hàng giao trước chưa được đặt ở phía cửa xe.
- Chỉ đặt kiện **vuông góc với các cạnh thùng** (không đặt nghiêng).

### 4.3. Ghi nhận kết quả giao & sau giao

1. **Nguồn kết quả giao** *(Quyết định 02/12/2026 — thay "webhook / ghi tay / file CSV")*: **Quản lý kho** của kho xuất ghi tay **từng shipment** khi bên vận chuyển báo lại (điện thoại, email, tin nhắn… ngoài hệ thống). Hệ thống không nhận webhook của bên vận chuyển và **không nhập kết quả giao từ file**.

2. **Giao thành công** — shipment → `Delivered` ("đã giao" là kết quả giao của shipment, không phải mốc hành trình — *Quyết định 02/12/2026*); đơn cập nhật theo các shipment. **Biên bản giao nhận (POD)** **bắt buộc** đính kèm shipment (1–5 file, PDF hoặc ảnh — *✅ Chốt lại 2026-12-04*): Quản lý kho tải lên khi ghi kết quả — thường là bản chụp / scan biên bản giao nhận in ở §4.2 bước 8 có chữ ký bên nhận. Hệ thống tạo **hoá đơn nháp** cho shipment để Kế toán phát hành; **ngày lập hoá đơn = ngày giao Quản lý kho ghi** theo hãng báo lại ([21](../../ecommerce/21-e-invoice/README.md) §4.1) *(Quyết định 02/12/2026)*. *(✅ 10/12/2026 — GN-3, GN-7)* Chỉ ghi `Delivered` khi biên bản đã ký **không có thùng bị từ chối hay thiếu**; khách có ghi bảo lưu mà vẫn nhận đủ (ví dụ "2 thùng móp nhẹ, đã nhận") thì vẫn là `Delivered`, Quản lý kho **chép nội dung bảo lưu** vào shipment — đó là căn cứ khi khách khiếu nại sau ([17](../../ecommerce/17-order-management/README.md) §4.10).

   > ~~⚠️ Giả định: POD là **tuỳ chọn** — thiếu POD vẫn ghi nhận được giao thành công.~~ *(✅ Chốt lại 2026-12-04 — thay giả định E16 "POD tuỳ chọn"; [open-questions E16, D139](../../open-questions/README.md))*: ghi nhận đã giao **bắt buộc kèm 1–5 file, PDF hoặc ảnh** — lưu làm POD của shipment. File được **tải lên trước khi xác nhận** (tải được khi shipment `Handed Over` / `Delivery Failed`); kết quả và file **lưu cùng một bước** — không có file thì hệ thống **từ chối**. Backend kiểm, không chỉ giao diện; cơ sở dữ liệu cũng kiểm ở **mỗi lần chuyển trạng thái mới**. Shipment đã `Delivered` trước thay đổi này mà không có POD **giữ nguyên** (không bổ sung).

2a. **Đã giao, có ngoại lệ** *(✅ Đã chốt 10/12/2026 — GN-3; [open-questions §L](../../open-questions/README.md))* — khách nhận hàng nhưng biên bản đã ký ghi **từ chối** một số thùng hoặc **thiếu** thùng → shipment `Delivered with Exceptions`. Quản lý kho ghi **trong một bước**, kèm POD bắt buộc như bước 2:
   - **từng thùng** của shipment: **nhận** / **từ chối** (lý do: hư hỏng do vận chuyển — móp, ướt, rách; sai hàng — SKU khác biên bản; khác — bắt buộc ghi chú) / **thiếu** (có trên biên bản, không có trên xe);
   - **nội dung bảo lưu** chép từ biên bản;
   - phải có **ít nhất một thùng nhận** và **ít nhất một thùng từ chối hoặc thiếu**; mọi thùng bị từ chối → ghi `Delivery Failed` (bước 3), mọi thùng nhận → ghi `Delivered` (bước 2).

   Hệ quả:
   - **Phần đã giao** của đơn = số thùng **nhận**; hoá đơn nháp của shipment lập theo số thùng nhận ([21](../../ecommerce/21-e-invoice/README.md) §4.1); rủi ro của các thùng nhận chuyển sang khách (BR-44).
   - **Thùng bị từ chối** theo xe về kho xuất, nhập lại qua [03](../03-receipt/README.md) **phiếu nhập Hàng hoàn** tham chiếu shipment (chỉ nhận thùng đã ghi từ chối).
   - **Thùng thiếu** là hàng mất trên đường — rủi ro của bên bán (BR-44).
   - Số thùng bị từ chối và thiếu **vẫn là phần bên bán còn nợ khách** của đợt giao: đợt chưa **Đã giao** ([17](../../ecommerce/17-order-management/README.md) §5.5). ⚠️ Cách trả phần nợ này (giao bù, giao kèm đợt sau, hay thoả thuận bớt và giảm tiền), khu nhận thùng bị từ chối và ai quyết **chốt ở đợt 2** — xem [open-questions GN-8](../../open-questions/README.md). Trong lúc chờ, hệ thống chỉ ghi nhận, không tự đóng phần nợ và không tự hoàn tiền.
3. **Giao thất bại** — shipment → `Delivery Failed`, **bắt buộc lý do**: Quản lý kho chọn một mã nội bộ dưới đây *(Quyết định 02/12/2026)*. *(✅ 10/12/2026 — GN-3)* Khách từ chối **toàn bộ** thùng của shipment cũng ghi ở đây (lý do `REFUSED`, hoặc `DAMAGED` khi mọi thùng hư do vận chuyển); từ chối **một phần** thì ghi bước 2a.

   | Lý do | Ý nghĩa | Sau khi hàng hoàn về *(✅ 2026-12-01 — bước 4)* |
   |-------|---------|------------------|
   | `CUSTOMER_ABSENT` | Khách vắng / đóng cửa | Chờ Sale quyết định |
   | `REFUSED` | Khách từ chối nhận | Chờ Sale quyết định |
   | `WRONG_ADDRESS` | Sai địa chỉ | Chờ Sale quyết định |
   | `LOST` | Thất lạc | Lỗi do bên vận chuyển — luật cũ, tất toán ngay |
   | `DAMAGED` | Hư hỏng | Lỗi do bên vận chuyển — luật cũ, tất toán ngay |
   | `OTHER` | Lý do khác — **bắt buộc ghi chú** | Chờ Sale quyết định |

   > ⚠️ *(10/12/2026 — GN-1, chờ đợt 2)* Rủi ro chuyển sang khách **khi ký biên bản tại địa chỉ giao** (BR-44), nên hàng `LOST` / `DAMAGED` là rủi ro của **bên bán**: bên bán vẫn nợ khách phần hàng đó. Luật cũ "tất toán ngay" (đóng số lượng, hoàn tiền) **mâu thuẫn** với nguyên tắc này và sẽ được làm lại ở đợt 2; trong lúc chờ, tài liệu giữ luật cũ. Xem [open-questions GN-8](../../open-questions/README.md).

   CSKH liên hệ khách. Bên vận chuyển có thể giao lại (ngoài hệ thống); giao lại thành công thì Quản lý kho ghi `Delivered`. *(✅ 2026-12-01)* Hàng hoàn **không có lý do** cũng chờ Sale quyết định. Khi quyết định, **Sale ghi nguyên nhân thực tế** ([17](../../ecommerce/17-order-management/README.md) §4.15 bước 64).
4. **Hoàn hàng về kho (RTO / Return)** — từ `Delivery Failed`, bên vận chuyển trả kiện về kho xuất; bên vận chuyển báo hoàn hàng, Quản lý kho ghi → shipment `Returned`. Đơn đi theo **lý do thất bại** (bước 3): lỗi do bên vận chuyển (`LOST`, `DAMAGED`) → đơn `Returned` (luật cũ dưới đây); **không do lỗi bên vận chuyển** (mọi lý do khác, kể cả không có lý do) → mở **ca giao thất bại** chờ Sale quyết định, **đợt sau của đơn không release**; kho xác nhận phiếu hàng hoàn thì đơn **treo `DELIVERY_FAILED`** ([17](../../ecommerce/17-order-management/README.md) §4.15 — *✅ Chốt lại 2026-12-01*). Kho nhập lại hàng qua [03](../03-receipt/README.md) bằng **phiếu nhập loại Hàng hoàn** tham chiếu shipment:
   - quét LPN từng thùng; chỉ nhận thùng thuộc shipment đó;
   - mọi thùng nhập **thẳng vào khu `QUARANTINE`** (tồn `Quarantine` — [20](../20-inventory-control/README.md) §4.4, §4.8), không cộng thẳng vào tồn khả dụng;
   - **Quản lý kho** quyết định từng thùng: **gỡ cách ly** đưa lại tồn khả dụng (cất về bin qua [05](../05-putaway/README.md)), hoặc **ghi giảm** bằng điều chỉnh tồn có duyệt ([20](../20-inventory-control/README.md) §4.3).

   Thùng hoàn về là **SKU riêng của khách**; sau khi gỡ cách ly, thùng dùng được cho đơn sau của chính khách đó. *(✅ 2026-12-01)* Không do lỗi bên vận chuyển: trong lúc ca còn mở, thùng được **giữ (theo SKU) cho chuyến giao lại** của đơn — ca chỉ giữ tồn khác của SKU sau khi chính thùng hoàn về của nó đã gỡ cách ly và cất xong, đúng số đã về; Sale chấm dứt thì thùng là tồn tự do của SKU như trên ([17](../../ecommerce/17-order-management/README.md) §4.15 bước 63, 65).

   Sau hoàn hàng — **lỗi do bên vận chuyển** (`LOST`, `DAMAGED`) *(✅ Đã chốt 2026-11-19; từ 2026-12-01 chỉ còn cho lỗi do bên vận chuyển — BR-31)*:
   - Hàng của đơn đã hoàn về kho → đơn `Returned` và đi tới hoàn tiền ([15](../../ecommerce/15-payment/README.md) §4.5). Muốn gửi lại, Sale tạo **đơn mới**. **Giao lại** chỉ làm được khi đơn còn `Delivery Failed`.
   - Đơn có **nhiều shipment** mà **chỉ một** shipment hoàn về: đơn vẫn `Partially Fulfilled`; shipment đó `Returned` và **phần của nó được hoàn tiền**; xong thì đơn → `Partially Refunded`.

   Sau hoàn hàng — **không do lỗi bên vận chuyển** (mọi lý do trừ `LOST`, `DAMAGED` — kể cả `OTHER` và không có lý do) *(✅ Chốt lại 2026-12-01 — thay khối trên cho trường hợp này; [open-questions D58](../../open-questions/README.md))*:
   - Từ khi bên vận chuyển báo hoàn hàng (ca mở, Sale thấy ca khi hàng đang trên đường về): **đợt sau của đơn không release**. Phiếu nhập hàng hoàn **chỉ nhập hàng**: không đóng số lượng của shipment trên đơn, không giảm đợt thanh toán, không tính tiền hoàn; xác nhận phiếu → **cả đơn treo** `DELIVERY_FAILED` tới khi Sale quyết ca đang mở cuối cùng. Sale đã **chấm dứt** trước khi hàng về → phiếu chỉ nhập hàng, không treo đơn, không mở ca mới.
   - Sale ghi nguyên nhân thực tế và một quyết định ([17](../../ecommerce/17-order-management/README.md) §4.15 bước 64) — giao lại chỉ **sau khi kho xác nhận phiếu**: **giao lại riêng** — một **shipment mới** của cùng đơn, cùng đợt giao, đi lại đủ các bước release → lấy hàng ([07](../07-picking/README.md)) → kiểm thùng ([08](../08-packing/README.md)) → kế hoạch xếp xe, đặt xe, bàn giao (§4.2); đợt sau của đơn không release tới khi chuyến này được bàn giao, và chuyến này không release khi một đợt của đơn đã release mà chưa bàn giao (hai chuyến không chung xe); **giao kèm đợt sau** — chỉ khi đợt sau đó **release được ngay** và **xuất từ kho đang giữ hàng hoàn** *(chốt lại 2026-12-01 theo backend — thay "đợt sau sớm nhất chưa release")*; shipment của đợt đó và **mọi** shipment hàng hoàn đi kèm (nhiều shipment hoàn về được đi kèm cùng một đợt) được **release cùng lúc, một lần**; mỗi shipment hàng hoàn phải đi trong **kế hoạch xếp xe của đợt đó**, trên **một xe chở đợt đó** — đợt **dùng được nhiều xe**; kế hoạch đặt hàng hoàn lên xe không chở đợt của nó **bị từ chối**, bàn giao kiểm lại; hàng hoàn chỉ đi khi không còn gì của đợt trong kế hoạch nếu Sale **cho phép giao một phần** *(chốt lại 2026-12-01, vòng 2 theo backend)*; mỗi shipment vẫn thuộc đợt của nó; quyết định rút lại được **trước khi release** (nhả phần hàng giữ vượt nhu cầu của ca mở lại; N ngày vẫn tính từ ngày hàng về); với cả hai, Sale **bắt buộc nhập phí giao lại** (chưa thuế, 0 được) — **09 không tính phí thu của khách** (BR-07); hệ thống **không gợi ý số** *(Quyết định 02/12/2026 — bỏ gợi ý từ giá thuê tham khảo của loại xe)*; chuyến giao lại **đặt một xe mới** như mọi chuyến, cước là giá đã thoả thuận của xe đó (BR-32); hoặc **chấm dứt** — ghi được từ lúc bên vận chuyển báo hoàn hàng; phần chưa giao của đơn bị đóng; chuyến giao lại **đã lấy hàng mà chưa bàn giao** thì hàng được cất lại (put-back), như huỷ đơn. Chấm dứt chỉ huỷ việc mà hàng **chưa rời kho**: shipment đã bàn giao hoặc đã giao giữ nguyên, thùng đã rời kho **không bao giờ** vào hàng chờ cất lại *(chốt lại 2026-12-01, vòng 2 theo backend)*.
   - **Không giao lại một phần**: thiếu thùng (thùng đã mở không nhập lại tồn, thùng ghi giảm) thì chuyến giao lại chờ tới khi tồn của SKU tại kho xuất đủ, không thì Sale chấm dứt.
   - Shipment chở hàng hoàn chịu các điều kiện bàn giao như mọi shipment (BR-04, BR-18); khoản phí giao lại **không chặn bàn giao** và **đến hạn khi shipment này `Delivered`** (hoàn về lần nữa thì theo nguyên nhân Sale ghi trên ca mới); bị **bỏ** khi hãng làm thất lạc / hư hỏng, đơn đã chấm dứt, nguyên nhân không phải của khách, hoặc kết quả `Delivered` bị Quản lý kho sửa thành thất bại không do khách *(chốt lại 2026-12-01 theo backend — thay "mở khi shipment này được bàn giao")*; giao thành công thì có hoá đơn riêng, kèm dòng phí giao lại nếu > 0, đúng một lần ([21](../../ecommerce/21-e-invoice/README.md) BR-16). Đợt của hàng hoàn chỉ tính **đã giao** khi shipment này `Delivered`, không phải lúc bàn giao. Shipment cũ giữ `Returned`.
5. **Sửa tay kết quả giao** — khi hãng báo sai, **Quản lý kho** sửa kết quả của shipment, **bắt buộc lý do**; ghi người, thời điểm, kết quả cũ → mới. *(✅ Chốt lại 2026-12-04 — [open-questions D139](../../open-questions/README.md))* Mọi lần sửa, **cả hai chiều**, **bắt buộc kèm 1–5 file chứng cứ, PDF hoặc ảnh** — kể cả khi shipment đã có POD; tải lên trước khi xác nhận, kết quả mới và file lưu cùng một bước, không có file thì hệ thống từ chối (backend và cơ sở dữ liệu cùng kiểm). Sửa thành `Delivered`: file lưu làm **POD** của shipment, gắn với lần sửa đó. Sửa thành `Delivery Failed`: file lưu cùng **bản ghi sửa** (chứng cứ của lần sửa), nhân viên xem được shipment thì xem được; khách không xem. Sửa `Delivered` → `Delivery Failed`: hoá đơn nháp của shipment bị huỷ; hoá đơn đã phát hành thì hệ thống tạo nháp **điều chỉnh giảm toàn bộ** cho Kế toán ([21](../../ecommerce/21-e-invoice/README.md) §4.4, §4.5). *(✅ 10/12/2026 — GN-3)* `Delivered with Exceptions` sửa được như `Delivered` (cùng điều kiện, kèm 1–5 file): sang `Delivered`, sang `Delivery Failed`, hoặc **sửa kết quả từng thùng**; số thùng nhận giảm thì hoá đơn nháp lập lại theo số mới, hoá đơn đã phát hành thì tạo nháp **điều chỉnh giảm** phần chênh; số thùng nhận tăng thì hoá đơn đã phát hành được bổ sung bằng **điều chỉnh tăng** ⚠️ (giả định — [open-questions GN-9](../../open-questions/README.md)).

   > ⚠️ Giả định: sửa tay được `Delivered` → `Delivery Failed` (và ngược lại) khi đơn **chưa hoàn tất**; mốc giao hàng của đợt `AFTER_DELIVERY` ([15](../../ecommerce/15-payment/README.md)) tính lại theo kết quả mới. Xem [open-questions E17](../../open-questions/README.md).
6. **Thanh toán sau giao & cước** ([15 Payment](../../ecommerce/15-payment/README.md)):
   - Hợp đồng có đợt `AFTER_DELIVERY`: ngày giao thành công là mốc tính hạn (+ N ngày) của đợt; đợt đó là **công nợ phải thu** có kỳ hạn của khách. *(✅ 2026-12-01)* Shipment hoàn về không do lỗi bên vận chuyển không phải lần giao thành công: phần đó chỉ tính là đã giao khi shipment chở hàng hoàn `Delivered`.
   - Đối soát bảng cước thực tế với bên vận chuyển (ngoài hệ thống, theo mã vận đơn và giá đã thoả thuận lưu ở từng chuyến).
7. **Đóng đơn** — [Order Management](../../ecommerce/17-order-management/README.md) tự hoàn tất đơn sau thời hạn đổi / trả khi không còn nợ.

### 4.4. Mã vận đơn theo chuyến & nhập thông tin xe từ file

*(✅ Đã chốt 04/12/2026 — NC-2, NC-2b, NC-2c, NC-2d; thay "mã vận đơn nhập tay / nhập hàng loạt từ file, không trùng trong cùng hãng" của 02/12/2026.)*

Mỗi chuyến (một xe) có **một mã vận đơn do hệ thống sinh**, kèm biển số, tên tài xế, điện thoại tài xế do kho nhập.

**Quy tắc sinh mã vận đơn:**

- Hệ thống **sinh khi ghi nhận đặt xe** (`Planned` → `Vehicle Booked`); không có thao tác "tạo mã" hay "nhập mã" riêng.
- Định dạng `<mã công ty>-<mã kho>-<YYMMDD>-<số thứ tự 3 chữ số>-<chữ số kiểm tra>`, ví dụ `SFC-HN-261204-007-4`:
  - `<mã công ty>` — **mã công ty ngắn, cấu hình được** (mặc định `SFC`);
  - `<mã kho>` — mã của kho xuất của chuyến (ví dụ `HN`);
  - `<YYMMDD>` — ngày sinh mã (hai chữ số năm, tháng, ngày; ví dụ `261204` là 04/12/2026);
  - `<số thứ tự 3 chữ số>` — **số thứ tự trong ngày, đếm riêng cho từng kho** (001, 002, …; ví dụ `007`);
  - `<chữ số kiểm tra>` — **một chữ số kiểm tra Luhn** ở cuối mã.
- **Duy nhất trong toàn hệ thống** (không còn "duy nhất trong một hãng"); **không nhập tay, không sửa** — kể cả Quản lý kho; không nhập từ file.
- **Kiểm chữ số kiểm tra:** mã vận đơn được **quét hoặc gõ** vào hệ thống (ví dụ ô tra cứu, **Thử quét** ở §4.2 bước 8) được kiểm chữ số kiểm tra trước; sai chữ số thì mã bị coi là không hợp lệ.
- In trên **biên bản bàn giao vận chuyển** dưới dạng **mã vạch** (§4.2 bước 8, BR-39) và hiện ở trang chuyến, trang đơn, cổng khách, thông báo "đã bàn giao vận chuyển".
- **Vẫn bắt buộc có mã vận đơn trước khi xác nhận bàn giao** (BR-23); chuyến đã đặt xe luôn có mã.
- **Chuyến cũ** (đặt xe trước ngày áp dụng) **giữ nguyên mã vận đơn đã có**, kể cả mã dạng cũ.
- Chi tiết định dạng còn mở (cách tính chữ số kiểm tra, quá 999 mã trong một ngày của một kho, ai cấu hình mã công ty): ⚠️ [open-questions NC-13](../../open-questions/README.md).

> ⚠️ Giả định: **huỷ đặt xe** đưa chuyến về `Planned` và **bỏ mã vận đơn khỏi chuyến** (mã vẫn lưu trong lịch sử, không dùng lại); **đặt xe lại** sinh mã mới; **đặt lại khi chuyến đang `Vehicle Booked`** (thay thông tin) **giữ nguyên mã**. Chuyến đã đặt xe từ trước ngày áp dụng mà chưa có mã thì được sinh mã khi đặt lại. Xem [open-questions NC-12](../../open-questions/README.md).

**Nhập thông tin xe hàng loạt từ file** *(thay "nhập mã vận đơn từ file" — ⚠️ giả định giữ cho biển số / tài xế, [open-questions NC-11](../../open-questions/README.md))*. Chỉ cho chuyến **đã ghi nhận đặt xe**, chưa `Cancelled`:

1. Tải **file mẫu** của hệ thống. Cột:

   | Cột | Bắt buộc |
   |-----|----------|
   | Mã chuyến (mã chuyến nội bộ) | Có |
   | Biển số | Không |
   | Tên tài xế | Không |
   | Điện thoại tài xế | Không |

   File là **.csv hoặc .xlsx** với **cùng các cột** trên; file .xlsx chỉ đọc **sheet đầu tiên** *(✅ Đã chốt 2026-11-18)*. Không còn cột mã vận đơn.

2. Người nhập **chọn kho** rồi tải file lên *(✅ Đã chốt 2026-11-19)* → hệ thống hiện **xem trước**, **kiểm từng dòng**:

   | Kiểm tra | Kết quả nếu không đạt |
   |----------|-----------------------|
   | Mã chuyến tồn tại | Dòng lỗi |
   | Chuyến thuộc **kho đã chọn** (và kho người nhập được gán); chuyến của kho khác không nhận | Dòng lỗi |
   | Chuyến đã ghi nhận đặt xe, **chưa rời kho**, chưa `Cancelled` | Dòng lỗi |
   | Chuyến đã có biển số / tài xế khác với file | Dòng hợp lệ, báo **"sẽ ghi đè"** |

3. Xác nhận → hệ thống **áp dụng các dòng hợp lệ**; dòng lỗi giữ trong kết quả nhập kèm lý do, sửa file rồi nhập lại.

   > ⚠️ Giả định: file có dòng lỗi vẫn **áp dụng một phần** (các dòng hợp lệ), không bắt buộc cả file hợp lệ. Xem [open-questions E18](../../open-questions/README.md).
4. File đã nhập được **lưu làm file vận đơn** của các chuyến được áp dụng.
5. **Phạm vi sau:** đọc file theo **định dạng riêng của từng bên vận chuyển**.

**Quy tắc mã vận đơn** (BR-23, BR-24):

- **Bắt buộc có mã vận đơn trước khi xác nhận bàn giao** — mã do hệ thống sinh nên chuyến đã đặt xe luôn có.
- **Không sửa mã vận đơn** (kể cả Quản lý kho); không có lịch sử sửa mã đối với chuyến mới. Biển số, tài xế nhập / sửa như §4.2 bước 6 và bước 8; đổi chúng sau khi in thì in lại bộ chứng từ (BR-37).

- **File vận đơn** (PDF / ảnh / Excel của bên vận chuyển) đính kèm chuyến: **tuỳ chọn**. Khách không xem file vận đơn (xin Sale qua chat). Chỉ đính kèm được cho chuyến **đã ghi nhận đặt xe** (từ `Vehicle Booked` trở đi); chuyến chưa đặt xe (`Planned`) hoặc đã `Cancelled` thì hệ thống **từ chối** *(✅ Đã chốt 2026-11-19)*.

### 4.5. Mốc hành trình (Quản lý kho ghi tay)

*(Quyết định 02/12/2026 — thay "Nhận trạng thái giao qua webhook".)* Hệ thống **không nhận trạng thái từ bên vận chuyển** (không webhook, không gọi API). Mốc hành trình vẫn giữ, do **Quản lý kho** của kho xuất ghi khi bên vận chuyển báo lại:

1. **Ghi mốc** — Quản lý kho ghi mốc **theo chuyến** (áp cho mọi shipment trên xe), chỉ hai loại: **đã lấy hàng** (`PICKED_UP`) và **đang giao** (`IN_TRANSIT`), kèm **thời điểm bên vận chuyển báo**. "Đã giao" **không phải mốc** — đó là kết quả giao của từng shipment (§4.3 bước 2).
2. Chỉ ghi cho chuyến đã `Dispatched`; thời điểm bên vận chuyển báo **không trước lúc chuyến rời kho** và **không ở tương lai**; mỗi loại mốc **tối đa một lần** mỗi chuyến. Mốc **chỉ ghi thêm**, không sửa, không xoá. Mỗi mốc lưu **người ghi** và **thời điểm ghi**. Quyền `fulfillment-tracking-milestones:UPDATE` (mặc định Quản lý kho, System Admin), trong phạm vi kho của chuyến.
3. Mốc **không đổi trạng thái** shipment / đơn / chuyến.
4. Khách thấy các mốc này cùng biển số, mã vận đơn trên trang đơn, theo từng xe ([17](../../ecommerce/17-order-management/README.md) BR-27). Bên vận chuyển không báo mốc thì không có mốc; khách vẫn thấy biển số, mã vận đơn và trạng thái giao.

---

## 5. Trạng thái / Vòng đời (Lifecycle)

### 5.1. Shipment

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Ready to Dispatch` | Sinh khi hoàn tất kiểm thùng ([08](../08-packing/README.md)); ở khu xuất hàng `DISPATCH` (có thể đã nằm trong kế hoạch chuyến xe) | → `Handed Over`, → `Cancelled` | Hệ thống / Dispatch Staff |
| `Handed Over` | Đã **xác nhận bàn giao** (đã in bộ chứng từ, tick đủ; chuyến có mã vận đơn); nhận mốc hành trình (không đổi trạng thái) | → `Delivered`, → `Delivered with Exceptions`, → `Delivery Failed` | Dispatch Staff |
| `Delivered` | Hãng báo giao thành công, Quản lý kho ghi ~~(kèm POD nếu có)~~ **kèm POD bắt buộc (1–5 file, PDF hoặc ảnh)** *(✅ Chốt lại 2026-12-04 — thay giả định E16 "POD tuỳ chọn")* | *(cuối)*; → `Delivery Failed` hoặc *(✅ 10/12/2026)* → `Delivered with Exceptions` chỉ khi **Quản lý kho sửa tay** kèm lý do **và 1–5 file chứng cứ** vì hãng báo sai, đơn chưa hoàn tất (⚠️ §4.3 bước 5) | Quản lý kho |
| `Delivered with Exceptions` — Đã giao, có ngoại lệ *(✅ 10/12/2026 — GN-3)* | Khách nhận hàng, biên bản đã ký ghi **từ chối** một số thùng hoặc **thiếu** thùng; Quản lý kho ghi kết quả **từng thùng** (nhận / từ chối / thiếu) kèm POD bắt buộc và nội dung bảo lưu (§4.3 bước 2a). Đã giao theo số thùng nhận; thùng bị từ chối theo xe về, nhập lại qua phiếu Hàng hoàn ([03](../03-receipt/README.md)); phần từ chối / thiếu bên bán còn nợ khách (⚠️ xử lý chốt ở đợt 2 — GN-8) | *(cuối)*; → `Delivered` / → `Delivery Failed` / sửa kết quả từng thùng chỉ khi **Quản lý kho sửa tay** kèm lý do và 1–5 file chứng cứ, đơn chưa hoàn tất (§4.3 bước 5) | Quản lý kho |
| `Delivery Failed` | Hãng báo giao không thành công, Quản lý kho ghi kèm lý do; kể cả khách từ chối **toàn bộ** thùng | → `Delivered`, → `Delivered with Exceptions` (giao lại thành công / thành công một phần, hoặc sửa tay), → `Returned` | Quản lý kho |
| `Returned` | Kiện đã hoàn về kho; thùng nhập lại qua phiếu Hàng hoàn ([03](../03-receipt/README.md)) vào khu `QUARANTINE`. *(✅ 2026-12-01)* Không do lỗi hãng mà Sale quyết **giao lại**: hàng đi bằng **shipment mới** của cùng đơn, cùng đợt; shipment này giữ `Returned` ([17](../../ecommerce/17-order-management/README.md) §4.15) | *(cuối)* | Quản lý kho |
| `Cancelled` | Huỷ trước khi bàn giao, có lý do (ví dụ mọi thùng của shipment hư hỏng phải loại); thùng vào hàng chờ cất lại ([07](../07-picking/README.md) §4.5); thùng hư hỏng được cất vào khu `QUARANTINE` như ở [08](../08-packing/README.md). **Mọi thùng của shipment bị huỷ đều bị loại khỏi đơn và nhãn vận chuyển của chúng bị vô hiệu** (thùng tốt: lý do huỷ shipment; thùng hỏng: lý do hư hỏng); thùng tốt **không giữ nhãn và không in lại** — nhân viên **bóc nhãn vận chuyển khi cất lại**; thùng thay thế là dòng lấy hàng mới, có mã nhãn mới `C<n+1>`; nhãn cũ vô hiệu (Thử quét báo "Thùng đã loại") *(✅ Đã chốt 02/12/2026 — mục 6)*. Huỷ đơn trước khi xếp xe cũng đi đường này ([08](../08-packing/README.md) BR-04). Quản lý kho huỷ shipment thì đơn đi theo đường **thiếu hàng** *(✅ Đã chốt 2026-11-19)*: (1) đơn → `On Hold`, lý do `INVENTORY` (thiếu hàng); (2) Quản lý kho phân bổ lại thùng khác ([07](../07-picking/README.md) §4.4); (3) task có thêm dòng lấy bổ sung ([07](../07-picking/README.md) §4.3 bước 7); (4) phần kiểm thùng được **mở lại** cho các thùng thay thế của đơn (dù phiên đang `Completed` hay `In Progress` — ngoại lệ của [07](../07-picking/README.md) §4.3 bước 7), thùng mới được kiểm ([08](../08-packing/README.md)); (5) gỡ treo, đơn về `Packed`. Quản lý kho **đánh dấu thùng hư hỏng** → khu `QUARANTINE`, thùng tốt → hàng chờ cất lại | *(cuối)* | Quản lý kho |

```mermaid
stateDiagram-v2
    [*] --> ReadyToDispatch: Đã kiểm thùng
    ReadyToDispatch --> HandedOver: In bộ chứng từ + có mã vận đơn + xác nhận bàn giao
    ReadyToDispatch --> Cancelled: Huỷ trước bàn giao
    HandedOver --> Delivered: Quản lý kho ghi giao thành công (kèm POD, 1–5 file)
    HandedOver --> DeliveredWithExceptions: Quản lý kho ghi đã giao có ngoại lệ, từng thùng nhận / từ chối / thiếu (kèm POD)
    HandedOver --> DeliveryFailed: Quản lý kho ghi giao thất bại (kể cả khách từ chối toàn bộ)
    DeliveryFailed --> Delivered: Giao lại thành công (kèm POD) / sửa tay (kèm 1–5 file)
    DeliveryFailed --> DeliveredWithExceptions: Giao lại thành công một phần / sửa tay
    Delivered --> DeliveryFailed: Quản lý kho sửa tay (hãng báo sai, có lý do, kèm 1–5 file)
    Delivered --> DeliveredWithExceptions: Quản lý kho sửa tay (kèm 1–5 file)
    DeliveredWithExceptions --> Delivered: Quản lý kho sửa tay (kèm 1–5 file)
    DeliveredWithExceptions --> DeliveryFailed: Quản lý kho sửa tay (kèm 1–5 file)
    DeliveryFailed --> Returned: Hàng hoàn về kho
    Delivered --> [*]
    DeliveredWithExceptions --> [*]
    Returned --> [*]
    Cancelled --> [*]
    note right of Returned
        Hàng hoàn không do lỗi bên vận chuyển, Sale quyết giao lại
        thì hàng đi bằng shipment mới của cùng đơn, cùng đợt
    end note
```

### 5.2. Chuyến bàn giao (Load)

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Planned` | Một xe của kế hoạch đã chốt; đã có **mã chuyến nội bộ**; chưa đặt xe | → `Vehicle Booked`, → `Cancelled` (theo kế hoạch; hoặc **bỏ xe khỏi kế hoạch** khi mọi xe khác đã rời kho — BR-14) | Hệ thống (khi chốt kế hoạch) |
| `Vehicle Booked` | Đã đặt xe với bên vận chuyển (ngoài hệ thống), đã gửi họ mã chuyến; giá đã thoả thuận; **mã vận đơn do hệ thống sinh lúc đặt xe**; biển số, tài xế điền dần (tay / file — §4.4). **In bộ chứng từ** và **gỡ lô khỏi xe** (BR-40) làm ở trạng thái này, không đổi trạng thái | → `Dispatched` (in bộ chứng từ + tick đủ + xác nhận bàn giao, có mã vận đơn), → `Planned` (huỷ đặt xe, có lý do), → `Cancelled` (theo kế hoạch) | Dispatch Staff |
| `Loading` | *(✅ 04/12/2026: không còn bước "Bắt đầu xếp xe" nên không chuyến mới nào vào trạng thái này; giữ cho dữ liệu cũ và chuyến đang xếp lúc triển khai.)* | → `Dispatched` (in bộ chứng từ + tick đủ + xác nhận bàn giao) | Dispatch Staff |
| `Dispatched` | Đã xác nhận bàn giao, xe rời kho; sau đó nhận mốc hành trình & kết quả giao của các shipment (không đổi trạng thái chuyến) | *(cuối)* | Dispatch Staff |
| `Cancelled` | Huỷ, có lý do; shipment & kiện trở lại khu `DISPATCH`. *(04/12/2026: bỏ "khoá tới khi quét dỡ" — không còn huỷ có kiểm soát)* | *(cuối)* | Theo kế hoạch (Dispatch Staff / Quản lý kho); Quản lý kho / System Admin (bỏ xe `Planned` khỏi kế hoạch) |

```mermaid
stateDiagram-v2
    state "Vehicle Booked" as VehicleBooked

    [*] --> Planned: Chốt kế hoạch (mỗi xe một chuyến, sinh mã chuyến)
    Planned --> VehicleBooked: Ghi nhận đặt xe (giá, sinh mã vận đơn, gửi mã chuyến)
    VehicleBooked --> Planned: Huỷ đặt xe
    VehicleBooked --> Dispatched: In bộ chứng từ + tick đủ + Xác nhận bàn giao
    VehicleBooked --> VehicleBooked: Gỡ lô khỏi xe (tính lại sơ đồ xe, in lại bộ chứng từ)
    Planned --> Cancelled: Theo kế hoạch / bỏ xe khỏi kế hoạch
    VehicleBooked --> Cancelled: Theo kế hoạch
    Dispatched --> [*]
    Cancelled --> [*]
```

**Bỏ xe khỏi kế hoạch** áp dụng cho xe còn `Planned` (chưa đặt xe) khi mọi xe khác đã rời kho: chuyến `Cancelled`, kế hoạch `Dispatched`, kiện chờ kế hoạch mới (BR-14) *(Quyết định 02/11/2026)*. *(✅ 04/12/2026)* Không còn **huỷ có kiểm soát** và chuyến `Planned` sinh lại từ huỷ có kiểm soát; xe đã đặt không đi được thì **huỷ đặt xe** (về `Planned`) hoặc **gỡ lô khỏi xe** (BR-40).

*(Quyết định 02/12/2026)* `Planned` → `Vehicle Booked` (và đặt lại khi đã `Vehicle Booked`) cần **giá đã thoả thuận** (BR-32) và sinh **mã vận đơn** (§4.4); không còn kiểm ngân sách chuyến hay duyệt vượt ngân sách, không còn chuyển `Loading` → `Planned` do bên vận chuyển huỷ đơn qua API. *(✅ 04/12/2026)* `Vehicle Booked` → `Dispatched` cần **bộ chứng từ đã in cho nội dung hiện tại và tick đủ** (BR-18).

### 5.3. Kế hoạch chuyến xe (Load Plan)

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Draft` | Đang chọn kiện, loại xe, chế độ chọn xe | → `Planned`, → `Cancelled` | Dispatch Staff |
| `Planned` | Đã có phương án xếp; xem 3D, chỉnh tay & tính lại từng xe; xác nhận để lại kiện không xếp được | → `Planned` (chỉnh tay, lưu bản tính thử — kể cả đổi kiện / loại xe / chế độ), → `Draft` (đổi kiện / loại xe / chế độ khi kế hoạch chưa có xe), → `Confirmed`, → `Cancelled` | Dispatch Staff / Load Planner |
| `Confirmed` | Đã chốt; khoá danh sách kiện & sơ đồ; mỗi xe một chuyến bàn giao | → `Dispatched` (mọi xe bàn giao & rời kho, hoặc **bỏ xe** `Planned` còn lại khỏi kế hoạch), → `Planned` (mở lại, có lý do, khi chưa xe nào bàn giao), → `Cancelled` (có lý do, khi chưa xe nào bàn giao) | Dispatch Staff; bỏ xe: Quản lý kho, System Admin |
| `Dispatched` | Mọi xe đã xác nhận bàn giao & rời kho (xe `Planned` không có xe thay thì đã bị bỏ khỏi kế hoạch) | *(cuối)* | Hệ thống |
| `Cancelled` | Huỷ; kiện trở lại khu `DISPATCH` chờ kế hoạch khác | *(cuối)* | Dispatch Staff / Quản lý kho / System Admin |

**Kiện được trả khỏi kế hoạch vì:**

| Lý do | Ý nghĩa |
|-------|---------|
| `INPUTS_CHANGED` | Đổi danh sách kiện / loại xe / chế độ |
| `LEFT_BEHIND` | Kiện không xếp được, đã xác nhận để lại |
| `PLAN_CANCELLED` | Kế hoạch bị huỷ |
| `VEHICLE_DROPPED` | Xe `Planned` bị bỏ khỏi kế hoạch khi các xe khác đã rời kho *(Quyết định 02/11/2026)* |
| `REMOVED_FROM_VEHICLE` | Lô bị gỡ khỏi xe đã đặt qua **"Gỡ lô khỏi xe"** (thùng hư hỏng, đơn đang treo, đơn chưa thu đợt…); trả về khu `DISPATCH` chờ kế hoạch khác *(✅ Đã chốt 2026-11-05; từ 04/12/2026 qua "Gỡ lô khỏi xe", BR-40 — không còn qua huỷ có kiểm soát)* |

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

*(✅ 2026-12-01)* Kế hoạch chụp **công tắc ghép đơn** lúc tạo; giá trị đó giữ suốt đời kế hoạch, kể cả khi mở lại hay sửa danh sách kiện (BR-34).

### 5.4. ~~Yêu cầu duyệt vượt ngân sách chuyến~~

*(Bỏ — Quyết định 02/12/2026: không còn ngân sách chuyến, ngưỡng và yêu cầu duyệt vượt ngân sách; giá đặt xe chỉ lưu theo chuyến — BR-32.)*


---

## 6. Ràng buộc nghiệp vụ (Business Rules) & Edge case

### Business rules

- **BR-01:** Chỉ bàn giao / đưa vào kế hoạch chuyến xe các thùng **đã kiểm & dán nhãn giao hàng** ([08](../08-packing/README.md)) thuộc shipment `Ready to Dispatch`, có khối lượng và kích thước theo quy cách thùng, **mã nhãn vận chuyển bản mới nhất đã in** (không còn quét — *04/12/2026*).
- **BR-02:** **Nguồn kết quả giao** *(cập nhật 02/12/2026 — bỏ webhook, gọi API bên vận chuyển và nhập file)*.
  - `Delivered` / `Delivered with Exceptions` *(✅ 10/12/2026)* / `Delivery Failed` / `Returned` do **Quản lý kho** của kho xuất **ghi tay** từng shipment khi bên vận chuyển báo lại, và **sửa tay kèm lý do** khi bên vận chuyển báo sai (§4.3).
  - *(✅ 10/12/2026 — GN-7)* Căn cứ ghi là **biên bản giao nhận đã ký** (POD): `Delivered` và `Delivered with Exceptions` chép **nội dung bảo lưu** của khách (nếu có); `Delivered with Exceptions` ghi thêm kết quả **từng thùng**. Khách không xác nhận nhận hàng trên cổng khách hàng.
  - Mỗi lần ghi lưu người, thời điểm; ghi lại cùng trạng thái không đổi gì.
  - Hệ thống **không gọi API** của bên vận chuyển (đặt xe, huỷ đơn, ước tính giá, hỏi trạng thái) và **không nhận webhook**; không nhập kết quả giao từ file.
- **BR-03:** Đơn chỉ chuyển `Shipped` khi **tất cả kiện** của đơn (mọi đợt giao) đã `Handed Over`. Còn phần chưa giao thì đơn ở `Partially Fulfilled`; điều này xảy ra khi đơn có **lịch giao nhiều đợt** ([14](../../ecommerce/14-cart-and-order/README.md) BR-23), hoặc khi đơn được Sale cho phép giao một phần.
- **BR-04:** **Chặn bàn giao theo hợp đồng.** Shipment của đơn chỉ được bàn giao khi:
  - **đợt thanh toán mốc `BEFORE_DELIVERY`** áp cho shipment đã `Paid` ([15](../../ecommerce/15-payment/README.md)): đợt **không gắn đợt giao** áp cho mọi shipment của đơn; đợt **gắn đợt giao *k*** chỉ áp cho shipment của đợt *k*. Đợt `Partially Paid` vẫn bị chặn. *(✅ 2026-12-05 — [open-questions D147](../../open-questions/README.md))* Ngoại lệ: đợt giao *k* Sale **cho phép giao trước khi trả** (bắt buộc lý do) — các đợt gắn đợt giao *k* không chặn shipment của đợt *k*; đợt không gắn đợt giao vẫn chặn; bàn giao không theo đợt giao không dùng lần cho phép. Các đợt thanh toán vẫn là nợ ([15](../../ecommerce/15-payment/README.md) §4.14, BR-32). Đợt `AFTER_DELIVERY` không chặn bàn giao. Hệ thống **không thu tiền khi giao** (không có thu hộ). *(Đã chốt 2026-11-04.)* *(Quyết định 02/12/2026 (tối): giữ nguyên chặn bàn giao khi đợt trả trước chưa thu — không chuyển thành cảnh báo. Lý do chặn hiện kèm liên kết tới màn hình đợt thanh toán của đơn, hiện cho người có quyền xem đợt thanh toán.)*

  **Ngày bắt đầu cửa sổ giao không phải điều kiện bàn giao** ([17](../../ecommerce/17-order-management/README.md) BR-29) *(Quyết định 02/12/2026 (tối); trước đó từng chặn ở bước xác nhận bàn giao)*: shipment của đợt giao chưa tới cửa sổ giao vẫn bàn giao được, hệ thống **không chặn và không cảnh báo**. Khách đồng ý nhận sớm thì Sale dời cửa sổ giao ([17](../../ecommerce/17-order-management/README.md) BR-28).

  > ✅ Đã chốt 2026-11-05, cập nhật 2026-11-07: với đơn giao nhiều lần, đợt `BEFORE_DELIVERY` **không gắn đợt giao** phải thu trước **lần bàn giao đầu tiên**; từ 2026-11-07 đợt **gắn được với một đợt giao** và chỉ chặn đợt đó (trước đây là phạm vi sau). Xem [open-questions D23, D37](../../open-questions/README.md).
- **BR-05:** Trạng thái đơn phía khách hàng phản ánh trạng thái shipment. Nhiều kiện → hiển thị trạng thái tổng hợp (ví dụ "giao một phần"). Khách xem, theo từng xe, chỉ **biển số, mã vận đơn và mốc hành trình** (Quản lý kho ghi — §4.5) *(✅ 04/12/2026)*; không xem file vận đơn / POD.
- **BR-06:** Hàng hoàn (RTO) nhập lại kho **chỉ qua [03](../03-receipt/README.md) phiếu loại Hàng hoàn** (không cộng thẳng tồn): chỉ nhận thùng thuộc shipment, nhập thẳng vào khu `QUARANTINE`; Quản lý kho quyết định gỡ cách ly hoặc ghi giảm có duyệt ([20](../20-inventory-control/README.md)). Hàng hoàn không do lỗi bên vận chuyển thì phiếu **chỉ nhập hàng**, không động tới tiền (BR-31).
- **BR-07:** **Phí thu khách và cước trả bên vận chuyển là hai khoản riêng, đối soát riêng** *(✅ Đã chốt 2026-11-05; chốt lại 2026-12-01; cập nhật 02/12/2026)*. **09 không tính phí thu của khách**: phí đó là **dòng phí vận chuyển** trên báo giá / đơn / hợp đồng ([14](../../ecommerce/14-cart-and-order/README.md) BR-20), thu theo các đợt thanh toán ([15](../../ecommerce/15-payment/README.md)). Cước trả bên vận chuyển là **giá đã thoả thuận** kho nhập khi đặt xe (BR-32), đối soát với bên vận chuyển ngoài hệ thống; khách không trả thêm khi cước cao hơn (phí trọn gói — [14](../../ecommerce/14-cart-and-order/README.md) BR-36). ~~Báo cáo lãi lỗ vận chuyển~~ *(bỏ — Quyết định 02/12/2026; giá đặt xe vẫn xem ở trang chuyến và trang đơn)*. **Không làm** báo cáo lợi nhuận đơn hàng (hệ thống không có giá vốn: đơn giá gia công đã bỏ, tồn kho không định giá) và **không có** bước kiểm giá trước ngày giao.

**Giao nguyên chuyến & Load Planning:**

- **BR-08:** **Mọi đơn giao bằng giao nguyên chuyến** ([17](../../ecommerce/17-order-management/README.md) BR-16); mọi shipment rời kho phải đi qua **kế hoạch chuyến xe** và một chuyến bàn giao sinh từ kế hoạch. Không có hình thức gửi kiện qua hãng *(✅ Đã chốt 2026-11-05)*.
- **BR-09:** Chỉ đưa vào kế hoạch **nguyên shipment** có đủ kích thước & khối lượng. Một kiện chỉ thuộc **tối đa một** kế hoạch chuyến xe chưa `Cancelled`. Một kế hoạch chỉ chứa shipment thuộc một kho; một kế hoạch / một xe chở được nhiều đơn — *(✅ Chốt lại 2026-12-01)* khi **công tắc ghép đơn tắt** (mặc định) thì chỉ nhiều đơn của **cùng một khách tới cùng một địa chỉ giao**; đơn của khách hoặc địa chỉ khác chỉ chung kế hoạch khi công tắc bật (BR-34).
- **BR-10:** Quy tắc xếp bắt buộc (ràng buộc cứng):
  - Kiện phải được đỡ **ít nhất 98% mặt đáy**; không lơ lửng, không chìa ra ngoài lòng thùng.
  - Tổng khối lượng các kiện trên một xe **không vượt tải trọng** của xe.
  - Kiện có cờ cho phép xoay được xoay theo **6 hướng**; kiện không cho phép xoay giữ nguyên hướng đặt.
  - **Chừa các góc gia cố** trên trần thùng.
  - Kiện chỉ đặt **vuông góc với các cạnh thùng**.
- **BR-11:** Chỉnh tay trên mô hình 3D vẫn phải thoả BR-10; vị trí vi phạm bị từ chối. Sau khi chỉnh, hệ thống tính lại xe bị chỉnh.
- **BR-12:** Số xe của một loại trong phương án **không vượt số chiếc sẵn có** của loại đó. Loại xe `Inactive` không được đề xuất cho kế hoạch mới.
- **BR-13:** Kế hoạch chỉ được `Confirmed` khi:
  - mọi kiện đã có vị trí, hoặc kiện không xếp được đã được xác nhận để lại;
  - không xe nào đang chờ tính lại.

  Không được để lại phần của đơn không cho giao một phần.
- **BR-14:** **Khoá kế hoạch từ khi xe đầu tiên bàn giao** *(✅ 04/12/2026 — thay "khoá từ khi bắt đầu xếp" và toàn bộ huỷ có kiểm soát; quyết định gốc 29/10 và 02/11/2026)*. Sau `Confirmed`, danh sách kiện và sơ đồ xếp bị khoá. **Chưa xe nào bàn giao:** mở lại về `Planned` (kèm lý do) hoặc huỷ kế hoạch; mở lại / huỷ làm huỷ các chuyến của kế hoạch, kể cả chuyến đã đặt xe, đã in bộ chứng từ. **Từ khi có một xe đã `Dispatched`** (xe đã rời kho): **không mở lại, không huỷ cả kế hoạch**; xe còn lại không đi được thì **huỷ đặt xe** rồi đặt xe khác, hoặc **gỡ lô khỏi xe** (BR-40), hoặc **bỏ xe khỏi kế hoạch** (dưới đây).
  - **Bỏ:** huỷ có kiểm soát (cả kế hoạch hay một xe), quét dỡ kiện, "xác nhận không quét", chuyến `Planned` sinh lại từ huỷ có kiểm soát, mã lý do `XE_HONG` / `SAI_XE` / `KIEN_KHONG_VUA` / `KHAC` của huỷ có kiểm soát. Dữ liệu cũ (chuyến đã huỷ có kiểm soát, lý do `REMOVED_FROM_VEHICLE`) giữ trong lịch sử.
  - **"Bỏ xe khỏi kế hoạch"** *(Quyết định 02/11/2026 — giữ)* — dùng khi các xe khác đã rời kho và không có xe thay cho xe này:
    - Quyền riêng (mặc định gán **Quản lý kho** và **System Admin** — [00 §2.3](../../00-system-overview/README.md)); bắt buộc **mã lý do và ghi chú**. *(04/12/2026: quyền này chỉ còn bảo vệ "bỏ xe khỏi kế hoạch".)*
    - Chỉ cho xe `Planned` của kế hoạch `Confirmed`, khi **mọi xe còn lại đã `Dispatched`** (ít nhất một xe). Xe đã đặt (`Vehicle Booked`) phải **huỷ đặt xe trước**.
    - Kết quả: chuyến của xe đó `Cancelled` kèm mã + ghi chú, xe bị gỡ khỏi kế hoạch, kế hoạch chuyển `Dispatched`; kiện của xe đó được trả khỏi kế hoạch với lý do `VEHICLE_DROPPED` và chờ lập kế hoạch mới.
    - Bị từ chối nếu một kiện khác của cùng shipment đã rời kho trên xe đã `Dispatched`; với đơn không cho giao một phần, bị từ chối nếu shipment khác của đơn đó đã rời kho.
- **BR-15:** Mỗi xe của kế hoạch là **một chuyến bàn giao** có biên bản riêng. Kế hoạch chỉ `Dispatched` khi **mọi xe** đã xác nhận bàn giao & rời kho.

**Chuyến bàn giao:**

- **BR-16:** Một chuyến thuộc **một kho** và **không gắn với hãng nào** *(✅ 04/12/2026 — thay "một chuyến một hãng (`Active`, chọn khi ghi nhận đặt xe)" và "đổi hãng chỉ bằng huỷ đặt xe")*. Kiện của xe / kho khác: **Thử quét** báo "Kiện xe khác ({mã chuyến})" (không ghi gì). Đổi xe hoặc đổi bên vận chuyển chỉ bằng huỷ đặt xe rồi đặt lại, khi chuyến chưa bàn giao.
- **BR-17:** **Kiện là thùng LPN; không quét** *(✅ 04/12/2026 — thay LC-XEPXE: xếp xe không còn quét mã nhãn)*. Mỗi thùng có mã nhãn vận chuyển (`<mã đơn>-C<n>-V<v>`); bàn giao **không bắt quét kiện**; **Thử quét** chỉ báo thông tin, không ghi gì. Nhãn cũ vô hiệu ([08](../08-packing/README.md) BR-08). Kích thước, khối lượng và cờ cho phép xoay dùng cho bàn giao và Load Planning lấy từ quy cách thùng của SKU ([01](../01-product-creation/README.md), [08](../08-packing/README.md) BR-07); kho không đo lại.
- **BR-18:** **Xác nhận bàn giao là tất cả hoặc không** *(✅ 04/12/2026 — thay điều kiện quét đủ / đã ký)*:
  - **bộ chứng từ bàn giao đã in cho nội dung hiện tại** của chuyến (BR-37) và **đã tick đủ các chứng từ của lần in đó**;
  - chuyến phải **có mã vận đơn** (BR-23), **tên tài xế** (nhập tay, không tự điền) và **biển số**;
  - **không còn thùng "Cần in lại nhãn"** trên xe ([08](../08-packing/README.md) BR-08);
  - mọi shipment phải được đơn cho phép đi: đợt `BEFORE_DELIVERY` áp cho shipment đã thu (BR-04), không đang treo, không thiếu phần khi đơn không cho giao một phần (đủ phần còn lại trong kế hoạch). Ngày bắt đầu cửa sổ giao không phải điều kiện (BR-04).
  - Không còn: quét đủ kiện, xác nhận đã ký, người đại diện hãng, "Người ký là tài xế", mã biên bản.
- **BR-19:** Chuyến chỉ thay đổi qua kế hoạch (chốt, mở lại, huỷ), ghi nhận / huỷ đặt xe, **gỡ lô khỏi xe** (BR-40) hoặc bỏ xe khỏi kế hoạch (BR-14). Không có huỷ chuyến riêng lẻ ngoài các đường này.
- **BR-20:** Ước tính tải **chỉ để tham khảo**; không chốt kế hoạch, không chặn kiểm thùng. *(✅ 2026-11-29)* Không bước nào của đơn chờ hay kiểm ước tính (BR-30).

**Mã vận đơn, thông tin xe & mốc hành trình** *(✅ Đã chốt 2026-11-05; cập nhật 02/12/2026 — bỏ kết nối hãng và webhook; ✅ 04/12/2026 — bỏ danh mục hãng, mã vận đơn hệ thống sinh)*:

- **BR-21:** *(Bỏ — Quyết định 02/12/2026: không còn cấu hình kết nối hãng; danh mục hãng chỉ còn mã, tên, người liên hệ, điện thoại, trạng thái — §4.1.)*
- **BR-22:** Mỗi chuyến có **mã chuyến nội bộ** duy nhất, sinh khi tạo chuyến, in trên phiếu đặt xe và gửi bên vận chuyển khi đặt xe. *(Bỏ phần ghép sự kiện webhook theo mã chuyến — Quyết định 02/12/2026.)*
- **BR-23:** **Bắt buộc có mã vận đơn trước khi xác nhận bàn giao**, nhưng mã **do hệ thống sinh khi ghi nhận đặt xe** (§4.4) *(✅ 04/12/2026 — thay "mã vận đơn nhập tay / từ file, không trùng với chuyến khác của cùng hãng")*. Mỗi chuyến một mã, dạng `<mã công ty>-<mã kho>-<YYMMDD>-<số thứ tự 3 chữ số>-<chữ số kiểm tra>`, ví dụ `SFC-HN-261204-007-4` (mã công ty cấu hình được, mặc định `SFC`; số thứ tự đếm theo kho trong ngày; chữ số kiểm tra Luhn), **duy nhất toàn hệ thống**, **không nhập tay, không sửa**, in kèm **mã vạch** trên biên bản bàn giao vận chuyển; mã được quét / gõ vào hệ thống thì kiểm chữ số kiểm tra. Chuyến cũ giữ mã đã có.
- **BR-24:** *(Bỏ — ✅ 04/12/2026: mã vận đơn không sửa được, kể cả Quản lý kho; không còn lịch sử sửa mã cho chuyến mới. Lịch sử sửa đã ghi của chuyến cũ giữ nguyên.)*
- **BR-25:** **Nhập thông tin xe (biển số, tài xế) từ file** *(✅ 04/12/2026 — thay "nhập mã vận đơn từ file"; ⚠️ NC-11)* chỉ theo file mẫu của hệ thống; kiểm từng dòng trước khi áp dụng (§4.4); chỉ **áp dụng các dòng hợp lệ** (⚠️ giả định); dòng ghi đè biển số / tài xế đã có phải được báo trước ở bước xem trước. File đã nhập lưu làm file vận đơn của các chuyến được áp dụng.
- **BR-26:** *(Bỏ — Quyết định 02/12/2026: không còn áp sự kiện webhook; kết quả giao do Quản lý kho ghi từng shipment — BR-02.)*
- **BR-27:** *(Bỏ — Quyết định 02/12/2026: không còn sự kiện hãng, nhật ký sự kiện và danh sách lỗi.)*
- **BR-28:** **File vận đơn** ~~và **POD**~~ là tuỳ chọn ~~(⚠️ giả định với POD — §4.3)~~; thiếu không chặn bàn giao ~~/ ghi nhận giao thành công~~. **POD bắt buộc** *(✅ Chốt lại 2026-12-04 — thay giả định E16 "POD tuỳ chọn")*: ghi nhận `Delivered` phải kèm **1–5 file, PDF hoặc ảnh**; mọi lần **sửa tay kết quả giao** (cả hai chiều) cũng phải kèm 1–5 file chứng cứ, kể cả khi shipment đã có POD (§4.3 bước 2, 5). Ghi giao thất bại lần đầu và ghi hoàn hàng về kho **không** bắt buộc file. Backend từ chối khi thiếu file; cơ sở dữ liệu kiểm ở mỗi lần chuyển trạng thái mới; shipment đã `Delivered` trước 2026-12-04 mà không có POD giữ nguyên. Khách không xem file vận đơn / POD / file chứng cứ sửa kết quả.
- **BR-29:** *(Bỏ — Quyết định 02/12/2026: không còn đặt xe qua API hãng, kể cả gửi toạ độ cho hãng.)*
- **BR-35:** *(Bỏ — Quyết định 02/12/2026: không còn giá tham khảo của hãng khi đặt xe.)*

**Ước tính tải** *(✅ Đã chốt 2026-11-29)*:

- **BR-30:** **Ai ước tính, ước tính cho gì, hết hiệu lực khi nào.** Ước tính tải theo đơn chỉ do **Quản lý kho của kho xuất** của đơn lập (theo phạm vi kho được gán — [00 §2.5.3](../../00-system-overview/README.md)), cho **cả đơn** hoặc **một đợt giao**; "ước tính thử" từ file Excel cũng chỉ Quản lý kho dùng. Sale không ước tính và không xem ước tính tải (Sale vẫn chọn kho xuất — [17](../../ecommerce/17-order-management/README.md) BR-22). Ước tính gắn với **kho xuất lúc ước tính**: Sale đổi kho xuất thì ước tính đó **hết hiệu lực** và phải ước tính lại ([17](../../ecommerce/17-order-management/README.md) BR-35). Ước tính ngân sách vận chuyển trên báo giá không phải ước tính tải (§4.0 bước 7).

  > Ghi chú tài liệu (2026-12-02): khi đưa `main` vào `develop`, quy tắc giá tham khảo khi đặt xe qua API (PR #72) đổi số thành **BR-35** (nay bỏ); BR-30 giữ nghĩa "ai ước tính tải" ([open-questions E27](../../open-questions/README.md)).

**Hàng hoàn theo lỗi** *(✅ Chốt lại 2026-12-01 — [open-questions D58](../../open-questions/README.md))*:

- **BR-31:** **Luật sau khi hàng hoàn về theo lý do thất bại** (§4.3 bước 3–4). **Lỗi do bên vận chuyển** (`LOST`, `DAMAGED`): luật cũ (đơn `Returned`, hoàn tiền; gửi lại bằng đơn mới). **Mọi lý do khác** — `CUSTOMER_ABSENT`, `REFUSED`, `WRONG_ADDRESS`, `OTHER` và không có lý do: bên vận chuyển báo hoàn hàng → **đợt sau của đơn không release**; phiếu nhập hàng hoàn chỉ nhập hàng, xác nhận phiếu → đơn treo `DELIVERY_FAILED`; Sale ghi nguyên nhân thực tế và quyết định giao lại riêng / giao kèm đợt sau (bắt buộc nhập phí giao lại, 0 được) hoặc chấm dứt ([17](../../ecommerce/17-order-management/README.md) §4.15, BR-38). Hàng giao lại đi bằng **shipment mới** của cùng đơn, cùng đợt, qua đủ các bước và điều kiện bàn giao như mọi shipment, chỉ sau khi kho xác nhận phiếu nhập hàng hoàn; **giao kèm đợt sau** (chỉ khi đợt đó release được ngay và xuất từ kho đang giữ hàng hoàn) thì đợt đó và mọi shipment hàng hoàn đi kèm **release cùng lúc**; hàng hoàn đi trong kế hoạch xếp xe của đợt, trên **một xe chở đợt đó** (đợt dùng được nhiều xe) — kế hoạch sai bị từ chối, bàn giao kiểm lại; đi riêng chỉ khi Sale cho giao một phần *(chốt lại 2026-12-01, vòng 2 theo backend)*; **giao lại riêng** thì đợt sau không release tới khi chuyến giao lại bàn giao, và chuyến giao lại không release khi một đợt đang release chưa bàn giao; không giao lại một phần. Đợt chỉ tính đã giao khi shipment chở hàng hoàn `Delivered`. Chấm dứt chỉ huỷ việc mà hàng chưa rời kho; thùng đã rời kho trong một shipment không được cất lại. Shipment cũ giữ `Returned`. 09 **không tính** phí giao lại (BR-07); hệ thống không gợi ý phí giao lại, chuyến giao lại đặt một xe mới với giá đã thoả thuận (BR-32) *(Quyết định 02/12/2026)*. *Trạng thái triển khai: backend đã làm (PR #540, #541 của repo backend, đã merge vào develop ngày 01/12/2026).*

**Giá đặt xe & ghép đơn** *(✅ Đã chốt 2026-12-01 — [open-questions D61, D62](../../open-questions/README.md); cập nhật 02/12/2026 — bỏ ngân sách chuyến và duyệt vượt)*:

- **BR-32:** **Lưu giá đặt xe** *(cập nhật 02/12/2026 — thay "lưu giá đặt xe và ngân sách chuyến")*. Mỗi lần ghi nhận đặt xe (kể cả đặt lại khi chuyến đã `Vehicle Booked` — thay giá cũ), Dispatch Staff / Quản lý kho **bắt buộc nhập giá đã thoả thuận với bên vận chuyển, chưa VAT**; hệ thống lưu giá, người nhập và thời điểm theo chuyến. Giá hiện ở **trang chuyến** và **trang đơn** (theo từng xe chở đơn, chỉ nhân viên xem). Không so với ngân sách nào, không cần duyệt; hệ thống không lấy giá từ bên vận chuyển. Huỷ đặt xe thì giá bị xoá khỏi chuyến, vẫn lưu trong lịch sử.
- **BR-33:** *(Bỏ — Quyết định 02/12/2026: không còn duyệt giá đặt xe vượt ngân sách chuyến, không còn ngưỡng duyệt.)*
- **BR-34:** **Công tắc "cho ghép đơn trên xe".** Cấu hình chung, **System Admin** bật / tắt (có nhật ký: trước, sau, người, thời điểm, ghi chú), **mặc định tắt**; người lập kế hoạch và Quản lý kinh doanh xem được giá trị. **Tắt**: một kế hoạch chuyến xe chỉ gồm hàng của **một khách tới một địa chỉ giao** — "cùng địa chỉ" là cùng khách, cùng phường / xã, tỉnh / thành và cùng dòng địa chỉ (bỏ qua khác biệt khoảng trắng, chữ hoa / thường; không xét người nhận, điện thoại, toạ độ — ⚠️ [open-questions D71](../../open-questions/README.md)); nhiều đơn của cùng khách tới cùng địa chỉ vẫn đi chung được. **Bật**: chạy như trước (nhiều khách, nhiều điểm giao trên một xe). Mỗi kế hoạch **chụp giá trị công tắc lúc lập** và giữ suốt đời kế hoạch; đổi công tắc chỉ áp cho **kế hoạch lập mới** (kế hoạch có trước khi có công tắc coi như bật). Quy tắc được **chặn ở hệ thống** khi tạo kế hoạch và khi sửa danh sách kiện, không chỉ ở màn hình; danh sách shipment chọn được cho một kế hoạch đã có shipment chỉ còn shipment cùng khách, cùng địa chỉ. Lý do: chủ dự án muốn chạy "một chuyến, một khách, một địa chỉ" nhưng giữ khả năng ghép để đổi nhanh nếu cần.

**Mốc hành trình** *(Quyết định 02/12/2026)*:

- **BR-36:** **Mốc hành trình do Quản lý kho ghi tay.** Chỉ người giữ quyền `fulfillment-tracking-milestones:UPDATE` (mặc định Quản lý kho, System Admin), trong phạm vi kho của chuyến, ghi mốc **đã lấy hàng** / **đang giao** **theo chuyến** cho chuyến đã `Dispatched`, kèm thời điểm bên vận chuyển báo — không trước lúc rời kho, không ở tương lai; mỗi loại mốc tối đa một lần mỗi chuyến; chỉ ghi thêm, không sửa / xoá; lưu người ghi, thời điểm ghi (§4.5). Mốc không đổi trạng thái shipment / đơn. "Đã giao" là kết quả giao của shipment, không phải mốc. Khách thấy mốc trên trang đơn theo từng xe (BR-05).

**Bộ chứng từ bàn giao, Phiếu xuất kho, biên bản, gỡ lô** *(✅ Đã chốt 04/12/2026 — [open-questions §J](../../open-questions/README.md))*:

- **BR-37:** **Bộ chứng từ bàn giao.** Một PDF theo thứ tự: **Phiếu xuất kho 02-VT** từng đơn trên xe (theo mã đơn) → **biên bản bàn giao** → **biên bản giao nhận** từng shipment có kiện trên xe này (theo mã đơn, mã shipment) → **sơ đồ xếp** của xe; **mỗi tờ một bản**. In khi chuyến `Vehicle Booked` và đã có tên tài xế, biển số, mã vận đơn; sau `Dispatched` vẫn in được **bản sao**; không in khi `Planned` / `Cancelled`. Mỗi lần in ghi người in, lúc in, danh sách chứng từ (chỉ ghi thêm). **In lại bắt buộc** khi **lô / kiện trên xe**, **địa chỉ giao** của một đơn, **tài xế**, **biển số** hoặc **mã vận đơn** đổi sau lần in; **in lại nhãn thùng không bắt buộc** in lại bộ. Chưa in, hoặc in cũ → không xác nhận bàn giao được (BR-18); màn hình ghi "Chưa in bộ chứng từ" / "Chuyến đã đổi — in lại". Chỉ làm trên web; mobile chỉ tick và xác nhận khi web đã in.
- **BR-38:** **Phiếu xuất kho 02-VT.** Mẫu 02-VT theo Thông tư 99/2025/TT-BTC, trình bày như phiếu 01-VT đã có của hệ thống. **Số** `<mã chuyến>/<mã đơn>`; **người nhận hàng** = tài xế; **bộ phận** = **"Xe <biển số>"** *(✅ 04/12/2026 — thay "hãng + biển số")*; **lý do xuất kho** "Xuất bán theo đơn hàng …, hợp đồng số …, đợt giao …"; **ngày** = ngày in; mỗi SKU của đơn trên xe một dòng (số thùng, số cái); **đơn giá, thành tiền để trống**. **Kế toán chưa có quyền** xem / in; **không hiện** ở chứng từ giao hàng của đơn cho Sale ([17](../../ecommerce/17-order-management/README.md)). Quyền in / xem theo quyền chuyến bàn giao, không thêm mã quyền mới.
- **BR-39:** **Biên bản bàn giao vận chuyển và Excel** *(✅ 04/12/2026)*. Tiêu đề **"BIÊN BẢN BÀN GIAO VẬN CHUYỂN"**; ô ký chỉ **Kho** và **Tài xế** (không còn ô đại diện hãng, không còn thông tin hãng); **mã vận đơn in kèm mã vạch**. Biên bản bàn giao của chuyến xuất **PDF và Excel** (kiện nhóm theo đơn; một sheet theo đơn, một sheet chi tiết kiện). **Chỉ biên bản bàn giao có Excel** — 02-VT, biên bản giao nhận và sơ đồ xếp chỉ PDF.
- **BR-40:** **Gỡ lô khỏi xe** *(XUAT5-GOLO)*. Chuyến `Vehicle Booked` của kế hoạch `Confirmed`, **trước khi bàn giao** (kể cả khi xe khác của kế hoạch đã đi): Dispatch Staff / Quản lý kho gỡ một hoặc vài lô khỏi xe, bắt buộc xác nhận, ghi chú tuỳ chọn. Kết quả: lô **rời xe và kế hoạch** (lý do `REMOVED_FROM_VEHICLE`), kiện về khu `DISPATCH` chờ kế hoạch khác; **chỉ xe đó được tính lại sơ đồ**; chuyến **giữ đặt xe và trạng thái**; **bộ chứng từ phải in lại** (BR-37). **Từ chối khi:** (a) lô có kiện trên xe khác của kế hoạch (409 `LOAD_REMOVAL_SPLITS_SHIPMENT`); (b) đơn **không cho giao một phần** mà phần còn lại của đơn vẫn trong kế hoạch → 409 `ORDER_PARTIAL_SHIPMENT_NOT_ALLOWED` (nêu đơn), nên phải gỡ **mọi lô của đơn đó trong kế hoạch** cùng một lần — nếu một lô của đơn nằm trên xe khác thì bị từ chối, trừ khi Sale cho phép giao một phần (giữ luật của huỷ có kiểm soát cũ); (c) gỡ hết lô của xe — dùng "Huỷ đặt xe" (rồi "Bỏ xe khỏi kế hoạch" nếu cần — BR-14, chỉ áp cho xe `Planned`); (d) sơ đồ tính lại không xếp đủ kiện còn lại. Chỉ làm trên web.

- **BR-41:** **Tính thử rồi mới lưu** *(✅ 04/12/2026 — XEP-THU)*. Với kế hoạch đã có xe, tính lại cả kế hoạch, tính lại một xe, đưa kiện từ khay vào xe và đổi lô / loại xe / chế độ chỉ cho **bản thử**; bố cục đang lưu (kể cả chỉnh tay) không đổi cho tới khi bấm "Lưu kết quả này". "Đổi loại xe / chế độ" đổi loại xe và chế độ của **cả kế hoạch** nên là bản thử của cả kế hoạch. Bản thử chỉ lưu được khi kế hoạch **chưa đổi** từ lúc tính thử và còn hạn (**30 phút**); nếu không, hệ thống từ chối và phải tính thử lại. Chỉ người tính thử lưu được bản đó; quyền như tính xếp xe. Lần tính đầu của kế hoạch chưa có xe lưu ngay. Chỉnh tay 3D lưu bằng "Lưu bố cục" (BR-11). Các nút tính giữ tên cũ; "Lưu kết quả này" là nút chính. Hệ thống không chặn các lời gọi lưu trực tiếp cũ.

- **BR-42:** **Form ghi nhận đặt xe không có hãng** *(✅ 04/12/2026 — NC-1, NC-1b)*. Ô nhập: **biển số, tên tài xế, điện thoại tài xế, giá đã thoả thuận chưa VAT (bắt buộc — BR-32), ghi chú**. Form **hiện chỉ đọc** loại xe, kích thước thùng xe (dài × rộng × cao, mm) và tải trọng của xe theo kế hoạch xếp xe; chỉ đổi bằng "Đổi loại xe / chế độ" trong kế hoạch (BR-41). Hệ thống không có danh mục hãng, không lưu hãng trên chuyến / shipment / đơn giao; quyền `fulfillment-carriers:*` và trang, menu, API danh mục hãng bị xoá (NC-3). Mã vận đơn do hệ thống sinh khi ghi nhận (BR-23).
- **BR-43:** **Lịch hẹn nhận hàng** *(✅ 10/12/2026 — GN-5)*.
  - Mỗi shipment phải có **lịch hẹn nhận hàng đã xác nhận với khách** trước khi chuyến chở nó được **ghi nhận đặt xe** (§4.2 bước 6); thiếu thì hệ thống từ chối ghi nhận đặt xe và nêu shipment thiếu lịch hẹn.
  - **Quản lý kinh doanh** ghi / sửa lịch hẹn: ngày, khung giờ, người nhận xác nhận (tên, điện thoại), kênh xác nhận (gọi / chat / email), ghi chú; lưu người ghi, thời điểm và lịch sử sửa.
  - ⚠️ Giả định: một lịch hẹn ghi **theo shipment**; ngày hẹn phải nằm trong cửa sổ giao của đợt, nếu ngoài cửa sổ thì phải dời cửa sổ giao trước ([17](../../ecommerce/17-order-management/README.md) BR-28); lịch hẹn sửa sau khi đã đặt xe thì báo Dispatch Staff / Quản lý kho của kho xuất. Xem [open-questions GN-10](../../open-questions/README.md).
  - Giao thất bại khi đã có lịch hẹn mà khách vắng mặt / từ chối nhận là **lỗi của khách** (căn cứ phí giao lại — chốt ở đợt 2).
- **BR-44:** **Chuyển rủi ro tại địa chỉ giao** *(✅ 10/12/2026 — GN-1; Luật Thương mại 2005 Điều 57)*. Rủi ro mất mát, hư hỏng của thùng hàng chuyển sang khách **khi người nhận của khách ký biên bản giao nhận tại địa chỉ giao**, cho các thùng ghi **nhận**. Trước thời điểm đó — trong kho, trên xe, thùng thiếu, thùng bị từ chối vì hư hỏng do vận chuyển — rủi ro thuộc **bên bán**: bên bán vẫn nợ khách phần hàng đó và tự đòi bồi thường bên vận chuyển **ngoài hệ thống**. In thành điều khoản trên hợp đồng mẫu ([14](../../ecommerce/14-cart-and-order/README.md) BR-50).
- **BR-45:** **Kiểm hàng khi nhận** *(✅ 10/12/2026 — GN-2; Luật Thương mại 2005 Điều 44)*. Người nhận đếm số thùng theo biên bản giao nhận và xem ngoại quan, không mở thùng; bất thường phải **ghi bảo lưu** lên biên bản, có chữ ký tài xế. Biên bản không ghi bảo lưu = khách đã nhận **đủ số thùng, nguyên vẹn bên ngoài**: khiếu nại sau đó về thiếu thùng hoặc thùng hư bên ngoài không được nhận. Lỗi **bên trong thùng** (in sai, lỗi sản xuất, thiếu cái) khiếu nại trong **thời hạn khiếu nại** của hợp đồng ([17](../../ecommerce/17-order-management/README.md) §4.10, BR-20).
- **BR-46:** **Đã giao, có ngoại lệ** *(✅ 10/12/2026 — GN-3)*. Shipment `Delivered with Exceptions` khi biên bản đã ký có ít nhất một thùng nhận và ít nhất một thùng từ chối hoặc thiếu; ghi trong một bước: kết quả từng thùng (`RECEIVED` / `REFUSED` kèm lý do / `MISSING`), nội dung bảo lưu, POD bắt buộc. Phần đã giao và hoá đơn tính theo số thùng nhận; thùng `REFUSED` nhập lại qua phiếu Hàng hoàn ([03](../03-receipt/README.md)), chỉ nhận đúng các thùng đó; phần từ chối / thiếu bên bán còn nợ khách, đợt giao chưa **Đã giao** (⚠️ xử lý chốt ở đợt 2 — GN-8).
- **BR-47:** **Không dung sai số lượng với khách** *(✅ 10/12/2026 — GN-4)*. Mỗi đợt giao phải giao **đúng số thùng** trên hợp đồng; hệ thống không có tỷ lệ cộng / trừ cho khách, hợp đồng không có ô dung sai số lượng ([14](../../ecommerce/14-cart-and-order/README.md)) và không tính tiền theo số lệch. Lệch số lượng chỉ là việc giữa công ty và đơn vị sản xuất khi nhận hàng vào kho: không nhận vượt số thùng của Đơn sản xuất ([03](../03-receipt/README.md) BR-02), thiếu thì đi luồng "Đơn thiếu N thùng" ([17](../../ecommerce/17-order-management/README.md) §4.14).

### Edge case

| Tình huống | Hướng xử lý |
|------------|-------------|
| Địa chỉ giao sai / vùng hãng không phục vụ | Phát hiện trước bàn giao: Sale treo đơn lý do `ADDRESS`, liên hệ khách đổi địa chỉ (chỉ tới khi xe đầu tiên chở hàng của đơn bàn giao; nhãn đã in thì in lại và **in lại bộ chứng từ** — [08](../08-packing/README.md) BR-04, BR-37; sau khi bàn giao thì bằng **phụ lục đổi địa chỉ** có bằng chứng khách đồng ý — [17](../../ecommerce/17-order-management/README.md) BR-34, *✅ 2026-11-29*) hoặc Dispatch Staff đổi hãng (huỷ đặt xe rồi đặt lại, khi chưa bàn giao). Hãng báo sau bàn giao → `Delivery Failed` lý do `WRONG_ADDRESS`. |
| Kiện thất lạc khi hãng vận chuyển | `Delivery Failed` lý do `LOST`; khiếu nại / bồi thường với hãng ngoài hệ thống; giao lại hàng mới theo chính sách (lỗi do hãng — luật cũ, BR-31) |
| Kiện hư hỏng khi giao | `Delivery Failed` lý do `DAMAGED`; hàng hoàn về → `Returned` (lỗi do hãng — luật cũ, BR-31). *(✅ 10/12/2026)* Chỉ **một số** thùng hư, khách nhận phần còn lại → `Delivered with Exceptions`, thùng hư ghi **từ chối — hư hỏng do vận chuyển** (BR-46); rủi ro của bên bán (BR-44) |
| *(✅ 10/12/2026)* Khách đếm thiếu thùng khi nhận | Khách ghi bảo lưu số thùng thiếu lên biên bản → `Delivered with Exceptions`, các thùng không có trên xe ghi **thiếu** (BR-46). Khách **không ghi** bảo lưu mà sau đó báo thiếu thùng → không nhận khiếu nại thiếu thùng (BR-45); thiếu **cái bên trong thùng** thì khiếu nại trong thời hạn ([17](../../ecommerce/17-order-management/README.md) §4.10) |
| *(✅ 10/12/2026)* Khách nhận nhưng ghi bảo lưu thùng móp nhẹ, không từ chối | `Delivered`, chép nội dung bảo lưu vào shipment (BR-02); là căn cứ nếu sau đó khách khiếu nại hàng bên trong thùng đó |
| *(✅ 10/12/2026)* Tới ngày đặt xe mà shipment chưa có lịch hẹn nhận hàng | Không ghi nhận đặt xe được (BR-43); Dispatch Staff báo Quản lý kinh doanh hẹn lịch với khách |
| *(✅ 10/12/2026)* Khách đổi lịch hẹn sau khi đã đặt xe | Quản lý kinh doanh sửa lịch hẹn; hệ thống báo Dispatch Staff / Quản lý kho của kho xuất để đặt lại hoặc huỷ đặt xe (§4.2 bước 6) — ⚠️ GN-10 |
| *(✅ 10/12/2026)* Xe tới nơi phải chờ lâu, khách chưa dỡ hàng được | **Ngoài phạm vi** (GN-6): hệ thống không quy định thời gian chờ, không tính phí chờ; kết quả cuối cùng vẫn ghi như thường (giao thành công / thất bại) |
| Hãng báo đã giao nhưng khách báo chưa nhận | Giữ đơn ở trạng thái tranh chấp; CSKH xác minh với hãng (ngoài hệ thống), đối chiếu POD ~~nếu có~~ *(✅ Chốt lại 2026-12-04: POD bắt buộc với shipment `Delivered` từ ngày này; shipment giao trước đó có thể không có POD)*; đơn không tự hoàn tất khi còn yêu cầu trả hàng mở. Hãng xác nhận báo sai → Quản lý kho sửa tay kết quả kèm lý do **và 1–5 file chứng cứ** (§4.3 bước 5) |
| Khách từ chối nhận / khách vắng, đóng cửa / sai địa chỉ / lý do khác / không có lý do *(✅ Chốt lại 2026-12-01 — D58)* | `Delivery Failed` lý do `REFUSED` / `CUSTOMER_ABSENT` / `WRONG_ADDRESS` / `OTHER` (hoặc không có) → hàng hoàn về → shipment `Returned`, đợt sau không release; nhập lại qua phiếu Hàng hoàn vào `QUARANTINE` — **chỉ nhập hàng**; xác nhận phiếu → đơn treo `DELIVERY_FAILED`; Sale ghi nguyên nhân thực tế (phí giao lại > 0 chỉ khi lỗi của khách); Sale quyết định giao lại riêng / giao kèm đợt sau (phí giao lại theo điều khoản hợp đồng, bắt buộc nhập, 0 được) hoặc chấm dứt (phí huỷ) ([17](../../ecommerce/17-order-management/README.md) §4.15) |
| Sale quyết giao lại sau hàng hoàn không do lỗi bên vận chuyển | Shipment **mới** của cùng đơn, cùng đợt; release, lấy hàng, kiểm thùng, xếp xe, bàn giao như thường; giao kèm đợt sau thì đợt đó (release được ngay, cùng kho) và mọi shipment hàng hoàn đi kèm được release cùng lúc, hàng hoàn đi trên **một xe chở đợt đó**, mỗi shipment vẫn thuộc đợt của nó (BR-31) |
| Kế hoạch xếp xe không xếp được shipment hàng hoàn lên xe nào chở đợt sau của nó | Kế hoạch bị từ chối: hàng hoàn phải đi trên một xe chở đợt đó (đợt dùng được nhiều xe); hàng hoàn chỉ đi khi không còn gì của đợt trong kế hoạch nếu Sale cho phép giao một phần (BR-31, *chốt lại 2026-12-01, vòng 2 theo backend — thay "các shipment đi cùng phải cùng một xe"*) — Dispatch Staff đổi loại xe / chế độ rồi tính lại; phí giao lại Sale đã nhập không tự đổi |
| Chuyến giao lại đã lấy hàng, chưa bàn giao, Sale chấm dứt *(✅ 2026-12-01)* | Chuyến bị rút, thùng đã lấy cất lại (put-back) như huỷ đơn; không thu phí giao lại (BR-31) |
| Chuyến giao lại bị bên vận chuyển làm thất lạc / hư hỏng *(✅ 2026-12-01)* | Phí giao lại bị bỏ; xử lý theo luật lỗi do bên vận chuyển (BR-31) |
| Sale chấm dứt khi một đợt của đơn đã bàn giao / đã giao *(chốt lại 2026-12-01, vòng 2 theo backend)* | Shipment đó giữ nguyên trạng thái; thùng đã rời kho không vào hàng chờ cất lại, không cất lại tồn; chỉ phần còn chờ (shipment ở khu xuất hàng chưa bàn giao, thùng chưa xuất) bị dừng (BR-31) |
| Hàng hoàn về nguyên vẹn | Quản lý kho gỡ cách ly → cất về bin ([05](../05-putaway/README.md)); tồn khả dụng của SKU riêng, dùng được cho đơn sau của chính khách; không do lỗi bên vận chuyển: trong lúc ca còn mở, **giữ (theo SKU) cho chuyến giao lại** của đơn — chỉ sau khi thùng của chính ca cất xong, đúng số đã về (*✅ 2026-12-01*) |
| Hàng hoàn thiếu thùng (thùng đã mở không nhập lại tồn, thùng ghi giảm) khi Sale quyết giao lại | Không giao lại một phần; chuyến chờ tới khi tồn của SKU tại kho xuất đủ, không thì Sale chấm dứt (*✅ 2026-12-01*) |
| Hàng hoàn về hư hỏng | Giữ ở `QUARANTINE`; ghi giảm cả thùng bằng điều chỉnh `DAMAGED` có duyệt ([20](../20-inventory-control/README.md)); khiếu nại bên vận chuyển ngoài hệ thống |
| Bên vận chuyển hoàn về thùng không thuộc shipment | Phiếu Hàng hoàn không nhận thùng đó ([03](../03-receipt/README.md)); Quản lý kho xử lý với bên vận chuyển ngoài hệ thống |
| Khách mới chuyển một phần đợt `BEFORE_DELIVERY` (`Partially Paid`) hoặc chưa thu đợt đó | Vẫn chặn bàn giao; Sale nhắc khách qua chat ([16](../../ecommerce/16-sales-chat/README.md)); xe chờ Kế toán ghi nhận tiền, hoặc **gỡ lô của đơn đó khỏi xe** (BR-40) |
| Xe đã đặt nhưng một đơn trên xe đang treo (ví dụ phiếu thu `ON_SIGNING` bị huỷ) | Xác nhận bàn giao xe đó bị chặn; chờ gỡ treo, hoặc **gỡ lô của đơn đó khỏi xe** (BR-40): lô về khu `DISPATCH` chờ kế hoạch khác, xe tính lại sơ đồ, **in lại bộ chứng từ** |
| Xe đã đặt nhưng một đơn trên xe chưa thu đợt `BEFORE_DELIVERY` | Xác nhận bàn giao xe đó bị chặn; chờ Kế toán ghi nhận tiền, hoặc **gỡ lô của đơn đó khỏi xe** (BR-40); lô về khu `DISPATCH`, xe tính lại sơ đồ, in lại bộ chứng từ |
| Chuyến đã đặt xe từ trước ngày áp dụng nhưng chưa có mã vận đơn *(⚠️ NC-12)* | Chặn in bộ chứng từ / xác nhận bàn giao ("Thiếu mã vận đơn"); Dispatch Staff đặt lại xe để hệ thống sinh mã (§4.4) |
| Nhãn giao rách / mất | **In lại nhãn** của thùng đó (nút "In lại" ở trạm kiểm thùng [08](../08-packing/README.md) và trên trang chuyến; phiên bản +1, nhãn cũ vô hiệu), dán nhãn mới. Xác nhận bàn giao chờ tới khi nhãn mới đã in; **không** phải in lại cả bộ chứng từ (BR-37) |
| In lại nhãn của kiện **đã trên xe** | In nhãn mới, dán lên thùng; bộ chứng từ **không** bắt in lại, nhưng còn thùng "Cần in lại nhãn" thì xác nhận bàn giao bị chặn ("Còn {k} thùng cần in lại nhãn") |
| Một đơn đi nhiều xe (nhiều bên vận chuyển) | Mỗi xe một chuyến, một mã vận đơn; đơn `Shipped` khi mọi kiện đã bàn giao. Khách thấy thông tin và mốc hành trình theo từng xe |
| Load Planning: còn kiện không xếp được | Hệ thống trả danh sách kèm lý do; Dispatch Staff thêm xe / đổi loại xe / đổi chế độ rồi tính lại, hoặc xác nhận để lại. Kiện để lại tách thành shipment mới cho chuyến sau tại lần xác nhận bàn giao đầu tiên của kế hoạch (§4.2 bước 7). |
| Load Planning: kiện thiếu kích thước / khối lượng | Chặn tính phương án; Quản lý kho bổ sung quy cách thùng của SKU ở [01](../01-product-creation/README.md) |
| Chế độ *Giữ nguyên dòng*: các kiện của một dòng hàng không vừa một xe | Phần vượt được báo là không xếp được; Dispatch Staff chọn loại xe lớn hơn hoặc đổi chế độ |
| Xe thực tế đến khác loại / kích thước so với kế hoạch | Mở lại kế hoạch về `Planned` (khi chưa xe nào bàn giao), đổi loại xe & tính lại, chốt lại; kiện không lên được ở lại khu `DISPATCH` |
| Thử quét kiện của xe / chuyến khác | Báo "Kiện xe khác ({mã chuyến})"; không ghi gì, không chặn gì |
| Thùng thực tế không vừa vị trí trên sơ đồ | Dừng; kiểm quy cách thùng của SKU ([01](../01-product-creation/README.md)), sửa nếu sai. Kế hoạch đã khoá: mở lại kế hoạch (khi chưa xe nào bàn giao) rồi tính lại, hoặc **gỡ lô khỏi xe** (BR-40) để xe tính lại sơ đồ |
| Xe hỏng / xe đến sai sau khi đã đặt xe | **Huỷ đặt xe** (chuyến về `Planned`, giữ mã chuyến), đặt xe khác với bên vận chuyển, in lại bộ chứng từ; các xe còn lại chạy tiếp (BR-14, §4.2 bước 6). Không còn huỷ có kiểm soát / quét dỡ (*04/12/2026*) |
| Các xe khác đã rời kho, còn một xe `Planned` không có xe thay | Quản lý kho **bỏ xe khỏi kế hoạch** (mã lý do + ghi chú; xe đã đặt thì huỷ đặt xe trước); kế hoạch `Dispatched`, kiện trả về với lý do `VEHICLE_DROPPED`, chờ kế hoạch mới (BR-14) |
| **Gỡ lô khỏi xe đã đặt** *(✅ 04/12/2026, XUAT5-GOLO)* — một lô không đi được, các lô khác vẫn đi | Dispatch Staff / Quản lý kho gỡ lô (BR-40): kiện về `DISPATCH` chờ kế hoạch khác, xe tính lại sơ đồ, giữ đặt xe, in lại bộ chứng từ. Từ chối nếu lô có kiện trên xe khác, hoặc gỡ hết lô của xe (dùng huỷ đặt xe / bỏ xe khỏi kế hoạch) |
| Gỡ lô của đơn **không cho giao một phần** khi đơn còn lô khác trong kế hoạch | Bị từ chối 409 `ORDER_PARTIAL_SHIPMENT_NOT_ALLOWED` (nêu đơn): phải gỡ **mọi lô của đơn đó trong kế hoạch** cùng một lần. Lô của đơn nằm trên xe khác thì không gỡ cùng được → bị từ chối, trừ khi Sale cho phép giao một phần. Lô có kiện trên xe khác: 409 `LOAD_REMOVAL_SPLITS_SHIPMENT` (BR-40, BR-18) |
| **Đổi lô / kiện, địa chỉ giao, tài xế, biển số, mã vận đơn** sau khi đã in bộ chứng từ | Bộ cũ hết hiệu lực: "Chuyến đã đổi — in lại"; in lại và tick lại mới xác nhận bàn giao được (BR-37). In lại nhãn thì không |
| Huỷ đơn khi chuyến đã đặt xe, chưa xe nào bàn giao | Cả kế hoạch mở lại, các chuyến (kể cả đã in bộ chứng từ) bị huỷ — giữ như cũ (§4.2 bước 9) |
| Huỷ đơn khi đã có xe bàn giao, đơn còn lô trên xe khác | Lô rời kế hoạch và chuyến ngay, không "chờ dỡ"; chuyến còn lại in lại bộ chứng từ; chuyến hết hàng tự huỷ (§4.2 bước 9) |
| Chuyến đang `Loading` từ trước ngày triển khai | In bộ chứng từ rồi xác nhận bàn giao như chuyến `Vehicle Booked` |
| Sale đổi kho xuất sau khi Quản lý kho của kho cũ đã ước tính tải *(✅ 2026-11-29)* | Ước tính cũ hết hiệu lực, màn đơn ghi "ước tính cũ theo kho X, cần ước tính lại"; Quản lý kho của kho mới ước tính lại (BR-30) |
| Quản lý kho muốn biết riêng đợt giao 2 cần mấy xe | Ước tính theo đợt giao 2 (§4.0 bước 2) thay vì cả đơn |
| Ước tính tải lệch nhiều so với kế hoạch (vượt > 10%) | Cờ cảnh báo trên đối chiếu; Dispatch Staff kiểm lại quy cách thùng của SKU |
| File nhập thông tin xe có dòng lỗi (mã chuyến sai, chuyến kho khác, chuyến chưa đặt xe hoặc đã rời kho) | Xem trước báo lỗi từng dòng; chỉ áp dụng các dòng hợp lệ; sửa file và nhập lại các dòng lỗi |
| Có người muốn nhập hoặc sửa tay mã vận đơn | Không cho nhập, không cho sửa (BR-23, BR-24); mã sinh lúc ghi nhận đặt xe. Mã gõ / quét sai chữ số kiểm tra bị báo không hợp lệ |
| Bên vận chuyển báo kết quả giao cho một xe chở nhiều đơn (điện thoại, tin nhắn) *(Quyết định 02/12/2026)* | Quản lý kho ghi kết quả cho **từng shipment** (§4.3); shipment chưa có tin thì chưa ghi |
| Quản lý kho sửa `Delivered` → `Delivery Failed` khi hoá đơn của shipment đã phát hành | Hoá đơn đã phát hành không sửa được; hệ thống tạo nháp điều chỉnh giảm toàn bộ, Kế toán phát hành ([21](../../ecommerce/21-e-invoice/README.md) §4.4 — ⚠️ giả định) |
| Công tắc ghép đơn tắt, Dispatch Staff chọn shipment của hai khách (hoặc hai địa chỉ) cho một kế hoạch | Hệ thống từ chối: "Đang tắt ghép đơn: một kế hoạch chỉ gồm hàng của một khách tới một địa chỉ"; lập kế hoạch riêng cho từng khách / địa chỉ (BR-34) |
| Admin đổi công tắc ghép đơn khi có kế hoạch đang lập dở | Kế hoạch đã lập giữ giá trị đã chụp; chỉ kế hoạch lập mới theo giá trị mới (BR-34) |

---

## 7. Liên kết với các module khác

| Module | Quan hệ |
|--------|---------|
| [08 · Kiểm thùng & Dán nhãn giao hàng](../08-packing/README.md) | Nhận shipment `Ready to Dispatch` (thùng LPN, kích thước, khối lượng, cờ xoay, mã nhãn vận chuyển); nhãn hỏng phải in lại (chỉ in, không quét lại); huỷ đơn / đổi địa chỉ giao được tới khi xe đầu tiên chở hàng của đơn bàn giao, nhãn không khoá |
| [07 · Picking](../07-picking/README.md) | Các thùng đã phân bổ dùng cho ước tính tải; shipment huỷ → thùng cất lại |
| [01 · Product Creation](../01-product-creation/README.md) | Quy cách thùng của SKU (số cái chuẩn / thùng, kích thước, khối lượng thùng đầy, cờ cho phép xoay) cho ước tính tải, Load Planning và nhãn |
| [06 · Warehouse Map & Slotting](../06-warehouse-map-slotting/README.md) | Khu xuất hàng (`DISPATCH`) — nơi kiểm thùng & dán nhãn, gom shipment, chờ xe; địa chỉ kho in trên nhãn kiện và biên bản |
| [17 · Order Management](../../ecommerce/17-order-management/README.md) | Mọi đơn giao nguyên chuyến (17 BR-16); kết quả giao và mốc hành trình do Quản lý kho ghi, thông tin vận chuyển khách xem (17 BR-27); kho xuất do Sale chọn ở đơn; giao theo **lịch giao** (đợt giao, cửa sổ giao — ngày bắt đầu không phải điều kiện bàn giao, 17 BR-29) và giao một phần do Sale quyết; trạng thái `Shipped` / `Partially Fulfilled` / `Delivered` / `Delivery Failed` / `Returned`; hàng hoàn không do lỗi bên vận chuyển → đơn treo `DELIVERY_FAILED`, Sale quyết định giao lại / chấm dứt, chuyến chở hàng hoàn là shipment mới của cùng đơn (17 §4.15, *✅ 2026-12-01*); đơn huỷ / đổi địa chỉ được tới khi xe đầu tiên chở hàng của đơn bàn giao (nhãn không khoá); Phiếu xuất kho 02-VT không hiện ở chứng từ giao hàng của đơn cho Sale (BR-38); trang đơn & thông báo "đã bàn giao vận chuyển" hiển thị biển số, mã vận đơn, mốc hành trình theo từng xe |
| [13 · Catalog](../../ecommerce/13-catalog/README.md) | Cổng khách hàng: khách xem thông tin vận chuyển của đơn (biển số, mã vận đơn, mốc hành trình) |
| [15 · Payment](../../ecommerce/15-payment/README.md) | Chặn bàn giao khi đợt `BEFORE_DELIVERY` của hợp đồng chưa thu, trừ đợt giao Sale cho phép giao trước khi trả (15 §4.14, *2026-12-05*); ngày giao thành công (Quản lý kho ghi) là mốc đến hạn của đợt `AFTER_DELIVERY` |
| [14 · Quote, Order & Contract](../../ecommerce/14-cart-and-order/README.md) | Hợp đồng mua bán của đơn: điều khoản giao hàng, lịch các đợt thanh toán; **dòng phí vận chuyển** thu của khách là tổng phụ phí theo thùng ở 14 (09 không tính phí — 14 BR-20); **ước tính ngân sách vận chuyển** của báo giá dùng lõi xếp xe của 09, không tạo ước tính tải (14 BR-34). *(Quyết định 02/12/2026)* Bỏ ngân sách chuyến và ngưỡng duyệt vượt ngân sách |
| [03 · Receipt](../03-receipt/README.md) | Hàng hoàn (RTO) nhập lại kho qua phiếu nhập loại **Hàng hoàn** (quét LPN, chỉ nhận thùng thuộc shipment), vào khu `QUARANTINE` |
| [20 · Inventory Control](../20-inventory-control/README.md) | Hàng hoàn ở `Quarantine`; Quản lý kho gỡ cách ly hoặc ghi giảm bằng điều chỉnh có duyệt |
| [05 · Putaway](../05-putaway/README.md) | Hàng hoàn đã gỡ cách ly được cất lại về bin |
| [16 · Sales Chat](../../ecommerce/16-sales-chat/README.md) | Kênh CSKH xử lý đơn trễ / khiếu nại giao hàng; khách xin file vận đơn / POD qua Sale |
| [21 · E-invoice](../../ecommerce/21-e-invoice/README.md) | Shipment `Delivered` (kèm ngày giao thành công) sinh hoá đơn nháp; sửa tay kết quả giao → huỷ nháp hoặc điều chỉnh giảm hoá đơn đã phát hành; shipment chở hàng hoàn mang thêm dòng **phí giao lại** (21 BR-16, *✅ 2026-12-01*) |
| [00 · System Overview §5](../../00-system-overview/README.md) | Bước 3 (cuối) của luồng Fulfillment |
| [00 · System Overview §2.3](../../00-system-overview/README.md) | Quyền công tắc ghép đơn (*✅ 2026-12-01*); quyền ghi mốc hành trình (*Quyết định 02/12/2026*) |
