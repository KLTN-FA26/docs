# 17 — Quản lý đơn hàng (Order Management)

> Đã chốt 2026-11-04: **sản xuất nằm ngoài hệ thống** (đơn vị sản xuất). Khi thiếu thành phẩm, Sale lập *(nay: Điều phối sản xuất — 2026-11-07)* **Đơn sản xuất (Production Order)** — chứng từ thuộc module này — và đơn chờ ở `Awaiting Stock` cho tới khi hàng nhập kho. Đơn chỉ được giữ hàng và xử lý xuất kho sau khi **Hợp đồng mua bán** đã ký và đủ điều kiện thanh toán theo hợp đồng ([14](../14-cart-and-order/README.md), [15](../15-payment/README.md)).
>
> Đã chốt 2026-11-04 (bổ sung): **không còn hàng trơn** — mọi dòng đơn là **SKU thành phẩm riêng của khách**. **Đơn sản xuất chỉ phát sinh từ đơn bán** (lập cho phần thiếu). Thành phẩm về kho đã được đơn vị sản xuất **đóng thùng sẵn (LPN)** và **chỉ xuất nguyên thùng**: không mở thùng, không lấy lẻ; thùng thành phẩm chính là kiện giao ([08 · Kiểm thùng & Dán nhãn giao hàng](../../warehouse/08-packing/README.md)).
>
> Đã chốt 2026-11-05: dòng đơn và dòng Đơn sản xuất tính bằng **số thùng** ([14](../14-cart-and-order/README.md) BR-08). **Mọi thùng đúng số cái chuẩn** của SKU — thùng lệch số chuẩn không được nhận vào kho ([03](../../warehouse/03-receipt/README.md)). Giữ hàng / phân bổ cho một dòng = **chọn đủ N thùng** của SKU (ưu tiên **FIFO** theo ngày nhập); thiếu thùng thì phần thiếu (tính theo thùng) đi Đơn sản xuất ([open-questions C32](../../open-questions/README.md)).
>
> Đã chốt 2026-11-05 (bổ sung):
> - "Yêu cầu sản xuất" đổi tên thành **Đơn sản xuất (Production Order)** — **một chứng từ chung** cho xưởng của công ty và đối tác ngoài, gửi theo **kênh kết nối** của đơn vị sản xuất; **Sale lập** *(nay: Điều phối sản xuất — 2026-11-07)*, **Quản lý kinh doanh (Sales Manager) duyệt và gửi** *(✅ Chốt lại 2026-11-20: bỏ bước duyệt — Điều phối sản xuất gửi, BR-23)*; có bước **khách duyệt mẫu in** (§4.3).
> - Bỏ hai role Điều phối đơn hàng và Inventory Planner: việc phía khách / sản xuất chuyển cho **Sale**, việc trong kho (release, task lấy hàng, khu chờ xuất, kết quả giao) chuyển cho **Quản lý kho** của kho xuất (§2). *(Cập nhật 2026-11-07: việc Đơn sản xuất chuyển sang role mới Điều phối sản xuất.)*
> - **Mỗi đơn bán có đúng một kho xuất**; mọi Đơn sản xuất của đơn giao về kho đó; không tách giao từ hai kho, không chuyển kho (module chuyển kho đã bỏ).
> - Ly / bao bì **không có hạn dùng**: phân bổ thùng theo **FIFO**; lô = lô sản xuất (gắn Đơn sản xuất) để truy vết.
> - Hàng trả / hàng hoàn nhập lại qua [03](../../warehouse/03-receipt/README.md) bằng **phiếu nhập loại Hàng hoàn** vào khu `QUARANTINE`.
>
> ✅ Đã chốt 2026-11-05 (khách tự thiết kế): **khách tự thiết kế trên app**, Quản lý kinh doanh duyệt *(✅ Chốt lại 2026-11-20: nay Điều phối sản xuất duyệt — [12](../12-product-design/README.md) §1 bước 3, §4.4)*; khi duyệt, **hệ thống tự xuất file in PDF/X** *(✅ Chốt lại 2026-12-01: nay chốt **file mô tả thiết kế**; đơn vị sản xuất tự dựng bản in)* và chốt design snapshot ([12](../12-product-design/README.md)). Đơn sản xuất đính kèm **file in PDF/X của snapshot** *(nay file mô tả thiết kế)* — luồng Đơn sản xuất không đổi. Khách muốn sửa thiết kế sau khi chốt đơn thì **tự tạo bản sửa** trên app; bản sửa được duyệt sinh SKU riêng mới, Sale đổi SKU dòng đơn (§4.7).
>
> ✅ Đã chốt 2026-11-05 (giao hàng): **bỏ hình thức gửi kiện qua hãng** — **mọi đơn giao nguyên chuyến** (thuê nguyên xe tải / container của bên vận chuyển, đi qua kế hoạch xếp xe 3D — [09](../../warehouse/09-shipping/README.md)); **bỏ bước Sale chọn cách giao**. Mỗi xe / chuyến có **mã vận đơn** (*từ 04/12/2026 do hệ thống sinh khi đặt xe, không nhập tay / từ file*). ~~Hãng có webhook thì **mốc hành trình** và kết quả giao (`Delivered` / `Delivery Failed` / `Returned`) **tự cập nhật**;~~ *(Quyết định 02/12/2026: không còn webhook — mốc hành trình và kết quả giao do)* Quản lý kho ghi / sửa tay kèm lý do. Khách xem **biển số, mã vận đơn và các mốc hành trình** trên trang đơn (§5.2). *(Lỗi thời 10/12/2026 — XR-0, XR-2, XR-4: chỉ xe và tài xế của công ty, không thuê ngoài; mã chuyến thay mã vận đơn; tài xế bấm mốc và ghi kết quả trên app — callout 10/12/2026 dưới.)*
>
> ✅ Đã chốt 2026-11-07 (góp ý hội đồng — giao theo lịch, sản xuất theo đợt): đơn giao theo **lịch giao** của hợp đồng ([14](../14-cart-and-order/README.md) BR-23) — mỗi **đợt giao** có **cửa sổ giao** (từ ngày – đến ngày). Hàng giữ cho đơn được tính cho **đợt sớm nhất trước**; **Đơn sản xuất gắn đúng một đợt giao**, ngày cần hàng = hạn giao X của đợt − N ngày *(✅ Chủ dự án chốt 2026-12-04 — [open-questions D140](../../open-questions/README.md): đợt giao là **giao chậm nhất ngày X**; N cấu hình, mặc định 3; trước đây = ngày bắt đầu cửa sổ giao)*. Xuất kho theo đợt; **ngày bắt đầu** cửa sổ giao **không phải điều kiện bàn giao** — không chặn, không cảnh báo (BR-29, *Quyết định 02/12/2026 (tối)*). Sau khi ký, Sale **dời được cửa sổ giao** kèm mã lý do và bằng chứng khách đồng ý (BR-28). Thêm **lịch sản xuất** và **cảnh báo trễ** (§4.12, BR-30). Xem [open-questions D37, B44](../../open-questions/README.md).
>
> ✅ Đã chốt 2026-11-07 (role Điều phối sản xuất): thêm role **Điều phối sản xuất (Production Coordinator)** ([00 §2.1](../../00-system-overview/README.md)). Điều phối sản xuất **lập & gửi duyệt Đơn sản xuất**, ghi nhận nhận đơn / tiến độ / **vòng mẫu in**, **đóng thiếu / huỷ** Đơn sản xuất, khai báo **danh mục đơn vị sản xuất** và **thời gian sản xuất chuẩn**, lập **Đơn sản xuất bù** khi hàng lỗi phát hiện sau nhập kho (§4.13). **Sale** giữ việc với khách: chọn kho xuất, treo đơn, giao một phần, đổi SKU dòng đơn, dời cửa sổ giao, nhắc khách duyệt mẫu in (thẻ do hệ thống tự đăng) và báo tiến độ cho khách. **Sales Manager** vẫn duyệt và gửi Đơn sản xuất *(chốt lại 2026-11-20: bỏ bước duyệt, Điều phối sản xuất gửi — xem BR-23)*.
>
> ✅ Chốt lại 2026-11-20 (Điều phối sản xuất làm chủ khâu sản xuất): **bỏ bước duyệt Đơn sản xuất** — Điều phối sản xuất **gửi thẳng** Đơn sản xuất `Draft` → `Sent` (kể cả đơn mình lập); **Sales Manager không duyệt nữa** mà **được báo mỗi lần một Đơn sản xuất được gửi** và xem mọi Đơn sản xuất. Ghi nhận đơn vị sản xuất nhận đơn có **ghi chú tuỳ chọn**. Lý do ở BR-23. Điều phối sản xuất cũng **duyệt bản thiết kế của khách** thay Quản lý kinh doanh ([12](../12-product-design/README.md) §1 bước 3, §4.4). Xem [open-questions B46](../../open-questions/README.md).
>
> ✅ Đã chốt 2026-11-28 (Sale phụ trách khách): việc vận hành sau khi ký — **chọn kho xuất, treo / gỡ treo, duyệt / từ chối yêu cầu huỷ, cho phép giao một phần, quyết định khi giao thất bại, đổi địa chỉ giao** — **không bị chặn** theo người phụ trách: mọi Sale vẫn làm được, để vận hành không tắc khi người phụ trách vắng. Nhưng mỗi lần một người **khác người phụ trách / người thay** làm, đơn ghi **"làm hộ"** trong lịch sử và **người phụ trách được báo** (BR-32). Thông báo của module dành cho Sale (cảnh báo trễ, yêu cầu huỷ, yêu cầu trả hàng *(nay: hồ sơ khiếu nại, báo cả Quản lý kinh doanh — 10/12/2026, KN-1)*, đơn chưa chọn kho…) đi tới **Sale phụ trách khách** theo quy tắc chung, không còn báo mọi Sale ([18](../18-customer-information/README.md) BR-20, [00 §6](../../00-system-overview/README.md)).
>
> ✅ Đã chốt 2026-11-28 (thiếu thùng — khách chọn hướng trên thẻ chat): khi đơn treo `INVENTORY` vì thiếu thùng mà Quản lý kho **không phân bổ lại được** từ kho xuất ([07](../../warehouse/07-picking/README.md) §4.4 bước 11, [08](../../warehouse/08-packing/README.md) §4.2 bước 4), Sale gửi **thẻ "Đơn thiếu N thùng"** trong [chat](../16-sales-chat/README.md); khách **bấm chọn một trong ~~bốn~~ ba hướng** — chờ sản xuất phần thiếu, giảm số thùng, giao một phần rồi đóng phần còn lại ~~, huỷ đơn~~ *(✅ Chốt lại 2026-11-29: bỏ hướng huỷ đơn khỏi thẻ — §4.14)*. **Lựa chọn của khách trên thẻ là bằng chứng**; **Sale bấm Thực hiện**, hệ thống chạy đúng thao tác hiện có của hướng đó. Giữ nguyên: mỗi đơn một kho xuất, không chuyển kho (BR-22); Sale vẫn là người thực hiện; Sale vẫn xử lý được không qua thẻ (§4.14, BR-33).
>
> ✅ Đã chốt 2026-11-29 (kho xuất, ước tính xe, địa chỉ, theo dõi theo vai trò):
> - **Sale vẫn chọn kho xuất** *(chốt lại 2026-12-06 — D149: hệ thống tự chọn kho của báo giá khi `Confirmed`, Sale chọn khi không được và vẫn đổi được)* (không đổi luồng, không đổi điều kiện đổi kho), bằng **hộp chọn kho gọn**: mỗi kho một dòng theo thứ tự gợi ý, chỉ cảnh báo khi kho có thể không đủ chỗ, không còn bảng m³ (§4.2 bước 2). Sale **không còn** ước tính tải, "ước tính thử" hay bảng sức chứa kho.
> - **Ước tính tải theo đơn** (tham khảo) do **Quản lý kho của kho xuất** làm, ước tính được cho cả đơn hoặc **từng đợt giao**; Sale đổi kho xuất thì ước tính hiện hành **hết hiệu lực**, phải ước tính lại (§4.2 bước 4, BR-35; [09](../../warehouse/09-shipping/README.md) §4.0).
> - **Đổi địa chỉ giao sau khi ký** phải qua **phụ lục** ghi địa chỉ mới và phụ phí vận chuyển tuỳ chọn, có hiệu lực khi có bằng chứng khách đồng ý (như dời cửa sổ giao — BR-28); phụ phí thu riêng; chỉ đổi được tới khi xe đầu tiên chở hàng của đơn bàn giao (§4.7 bước 25a, BR-34).
> - Sale theo dõi sản xuất trên màn **"Tiến độ đơn của khách"** (chỉ đọc), không dùng màn lịch sản xuất của Điều phối sản xuất (§4.12 bước 47a, BR-36).
> - **Đợt giao và đợt thanh toán** hiện theo việc của từng người: khách thấy trạng thái từng đợt giao kèm đợt thanh toán gắn đợt đó; Sale thấy đợt thanh toán nào chặn bàn giao; Kế toán thấy đợt giao gắn kèm đã giao chưa (§5.5, BR-37; [15](../15-payment/README.md) §4.8).
>
> *(Thay 10/12/2026 — GT-1 … GT-9, BR-42, BR-43: xem callout đội xe riêng & giao thất bại dưới; đoạn này chỉ còn là lịch sử.)* ✅ Chốt lại 2026-12-01 (chủ dự án — hàng hoàn không do lỗi bên vận chuyển, [open-questions D58](../../open-questions/README.md)) — thay, **cho mọi hàng hoàn không do lỗi bên vận chuyển** (mọi lý do trừ `LOST`, `DAMAGED` — kể cả `OTHER` và không có lý do), quyết định 2026-11-19 "hàng hoàn về kho → đơn `Returned`, đi tới hoàn tiền; muốn gửi lại thì Sale tạo đơn mới" và các quyết định 2026-11-23 "phiếu nhập hàng hoàn tất toán chuyến hàng; không thu phí chuyến hỏng":
> - bên vận chuyển báo hoàn hàng → **ca giao thất bại** chờ **Sale quyết định** (Sale thấy ca trong lúc hàng đang trên đường về), đợt sau không release; phiếu nhập hàng hoàn **chỉ nhập hàng** (không động tới tiền, không đóng số lượng) và đưa **cả đơn treo** `DELIVERY_FAILED` (treo khác tạm dừng, không bị gỡ);
> - Sale ghi nguyên nhân thực tế và một quyết định: **giao lại riêng** (shipment mới cùng đơn, cùng đợt), **giao kèm đợt sau** (đợt sau release được ngay, xuất từ kho đang giữ hàng hoàn; release cùng lúc, hàng hoàn đi trên một xe chở đợt đó; vẫn tính cho đợt của mình) — cả hai chỉ sau khi kho nhận hàng, **bắt buộc nhập phí giao lại** (chưa thuế, 0 được; ~~hệ thống gợi ý số~~ — bỏ, Quyết định 02/12/2026; > 0 chỉ khi lỗi của khách và hợp đồng có điều khoản; theo nguyên nhân Sale ghi trên ca, đến hạn khi chuyến `Delivered`), hoặc **chấm dứt** — ghi được từ lúc bên vận chuyển báo hoàn hàng, căn cứ thoả thuận hoặc thông báo (đóng phần chưa giao, phí huỷ theo điều khoản huỷ); nhắc Sale sau N ngày kể từ khi hàng về kho (mặc định 7), không tự huỷ (§4.15, §5.7, BR-38);
> - lỗi do bên vận chuyển (`LOST`, `DAMAGED`) **giữ luật cũ**; đơn và ca đã tất toán theo luật cũ giữ nguyên; đơn có yêu cầu trả hàng còn mở vẫn tất toán hàng hoàn khi kho nhận hàng (ngoại lệ).
>
> *Trạng thái triển khai: backend đã làm (PR #540, #541 của repo backend, đã merge vào develop ngày 01/12/2026). Các chi tiết chốt theo backend (chủ dự án, 2026-12-01) ghi trong §4.15, §5.7, BR-38.*
>
> ✅ Chủ dự án chốt 2026-12-06 (kho của báo giá thành kho xuất — [open-questions D149](../../open-questions/README.md); backend PR #664): đơn vừa `Confirmed` thì **hệ thống tự chọn kho dự kiến xuất của báo giá gốc** làm kho xuất và giữ hàng ở đó theo đợt giao, kể cả khi kho khác nhiều hàng hơn; không được thì Sale chọn tay như cũ và được báo. Sale vẫn đổi được theo điều kiện cũ; phí vận chuyển không đổi (§4.1, §4.2 bước 2, BR-22).
> ✅ **Đã chốt 10/12/2026 (chủ dự án — giao nhận tại điểm giao, đợt 1 làm lại giao / giao lại / trả hàng; [open-questions §L](../../open-questions/README.md) GN-1 … GN-7):** rủi ro chuyển sang khách **khi ký biên bản giao nhận tại địa chỉ giao**; khách **đếm thùng, xem ngoại quan, ghi bảo lưu**, không ghi là đã nhận đủ, nguyên vẹn bên ngoài; thêm kết quả giao **`Delivered with Exceptions`** — ghi theo từng thùng (nhận / từ chối / thiếu), đơn tính đã giao theo số thùng nhận, phần từ chối / thiếu bên bán còn nợ khách; **không dung sai số lượng** với khách; **lịch hẹn nhận hàng** do Quản lý kinh doanh ghi, bắt buộc trước khi ~~đặt xe~~ phân xe *(10/12/2026 — XR-2)* ([09](../../warehouse/09-shipping/README.md) BR-43 – BR-47; [14](../14-cart-and-order/README.md) BR-50). Đơn ở §4.6 bước 19–20, §5.1, §5.2, §5.5, BR-40. ~~⚠️ Cách xử lý phần từ chối / thiếu và luật `LOST` / `DAMAGED` theo nguyên tắc chuyển rủi ro **chốt ở đợt 2** (GN-8).~~ *(✅ Giải quyết 10/12/2026 — GT-2, GT-8, GT-11 … GT-14: §4.16, BR-40, BR-41.)*
>
> ✅ **Đã chốt 10/12/2026 (chủ dự án — đội xe riêng & giao thất bại, đợt 1b và 2 làm lại giao / giao lại / trả hàng; [open-questions §M](../../open-questions/README.md) XR-0 … XR-6, GT-1 … GT-14):**
> - **Chỉ xe và tài xế của công ty**, không thuê ngoài (XR-0): bỏ "bên vận chuyển", "đặt xe", "mã vận đơn". Kết quả giao do **tài xế ghi trên app** tại điểm giao, Quản lý kho xem lại / sửa / nhập thay (XR-3); khách theo dõi bằng **mã chuyến, biển số, tên tài xế** và các **mốc tài xế bấm** — xe đã rời kho, đã tới nơi, kết quả (XR-2, XR-4) (§4.6, §5.2, BR-27).
> - **Giao thất bại không treo đơn** (GT-9): bỏ lý do treo `DELIVERY_FAILED` và cơ chế tạm dừng / khôi phục các treo khác (D115); đơn giữ `Shipped` / `Partially Fulfilled`; đợt giao mang **cờ "Giao thất bại — chờ xử lý"**, chặn release các đợt sau (§4.9, §5.1, §5.5, BR-42).
> - **Ca giao thất bại** mở ngay khi shipment `Delivery Failed`, tự đóng khi giao lại tại chỗ thành công; Sale ghi **nhóm lỗi** (do khách / do bên bán — GT-1) và quyết định: giao lại riêng, giao kèm đợt sau (chỉ cần cùng kho, cùng địa chỉ), giao lại tới địa chỉ mới, giữ hàng chờ khách nhận, chấm dứt (GT-6, GT-7); hạn khách trả lời N ngày từ ngày giao thất bại, không reset (GT-4); phí do Sale nhập, chỉ khi do khách, đến hạn lúc quyết (GT-5) (§4.15, §5.7, BR-43). Bỏ luật "tất toán ngay" cho `LOST` / `DAMAGED` (GT-2).
> - **Giao thiếu sau khi giao** (thùng bị từ chối trong tiêu chí, hoặc thiếu): thẻ **"Giao thiếu N thùng"** — thiếu ≤ ngưỡng thì bớt; trên ngưỡng khách chọn giao bù (kèm đợt sau) hoặc bớt; quá hạn mặc định bớt; bên bán chịu chi phí (GT-11 … GT-14; §4.16, §5.8, BR-41). BR-40 sửa; [open-questions GN-8](../../open-questions/README.md) đã giải quyết.
> - Thay các quyết định cũ: D58 (phần luật theo lý do thất bại), D115, D116, D117 (treo `DELIVERY_FAILED`, hàng hoàn về khu xuất hàng, giao lại bỏ qua lấy hàng); **BR-38 bỏ**.
>
> ✅ **Đã chốt 10/12/2026 (chủ dự án — khiếu nại sau nhận & trả hàng, đợt 3 làm lại giao / giao lại / trả hàng; [open-questions §N](../../open-questions/README.md) KN-1 … KN-11):**
> - **Hồ sơ khiếu nại (Claim)** là chứng từ riêng, thay "yêu cầu trả hàng" làm đổi trạng thái đơn: mỗi hồ sơ gắn **một shipment đã giao**, **SKU** và **danh sách thùng (LPN)** khách đã nhận; một đơn có nhiều hồ sơ, xử lý song song; **đơn không đổi trạng thái** — **bỏ trạng thái đơn `Return Requested`** (dữ liệu cũ giữ). Khách gửi trên cổng (trang đơn / lối từ chat), **Sale gửi thay** (ghi "làm hộ"); hệ thống báo **Sale phụ trách khách** và **Quản lý kinh doanh**; **Sale tự quyết mọi hồ sơ**; đơn **không tự hoàn tất** khi còn hồ sơ chưa đóng (KN-1, KN-6; §4.10, §5.9, BR-44).
> - **Phạm vi**: in sai so với mẫu in khách đã duyệt, lỗi sản xuất, thiếu cái trong thùng còn niêm phong, lẫn SKU / nhãn sai bên trong thùng, hư bên trong mà thùng ngoài nguyên vẹn; **không nhận** đổi ý, nội dung giống bản đã duyệt, hư / thiếu bên ngoài không ghi bảo lưu, hư do khách bảo quản / sử dụng sai; **không có ngưỡng lỗi**. **Một thời hạn khiếu nại** trên hợp đồng (mặc định **7 ngày** từ ngày giao của shipment — ⚠️ KN-12), quá hạn hệ thống **chặn**; đơn `Completed` / `Closed` không mở được hồ sơ mới (KN-2 … KN-4; BR-19, BR-20, BR-45).
> - **Chứng cứ**: thùng lỗi, loại lỗi, số cái lỗi ước tính, **1–10 ảnh / video**; chỉ thẩm định qua ảnh / video; Sale yêu cầu bổ sung được (KN-5; BR-46).
> - **Hai hướng**: **in bù / giao bù** (kèm đợt sau, không thì shipment giao bù riêng; thiếu tồn thì Đơn sản xuất bù) hoặc **bớt** — bỏ "giảm giá, khách giữ hàng" và "đổi hàng"; Sale đề xuất trên **thẻ "Khiếu nại"** ([16](../16-sales-chat/README.md) BR-25), khách bấm **Đồng ý / Không đồng ý**. **Luôn thu hồi** thùng lỗi: hệ thống cấp **mã RMA**, khách tự gửi về kho xuất, phiếu nhập Hàng hoàn tham chiếu hồ sơ → `QUARANTINE` → Quản lý kho kiểm từng thùng; chỉ giải quyết thùng đã về và được xác nhận lỗi; **luôn theo nguyên thùng**; không truy xuất / khoá lô; đòi đơn vị sản xuất ngoài hệ thống (KN-7 … KN-11; BR-18, BR-47).
> - Điều khoản khiếu nại trên hợp đồng: [14](../14-cart-and-order/README.md) BR-51. Tiền và hoá đơn của bớt / in bù chốt ở đợt 4 (⚠️ KN-17); `Refunded` / `Partially Refunded` tạm giữ (⚠️ KN-18). Thay luồng trả hàng cũ của §4.10 (yêu cầu trả hàng, Sale duyệt rồi phát hành RMA, `Return Requested` → `Returned` → hoàn tiền, đổi hàng).

## 1. Mục đích (Purpose)

Trung tâm **theo dõi và điều hành vòng đời đơn hàng**, từ lúc Sale tạo đơn ([14](../14-cart-and-order/README.md)) đến khi hoàn tất / đóng. Module này:

- giám sát trạng thái đơn;
- **chọn kho xuất** (một kho cho mỗi đơn — mặc định kho dự kiến xuất của báo giá, *2026-12-06*), **kiểm tồn SKU riêng tại kho xuất** (hàng dư từ đơn trước, hàng trả) và giữ hàng **theo số thùng** (nguyên thùng) khi đơn `Confirmed`;
- lập, gửi và theo dõi **Đơn sản xuất** cho phần thiếu của **từng đợt giao**, gồm **duyệt mẫu in** với khách; **lịch sản xuất** và **cảnh báo trễ** (§4.12); **Đơn sản xuất bù** khi hàng lỗi phát hiện sau nhập kho (§4.13);
- giao theo **lịch giao** của hợp đồng: xuất kho theo đợt (ngày bắt đầu cửa sổ giao không chặn và không cảnh báo khi bàn giao), **dời cửa sổ giao** khi hai bên đồng ý (§4.5);
- cảnh báo **sức chứa kho** khi lập Đơn sản xuất / chọn kho xuất ([06](../../warehouse/06-warehouse-map-slotting/README.md));
- quyết định dùng **khu chờ xuất (`STAGING`)** cho đơn chưa xuất ngay;
- chuyển đơn cho kho thực hiện [Fulfillment](../../warehouse/07-picking/README.md);
- **treo / gỡ treo đơn**;
- xử lý **huỷ đơn** (yêu cầu huỷ, phí huỷ), **giao một phần** (thiếu hàng trong một đợt giao; mọi đợt từ cùng kho xuất);
- xử lý **khiếu nại sau nhận & trả hàng** — **hồ sơ khiếu nại**: Sale đề xuất in bù hoặc bớt, thu hồi thùng lỗi bằng mã RMA, Quản lý kho kiểm từng thùng; đơn không đổi trạng thái (§4.10, §5.9) *(✅ 10/12/2026 — KN-1 … KN-11; thay "đổi / trả hàng")*;
- xử lý **giao thất bại** — **ca giao thất bại**: Sale ghi nhóm lỗi và quyết định giao lại (kèm phí khi do khách), giữ hàng chờ khách nhận hoặc chấm dứt (kèm phí huỷ); đơn không treo, đợt mang cờ chặn release đợt sau (§4.15) — và **giao thiếu sau khi giao** — thẻ "Giao thiếu N thùng": giao bù kèm đợt sau hoặc bớt (§4.16) *(✅ 10/12/2026 — GT-1 … GT-14; thay "hàng hoàn không do lỗi bên vận chuyển", 2026-12-01)*;
- là nguồn thông tin đơn cho khách, Sale, kho, kế toán.

Order Management là **lớp điều hành** (orchestration): nó không tự lấy hàng, kiểm thùng, giao hàng hay sản xuất mà **ra lệnh** cho các module thực thi (và gửi Đơn sản xuất cho đơn vị sản xuất), rồi **hợp nhất trạng thái** từ chúng.

---

## 2. Actor liên quan

| Actor | Vai trò |
|-------|---------|
| **Nhân viên Sale (Sales Staff)** | *(✅ 2026-11-28)* Mọi Sale làm được các việc dưới đây cho mọi đơn; làm cho khách **không do mình phụ trách / lo thay** thì ghi "làm hộ" và người phụ trách được báo (BR-32). Tra cứu đơn, CSKH. **Chọn kho xuất** khi hệ thống không tự chọn được theo báo giá, **đổi kho xuất** khi còn đổi được (*✅ 2026-12-06, D149*) (hệ thống gợi ý; hộp chọn gọn — *✅ 2026-11-29: không ước tính tải, không xem bảng sức chứa kho*). Xem **tóm tắt tiến độ** Đơn sản xuất của đơn (chỉ đọc, không có thông tin gửi xưởng — BR-36), nhắc khách **duyệt mẫu in** khi cần (thẻ duyệt mẫu in do **hệ thống tự đăng** vào chat, hệ thống tự nhắc khách khi vòng chờ lâu — §4.3 bước 9, 9a, *✅ 2026-12-03*), **báo tiến độ sản xuất** cho khách (⚠️ thẻ **tiến độ in** trong chat tự cập nhật theo mốc của Đơn sản xuất — [16](../16-sales-chat/README.md) §4.5 bước 14, *2026-12-03*). Theo dõi tiến độ trên màn **"Tiến độ đơn của khách"** (§4.12 bước 47a, *✅ Chốt lại 2026-11-29 — thay "theo dõi lịch sản xuất"*), nhận **cảnh báo trễ**; báo khách và **dời cửa sổ giao** (kèm bằng chứng khách đồng ý). **Đổi SKU dòng đơn** khi khách sửa thiết kế (§4.7). **Lập phụ lục đổi địa chỉ giao** kèm phụ phí vận chuyển (§4.7 bước 25a, *✅ 2026-11-29*). **Treo / gỡ treo đơn** (trừ treo tín dụng). **Duyệt / từ chối yêu cầu huỷ** của khách; huỷ đơn thay khách. **Quyết định cho phép giao một phần**; **đóng phần còn lại**. *(✅ 10/12/2026 — KN-1, KN-5 … KN-8; thay "duyệt / từ chối yêu cầu trả hàng")* **Xử lý hồ sơ khiếu nại** (§4.10): **tự quyết mọi hồ sơ** — không ngưỡng giá trị, không cần Quản lý kinh doanh duyệt; **yêu cầu khách bổ sung** ảnh / video, **từ chối** kèm lý do (⚠️ KN-13), hoặc gửi **đề xuất** (in bù / bớt, số thùng) trên thẻ "Khiếu nại" trong chat; **thực hiện** hướng đã thống nhất cho các thùng đã về kho và được Quản lý kho xác nhận lỗi; **gửi hồ sơ thay khách** (khách báo qua chat, điện thoại) — hồ sơ ghi "làm hộ". *(✅ 2026-11-28)* Khi đơn thiếu thùng mà không phân bổ lại được: **gửi thẻ "Đơn thiếu N thùng"** cho khách trong chat (người đang được giao hội thoại — [16](../16-sales-chat/README.md) BR-12), nhắc khách chọn, **Thực hiện** hướng khách đã chọn (§4.14). *(✅ 10/12/2026 — GT-1, GT-5 … GT-7)* **Giao thất bại**: liên hệ khách, ghi **nhóm lỗi** (do khách / do bên bán) và **quyết định cho ca giao thất bại** — giao lại riêng / giao kèm đợt sau / giao lại tới địa chỉ mới (qua phụ lục đổi địa chỉ), kèm **phí giao thất bại** (chưa thuế, chỉ > 0 khi do khách); giữ hàng chờ khách nhận; hoặc chấm dứt (nhập **phí huỷ** theo điều khoản huỷ, chọn bên chịu phí) (§4.15). **Giao thiếu sau khi giao**: **Thực hiện** hướng trên thẻ "Giao thiếu N thùng" — giao bù hoặc bớt (§4.16). |
| **Điều phối sản xuất (Production Coordinator)** *(thêm 2026-11-07)* | Phạm vi mọi kho. **Lập, gửi và theo dõi Đơn sản xuất** cho phần thiếu của từng đợt giao — gửi thẳng cho đơn vị sản xuất, không qua duyệt, kể cả đơn mình lập *(✅ Chốt lại 2026-11-20, BR-23)*: chọn đơn vị sản xuất, ngày cần hàng, bật / tắt cờ duyệt mẫu in; ghi nhận đơn vị sản xuất `Accepted` và ngày hoàn thành dự kiến (kèm ghi chú tuỳ chọn), tiến độ, chuyển `In Production`; các **vòng mẫu in** (tải ảnh / video — mỗi tệp gắn **SKU** nó thể hiện, ngày gửi mẫu vật, mở vòng in lại cho các SKU khách gửi lại, phân loại lý do in lại) và **hàng đợi việc mẫu** (§4.3 bước 9a, *✅ 2026-12-03*); **đóng thiếu / huỷ** Đơn sản xuất. Theo dõi **lịch sản xuất**, nhận và xử lý **cảnh báo trễ** với đơn vị sản xuất (§4.12). Khai báo **danh mục đơn vị sản xuất** và **thời gian sản xuất chuẩn**. Lập **Đơn sản xuất bù** khi hàng lỗi phát hiện sau nhập kho (§4.13), và khi **in bù theo khiếu nại** thiếu tồn (§4.13 bước 54b — *✅ 10/12/2026*). **Được báo** khi Sale thực hiện hướng **chờ sản xuất** khách chọn trên thẻ thiếu thùng, để lập Đơn sản xuất cho đợt (§4.14) *(✅ 2026-11-28)*. Không chat với khách. |
| **Quản lý kinh doanh (Sales Manager)** | **Nhận thông báo** mỗi khi một Đơn sản xuất được gửi và **xem** mọi Đơn sản xuất (chỉ đọc) — **không duyệt** Đơn sản xuất *(✅ Chốt lại 2026-11-20: bỏ quyền "Duyệt Đơn sản xuất" và bước trả lại, BR-23)*. Xem dashboard bán hàng (§4.11), **lịch sản xuất** và nhận **cảnh báo trễ** (§4.12). *(✅ 10/12/2026 — KN-1, KN-6)* **Được báo** khi có hồ sơ khiếu nại mới; **không duyệt** hồ sơ — Sale tự quyết, cần thì hỏi bằng câu hỏi nội bộ trong [chat](../16-sales-chat/README.md) (§4.10). |
| **Quản lý kho (Warehouse Manager)** *(của kho xuất)* | **Release đơn** cho kho **theo từng đợt giao**, tạo tác vụ lấy hàng & giao người; **ước tính tải** (tham khảo) cho đơn hoặc từng đợt giao của đơn có kho xuất là kho mình (§4.2 bước 4, BR-35 — *✅ 2026-11-29*); xem **lịch sản xuất** của kho mình, nhận cảnh báo **đợt giao trễ**; **quyết định giữ hàng ở khu chờ xuất**; **chuyển tác vụ sang khu xuất hàng**. *(✅ 10/12/2026 — XR-3)* **Xem lại và sửa** kết quả giao tài xế ghi trên app (bắt buộc lý do và file), **nhập thay** khi tài xế không dùng được app (⚠️ GT-16) ([09](../../warehouse/09-shipping/README.md) BR-50); quyết với tài xế, ngoài app, xe chờ giao lại tại chỗ hay chở hàng về (GT-3, [09](../../warehouse/09-shipping/README.md) BR-54). Quyết định hàng hoàn / hàng trả trong khu `QUARANTINE` ([03](../../warehouse/03-receipt/README.md), [20](../../warehouse/20-inventory-control/README.md)). *(✅ 10/12/2026 — KN-8)* **Nhận thùng khiếu nại** khách gửi về (phiếu nhập Hàng hoàn tham chiếu hồ sơ khiếu nại / mã RMA — [03](../../warehouse/03-receipt/README.md) BR-14) và **kiểm từng thùng**: lỗi thật → ghi giảm có duyệt ([20](../../warehouse/20-inventory-control/README.md) §4.3) tham chiếu hồ sơ; không thấy lỗi → gỡ cách ly; ghi kết quả kiểm vào hồ sơ (§4.10 bước 40). Release **shipment giao bù theo khiếu nại** (§4.10 bước 41). *(✅ 10/12/2026)* Release **shipment giao lại** sau khi Sale quyết giao lại (riêng, hoặc cùng lần release của đợt sau) và **shipment giao bù** cùng đợt sau (§4.15, §4.16). Theo dõi bảng sức chứa kho và **nhận thông báo** khi Đơn sản xuất được gửi về kho mình ([06](../../warehouse/06-warehouse-map-slotting/README.md) §4.6). Cách ly và ghi giảm thùng lỗi của Đơn sản xuất — hệ thống báo Điều phối sản xuất để lập Đơn sản xuất bù (§4.13). Báo Sale khi thiếu thùng mà không phân bổ lại được; **được báo** khi Sale thực hiện hướng khách chọn trên thẻ thiếu thùng (§4.14) *(✅ 2026-11-28)*. Xem dashboard bán hàng. |
| **Kế toán (Accountant)** | **Duyệt / từ chối đơn treo vì tín dụng** ([15](../15-payment/README.md) §4.3); hoàn tiền; đối soát; **xem chi tiết & lịch sử đơn (chỉ đọc)** *(Quyết định 21/10/2026)*; xem đợt giao gắn đợt thanh toán **đã giao ngày nào / chưa giao** (§5.5, *✅ 2026-11-29*) |
| **Tài xế (Driver)** *(thêm 10/12/2026 — XR-1)* | Không thao tác trên đơn. Ghi trên app các **mốc hành trình** và **kết quả giao từng shipment** — POD, từng thùng nhận / từ chối / thiếu, lý do giao thất bại kèm ảnh ([09](../../warehouse/09-shipping/README.md) BR-50, BR-51); module này lấy kết quả đó để tính đơn, đợt giao, ca giao thất bại (§4.15) và thẻ giao thiếu (§4.16) |
| **Nhân viên kho (Warehouse Staff)** | Nhận lệnh xuất; lấy nguyên thùng theo LPN; kiểm đủ thùng & dán nhãn giao hàng; bàn giao; nhập kho thành phẩm (theo thùng) theo Đơn sản xuất và nhập hàng hoàn — kể cả thùng khiếu nại theo mã RMA, chỉ thùng trong hồ sơ ([03](../../warehouse/03-receipt/README.md)) |
| **Đơn vị sản xuất** *(ngoài hệ thống — xưởng của công ty hoặc đối tác ngoài)* | Nhận phiếu Đơn sản xuất kèm **file mô tả thiết kế** và bộ file của design snapshot qua kênh kết nối; **tự dựng bản in** từ file mô tả (lề tràn, đường bế, mép dán, tách màu — [12](../12-product-design/README.md) §3, *✅ Chốt lại 2026-12-01*); xác nhận nhận đơn và ngày hoàn thành dự kiến; in **mẫu thử** khi đơn cần duyệt mẫu in; sản xuất, đóng thùng đúng số chuẩn, giao về **đúng kho nhận** |
| **Khách hàng sỉ** | Xem đơn, hợp đồng, các đợt thanh toán, **lịch giao và tình trạng từng đợt giao** — kèm các đợt thanh toán gắn đợt đó (*✅ 2026-11-29*) — trên cổng (trạng thái rút gọn, §5.2); **theo dõi giao hàng** theo từng chuyến: **mã chuyến, biển số, tên tài xế**, các mốc hành trình (*✅ 10/12/2026 — XR-2, XR-4*). **Duyệt mẫu in** hoặc **yêu cầu in lại** kèm ghi chú (trên sàn — mục mẫu thiết kế của tôi, [13](../13-catalog/README.md) — hoặc thẻ hành động trong [chat](../16-sales-chat/README.md)). **Gửi yêu cầu huỷ** trên trang đơn ở cổng — *(✅ 2026-12-03)* "qua chat" nghĩa là lối từ hội thoại về đơn mở đúng hộp đó; yêu cầu và kết quả hiện lại thành **thẻ** trong hội thoại ([16](../16-sales-chat/README.md) §4.6 bước 15). *(✅ 10/12/2026 — KN-1, KN-5, KN-7, KN-8)* **Gửi hồ sơ khiếu nại** (trang đơn, hoặc lối từ chat) trong thời hạn khiếu nại — chọn thùng đã nhận, loại lỗi, số cái lỗi ước tính, 1–10 ảnh / video; bổ sung khi Sale yêu cầu; bấm **Đồng ý / Không đồng ý** đề xuất trên thẻ "Khiếu nại"; **tự gửi thùng lỗi** về kho xuất kèm mã RMA; rút hồ sơ (§4.10). **Chọn hướng xử lý khi đơn thiếu thùng** trên thẻ "Đơn thiếu N thùng" (trong chat hoặc trên trang đơn — §4.14) *(✅ 2026-11-28)*. **Chọn giao bù hoặc bớt** trên thẻ "Giao thiếu N thùng" (§4.16) *(✅ 10/12/2026)*. |
| **Hệ thống** | Hợp nhất trạng thái từ Payment / Đơn sản xuất / Receipt / Picking / Kiểm thùng & Dán nhãn / Shipping — kể cả kết quả giao và mốc hành trình **tài xế ghi trên app** (Quản lý kho sửa / nhập thay) ở [09](../../warehouse/09-shipping/README.md) *(✅ 10/12/2026 — XR-3, XR-4)*. **Gợi ý kho xuất** và hiện **còn trống dự kiến** của các kho; **cảnh báo sức chứa** (với Sale chỉ là cảnh báo trong hộp chọn kho — *✅ 2026-11-29*); đổi kho xuất thì cho **ước tính tải** hiện hành **hết hiệu lực** (BR-35). Kiểm tồn và giữ đủ số thùng của dòng tại kho xuất; **tính thùng đã giữ cho từng đợt giao** (đợt sớm nhất trước) và trạng thái hiển thị của đợt (§5.5). Không dùng ngày bắt đầu cửa sổ giao làm điều kiện bàn giao. **Sinh cảnh báo trễ** (§4.12). Khi Điều phối sản xuất gửi Đơn sản xuất: **kiểm lại file in, xuất phiếu và gửi qua kênh** của đơn vị sản xuất, báo Quản lý kho của kho nhận và Sales Manager. **Cảnh báo vượt số lần in mẫu miễn phí**. Giữ hàng nhập theo Đơn sản xuất cho đơn liên quan khi cất hàng xong. Đóng yêu cầu huỷ không còn quyết được. **Lập nội dung thẻ "Đơn thiếu N thùng"** từ đơn (số thùng thiếu, hệ quả tiền / ngày của từng hướng) và cho thẻ **hết hiệu lực** khi tình huống không còn (§4.14). *(✅ 10/12/2026 — GT-4, GT-9, GT-11 … GT-14)* **Mở ca giao thất bại** khi shipment `Delivery Failed` (tự đóng khi giao lại tại chỗ thành công), gắn **cờ "Giao thất bại — chờ xử lý"** cho đợt và chặn release các đợt sau (không treo đơn), giữ hàng hoàn cho ca, **nhắc Sale** khi quá hạn khách trả lời (N ngày từ ngày giao thất bại lần đầu, mặc định 7) — không tự chấm dứt, không tự nhắn khách (§4.15). **Lập thẻ "Giao thiếu N thùng"** khi giao có ngoại lệ do bên bán, tính ngưỡng thiếu nhỏ, chọn sẵn hướng bớt khi ≤ ngưỡng / quá hạn / không còn đợt sau (§4.16). *(✅ 10/12/2026 — KN-1, KN-3, KN-8)* **Chặn gửi hồ sơ khiếu nại** quá thời hạn của shipment và trên đơn `Completed` / `Closed`; báo Sale phụ trách khách và Quản lý kinh doanh khi có hồ sơ mới; đăng và cập nhật **thẻ "Khiếu nại"** ([16](../16-sales-chat/README.md) BR-25); **cấp mã RMA** khi khách đồng ý đề xuất (§4.10). Tự hoàn tất (không khi còn hồ sơ khiếu nại chưa đóng) và tự đóng đơn mỗi đêm. Thông báo Điều phối sản xuất / Sale / Sales Manager / Quản lý kho. |

---

## 3. Input / Output

### Input

| Nguồn | Dữ liệu |
|-------|---------|
| [14 Quote, Order & Contract](../14-cart-and-order/README.md) | Đơn và hợp đồng (dòng hàng kèm **ngày giao khách yêu cầu** của từng dòng, dòng phí khuôn / bản in, dòng phí vận chuyển, thuế VAT từng dòng, địa chỉ, tổng tiền có thuế, lịch thanh toán (kèm đợt giao gắn kèm, nếu có), **lịch giao** (các đợt, cửa sổ giao, số thùng từng SKU), **số lần in mẫu miễn phí**); đơn chuyển `Confirmed` |
| [15 Payment](../15-payment/README.md) | Trạng thái các đợt thanh toán, huỷ phiếu thu, vị thế tín dụng, số tiền phải hoàn / đã hoàn |
| [20 Inventory Control](../../warehouse/20-inventory-control/README.md) | Tồn khả dụng theo SKU riêng / kho, theo **số thùng** (từng thùng LPN, mỗi thùng đúng số cái chuẩn); kết quả giữ hàng |
| [06 Warehouse Map & Slotting](../../warehouse/06-warehouse-map-slotting/README.md) | **Bảng sức chứa kho** từng kho (m³): sức chứa, đang chiếm, sắp về, **còn trống dự kiến** |
| [01 Product Creation](../../warehouse/01-product-creation/README.md) | Quy cách thùng của SKU (số cái / thùng, kích thước D × R × C → thể tích thùng) |
| Danh mục **Đơn vị sản xuất** (Điều phối sản xuất khai báo) | Tên, mã, liên hệ nhận đơn, **kênh kết nối** (phiếu PDF / email; API là phạm vi sau), **thời gian sản xuất chuẩn** (số ngày — dùng cho cảnh báo, §4.12) |
| [03 Receipt](../../warehouse/03-receipt/README.md) | Số thùng thành phẩm đã nhập theo từng Đơn sản xuất (thùng lệch số chuẩn không nhận); phiếu nhập Hàng hoàn — kể cả phiếu tham chiếu **hồ sơ khiếu nại / mã RMA** (*✅ 10/12/2026 — KN-8*) |
| [12 Design Management](../12-product-design/README.md) | Design snapshot của SKU riêng và bộ file chốt khi bản thiết kế được duyệt — **file mô tả thiết kế**, ảnh xem trước, đặc tả — đính kèm Đơn sản xuất |
| [07](../../warehouse/07-picking/README.md)/[08](../../warehouse/08-packing/README.md)/[09](../../warehouse/09-shipping/README.md) | Cập nhật picked / short, packed (đã kiểm đủ thùng & dán nhãn giao hàng), đã bàn giao; theo từng chuyến: **mã chuyến, biển số, tên tài xế, các mốc hành trình** (kèm thời điểm); kết quả giao từng shipment — từng thùng nhận / từ chối / thiếu, lý do giao thất bại — tài xế ghi trên app, Quản lý kho sửa / nhập thay *(✅ 10/12/2026 — XR-2 … XR-4)* |
| Khách / Sale | Yêu cầu huỷ (kèm mã lý do), **hồ sơ khiếu nại** (*✅ 10/12/2026* — bảng dưới) và câu trả lời **Đồng ý / Không đồng ý** đề xuất của Sale, đổi địa chỉ, **duyệt mẫu in / yêu cầu in lại theo từng SKU** (*✅ 2026-12-03*), **hướng xử lý thiếu thùng khách chọn trên thẻ** và lệnh **Thực hiện** của Sale (§4.14); *(✅ 10/12/2026)* **nhóm lỗi và quyết định của Sale** trên ca giao thất bại (§4.15); **hướng khách chọn trên thẻ "Giao thiếu N thùng"** và lệnh Thực hiện (§4.16) |
| [20 Inventory Control](../../warehouse/20-inventory-control/README.md) — điều chỉnh tồn | Điều chỉnh ghi giảm `DAMAGED` đã duyệt của thùng thuộc lô một Đơn sản xuất — căn cứ lập **Đơn sản xuất bù** (§4.13); *(✅ 10/12/2026 — KN-8)* kết quả kiểm từng thùng khiếu nại — ghi giảm có duyệt tham chiếu hồ sơ khiếu nại, hoặc gỡ cách ly |

**Hồ sơ khiếu nại (Claim)** *(✅ 10/12/2026 — KN-1, KN-2, KN-5, KN-7 … KN-9; §4.10, §5.9)* — dữ liệu của một hồ sơ:

| Trường | Nội dung | Ai nhập |
|--------|----------|---------|
| Đơn, **shipment** | Một shipment đã giao của đơn; **ngày giao** của shipment là mốc tính thời hạn khiếu nại (⚠️ KN-12) | Khách / Sale (gửi thay) |
| **SKU** | SKU riêng của khách của các thùng khiếu nại | Khách / Sale |
| **Danh sách thùng (LPN)** | Chọn từ các thùng khách đã nhận của shipment (shipment `Delivered`, hoặc thùng `RECEIVED` của `Delivered with Exceptions`), hoặc quét / nhập mã LPN; thùng khác không nhận | Khách / Sale |
| **Loại lỗi** (bắt buộc) | `PRINT_DEFECT`, `PRODUCTION_DEFECT`, `SHORT_COUNT`, `MIXED_SKU`, `CONCEALED_DAMAGE` (§4.10 bước 37) | Khách / Sale |
| **Số cái lỗi ước tính** | Chỉ là thông tin; giải quyết theo nguyên thùng (KN-9) | Khách / Sale |
| **Ảnh / video** | **1–10** tệp — ảnh nhãn thùng và ảnh lỗi; thêm khi Sale yêu cầu bổ sung | Khách (Sale khi gửi thay) |
| Người gửi | Khách, hoặc Sale gửi thay — ghi "làm hộ"; thời điểm gửi | Hệ thống |
| **Đề xuất** | Hướng (**in bù** / **bớt**) và **số thùng chấp nhận**; mỗi lần đề xuất và câu trả lời **Đồng ý / Không đồng ý** của khách (bằng chứng) | Sale / Khách |
| Lý do từ chối | Khi Sale từ chối cả hồ sơ, hoặc phần thùng Quản lý kho thấy không lỗi; khách thấy (⚠️ KN-13) | Sale |
| **Mã RMA** | Cấp khi khách đồng ý đề xuất; kèm địa chỉ kho xuất để gửi thùng về (⚠️ KN-16) | Hệ thống |
| **Kết quả kiểm từng thùng** | Phiếu nhập Hàng hoàn tham chiếu hồ sơ; từng thùng: đã về / chưa về, **lỗi xác nhận** (phiếu ghi giảm) hoặc **không thấy lỗi** (gỡ cách ly) | Quản lý kho |
| Kết quả giải quyết | Số thùng in bù (shipment giao bù, Đơn sản xuất bù nếu có) hoặc bớt; số thùng bị từ chối | Sale / Hệ thống |
| Trạng thái, lịch sử | Vòng đời §5.9 | Hệ thống |

### Output

| Kết quả | Dùng bởi |
|---------|----------|
| **Trạng thái đơn hợp nhất** + dòng thời gian sự kiện | Khách, Sale, kho, kế toán |
| **Thông tin theo dõi giao hàng cho khách** — theo từng chuyến: mã chuyến, biển số, tên tài xế, các mốc hành trình kèm thời điểm (§5.2) *(✅ 10/12/2026 — XR-2, XR-4)* | Khách (trang đơn trên cổng, thông báo "xe đã rời kho") |
| **Kho xuất** của đơn | 20, 07, 03 (kho nhận của Đơn sản xuất), 06 (sắp xuất) |
| **Giữ hàng** theo SKU riêng, theo số thùng (nguyên thùng), tại kho xuất, cho đơn `Confirmed` | [20 Inventory Control](../../warehouse/20-inventory-control/README.md) |
| **Đơn sản xuất** (kèm **đợt giao**, ngày cần hàng; loại thường / **bù** — §4.13) + phiếu Đơn sản xuất (PDF) kèm file mô tả thiết kế của snapshot, gửi qua kênh của đơn vị sản xuất | Đơn vị sản xuất; [03 Receipt](../../warehouse/03-receipt/README.md) (nhập kho theo Đơn sản xuất); [06](../../warehouse/06-warehouse-map-slotting/README.md) (phần "sắp về" của bảng sức chứa) |
| **Mẫu in chờ duyệt** (ảnh / video từng vòng, **nhóm theo SKU** — *✅ 2026-12-03*) | Khách ([13](../13-catalog/README.md) trang **"Mẫu in chờ duyệt"** trong mẫu thiết kế của tôi, [16](../16-sales-chat/README.md) thẻ hành động do hệ thống tự đăng); **thông báo trong app và email** cho khách khi mở vòng, khi thêm ảnh / video và khi nhắc (§4.3 bước 9, 9a) |
| **Hàng đợi việc mẫu** — Đơn sản xuất cần tải vòng 1 / đang chờ khách / khách gửi lại SKU (§4.3 bước 9a, *✅ 2026-12-03*) | Điều phối sản xuất |
| **Lệnh xuất kho (release)** — danh sách thùng (LPN) đã phân bổ, kèm chỉ định lấy về **khu chờ xuất** (`STAGING`) hay thẳng **khu xuất hàng** (`DISPATCH`) | [07 Picking](../../warehouse/07-picking/README.md) |
| **Yêu cầu huỷ** và quyết định | Khách, Sale |
| **Tiền hoàn / phí huỷ** khi huỷ, đóng phần còn lại, chấm dứt ca giao thất bại; tiền của **bớt** theo khiếu nại (⚠️ KN-17 — chốt ở đợt 4) | [15 Payment](../15-payment/README.md) |
| **Ca giao thất bại** (§4.15, §5.7) *(✅ 10/12/2026 — thay bản 2026-12-01)*: shipment giao thất bại, lý do và ảnh tài xế ghi, **nhóm lỗi** Sale ghi (kèm ghi chú căn cứ), quyết định (giao lại riêng / giao kèm đợt sau / giao lại tới địa chỉ mới / giữ hàng chờ khách nhận / chấm dứt), **phí giao thất bại** (chưa thuế, chứng từ tuỳ chọn, thuế suất ngày quyết định) hoặc **phí huỷ** kèm bên chịu phí và căn cứ chấm dứt, ngày giao thất bại và hạn trả lời, người, thời điểm, ghi chú | [15 Payment](../15-payment/README.md) (khoản phí giao thất bại — BR-35; đợt thanh toán đến hạn khi giữ hàng chờ khách — BR-34; tiền khi chấm dứt); [07](../../warehouse/07-picking/README.md) / [09](../../warehouse/09-shipping/README.md) (shipment giao lại, lịch hẹn mới — 09 BR-43); [21 E-invoice](../21-e-invoice/README.md) (dòng phí — ⚠️ GT-17); Sale, Kế toán |
| **Bớt theo hồ sơ khiếu nại** *(✅ 10/12/2026 — KN-7; thay "trả hàng được duyệt hoàn tiền")* (thùng bớt, shipment chứa các thùng đó) — để lập nháp hoá đơn điều chỉnh giảm khi thùng đã có hoá đơn; in bù không đổi hoá đơn (⚠️ KN-17) | [21 E-invoice](../21-e-invoice/README.md) |
| **Hồ sơ khiếu nại** (§4.10, §5.9) *(✅ 10/12/2026)* — trạng thái, đề xuất và câu trả lời của khách, **mã RMA** và địa chỉ kho xuất, kết quả kiểm từng thùng, kết quả giải quyết (in bù / bớt / từ chối kèm lý do); **shipment giao bù** theo khiếu nại | Khách (trang đơn §5.2; [16](../16-sales-chat/README.md) thẻ "Khiếu nại" — 16 BR-25); Sale phụ trách khách, Quản lý kinh doanh (được báo khi có hồ sơ mới); Quản lý kho của kho xuất (phiếu Hàng hoàn — [03](../../warehouse/03-receipt/README.md) BR-14; release shipment giao bù); [20](../../warehouse/20-inventory-control/README.md) (ghi giảm tham chiếu hồ sơ); Điều phối sản xuất (Đơn sản xuất bù — §4.13 bước 54b); [15](../15-payment/README.md), [21](../21-e-invoice/README.md) (bớt — ⚠️ KN-17) |
| **Dashboard bán hàng** — đơn & **doanh số (đơn đã ký)** theo ngày, SKU bán chạy, đơn theo trạng thái (§4.11) | Sales Manager, Kế toán, Quản lý kho, System Admin |
| **Lịch sản xuất** — mọi Đơn sản xuất đang mở theo ngày cần hàng, kèm đơn / đợt giao, ngày hoàn thành dự kiến, cờ trễ (§4.12) | Điều phối sản xuất, Sale, Sales Manager, Quản lý kho (kho của mình) |
| **Cảnh báo trễ** — `AT_RISK`, `PRODUCTION_LATE`, `PO_NEEDED`, `DELIVERY_LATE` (§4.12) | Điều phối sản xuất (trừ `DELIVERY_LATE`), Sale, Sales Manager; Quản lý kho (đợt giao trễ) |
| **Lịch sử dời cửa sổ giao** — đợt, cửa sổ cũ / mới, mã lý do, bằng chứng khách đồng ý, người, thời điểm (BR-28) | Sale, Sales Manager, Kế toán; khách thấy lịch giao hiệu lực |
| **Thẻ "Đơn thiếu N thùng"** — đợt giao, SKU và số thùng thiếu, ba hướng (*✅ Chốt lại 2026-11-29*, bỏ huỷ đơn) kèm hệ quả tiền / ngày; **lựa chọn của khách** (ai, lúc nào, hướng — bằng chứng), người và thời điểm **Thực hiện**, trạng thái thẻ (§4.14, §5.6) | Khách ([16](../16-sales-chat/README.md) thẻ hành động, trang đơn §5.2); Sale, Sales Manager (trang đơn, lịch sử đơn); Quản lý kho của kho xuất, Điều phối sản xuất (được báo khi Sale thực hiện) |
| **Thẻ "Giao thiếu N thùng"** (§4.16, §5.8) *(✅ 10/12/2026)* — shipment, đợt, SKU và số thùng thiếu do bên bán (bị từ chối trong tiêu chí / thiếu), ngưỡng thiếu nhỏ, hướng (giao bù kèm đợt nào / bớt) kèm hệ quả tiền, hạn chọn, lựa chọn của khách (bằng chứng) hoặc hướng chọn sẵn, người và thời điểm Thực hiện; **shipment giao bù** của đợt cũ | Khách ([16](../16-sales-chat/README.md) thẻ hành động, trang đơn §5.2); Sale; Quản lý kho của kho xuất (release giao bù cùng đợt sau); [15](../15-payment/README.md) (đợt `AFTER_DELIVERY` tách theo giá trị, giảm khi bớt — BR-34); Điều phối sản xuất (Đơn sản xuất bù khi thiếu tồn) |

---

## 4. Luồng nghiệp vụ từng bước (Step-by-step)

### 4.1. Tiếp nhận đơn đã xác nhận

1. Đơn từ [14](../14-cart-and-order/README.md) vào xử lý khi `Confirmed`: hợp đồng `Signed`, mọi đợt `ON_SIGNING` đã thu đủ ([15](../15-payment/README.md)), không bị treo tín dụng. Trước đó (`Draft`, `Pending Contract`, `Pending Payment`) đơn chỉ được theo dõi, chưa chọn kho xuất, chưa giữ hàng. *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D113](../../open-questions/README.md))* Đơn vừa `Confirmed` ~~thì hệ thống **báo ngay** Sale phụ trách khách (quy tắc chung) **chọn kho xuất**~~ *(✅ Chủ dự án chốt 2026-12-06 — [open-questions D149](../../open-questions/README.md))*: theo bất kỳ lối nào (thu đủ tiền khi ký, không có tiền khi ký, Kế toán duyệt tín dụng) thì **hệ thống tự chọn kho xuất** theo báo giá (§4.2 bước 2); chỉ khi không chọn được, hệ thống **báo ngay** Sale phụ trách khách (quy tắc chung) **chọn kho xuất**; lượt quét mỗi giờ giữ lại làm lưới an toàn. Đơn chưa có kho xuất thì trang đơn nêu bước tiếp theo **"Chọn kho xuất"** ở đầu trang cho người có quyền.

### 4.2. Chọn kho xuất, kiểm tồn & release

2. **Chọn kho xuất** — mỗi đơn có **đúng một kho xuất** (BR-22). Khi đơn `Confirmed`, hệ thống ~~hiện cho Sale, theo từng kho: **tồn khả dụng** (số thùng) của từng SKU riêng trong đơn và **còn trống dự kiến** (m³) theo bảng sức chứa kho~~ tính, theo từng kho, **tồn khả dụng** (số thùng) của từng SKU riêng trong đơn và **còn trống dự kiến** (m³) theo bảng sức chứa kho ([06](../../warehouse/06-warehouse-map-slotting/README.md)) — Sale chỉ thấy kết quả qua **hộp chọn kho** dưới đây *(✅ Chốt lại 2026-11-29)*; hệ thống **gợi ý** theo thứ tự ưu tiên *(✅ Đã chốt 2026-11-05 — [open-questions C3](../../open-questions/README.md))*:
   1. kho **đang có đủ hàng** (tồn khả dụng đủ số thùng) cho mọi dòng của đơn;
   2. rồi tới kho **còn chỗ** (còn trống dự kiến) cho phần phải sản xuất — còn trống dự kiến không nhỏ hơn thể tích phần phải sản xuất; kho **còn trống dự kiến lớn hơn** trước. Kho chưa tính được thể tích phần phải sản xuất (thiếu kích thước thùng) hoặc chưa tính được bảng sức chứa coi như không còn chỗ;
   3. rồi tới các kho còn lại. Trong mỗi nhóm, sau các tiêu chí trên: kho có **nhiều thùng khả dụng hơn** trước, rồi theo **mã kho**.

   *(✅ Đã chốt 2026-11-15: thứ tự chi tiết của gợi ý.)*

   **Kho của báo giá thành kho xuất** *(✅ Chủ dự án chốt 2026-12-06 — [open-questions D149](../../open-questions/README.md))* — đơn vừa `Confirmed` (cả ba lối: thu đủ tiền khi ký, không có tiền khi ký, Kế toán duyệt tín dụng) thì **hệ thống tự chọn kho dự kiến xuất của báo giá gốc của đơn** ([14](../14-cart-and-order/README.md) BR-33; không bao giờ báo giá bổ sung) làm kho xuất, rồi giữ hàng ở đó theo từng đợt giao (bước 3) — **kể cả khi kho khác nhiều hàng hơn**; thứ tự gợi ý ở trên không dùng cho lần chọn này. Phần thiếu đi Đơn sản xuất như cũ (bước 5). Người chọn ghi là Sale phụ trách của báo giá, không có thì người lập, rồi người gửi báo giá.
   - Báo giá **không có kho**, kho **không còn hoạt động**, hoặc việc chọn **bị từ chối** → Sale chọn tay như dưới đây và được báo (§4.1); việc xác nhận đơn và phiếu thu không bị ảnh hưởng.
   - Đơn `Confirmed` trước thay đổi không được chọn bù; đơn trở lại `Confirmed` khi gỡ treo (không qua Kế toán duyệt tín dụng) mà chưa có kho xuất thì Sale chọn tay.

   **Sale chọn kho xuất** *(khi hệ thống không tự chọn được, hoặc khi đổi kho)*. Chỉ báo còn hàng trên sàn tính theo **mọi kho** ([13](../13-catalog/README.md) BR-07), nên có thể khác hàng có sẵn ở kho xuất được chọn.

   **Hộp chọn kho** *(✅ Chốt lại 2026-11-29 — thay "hiện cho Sale tồn khả dụng và còn trống dự kiến (m³) theo bảng sức chứa kho")* — Sale vẫn là người chọn, theo cùng thứ tự gợi ý ở trên, nhưng hộp chọn chỉ nêu điều Sale cần để quyết:
   - mỗi kho **một dòng**, đúng thứ tự gợi ý: "Kho A — có sẵn 40/60 thùng; thiếu 20 thùng phải sản xuất"; kho đứng đầu gắn nhãn **"Gợi ý"**;
   - **không hiện bảng m³** — hệ thống **không gửi** các số m³ sức chứa cho người không có quyền xem sức chứa, không chỉ ẩn trên màn; Sale không xem bảng sức chứa kho ([06](../../warehouse/06-warehouse-map-slotting/README.md) §4.6);
   - nhắc **điều kiện đổi kho** (dưới đây), và cho biết kho đã bị **khoá** vì đã gửi Đơn sản xuất để Sale biết trước khi bấm;
   - chọn kho khác kho gợi ý trong khi kho gợi ý đang có hàng của khách → hệ thống **hỏi xác nhận**, vì số thùng đó sẽ không dùng cho đơn này.
   - Thể tích phần phải sản xuất (số thùng thiếu × thể tích thùng) lớn hơn còn trống dự kiến của kho được chọn → **cảnh báo** Sale "Kho có thể không đủ chỗ — hỏi Điều phối sản xuất trước khi chọn", không chặn (BR-25).
   - Hàng dư của SKU nằm ở kho khác kho xuất **không dùng cho đơn này**; không có chuyển kho.
   - *(✅ 2026-12-06, D149)* Đơn đã có kho xuất theo báo giá thì hộp chọn **chọn sẵn kho đó** và nhắc **"Phí đã tính theo kho X"**; đổi sang kho khác không bắt buộc lý do, **phí vận chuyển không đổi**.
   - **Đổi kho xuất** chỉ được khi đơn chưa có hàng giữ và chưa có Đơn sản xuất nào từ `Sent` trở đi; đổi kho thì đổi kho nhận của các Đơn sản xuất chưa gửi (`Draft`). *(✅ 2026-11-29)* Đổi kho thì **ước tính tải** hiện hành của đơn (do Quản lý kho của kho cũ lập — bước 4) **hết hiệu lực** (chuyển sang "đã bị thay", không thêm trạng thái mới); màn đơn ghi "ước tính cũ theo kho X, cần ước tính lại" và Quản lý kho của kho mới ước tính lại (BR-35).

   > ✅ Đã chốt 2026-11-05: kho xuất chỉ đổi được trước khi có hàng giữ / Đơn sản xuất đã gửi. Xem [open-questions](../../open-questions/README.md).
3. **Kiểm tồn & giữ hàng** — hệ thống kiểm **tồn khả dụng của SKU riêng tại kho xuất** cho từng dòng — có thể còn **hàng dư** từ đơn trước hoặc **hàng trả** đã đưa lại tồn khả dụng — và **giữ phần có sẵn** cho đơn ([20](../../warehouse/20-inventory-control/README.md)). Luôn kiểm tồn trước khi lập Đơn sản xuất.
   - **Giữ theo số thùng** — dòng đơn tính bằng số thùng và mọi thùng đúng số cái chuẩn của SKU, nên giữ hàng cho dòng cần N thùng = **chọn đủ N thùng (LPN)** của SKU tại kho xuất, ưu tiên **FIFO** theo ngày nhập (BR-21). Có sẵn ít hơn N thùng thì giữ hết số thùng có sẵn; phần còn lại (tính theo thùng) là phần thiếu.
   - **Theo đợt giao** *(✅ Đã chốt 2026-11-07)* — thùng đã giữ cho dòng được **tính cho đợt giao sớm nhất trước** (theo thứ tự đợt của lịch giao — [14](../14-cart-and-order/README.md) BR-23); phần thiếu được tính **riêng cho từng đợt**. Hàng nhập về sau (theo Đơn sản xuất, hàng trả) cũng bù vào đợt sớm nhất còn thiếu. Đơn một đợt thì như cũ.
4. **Hình thức giao** — **mọi đơn giao nguyên chuyến**: kho dùng **xe tải của công ty**, tài xế của công ty (*✅ 10/12/2026 — XR-0; trước đây thuê nguyên xe ngoài*), và lập **kế hoạch xếp hàng 3D** theo kích thước / khối lượng thùng ([09](../../warehouse/09-shipping/README.md)); một xe có thể chở nhiều đơn của cùng kho (*chốt lại 2026-12-01:* khi công tắc ghép đơn tắt — mặc định — chỉ nhiều đơn của cùng khách tới cùng địa chỉ — [09](../../warehouse/09-shipping/README.md) BR-34). **Không có bước chọn cách giao** (BR-16).
   > ✅ Đã chốt 2026-11-05: bỏ hình thức gửi kiện qua hãng; khách không chọn hình thức giao hay hãng trên cổng khách hàng. Phí vận chuyển là **dòng phí vận chuyển** trên báo giá / đơn / hợp đồng ([14](../14-cart-and-order/README.md) BR-20); ~~do Sale nhập, hệ thống không tự tính~~ *(chốt lại 2026-12-01: tổng phụ phí theo thùng Sale đặt, hệ thống gợi ý từ ngân sách xe)*.

   - **Ước tính tải** *(✅ Chốt lại 2026-11-29 — thay "Sale / Quản lý kho ước tính tải")* — **Quản lý kho của kho xuất** ước tính số thùng, m³, kg và số xe dự kiến cho **cả đơn** hoặc cho **một đợt giao** của đơn, từ khi đơn `Confirmed` và đã có kho xuất ([09](../../warehouse/09-shipping/README.md) §4.0). Ước tính **chỉ để tham khảo**: không bước nào của đơn chờ hay kiểm ước tính. Quản lý kho của kho khác không ước tính được đơn này. Sale không ước tính và không xem ước tính: điều Sale cần để trả lời khách là **kho xuất** và **ngày giao dự kiến**, không phải số xe (BR-35).
5. **Kết quả kiểm tồn:**
   - **Đủ hàng** — đợt giao kế tiếp đã giữ đủ thùng → *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D113](../../open-questions/README.md))* hệ thống **báo Quản lý kho của kho xuất** (đợt đủ hàng chờ xuất kho); nút **Xuất kho** chỉ hiện khi đợt kế tiếp đã giữ đủ thùng, chưa đủ thì nêu lý do (đã giữ bao nhiêu / cần bao nhiêu thùng). **Quản lý kho của kho xuất release** đơn → đơn `Ready to Fulfill` (đã xuất kho): hàng giữ được phân bổ vào **các thùng (LPN) cụ thể** (bin, lô) ([20](../../warehouse/20-inventory-control/README.md)), tạo tác vụ lấy hàng và giao người → [Picking](../../warehouse/07-picking/README.md).
   - **Thiếu hàng** → đợt giao thiếu hiện trong danh sách **đợt giao còn thiếu** của lịch sản xuất (§4.12); *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D113](../../open-questions/README.md))* kho xuất được chọn (hệ thống theo báo giá hoặc Sale) mà đợt còn thiếu thì hệ thống **báo Điều phối sản xuất**; trang đầu của Điều phối sản xuất có hàng việc **"Cần lập đơn sản xuất"** và trang đơn có lối **lập Đơn sản xuất** cho đợt thiếu; **Điều phối sản xuất** lập **Đơn sản xuất** cho phần thiếu (§4.3); khi Đơn sản xuất được gửi (`Sent`) → đơn `Awaiting Stock`. Khách không muốn chờ sản xuất thì Sale giảm số thùng với khách (theo quy tắc sửa đơn §4.7). Sale báo khách và **dời cửa sổ giao** (§4.5) nếu trễ so với lịch giao.
   - **Đơn nhiều đợt giao** — "đủ hàng / thiếu hàng" ở trên xét cho **đợt giao kế tiếp** (đợt sớm nhất chưa bàn giao): đợt 1 đủ thì đơn `Ready to Fulfill` dù đợt sau còn thiếu. Phần thiếu của các đợt sau được Điều phối sản xuất lập Đơn sản xuất **dần theo từng đợt**; hệ thống nhắc bằng cảnh báo `PO_NEEDED` (§4.12).

### 4.3. Đơn sản xuất (Production Order)

Đơn sản xuất là **một chứng từ chung** cho mọi đơn vị sản xuất (xưởng của công ty hoặc đối tác ngoài); quy trình không phân nhánh theo loại đơn vị, chỉ khác **kênh kết nối** khai báo trong danh mục **Đơn vị sản xuất** (tên, mã, liên hệ nhận đơn, kênh kết nối: phiếu PDF / email ở giai đoạn này; API là phạm vi sau; **thời gian sản xuất chuẩn** — số ngày từ khi gửi đơn tới khi hàng về kho, dùng cho cảnh báo §4.12).

> ⚠️ Giả định: thời gian sản xuất chuẩn mặc định **14 ngày** (cấu hình chung), Điều phối sản xuất chỉnh theo từng đơn vị sản xuất. Xem [open-questions B44](../../open-questions/README.md).

> ✅ Đã chốt 2026-11-05, cập nhật 2026-11-07: danh mục Đơn vị sản xuất do **Điều phối sản xuất** khai báo và duy trì (trước đây Sales Manager). Xem [open-questions](../../open-questions/README.md).

6. **Lập Đơn sản xuất** (`Draft`) — **Điều phối sản xuất lập, chỉ từ đơn bán**, cho phần thiếu của **một đợt giao**: đơn `Confirmed` thiếu thành phẩm sau khi đã kiểm tồn SKU riêng tại kho xuất (bước 3); Điều phối sản xuất chọn đợt giao (từ danh sách đợt giao còn thiếu — §4.12), hệ thống điền sẵn các dòng thiếu của đợt đó. Đơn nhiều đợt thì lập dần cho từng đợt, không cần lập hết khi đơn vừa `Confirmed`. *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D113](../../open-questions/README.md))* Đơn **chưa có kho xuất** thì chưa lập được Đơn sản xuất (kho nhận = kho xuất của đơn); danh sách cần lập xếp các đơn đó vào nhóm **"Chờ Sale chọn kho xuất"** kèm Sale phụ trách. Không có Đơn sản xuất bổ sung tồn; **Đơn sản xuất bù** cho hàng lỗi vẫn gắn đơn bán (§4.13). *(✅ Chốt lại 2026-12-04 — vòng đời mới)* Sản phẩm hoặc quy cách gốc của SKU **ngừng xuất bản** sau khi đơn đã tạo **không chặn** lập, gửi Đơn sản xuất cho đơn đó — đơn đang chạy đi tiếp ([01](../../warehouse/01-product-creation/README.md) BR-04).

   | Phần | Nội dung |
   |------|----------|
   | **Đầu đơn** | Mã; **loại** — thường / **bù** (§4.13; Đơn sản xuất bù kèm tham chiếu Đơn sản xuất gốc và phiếu điều chỉnh ghi giảm); **đơn bán liên quan**; **đợt giao** (đúng một đợt của lịch giao); khách; **đơn vị sản xuất** (chọn từ danh mục); **kho nhận = kho xuất của đơn bán** (không sửa riêng); **ngày cần hàng** — mặc định = **hạn giao X của đợt giao − N ngày** (N cấu hình `stockflow.order.production.need-by-lead-days`, mặc định 3; sớm hơn hôm nay thì lấy hôm nay — *✅ 2026-12-04, D140*; trước đây = ngày bắt đầu cửa sổ giao) (BR-26); người lập; **người gửi** *(✅ Chốt lại 2026-11-20; Đơn sản xuất gửi trước ngày này còn ghi người duyệt)* |
   | **Dòng** | **SKU riêng của khách**; **số thùng** = phần thiếu của dòng đơn trong đợt giao đó; số cái / thùng; **tổng số cái** = số thùng × số cái / thùng (để đơn vị sản xuất đóng đúng số chuẩn mỗi thùng); quy cách thùng; **file mô tả thiết kế** và bộ file của design snapshot (chốt khi bản thiết kế được duyệt), kèm **tệp gốc của khách** (ảnh, logo bố cục đã duyệt dùng) — link tải có kiểm checksum ([12 §3](../12-product-design/README.md)); yêu cầu đóng thùng / dán nhãn |
   | **Tuỳ chọn** | Ghi chú |
   | **Cờ "cần duyệt mẫu in"** | Điều phối sản xuất bật / tắt theo từng đơn khi lập. **Mặc định bật** khi Đơn sản xuất có SKU **sản xuất lần đầu** (SKU chưa có Đơn sản xuất nào tới `In Production`); tắt khi mặc định bật thì **bắt buộc lý do** |
   | **Vòng mẫu in** | Danh sách các vòng mẫu; mỗi vòng gồm các **SKU** đang chờ khách trả lời (bước 9) |

   > ⚠️ Giả định: giữ quy tắc hiện hành ở bảng trên (mặc định bật chỉ khi có SKU sản xuất lần đầu). **Còn mở** (chờ chủ dự án chốt): với sản phẩm thiết kế riêng, có bật **mặc định** cờ "cần duyệt mẫu in" cho **mọi** Đơn sản xuất không — đơn vị sản xuất tự chế bản từ file in vector và file mô tả thiết kế ([12 §3](../12-product-design/README.md)), nên bản in thử là chốt chặn cuối. Xem [open-questions B47](../../open-questions/README.md).

   **Cảnh báo sức chứa** — khi lập, hệ thống hiện **còn trống dự kiến**, **chờ duyệt** và **còn trống nếu duyệt hết** của kho nhận ([06](../../warehouse/06-warehouse-map-slotting/README.md) §4.6); thể tích Đơn sản xuất (Σ số thùng × thể tích thùng D × R × C — [01](../../warehouse/01-product-creation/README.md)) lớn hơn còn trống dự kiến, hoặc lớn hơn còn trống nếu duyệt hết (các Đơn sản xuất khác **chưa gửi** — `Draft` — về cùng kho; tên cột giữ từ khi còn bước duyệt, ✅ Chốt lại 2026-11-20) → **cảnh báo**, không chặn (BR-25).

   > ✅ Đã chốt 2026-11-05, cập nhật 2026-11-07: **ngày cần hàng** của Đơn sản xuất lấy mặc định từ **ngày bắt đầu cửa sổ giao** của đợt giao (trước đây: ngày giao khách yêu cầu của dòng đơn); Điều phối sản xuất chỉnh được khi Đơn sản xuất còn `Draft` (kể cả sau khi bị trả lại — *✅ Chốt lại 2026-11-20: không còn trả lại*), lịch giao không đổi theo. Xem [open-questions B33](../../open-questions/README.md). *(✅ Chủ dự án chốt 2026-12-04 — [open-questions D140](../../open-questions/README.md))* Ngày cần hàng mặc định nay = **hạn giao X − N ngày** (N cấu hình, mặc định 3), không sớm hơn hôm nay.
7. **Gửi** — Điều phối sản xuất thoả thuận trước với đơn vị sản xuất ngoài hệ thống (điện thoại / Zalo / email), xem lại **bảng sức chứa tính tại thời điểm gửi** cùng cảnh báo nếu vượt (BR-25, không chặn), rồi **gửi** → `Sent` — không qua duyệt, người lập tự gửi được (BR-23):
   - hệ thống **kiểm lại file mô tả thiết kế** của từng design snapshot (file không còn khớp bản khách đã chốt → **chặn**, không gửi gì) và kiểm đơn vị sản xuất còn dùng;
   - hệ thống xuất **phiếu Đơn sản xuất (PDF)** kèm file mô tả thiết kế, bộ file của snapshot và **tệp gốc của khách**, rồi **gửi qua kênh kết nối** của đơn vị sản xuất; ghi **người gửi** và thời điểm gửi;
   - đơn bán → `Awaiting Stock`; **thông báo cho Quản lý kho của kho nhận** (số thùng, thể tích, ngày cần hàng), kèm `WARN` nếu lần gửi này làm còn trống dự kiến của kho chuyển sang âm ([06](../../warehouse/06-warehouse-map-slotting/README.md) §4.6); **thông báo cho Sales Manager** (mã Đơn sản xuất, số thùng, ngày cần hàng — trong app).
   - Gửi rồi không rút lại: đơn vị sản xuất rút lui thì Điều phối sản xuất **huỷ** (bước 13) và lập Đơn sản xuất mới cho đơn vị khác.

   > ✅ Chốt lại 2026-11-20 *(thay "Gửi duyệt & duyệt": Điều phối sản xuất gửi duyệt → `Pending Approval`, Sales Manager — người duyệt ≠ người lập — duyệt → `Sent` hoặc trả lại → `Draft`)*: bỏ bước duyệt; mọi việc bước duyệt làm lúc gửi vẫn làm lúc gửi. Lý do ở BR-23. Xem [open-questions B46](../../open-questions/README.md).
8. **Đơn vị sản xuất nhận đơn** → `Accepted` — đơn vị sản xuất xác nhận nhận đơn và **ngày hoàn thành dự kiến**; Điều phối sản xuất ghi nhận tay, kèm **ghi chú tuỳ chọn** (ví dụ ai xác nhận, qua kênh nào; tối đa 500 ký tự, ghi một lần) *(✅ Chốt lại 2026-11-20)*. Không bắt buộc bằng chứng: điều cần chứng minh khi tranh chấp với đơn vị sản xuất — đã gửi gì, lúc nào, ai gửi, cho ai — hệ thống đã giữ (phiếu đúng như đã gửi, file in có checksum, nhật ký, lịch sử trạng thái). Chưa ghi nhận nhận đơn mà hàng đã về vẫn nhập được khi Đơn sản xuất không cần duyệt mẫu in (bước 11). Ngày hoàn thành dự kiến muộn hơn ngày cần hàng → cảnh báo `AT_RISK` (§4.12).
9. **Duyệt mẫu in** *(chỉ khi bật cờ; ✅ Chủ dự án chốt lại 2026-12-03 — **duyệt theo từng SKU**, [open-questions D137](../../open-questions/README.md))* — đơn vị sản xuất in vài **mẫu thử** theo file mô tả thiết kế đã chốt. Vòng mẫu thuộc **cả Đơn sản xuất** (một đợt giao, có thể nhiều SKU), nhưng khách **trả lời theo từng SKU**. Điều phối sản xuất tải **ảnh / video** mẫu của vòng 1 lên → `Sample Pending`; vòng 1 gồm **mọi SKU** của Đơn sản xuất. Khi mở vòng và mỗi lần thêm ảnh / video, hệ thống **báo khách**: **thông báo trong app** (chuông), **email** tới địa chỉ liên hệ của khách kèm link tới trang **"Mẫu in chờ duyệt"** trên sàn ([13](../13-catalog/README.md) §4.5 bước 5), và **thẻ duyệt mẫu in** trong chat — thẻ do **hệ thống tự đăng**, Sale không bấm gửi ([16](../16-sales-chat/README.md) BR-10). Mỗi **vòng mẫu**:
   - Điều phối sản xuất tải ảnh / video mẫu; mỗi tệp **bắt buộc gắn dòng Đơn sản xuất / SKU** mà nó thể hiện. **Mẫu vật tuỳ chọn** — Điều phối sản xuất ghi ngày gửi mẫu vật cho khách.
   - Khách xem trên sàn (trang **"Mẫu in chờ duyệt"** — [13](../13-catalog/README.md)) hoặc trên **thẻ duyệt mẫu in** trong chat ([16](../16-sales-chat/README.md)) — ảnh / video **nhóm theo SKU** — và trả lời **từng SKU**; một SKU chỉ trả lời được khi vòng đã có **ít nhất một ảnh / video** của SKU đó:
     - **Duyệt** SKU → SKU đó **đã duyệt** và giữ nguyên ở các vòng sau;
     - **Yêu cầu in lại** SKU kèm ghi chú (bắt buộc).

     Vẫn có thao tác **trả lời cả vòng một lần** (Duyệt / Yêu cầu in lại): áp cùng câu trả lời cho **mọi SKU còn chờ** của vòng. Mỗi SKU trong vòng nhận đúng một câu trả lời, đã ghi (trên sàn hay trên thẻ) thì không đổi.
   - **Vòng đóng** khi mọi SKU của vòng đã có câu trả lời. **Kết quả chung** của vòng do hệ thống suy ra: **duyệt** khi mọi SKU của vòng được duyệt, **yêu cầu in lại** khi có SKU bị gửi lại.
     - **Mọi SKU** của Đơn sản xuất đã duyệt (qua các vòng) → Đơn sản xuất `In Production`; hệ thống gửi **thông báo mẫu đã duyệt** tới đơn vị sản xuất qua kênh kết nối để bắt đầu in hàng loạt, Điều phối sản xuất theo dõi xác nhận (✅ đã chốt 2026-11-05 — xem [open-questions B31](../../open-questions/README.md)). Không in hàng loạt từng phần: còn một SKU chưa duyệt thì cả Đơn sản xuất vẫn `Sample Pending`.
     - Có SKU bị gửi lại → Điều phối sản xuất ghi **lý do in lại** của vòng và mở **vòng mới** gồm **đúng các SKU bị gửi lại** (Đơn sản xuất vẫn `Sample Pending`).
   - Mỗi vòng ghi: **số vòng**, các SKU của vòng, ảnh / video (mỗi tệp gắn một SKU), ngày gửi mẫu vật, **câu trả lời và ghi chú của khách cho từng SKU**, kết quả chung (suy ra), **lý do in lại** (một lý do cho cả vòng, Điều phối sản xuất phân loại):

     | Mã lý do in lại | Nghĩa | Tính vào số lần in mẫu miễn phí |
     |-----------------|-------|--------------------------------|
     | `PRINT_DEFECT` | Lỗi in của đơn vị sản xuất | Không |
     | `CUSTOMER_CHANGE` | Khách đổi ý (màu, vị trí, chi tiết in…) với cùng file in | Có |

   - **Số lần in mẫu miễn phí** lấy từ điều khoản hợp đồng của đơn bán ([14](../14-cart-and-order/README.md)); đếm **theo vòng của Đơn sản xuất**, không theo SKU (*không đổi khi duyệt theo SKU — 2026-12-03*). Mở vòng mới làm số lần in mẫu tính phí vượt số lần miễn phí → hệ thống **cảnh báo** Điều phối sản xuất và Sale, **không chặn**; phí phát sinh xử lý bằng phụ lục ngoài hệ thống (phạm vi sau).
   - Khách cần **sửa thiết kế** (không phải lỗi in) → khách tự **tạo bản sửa** trên app và gửi duyệt ([12](../12-product-design/README.md)); bản sửa được duyệt sinh SKU mới; Sale đổi SKU của dòng đơn (§4.7 bước 25); Điều phối sản xuất huỷ Đơn sản xuất hiện tại và lập Đơn sản xuất mới với SKU mới.
   - **Vòng có từ trước khi duyệt theo SKU** (*✅ 2026-12-03*): mọi SKU của Đơn sản xuất coi như nằm trong vòng, mang **câu trả lời của vòng** chép sang; ảnh / video của vòng là ảnh **chung** (không gắn SKU) và được coi là thể hiện **mọi SKU** của vòng — riêng Đơn sản xuất **một SKU** thì ảnh / video được gắn vào SKU đó.

   > ✅ Đã chốt 2026-11-05: số lần in mẫu tính trên từng Đơn sản xuất, gồm cả vòng đầu; vòng in lại `PRINT_DEFECT` không tính. Khách chỉ ghi chú khi yêu cầu in lại; **Điều phối sản xuất phân loại** lý do `PRINT_DEFECT` / `CUSTOMER_CHANGE` *(cập nhật 2026-11-07; trước đây Sale)*. Xem [open-questions](../../open-questions/README.md). *(✅ Chốt lại 2026-12-03: khách trả lời **từng SKU**, ghi chú khi yêu cầu in lại một SKU; trước đây một kết quả cho cả vòng — [open-questions D137](../../open-questions/README.md).)*

   9a. **Hàng đợi việc mẫu & nhắc khách** *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D137](../../open-questions/README.md))* — màn back-office cho **Điều phối sản xuất**, liệt kê các Đơn sản xuất cần việc mẫu:

   | Nhóm | Khi nào | Việc tiếp theo |
   |------|---------|----------------|
   | **Cần tải vòng 1** (`NEEDS_ROUND`) | Đơn sản xuất `Accepted`, bật cờ duyệt mẫu in, chưa có vòng nào | Tải ảnh / video mẫu vòng 1 |
   | **Chờ khách** (`AWAITING_CUSTOMER`) | Một vòng đang chờ khách trả lời; hiện **số ngày đã chờ** | Theo dõi; hệ thống tự nhắc khách |
   | **Khách gửi lại** (`REPRINT_REQUESTED`) | Vòng gần nhất đã đóng, có SKU khách yêu cầu in lại | Phân loại lý do in lại, mở vòng mới cho các SKU đó |

   Xếp theo **ngày cần hàng của đợt giao**; lọc theo nhóm, đơn vị sản xuất, khách; có phân trang. Ai xem: người có quyền **xem Đơn sản xuất**, cùng **phạm vi dữ liệu theo kho** như danh sách Đơn sản xuất.

   **Nhắc khách** — một tác vụ định kỳ nhắc khách khi một vòng đã chờ quá **N ngày** (cấu hình, mặc định **2**), **tối đa một lần mỗi ngày cho mỗi vòng**: thông báo trong app và email kèm link trang "Mẫu in chờ duyệt", như lúc mở vòng. Sale vẫn nhắc thêm trong hội thoại khi cần.
10. **Sản xuất hàng loạt** → `In Production`:
    - có cờ duyệt mẫu in: hệ thống chuyển khi khách đã **duyệt mẫu mọi SKU** của Đơn sản xuất (bước 9);
    - không có cờ: Điều phối sản xuất chuyển từ `Accepted` khi đơn vị sản xuất báo bắt đầu (có thể cập nhật ngày hoàn thành dự kiến).

    Tiến độ do Điều phối sản xuất ghi nhận tay, Sale xem trên đơn để báo khách; hệ thống không tích hợp hệ thống sản xuất (kênh API là phạm vi sau).
11. **Nhập kho thành phẩm** — đơn vị sản xuất giao hàng **đã đóng thùng sẵn** về **kho nhận** (= kho xuất của đơn bán); kho nhập **theo Đơn sản xuất** ([03](../../warehouse/03-receipt/README.md)) theo **số thùng**: quét / dán nhãn LPN, hệ thống tự gán lô = mã Đơn sản xuất, cất nguyên thùng vào bin. Thùng có số cái khác số chuẩn **không được nhận** (trả lại đơn vị sản xuất; phần đó của Đơn sản xuất vẫn mở). Kho đầy → nhận vào khu tạm `OVERFLOW` ([06](../../warehouse/06-warehouse-map-slotting/README.md)), cất lên bin khi có chỗ. Hệ thống cập nhật số thùng đã nhận từng dòng:
    - nhận một phần → `Partially Received`; nhận đủ mọi dòng → `Received`;
    - Đơn sản xuất **không có cờ duyệt mẫu in** còn ở `Sent` / `Accepted` mà hàng đã về → hệ thống chuyển `In Production` trước rồi mới ghi nhận. Đơn sản xuất **có cờ** mà mẫu chưa được duyệt (`Sent` / `Accepted` / `Sample Pending`) → **không nhập theo đơn này** được;
    - các thùng nhận được **giữ cho đơn liên quan ngay khi cất hàng xong** ([05](../../warehouse/05-putaway/README.md)) — tồn chỉ khả dụng sau Putaway.
12. **Đóng thiếu** — Điều phối sản xuất **đóng** → `Closed` (bắt buộc lý do) khi: Đơn sản xuất `Partially Received` mà đơn vị sản xuất không giao nốt; hoặc `In Production` mà đơn vị sản xuất dừng hẳn khi chưa giao gì. Phần thiếu của đơn được xử lý theo §4.4 bước 16.
13. **Huỷ** — Đơn sản xuất **chưa in hàng loạt** (`Draft` / `Sent` / `Accepted` / `Sample Pending`) huỷ được → `Cancelled` (bắt buộc lý do), ví dụ đơn bán bị huỷ, khách sửa file thiết kế, hàng đã có (hàng trả về kho xuất), hoặc đơn vị sản xuất rút lui sau khi đã gửi. Đơn đã gửi thì Điều phối sản xuất báo đơn vị sản xuất dừng qua kênh kết nối.

> Đã chốt 2026-11-05: phiếu Đơn sản xuất (PDF) gửi qua kênh kết nối của đơn vị sản xuất (email ở giai đoạn này); phản hồi `Accepted`, tiến độ và mẫu in do Điều phối sản xuất ghi nhận tay *(cập nhật 2026-11-07)*; không tích hợp hệ thống sản xuất. Đơn sản xuất `In Production` mà đơn vị sản xuất dừng hẳn khi chưa giao gì thì **đóng** (`Closed`), không huỷ.

### 4.4. Chờ hàng & khu chờ xuất (Staging)

14. **Đích lấy hàng** — mỗi tác vụ lấy hàng (pick task) Quản lý kho release gồm các thùng (LPN) đã phân bổ, lấy nguyên thùng, có **đích** là `DISPATCH` (khu xuất hàng — mặc định) hoặc `STAGING` (khu chờ xuất) ([07](../../warehouse/07-picking/README.md)). **Quản lý kho quyết định** có giữ hàng ở khu chờ xuất hay không. Lấy về `STAGING` chỉ **chuyển vị trí**: khoản phân bổ vẫn `Held`, **chưa trừ tồn**; tác vụ / dòng ở trạng thái `Staged`; hàng được **gom và giữ riêng cho đơn**.

    > ✅ Đã chốt 2026-11-05: tồn ở `STAGING` đã gắn đơn, không khả dụng cho đơn khác. Xem [open-questions](../../open-questions/README.md).
15. **Đơn `Awaiting Stock`** — phần có sẵn tại kho xuất đã được giữ. Chỉ tạo được tác vụ lấy hàng khi **đích là `STAGING`**, hoặc khi Sale **cho phép giao một phần** (§4.5):
    - **Dùng khu chờ xuất** → lấy trước phần có sẵn về `STAGING`.
    - **Không dùng** → phần có sẵn nằm tại bin (đã giữ cho đơn) tới khi đủ hàng.
16. **Đủ hàng** — khi hệ thống đã giữ đủ thùng cho **đợt giao kế tiếp** (đơn một đợt: mọi Đơn sản xuất của đơn đã `Received`) → đơn `Ready to Fulfill` (hoặc, với đợt thứ hai trở đi, đơn vẫn ở `Partially Fulfilled` và đợt chuyển "Sẵn sàng" — §5.5):
    - Đơn đã có tác vụ về `STAGING` → các thùng còn lại được **lấy bổ sung vào cùng tác vụ** về `STAGING`. Khi đủ, Quản lý kho **chuyển cả tác vụ sang khu xuất hàng** một lần: lúc đó mới **trừ tồn**, khoản phân bổ thành `Consumed`, thùng sang khu xuất hàng.
    - Đơn chưa có tác vụ → Quản lý kho release tác vụ đích `DISPATCH` (hoặc `STAGING` nếu chưa xuất ngay).

    Đơn sản xuất bị đóng thiếu (`Closed`) mà đơn vẫn thiếu → Điều phối sản xuất lập Đơn sản xuất mới cho phần còn thiếu, hoặc Sale (nếu cho phép giao một phần) giao phần đã có rồi đóng phần còn lại (§4.8).
17. **Chờ đợt `BEFORE_DELIVERY`** — đơn đủ hàng nhưng khách chưa trả đợt thu trước giao: Quản lý kho có thể cho lấy hàng về `STAGING` chờ rồi mới chuyển sang khu xuất hàng, hoặc vẫn kiểm thùng & dán nhãn — bàn giao vận chuyển bị chặn tới khi đợt `Paid` ([15](../15-payment/README.md) BR-08). Đơn đủ hàng, xuất ngay → lấy thẳng sang khu xuất hàng, không qua `STAGING`.

### 4.5. Giao theo lịch giao & giao một phần

**Giao theo lịch giao** *(✅ Đã chốt 2026-11-07 — góp ý hội đồng)* — lịch giao lấy từ hợp đồng ([14](../14-cart-and-order/README.md) BR-23); đơn một đợt chạy như đơn giao một lần.

*(✅ Chủ dự án chốt 2026-12-04 — [open-questions D140](../../open-questions/README.md))* Mỗi đợt giao là **giao chậm nhất ngày X** (hạn giao; cửa sổ giao có ngày bắt đầu = ngày kết thúc = X): giao được bất kỳ ngày nào tới hết ngày X; hạn giao của đợt sau không sớm hơn đợt trước. Dưới đây "cửa sổ giao" của đợt là hạn giao X.

- **Xuất kho theo đợt** — Quản lý kho release tác vụ lấy hàng cho **các thùng của đợt giao kế tiếp** khi đợt đó đủ hàng (hoặc về `STAGING` như §4.4). Release, lấy hàng, kiểm thùng làm được **trước** ngày bắt đầu cửa sổ giao để kịp xếp xe.
- **Ngày bắt đầu cửa sổ giao không phải điều kiện bàn giao** *(Quyết định 02/12/2026 (tối))* — shipment của một đợt chưa tới **ngày bắt đầu** cửa sổ giao vẫn xác nhận bàn giao vận chuyển bình thường; hệ thống **không chặn và không hiện cảnh báo** nào về việc này ([09](../../warehouse/09-shipping/README.md) BR-04). Trước đây (tới 02/12/2026) chặn ở bước xác nhận bàn giao. Khách đồng ý nhận sớm → Sale **dời cửa sổ giao** (dưới đây). Hàng xong sớm mà khách chưa muốn nhận thì giữ tại kho (bin hoặc `STAGING`) (BR-29).
- **Đợt thanh toán gắn đợt giao** — `BEFORE_DELIVERY` gắn đợt *k* chặn bàn giao của đợt *k*; `AFTER_DELIVERY` gắn đợt *k* đến hạn khi đợt *k* giao xong ([15](../15-payment/README.md) §4.1).
- **Trạng thái đơn không thêm mới** — trước khi đợt 1 bàn giao, đơn đi như hiện nay theo đợt 1 (`Confirmed` → `Awaiting Stock` / `Ready to Fulfill` → `Picking` → `Packed`; đợt 1 **hoàn tất kiểm thùng một phần** (giao một phần, bước 18) → `Partially Fulfilled` **ngay lúc hoàn tất** — [08](../../warehouse/08-packing/README.md) §4.4); đợt 1 bàn giao mà còn đợt chưa giao → `Partially Fulfilled`; các đợt sau được lấy hàng, kiểm thùng (kể cả kiểm đủ), bàn giao trong lúc đơn **vẫn ở** `Partially Fulfilled` — không quay về `Packed` *(✅ Đã chốt 2026-11-13)*; đợt cuối bàn giao → `Shipped`; mọi đợt giao thành công → `Delivered`. Tình trạng từng đợt là **trạng thái hiển thị** do hệ thống tính (§5.5).
- **Dời cửa sổ giao** *(BR-28)* — Sale dời cửa sổ giao của một đợt **chưa có thùng nào bàn giao**, khi hai bên đồng ý (khách xin dời, khách đồng ý nhận sớm, hoặc bên bán giao trễ):
  - nhập cửa sổ mới (không ở quá khứ; vẫn giữ thứ tự với các đợt khác — cần thì dời cả các đợt sau);
  - chọn **mã lý do**: `CUSTOMER_REQUEST` (khách xin dời / đồng ý nhận sớm) hoặc `SELLER_DELAY` (bên bán chậm, ví dụ sản xuất trễ); ghi chú bắt buộc;
  - đính **bằng chứng khách đồng ý**: file (email, văn bản xác nhận) hoặc tin nhắn trong [chat](../16-sales-chat/README.md);
  - không đổi SKU, số thùng, số đợt (cần phụ lục — phạm vi sau);
  - hệ thống ghi **lịch sử** (cửa sổ cũ / mới, lý do, bằng chứng, người, thời điểm), cập nhật **lịch giao hiệu lực** hiện cho khách; bản hợp đồng đã ký giữ nguyên ([14](../14-cart-and-order/README.md) BR-14). Đơn sản xuất còn `Draft` của đợt lấy lại ngày cần hàng mặc định (hạn giao mới − N ngày, không sớm hơn hôm nay — D140); Đơn sản xuất đã gửi không tự đổi — Điều phối sản xuất báo đơn vị sản xuất nếu cần.

  > ⚠️ Giả định: phạt chậm giao (khi `SELLER_DELAY`) xử lý **ngoài hệ thống**; hệ thống chỉ lưu dấu vết qua mã lý do. Xem [open-questions D37](../../open-questions/README.md).

18. **Giao một phần** — áp cho phần **thiếu hàng trong một đợt giao** (giao trước phần có sẵn của đợt, phần còn lại của đợt đi sau); giao nhiều đợt theo lịch giao **không cần** bật quyết định này. Sale quyết định **cho phép giao một phần** theo từng đơn (mặc định tắt; bật / tắt, ghi chú ≤ 500 ký tự; mọi lần quyết định được ghi lại); kho chỉ làm theo *(Quyết định 19/10 và 21/10/2026)*. Mọi đợt giao đều **từ cùng kho xuất** của đơn — **không tách giao từ hai kho** (BR-22).
    - Có cho phép: các thùng có sẵn được kiểm, dán nhãn giao hàng và **bàn giao trước** trong lúc chờ phần thiếu từ Đơn sản xuất; đơn → `Partially Fulfilled` **ngay khi hoàn tất kiểm thùng một phần** ([08](../../warehouse/08-packing/README.md) §4.4), không đợi tới lúc bàn giao. Phần còn lại kiểm đủ: **chưa có thùng nào bàn giao** → `Packed`; đã bàn giao phần trước → đơn **vẫn `Partially Fulfilled`**; bàn giao hết → `Shipped` *(✅ Đã chốt 2026-11-13 — §4.5: đơn ở `Partially Fulfilled` suốt các phần / đợt giao sau)*.

      > ✅ Đã chốt 2026-11-12: theo 08 §4.4 — hoàn tất kiểm thùng một phần thì đơn chuyển `Partially Fulfilled` ngay lúc hoàn tất (trước đây §5.1 chỉ ghi `Partially Fulfilled` khi đã bàn giao một phần).
    - Không cho phép: không được để lại hàng khi bàn giao.
    - Quyết định **khoá** từ khi đơn `Shipped` trở đi, hoặc khi đã có hàng rời kho trên một chuyến xe.
    - Nhiều đơn đi chung một xe: xử lý ở lập kế hoạch chuyến xe ([09](../../warehouse/09-shipping/README.md)); mỗi thùng vẫn thuộc một đơn.

### 4.6. Theo dõi fulfillment & hoàn tất

19. **Theo dõi Fulfillment** — hợp nhất cập nhật: `Picking` → `Packed` → `Shipped` → `Delivered`. Bàn giao bị chặn khi còn đợt `BEFORE_DELIVERY` chưa thu đủ; chuyến chỉ được xác nhận bàn giao khi **đã phân xe và tài xế** ([09](../../warehouse/09-shipping/README.md) BR-23, BR-49 — *✅ 10/12/2026, XR-2; thay "đã có mã vận đơn"*). Khi xe chở hàng của đơn rời kho, khách nhận thông báo **"xe đã rời kho"** kèm **mã chuyến, biển số, tên tài xế** của từng chuyến chở hàng của đơn. Sau `Shipped`:
    - **mốc hành trình** do **tài xế bấm trên app** *(✅ 10/12/2026 — XR-4; thay "Quản lý kho ghi khi bên vận chuyển báo lại", 02/12/2026)*: theo chuyến **rời kho**, theo từng shipment **tới nơi giao** rồi kết quả giao, theo chuyến **về kho**; mỗi mốc một lần (giao lại tại chỗ thì mốc tới nơi thêm lần nữa); không GPS; **không đổi trạng thái đơn** ([09](../../warehouse/09-shipping/README.md) BR-51);
    - kết quả giao (`Delivered` / `Delivered with Exceptions` / `Delivery Failed`) do **tài xế ghi trên app tại điểm giao** *(✅ 10/12/2026 — XR-3)* theo **biên bản giao nhận đã ký** (POD): **từng thùng** nhận / từ chối / thiếu, nội dung bảo lưu của khách, ảnh thùng bị từ chối; giao thất bại thì lý do và ảnh bằng chứng ([09](../../warehouse/09-shipping/README.md) BR-45, BR-46, BR-50, BR-52); xe chở hàng về thì shipment `Returned` khi kho nhập phiếu Hàng hoàn ([09](../../warehouse/09-shipping/README.md) BR-54);
    - ghi sai → **Quản lý kho sửa** kết quả giao, bắt buộc lý do và file; tài xế không dùng được app thì Quản lý kho **nhập thay** (⚠️ GT-16) (BR-27).
20. **`Delivered`** — đơn đã có shipment thì kết quả giao ghi **theo từng shipment** *(Quyết định 19/10/2026)*. *(✅ 10/12/2026 — GN-3)* Shipment `Delivered with Exceptions` tính **đã giao theo số thùng khách nhận**; thùng bị từ chối / thiếu là phần **chưa giao** của đợt (BR-40). Đơn chỉ `Delivered` khi **mọi thùng** của đơn đã được khách nhận, hoặc phần thiếu đã xử lý xong bằng **bớt** / **giao bù** (§4.16). Giao xong làm đợt `AFTER_DELIVERY` đến hạn — đợt gắn một đợt giao thì đến hạn khi **đợt giao đó** giao xong; đợt giao có ngoại lệ thì **tách theo giá trị** ([15](../15-payment/README.md) §4.1, BR-34 — GT-13).
    - *(✅ 10/12/2026 — GT-9)* Shipment **`Delivery Failed`** **không** đổi trạng thái đơn — đơn giữ `Shipped` / `Partially Fulfilled`, **không treo**: hệ thống mở **ca giao thất bại** và gắn cờ **"Giao thất bại — chờ xử lý"** cho đợt (§4.15, BR-42, BR-43).
    - *(✅ 10/12/2026 — GT-2, GT-11 … GT-14)* Thùng **bị từ chối trong tiêu chí** hoặc **thiếu** (lỗi bên bán, kể cả mất / hư trên đường) đi **thẻ "Giao thiếu N thùng"** — giao bù hoặc bớt (§4.16, BR-41); thùng khách từ chối **ngoài tiêu chí** (`CUSTOMER_OTHER`) đi ca giao thất bại cho riêng số thùng đó (⚠️ GT-15).
    - Hàng xe chở về (thùng bị từ chối, hàng giao thất bại) nhập lại kho xuất qua [03](../../warehouse/03-receipt/README.md) bằng **phiếu nhập Hàng hoàn** vào `QUARANTINE`; Quản lý kho gỡ cách ly hoặc ghi giảm có duyệt; ghi giảm thùng hư tham chiếu **sự cố vận chuyển** ([09](../../warehouse/09-shipping/README.md) BR-53) (BR-18 — GT-8).

    > *Lỗi thời 10/12/2026 — GT-2, GT-9:* luật "tất toán ngay" cho hàng hoàn do lỗi bên vận chuyển (`LOST`, `DAMAGED` — kết thúc lần giao, đóng số lượng, hoàn tiền, muốn gửi lại thì tạo đơn mới; ✅ 2026-11-19, 2026-11-23) và luật treo `DELIVERY_FAILED` cho hàng hoàn còn lại (✅ 2026-12-01, D58, D115) **bỏ**. Đơn và ca đã xử lý theo các luật đó giữ nguyên, không mở lại.
21. **Tự hoàn tất** *(Quyết định 21/10/2026; ✅ cập nhật 10/12/2026 — KN-1, KN-3)* — mỗi đêm (00:30) hệ thống chuyển `Delivered` → `Completed` khi đủ bốn điều kiện:
    - hết **thời hạn khiếu nại** ghi trên hợp đồng (một mức, mặc định theo cấu hình, 7 ngày — BR-20) tính từ **ngày giao của lần giao cuối** (⚠️ KN-12) — kể cả shipment giao bù theo khiếu nại (⚠️ KN-19);
    - mọi đợt thanh toán của hợp đồng đã `Paid` (không còn tiền phải thu);
    - không còn **hồ sơ khiếu nại** chưa đóng (§4.10, §5.9 — *thay "không có yêu cầu trả hàng đang mở"*).
    - **mọi lần giao thành công (shipment `Delivered`) đã có hoá đơn điện tử phát hành**, kể cả hoá đơn phần phí vận chuyển còn lại ([21](../21-e-invoice/README.md)) *(✅ Cập nhật 2026-11-14 — đồng bộ code backend, WF-05)*.

22. **Tự đóng** — `Completed`, `Refunded` hoặc `Partially Refunded` → `Closed` sau **30 ngày**.

### 4.7. Sửa đơn (Order amendment)

23. Yêu cầu từ khách / Sale: đổi số thùng, thêm / bớt dòng, đổi địa chỉ.
24. **Quy tắc theo trạng thái:**

    | Đơn đang ở | Cho phép sửa gì |
    |-----------|-----------------|
    | `Draft` | Sửa tự do ([14](../14-cart-and-order/README.md)) |
    | `Pending Contract` | Sale huỷ hợp đồng đã gửi → đơn về `Draft` để sửa, rồi lập hợp đồng thay thế |
    | `Pending Payment` → `Picking` | Đổi địa chỉ giao (tới khi xe đầu tiên chở hàng của đơn bàn giao) — *✅ Chốt lại 2026-11-29:* bằng **phụ lục đổi địa chỉ** (bước 25a); **đổi SKU của dòng** khi khách sửa thiết kế (bước 25); đổi dòng / số thùng / giá cần phụ lục hợp đồng — phạm vi sau (trừ **bỏ số thùng thiếu** của đợt đang xuất theo thẻ thiếu thùng — không cần phụ lục, §4.14, D45); hoặc huỷ (§4.8) |
    | `Packed` | Huỷ và đổi địa chỉ giao được tới khi xe đầu tiên chở hàng của đơn bàn giao (BR-12); không sửa dòng / số thùng / giá |
    | Từ khi xe đầu tiên chở hàng của đơn bàn giao | Không sửa, không huỷ; sau khi nhận hàng chỉ còn **khiếu nại** lỗi trong phạm vi (§4.10) |

25. **Đổi SKU của dòng đã chốt** — khách tự tạo bản sửa của bản thiết kế đã duyệt trên app và bản sửa được Điều phối sản xuất duyệt *(✅ Chốt lại 2026-11-20; trước đây Quản lý kinh doanh)* ([12](../12-product-design/README.md)) — kể cả khi đang duyệt mẫu in mà cần sửa thiết kế — sinh SKU theo mẫu mới; Sale đổi SKU của dòng đơn sang SKU mới, **giữ số thùng, số cái / thùng và đơn giá / cái** (thành tiền không đổi). Chỉ cho phép khi SKU mới có **cùng số cái / thùng**, **Đơn sản xuất liên quan chưa `In Production`** (Đơn sản xuất `Draft` / `Sent` / `Accepted` / `Sample Pending` được Điều phối sản xuất huỷ và lập lại với SKU mới) và hàng của dòng chưa được lấy. Mỗi lần đổi ghi lịch sử.

    > ⚠️ Giả định: đổi SKU theo mẫu mới (cùng số thùng, cùng số cái / thùng, cùng giá) không cần phụ lục hợp đồng; hợp đồng đã ký giữ nguyên. SKU mới khác số cái / thùng làm đổi thành tiền → cần phụ lục (phạm vi sau). Xem [open-questions](../../open-questions/README.md).

    25a. **Đổi địa chỉ giao bằng phụ lục** *(✅ Chốt lại 2026-11-29 — thay "Sale đổi thẳng địa chỉ giao tới trước khi dán nhãn thùng đầu tiên, phí vận chuyển không tính lại")* — khách xin đổi địa chỉ sau khi hợp đồng `Signed`:
    - Sale lập **phụ lục đổi địa chỉ giao**: **địa chỉ mới** (từ sổ địa chỉ của khách — [18](../18-customer-information/README.md)), **phụ phí vận chuyển** do Sale nhập theo thoả thuận (VND ≥ 0, có thể bằng 0, **chưa gồm thuế GTGT** — *chốt lại 2026-11-29*), ghi chú; đính **bằng chứng khách đồng ý** — file (email, văn bản xác nhận) hoặc tin nhắn trong [chat](../16-sales-chat/README.md), như khi dời cửa sổ giao (BR-28).
    - Thiếu bằng chứng thì phụ lục không có hiệu lực, **địa chỉ không đổi**. Có bằng chứng thì địa chỉ giao của đơn đổi cho **mọi đợt chưa bàn giao** (một đơn một địa chỉ — [14](../14-cart-and-order/README.md) BR-23).
    - Phụ phí > 0 → hệ thống mở **khoản thu riêng** ([15](../15-payment/README.md) §4.9, BR-24); **hợp đồng đã ký không sửa**, dòng phí vận chuyển và các đợt thanh toán giữ nguyên; phụ lục lưu kèm hợp đồng; khách thấy địa chỉ mới trên trang đơn (§5.2).
    - *(✅ Chốt lại 2026-11-29 — thay "thuế và hoá đơn như khoản phí huỷ")* Phụ phí **chịu thuế GTGT như dòng phí vận chuyển**: thuế suất nhóm `STANDARD` có hiệu lực ngày phụ lục có hiệu lực, tiền thuế làm tròn tới đồng; khoản thu = phụ phí + thuế; phụ lục ghi phụ phí (chưa thuế), thuế suất, tiền thuế và tổng. Phụ phí được xuất **hoá đơn GTGT** trên **hoá đơn gốc đầu tiên** của đơn ([21](../21-e-invoice/README.md) BR-15) — phụ lục chỉ lập được trước khi xe đầu tiên chở hàng của đơn bàn giao, nên khi đó đơn chưa có hoá đơn nào.
    - Chỉ làm được **tới khi xe đầu tiên chở hàng của đơn bàn giao** ([08](../../warehouse/08-packing/README.md) BR-04, *✅ 02/12/2026 tối; mốc đổi 04/12/2026 — XUAT3-HUY*). Nhãn đã in thì **hệ thống tự phát nhãn phiên bản +1** (lý do `SPEC_CHANGED`), thùng hiện "Cần in lại nhãn" + nút "In lại" ở trạm kiểm thùng và trang chuyến; bàn giao chặn tới khi nhãn mới đã in *(✅ 02/12/2026 tối — LC-DOIDC-0212)*; đơn đã trên chuyến thì **bộ chứng từ bàn giao của chuyến phải in lại** *(✅ 04/12/2026)*. *(✅ 10/12/2026 — GT-6)* **Ngoại lệ**: đơn có **ca giao thất bại đang mở** thì Sale lập được phụ lục để **giao lại tới địa chỉ mới** (§4.15 bước 64) cả sau mốc này; địa chỉ mới áp cho hàng giao lại và mọi đợt chưa bàn giao. Đơn trước `Signed` (`Draft`, `Pending Contract`) vẫn sửa địa chỉ theo [14](../14-cart-and-order/README.md) (sửa đơn / hợp đồng thay thế).
    - Người làm khác người phụ trách / người thay thì ghi "làm hộ" và báo người phụ trách (BR-32). Mỗi phụ lục ghi lịch sử: địa chỉ cũ / mới, phụ phí, bằng chứng, người, thời điểm (BR-34).
26. Sửa có ảnh hưởng tiền → tạo khoản thu thêm / hoàn tiền tương ứng ([15](../15-payment/README.md)).

    **Đổi địa chỉ giao** chọn một địa chỉ **có sẵn trong sổ địa chỉ** của khách — bước này không gõ địa chỉ mới nên không có ô gợi ý địa chỉ; đơn nhận địa chỉ cùng toạ độ của mục đã chọn, nếu mục đó có (BR-39). Địa chỉ chưa có trong sổ thì thêm vào sổ địa chỉ trước ([18](../18-customer-information/README.md) §4.2 bước 8, BR-29).

### 4.8. Huỷ đơn (Cancellation)

27. **Trước khi ký hợp đồng** (`Draft`, `Pending Contract`) — Sale huỷ đơn (kèm mã lý do); hợp đồng chưa ký bị huỷ theo.
28. **Khách gửi yêu cầu huỷ** — từ `Pending Contract` tới khi **xe đầu tiên chở hàng của đơn bàn giao** ([08](../../warehouse/08-packing/README.md) BR-04, *✅ 02/12/2026 tối; mốc đổi 04/12/2026*), khách gửi **yêu cầu huỷ** trên trang đơn ở cổng (từ chat: lối "Yêu cầu huỷ / trả hàng cho đơn này" — *✅ 2026-12-03*):
    - Mỗi đơn chỉ có **một yêu cầu đang chờ**.
    - Hệ thống báo **Sale phụ trách khách (quy tắc chung)** ([00 §6](../../00-system-overview/README.md)).
    - *(✅ 2026-12-03)* Hệ thống đăng **thẻ "Yêu cầu huỷ đơn"** vào hội thoại về đơn ([16](../16-sales-chat/README.md) §4.6 bước 15) và cập nhật thẻ khi yêu cầu được duyệt / từ chối / hết hiệu lực; thẻ không có nút. Sale huỷ đơn thẳng (bước 27, 30) → **thẻ trạng thái đơn** "Đã huỷ".
    - Sale:
      - **Duyệt** → huỷ đơn ngay, kèm phí nếu có (bước 30);
      - **Từ chối**, bắt buộc ghi lý do.
    - Đơn tiến tới mức không huỷ được nữa (xe đầu tiên chở hàng của đơn đã bàn giao, hoặc đã huỷ) trong lúc yêu cầu còn chờ → yêu cầu tự **hết hiệu lực** (`Expired`), kèm ghi chú hướng khách sang **khiếu nại sau nhận** khi hàng có lỗi trong phạm vi (§4.10 — không trả vì đổi ý).

    > ✅ Đã chốt 2026-11-05: khách **không tự huỷ ngay** trên cổng (đơn do Sale chốt và gắn hợp đồng); mọi huỷ từ phía khách đi qua yêu cầu huỷ. Xem [open-questions](../../open-questions/README.md).
29. **Mã lý do huỷ** (BR-13) — khách chỉ chọn 3 lý do đầu *(Quyết định 21/10/2026)*:

    | Mã | Nghĩa | Khách được chọn |
    |----|-------|-----------------|
    | `CUSTOMER_REQUEST` | Khách yêu cầu | ✓ (mặc định) |
    | `DUPLICATE_ORDER` | Đặt trùng | ✓ |
    | `OTHER` | Lý do khác — **bắt buộc ghi chú** | ✓ |
    | `PAYMENT_NOT_RECEIVED` | Không nhận được tiền theo hợp đồng | |
    | `OUT_OF_STOCK` | Không đủ hàng | |
    | `SUSPECTED_FRAUD` | Nghi gian lận | |
    | `CREDIT_REJECTED` | Kế toán từ chối tín dụng | |
    | `PRODUCTION_ISSUE` | Đơn vị sản xuất không đáp ứng được | |

30. **Nhân viên huỷ & phí huỷ** — Sale huỷ đơn (kèm mã lý do) hoặc duyệt yêu cầu huỷ.

    **Chưa có Đơn sản xuất nào của đơn tới `In Production`:** **hoàn toàn bộ**, không được tính phí (BR-11); Đơn sản xuất `Draft` / `Sent` / `Accepted` / `Sample Pending` bị huỷ.

    > ✅ Đã chốt 2026-11-05: huỷ đơn trước khi có Đơn sản xuất tới `In Production` thì hoàn toàn bộ, **kể cả dòng phí khuôn / bản in** ([14](../14-cart-and-order/README.md)) dù mẫu in thử đã làm; giữ lại phí khuôn khi huỷ là phạm vi sau. Xem [open-questions](../../open-questions/README.md).

    **Đơn vị sản xuất đã in hàng loạt** (Đơn sản xuất `In Production` trở đi): chỉ nhân viên huỷ, được tính phí.
    - Phí theo **% số tiền đã thu**, hoặc theo **số tiền thoả thuận** (số nguyên dương, ≤ tổng đơn, kèm lý do ≤ 500 ký tự và chi tiết ≤ 2.000 ký tự).
    - *(✅ 2026-11-28, D46 · D50)* **Bên chịu phí** — mọi lần huỷ đơn **có phí** (Sale huỷ, duyệt yêu cầu huỷ ~~, hay huỷ theo **thẻ thiếu thùng** — §4.14~~ — *✅ 2026-11-29: thẻ không còn hướng huỷ; khách thiếu thùng muốn huỷ thì gửi yêu cầu huỷ như thường*) và phí khi **đóng phần còn lại** (bước 33) đều có trường **Bên chịu phí**, **do Sale chọn** (ý chủ dự án: *"cho nó chọn bên nào chịu phí, bên sales chọn"*): **Khách** (như dưới đây) hoặc **Công ty** (khách không bị tính phí: tiền đã thu hoàn như không phí, không có khoản phí huỷ, không vào công nợ phải thu; số phí kèm lý do, chi tiết ghi nhận là chi phí của công ty — [15](../15-payment/README.md) §4.6 bước 18). Trường **bắt buộc, không chọn sẵn** mỗi khi nhập phí. Kế toán thấy nhãn **"Phí do công ty chịu"** ở phần tiền của đơn và **lọc được danh sách đơn** theo trường này.
    - Tiền đã thu **trả phí trước**. Phần thừa thành **số tiền phải hoàn** (Kế toán chuyển ngoài hệ thống rồi ghi nhận đã hoàn — [15](../15-payment/README.md) §4.5). Phần phí còn thiếu thành **khoản phí huỷ** ([15](../15-payment/README.md) §4.6).
    - Đơn sản xuất `In Production` không huỷ được trong hệ thống: Điều phối sản xuất báo đơn vị sản xuất dừng qua kênh kết nối; hàng đã làm nếu giao về vẫn nhập kho theo Đơn sản xuất (BR-07); không giao gì thì Điều phối sản xuất đóng Đơn sản xuất (`Closed`).
31. **Mốc khoá huỷ** *(Quyết định 21/10/2026: đơn `Packed` không huỷ được; 2026-11-04: dời về thùng đầu tiên dán nhãn; ✅ 02/12/2026 tối: dời về bắt đầu xếp xe, nhãn không còn khoá; **✅ 04/12/2026: dời về xe đầu tiên chở hàng của đơn bàn giao** — không còn bước "Bắt đầu xếp xe")* — Đơn **huỷ được cho tới khi xe đầu tiên chở hàng của đơn được bàn giao**; từ đó đơn **không huỷ được nữa**; sau khi nhận hàng chỉ còn **khiếu nại** lỗi trong phạm vi (§4.10 — *cập nhật 10/12/2026, KN-2; trước đây "mọi thay đổi đi qua trả hàng"*). *(✅ 02/12/2026 tối — LC-SAUXEP-0212; chữ cập nhật 04/12/2026)* Khi xe đầu tiên chở hàng của đơn đã bàn giao, nút **Huỷ** và **Đổi địa chỉ** bị **ẩn** và chỉ hiện một dòng "Đơn đã bàn giao, không huỷ hay đổi địa chỉ được". Huỷ đơn sau khi đã kiểm thùng (`Packed` / `Partially Fulfilled` chưa bàn giao): kho huỷ phiên kiểm thùng và shipment `Ready to Dispatch`, thùng về kệ (hàng chờ cất lại — [07](../../warehouse/07-picking/README.md) §4.5), nhãn vô hiệu và được bóc ([08](../../warehouse/08-packing/README.md) BR-04).
32. **Dừng tác vụ kho khi huỷ** — huỷ pick task, put-back nguyên thùng đã lấy (kể cả thùng ở khu `STAGING`), huỷ nhãn giao hàng / gỡ thùng khỏi kế hoạch xếp hàng, huỷ Đơn sản xuất chưa in hàng loạt, nhả giữ hàng ([20](../../warehouse/20-inventory-control/README.md)).
33. **Đóng phần còn lại** — Đơn `Partially Fulfilled` mà phần còn lại sẽ không giao nữa → Sale **đóng phần còn lại** (kèm mã lý do nội bộ; đơn đang treo thì phải gỡ treo trước; *✅ 10/12/2026:* đơn có **ca giao thất bại đang mở** thì không đóng theo bước này — do khách thì Sale ghi **chấm dứt** trên ca, do bên bán thì giao lại (§4.15, BR-43); đóng được cả khi phần đã kiểm thùng & dán nhãn **chưa bàn giao** — phần đó không bị đóng, vẫn được xếp xe và bàn giao như thường; chỉ đóng các thùng chưa kiểm thùng — *✅ Đã chốt 2026-11-13*):
    - Mọi thùng chưa giao **và chưa kiểm thùng** bị đóng (thùng đã kiểm & dán nhãn vẫn giao); đơn đi theo trạng thái các chuyến đã giao, không chuyển thẳng `Completed` *(Quyết định 21/10/2026)*.
    - Đơn sản xuất liên quan: chưa in hàng loạt → huỷ; `In Production` / `Partially Received` → đóng (`Closed`).
    - Phí chỉ tính khi phần bị đóng có hàng đơn vị sản xuất đã làm, ≤ giá trị các thùng bị đóng (số thùng × số cái / thùng × đơn giá / cái), kèm lý do và chi tiết. Có phí thì Sale chọn **Bên chịu phí** (Khách / Công ty) như bước 30 *(✅ 2026-11-28, D50)*.
    - Số phải thu của các đợt được giảm tương ứng; tiền thừa trả phí trước, phần còn lại hoàn; thiếu thì thành khoản phí huỷ ([15](../15-payment/README.md) §4.6).

### 4.9. Treo đơn (On Hold)

34. **Lý do treo:**

    | Lý do | Ai đặt | Ai gỡ |
    |-------|--------|-------|
    | `CREDIT` — tín dụng (vượt hạn mức / quá hạn) | Hệ thống, lúc hợp đồng `Signed` | Kế toán duyệt / từ chối ([15](../15-payment/README.md) §4.3) |
    | `PAYMENT` — thiếu đợt `ON_SIGNING` sau khi huỷ phiếu thu | Kế toán (khi huỷ phiếu thu) hoặc Sale | Sale, **chỉ khi tiền đã đủ lại** |
    | `ADDRESS`, `INVENTORY`, `CUSTOMER`, `FRAUD`, `OTHER` (bắt buộc ghi chú) | Sale | Sale |

    > *(✅ 10/12/2026 — GT-9)* **Bỏ lý do treo `DELIVERY_FAILED`** (✅ 2026-12-01, D115) cùng cơ chế tạm dừng / khôi phục các treo khác: giao thất bại **không treo đơn** — đợt giao mang cờ **"Giao thất bại — chờ xử lý"** (§4.15, BR-42). Treo `DELIVERY_FAILED` chỉ còn trong lịch sử của đơn cũ.

35. Sale treo tay được đơn ở `Confirmed`, `Awaiting Stock`, `Ready to Fulfill`, `Picking`, `Partially Fulfilled`, `Packed`. Đơn đang treo thì không treo thêm lần nữa.
36. **Gỡ treo** (bắt buộc ghi chú) → đơn **quay về trạng thái trước khi treo**, rồi cập nhật theo các chuyến hàng đã có *(Quyết định 19/10/2026)*. Khách chỉ thấy lý do công khai ("đang được xem xét"), không thấy mã lý do nội bộ hay ghi chú.

### 4.10. Khiếu nại sau nhận & trả hàng (Claims & Returns)

> ✅ **Viết lại 10/12/2026 (chủ dự án — [open-questions §N](../../open-questions/README.md) KN-1 … KN-11; ⚠️ KN-12 … KN-20)** — thay luồng "yêu cầu trả hàng" (đơn `Return Requested` → Sale duyệt, phát hành RMA → `Returned` → hoàn tiền; đổi hàng = trả + đơn mới) của 2026-10-06 … 2026-12-03, kể cả ghi chú "quy trình trả hàng làm lại ở đợt 3" của bước 37 cũ (GN-2). Khiếu nại sau nhận là **hồ sơ khiếu nại (Claim)** — chứng từ riêng (§5.9), **không đổi trạng thái đơn**; một đơn có nhiều hồ sơ, xử lý song song (BR-44). Bỏ hướng "giảm giá, khách giữ hàng" và "đổi hàng": chỉ còn **in bù** hoặc **bớt**, luôn **thu hồi thùng lỗi** trước khi giải quyết và luôn **theo nguyên thùng** (BR-47). Thùng bị từ chối / thiếu đã ghi trên biên bản lúc giao **không** đi khiếu nại mà đi thẻ "Giao thiếu N thùng" (§4.16) hoặc ca giao thất bại (§4.15). Đơn đã ở `Return Requested` / `Returned` theo luồng cũ là dữ liệu cũ, giữ nguyên.

37. **Phạm vi & thời hạn khiếu nại** (KN-2 … KN-4; BR-45) — chỉ khiếu nại lỗi **bên trong các thùng khách đã nhận**; loại lỗi là trường bắt buộc của hồ sơ:

    | Mã | Loại lỗi |
    |----|----------|
    | `PRINT_DEFECT` | In sai so với **mẫu in khách đã duyệt** (§4.3) — màu lệch rõ, lem, mờ, lệch vị trí |
    | `PRODUCTION_DEFECT` | Lỗi sản xuất — rò, bong keo, biến dạng, mùi lạ |
    | `SHORT_COUNT` | Thiếu cái trong thùng còn niêm phong |
    | `MIXED_SKU` | Lẫn SKU / nhãn sai bên trong thùng |
    | `CONCEALED_DAMAGE` | Hư bên trong mà thùng ngoài nguyên vẹn (lỗi đóng gói) |

    - **Không nhận**: nội dung giống bản khách đã duyệt (kể cả lỗi chính tả trong file của khách); đổi ý; hư / thiếu **bên ngoài** mà biên bản giao nhận không ghi bảo lưu (GN-2 — [09](../../warehouse/09-shipping/README.md) BR-45); hư do khách bảo quản / sử dụng sai.
    - **Không có ngưỡng lỗi** chấp nhận (KN-4): mọi lỗi trong phạm vi đều được giải quyết theo số thùng lỗi.
    - **Một thời hạn khiếu nại** in trên hợp đồng ([14](../14-cart-and-order/README.md) BR-51), mặc định **7 ngày**, tính từ **ngày giao của shipment** chứa thùng. Quá hạn → hệ thống **chặn** gửi hồ sơ cho thùng của shipment đó, cả khách lẫn Sale. Đơn `Completed` / `Closed` **không mở được hồ sơ mới** (BR-19).

    > ⚠️ Giả định: thời hạn tính theo **ngày giao của từng shipment** — đơn nhiều đợt có nhiều mốc; thùng của shipment giao bù / giao lại tính theo ngày giao của chính shipment đó, như mọi shipment. Xem [open-questions KN-12, KN-19](../../open-questions/README.md).

    > ⚠️ Giả định: hồ sơ gửi **trước mốc hết hạn** được nhận kể cả khi cùng đêm đó đơn tới mốc tự hoàn tất — đơn chờ hồ sơ đóng (BR-20). Xem [open-questions KN-20](../../open-questions/README.md).
38. **Gửi hồ sơ** (KN-1, KN-5; BR-44, BR-46) — **khách** gửi trên trang đơn ở cổng hoặc lối từ hội thoại về đơn ([16](../16-sales-chat/README.md)); **Sale gửi thay** khi khách báo qua chat / điện thoại — hồ sơ ghi **"làm hộ"**. Hồ sơ gồm (bảng ở §3):
    - **shipment** đã giao của đơn và **SKU**;
    - **thùng lỗi (LPN)** — chọn từ các thùng khách đã nhận của shipment (shipment `Delivered`, hoặc thùng `RECEIVED` của `Delivered with Exceptions` — BR-40), hoặc quét / nhập mã LPN; thùng khác không chọn được;
    - **loại lỗi** (bước 37) và **số cái lỗi ước tính** (chỉ là thông tin);
    - **1–10 ảnh / video** — ảnh nhãn thùng và ảnh lỗi.

    Hồ sơ → **`Submitted`** (Chờ Sale xem xét). Hệ thống báo **Sale phụ trách khách** (quy tắc chung — [00 §6](../../00-system-overview/README.md)) và **Quản lý kinh doanh**; đăng **thẻ "Khiếu nại"** vào hội thoại về đơn và cập nhật thẻ theo vòng đời hồ sơ ([16](../16-sales-chat/README.md) BR-25 — thay thẻ "Yêu cầu trả hàng" chỉ đọc). **Đơn không đổi trạng thái**; khách thấy "đang khiếu nại" theo từng hồ sơ (§5.2).
39. **Sale xem xét & đề xuất** (KN-5 … KN-7; BR-44, BR-46, BR-47) — **chỉ thẩm định qua ảnh / video**: không yêu cầu gửi mẫu, không cử người tới tận nơi. **Sale tự quyết mọi hồ sơ** — không ngưỡng giá trị, không cần Quản lý kinh doanh duyệt, không có hạn xử lý; mọi Sale làm được, người khác người phụ trách / người thay thì ghi "làm hộ" (BR-32). Sale chọn một:
    - **Yêu cầu bổ sung** ảnh / video → `Info Requested`; khách bổ sung → `Submitted`. Hồ sơ đã gửi trong hạn thì thời gian bổ sung **không tính** vào hạn khiếu nại.
    - **Từ chối** (ngoài phạm vi, không đủ chứng cứ) → `Rejected`, kèm **lý do** gửi khách.
    - **Chấp nhận & đề xuất** — một trong hai hướng dưới và **số thùng chấp nhận** → `Proposed`; đề xuất hiện trên thẻ "Khiếu nại" và trang đơn.

    | Hướng | Nghĩa | Hàng | Tiền & hoá đơn |
    |-------|-------|------|----------------|
    | **In bù / giao bù** | Giao lại cho khách **số thùng được chấp nhận** — mặc định khi khách đòi hàng (LTM 2005 Đ297) | Còn tồn của SKU tại kho xuất → giao theo luồng thường (release → lấy hàng → kiểm thùng → xếp xe → phân xe & tài xế, có lịch hẹn nhận hàng — [09](../../warehouse/09-shipping/README.md) BR-43); thiếu tồn → **Đơn sản xuất bù** tham chiếu hồ sơ (§4.13 bước 54b). Đi **kèm đợt sau** nếu đơn còn đợt chưa release (cùng lần release), không thì **shipment giao bù riêng** — khác giao bù của thẻ "Giao thiếu N thùng" (chỉ kèm đợt sau — §4.16) | Không thu thêm; hoá đơn không đổi — hàng thay thế miễn phí (⚠️ KN-17) |
    | **Bớt** | Không giao bù; số thùng được chấp nhận **trừ khỏi phần đã giao** của đơn | Không có hàng đi | Hoàn tiền hoặc trừ vào đơn sau; thùng đã có hoá đơn → **hoá đơn điều chỉnh giảm** do bên bán lập (NĐ 254/2026 + TT 91/2026 — [21](../21-e-invoice/README.md) §4.4); chi tiết tiền ở đợt 4 (⚠️ KN-17) |

    > ⚠️ Giả định: từ chối **bắt buộc lý do**, khách thấy lý do trên thẻ "Khiếu nại" và trang đơn. Xem [open-questions KN-13](../../open-questions/README.md).
40. **Khách trả lời, thu hồi & kiểm thùng** (KN-7 … KN-11; BR-18, BR-47) — khách (chủ sở hữu đơn) bấm **Đồng ý** / **Không đồng ý** trên thẻ "Khiếu nại" (trong chat hoặc trên trang đơn); lựa chọn là **bằng chứng** (ai, lúc nào, nội dung đề xuất lúc đó).
    - **Không đồng ý** → hồ sơ về `Submitted`; Sale đề xuất lại — cần thì hỏi Quản lý kinh doanh bằng **câu hỏi nội bộ** ([16](../16-sales-chat/README.md)).
    - **Đồng ý** → hệ thống cấp **mã trả hàng (RMA)** → `Awaiting Return`; thẻ và trang đơn hiện mã RMA và **địa chỉ kho xuất** của đơn. **Khách tự gửi** các thùng lỗi trong hồ sơ về **kho xuất**, ghi mã RMA trên thùng / phiếu gửi. **Luôn thu hồi** trước khi giải quyết — kể cả thùng thiếu cái hay đã dùng một phần (trả cả phần còn lại của thùng — KN-9).
    - **Kho nhận** qua [03](../../warehouse/03-receipt/README.md) bằng **phiếu nhập Hàng hoàn** tham chiếu **hồ sơ khiếu nại / mã RMA**: quét LPN, **chỉ nhận thùng trong hồ sơ** ([03](../../warehouse/03-receipt/README.md) BR-14), nhập vào khu `QUARANTINE` → hồ sơ `Received`. Phiếu **chỉ nhập hàng**, không động tới tiền.
    - **Quản lý kho kiểm từng thùng** (như GT-8): **lỗi thật** → **ghi giảm có duyệt** ([20](../../warehouse/20-inventory-control/README.md) §4.3) tham chiếu hồ sơ khiếu nại; **không thấy lỗi** → **gỡ cách ly** — thùng thành tồn SKU riêng của chính khách tại kho xuất (cất qua [05](../../warehouse/05-putaway/README.md)); ghi **kết quả kiểm** từng thùng vào hồ sơ.
    - **Không truy xuất / khoá lô** từ khiếu nại — chỉ xử lý đúng các thùng trong hồ sơ (KN-10). **Đòi đơn vị sản xuất** hoàn toàn **ngoài hệ thống** (KN-11).

    > ⚠️ Giả định: thẻ "Khiếu nại" và hồ sơ hiện cho khách **trạng thái, đề xuất, mã RMA và địa chỉ kho xuất** để gửi thùng về. Xem [open-questions KN-16](../../open-questions/README.md).

    > ⚠️ Giả định: chi phí khách gửi trả thùng lỗi do **bên bán chịu** khi khiếu nại được chấp nhận; thùng Quản lý kho thấy không lỗi thì **khách chịu**; cách hoàn chi phí chốt ở đợt 4. Xem [open-questions KN-14](../../open-questions/README.md).

    > ⚠️ Giả định: khách **không gửi / gửi thiếu** → chỉ giải quyết các thùng đã về; hồ sơ ở `Awaiting Return` **không có hạn**, Sale nhắc khách (có thể cần thêm hạn). Xem [open-questions KN-15](../../open-questions/README.md).
41. **Giải quyết & đóng hồ sơ** (KN-8, KN-9; BR-44, BR-47) — **chỉ sau khi hàng về**: Sale thực hiện hướng đã thống nhất cho **số thùng đã về kho và được Quản lý kho xác nhận lỗi**; thùng Quản lý kho thấy không lỗi → Sale **từ chối phần đó** kèm lý do → hồ sơ **`Resolved`**. Mọi con số theo **nguyên thùng**; số cái lỗi chỉ là thông tin.
    - **In bù** → hệ thống tạo **shipment giao bù** tham chiếu hồ sơ (kèm đợt sau, hoặc riêng — bước 39); Quản lý kho của kho xuất được báo để release; thiếu tồn thì Điều phối sản xuất được báo lập Đơn sản xuất bù (§4.13 bước 54b). Đơn **không đổi trạng thái**. Shipment giao bù giao thất bại → ca giao thất bại (§4.15); giao có ngoại lệ → thẻ "Giao thiếu N thùng" (§4.16); thùng của shipment này khiếu nại được như mọi shipment (⚠️ KN-19).
    - **Bớt** → số thùng chấp nhận trừ khỏi phần đã giao của dòng đơn; tiền (hoàn / trừ đơn sau) và nháp hoá đơn điều chỉnh giảm theo bước 39 (⚠️ KN-17).
    - **Rút hồ sơ** — khách rút được khi hồ sơ ở `Submitted`, `Info Requested`, `Proposed` hoặc `Awaiting Return` → `Withdrawn`; kho đã nhận hàng (`Received`) thì không rút.
    - **Đơn không tự hoàn tất** khi còn hồ sơ chưa đóng (`Submitted` … `Received`); mọi hồ sơ đã đóng (`Resolved`, `Rejected`, `Withdrawn`) thì đơn tự hoàn tất theo §4.6 bước 21 (BR-20).

    > ⚠️ Giả định: khiếu nại **bớt** có hoàn tiền có đưa đơn tới `Refunded` / `Partially Refunded` hay không chốt ở đợt 4; tạm thời hai trạng thái giữ như hiện tại và hồ sơ khiếu nại không đổi trạng thái đơn. Xem [open-questions KN-17, KN-18](../../open-questions/README.md).

> ✅ Đã chốt 2026-10-06: ly và bao bì in theo thiết kế **chỉ đổi / trả khi lỗi sản xuất**, không đổi / trả vì đổi ý. *(✅ 10/12/2026 — KN-2: nay phạm vi khiếu nại là năm loại lỗi của bước 37; đổi ý vẫn không nhận.)*

### 4.11. Dashboard bán hàng

42. **Ai xem** — Quản lý kinh doanh (Sales Manager), Kế toán, System Admin, Quản lý kho; phạm vi **toàn hệ thống**. Sale **không** xem dashboard. *(✅ 2026-11-28)* Danh sách khách, báo giá, đơn và chat có bộ lọc **"Khách của tôi"** theo Sale phụ trách khách ([18](../18-customer-information/README.md) BR-21); **báo cáo doanh số và số khách theo Sale** (theo Sale phụ trách lúc lập — [14](../14-cart-and-order/README.md) BR-26) chưa làm, để sau. *(✅ 2026-11-29)* Nhân viên Sale, Quản lý kinh doanh, Kế toán mở back office vào trang **"Việc của bạn"** của vai trò mình ([00 §2.6](../../00-system-overview/README.md)); dashboard này là phần báo cáo, không phải trang đầu của ba vai trò đó.
43. **Kỳ báo cáo** — tính theo **lịch Việt Nam** (Asia/Ho_Chi_Minh); mặc định **30 ngày** tính đến hôm nay, tối đa **366 ngày**.
44. **Chỉ số:**

    | Chỉ số | Cách tính |
    |--------|-----------|
    | **Đơn & doanh số (đơn đã ký) theo ngày** | Mỗi ngày (kể cả ngày không có đơn): số đơn, doanh số. **Doanh số (đơn đã ký) = tổng chưa thuế của các đơn đã ký hợp đồng − đơn đã huỷ** (dòng hàng + dòng phí, không gồm tiền thuế VAT — [14](../14-cart-and-order/README.md) BR-09, BR-21), ghi vào **ngày ký hợp đồng**; đơn bị huỷ sau đó được trừ ở chính ngày ký. Đơn treo (kể cả treo tín dụng khi ký) vẫn tính; đơn chưa ký hợp đồng (`Draft`, `Pending Contract`) không tính |
    | **Tổng kỳ** | Số đơn, doanh số, **giá trị đơn trung bình**, so sánh % với kỳ liền trước cùng độ dài |
    | **SKU bán chạy** | Xếp theo doanh số (thành tiền dòng, chưa thuế) rồi số thùng; mặc định 10, tối đa 100 |
    | **Đơn theo trạng thái** | Số đơn hiện tại ở từng trạng thái (§5.1), không theo kỳ |

    > ✅ Đã chốt 2026-11-15 ([open-questions D33](../../open-questions/README.md)): chỉ số trên dashboard là **doanh số (đơn đã ký)**, không gọi là doanh thu — một đơn được tính từ khi **hợp đồng được ký**, **trước thuế**, gồm dòng phí khuôn / bản in và vận chuyển; SKU bán chạy xếp theo thành tiền dòng chưa thuế. **Doanh thu** (theo hoá đơn đã phát hành cho từng lần giao) xem ở **sổ hoá đơn** của Kế toán ([21](../21-e-invoice/README.md)), không ở dashboard này.

45. Chỉ tính đơn **VND**; chỉ nhóm **theo ngày** (theo tuần / tháng, khách hàng mua nhiều nhất, xuất file: phạm vi sau — [open-questions D18](../../open-questions/README.md)).
46. Người có quyền xuất báo cáo có thể yêu cầu **tính lại** số liệu tổng hợp.

Báo cáo khác: bảng sức chứa kho ([06](../../warehouse/06-warehouse-map-slotting/README.md)), **báo cáo công nợ theo khách & tuổi nợ** ([15](../15-payment/README.md) §4.7), **báo cáo xuất – nhập – tồn** ([20](../../warehouse/20-inventory-control/README.md) §4.10), sổ hoá đơn ([21](../21-e-invoice/README.md)), danh sách Đơn sản xuất theo trạng thái (§5.3), **lịch sản xuất** (§4.12).

### 4.12. Lịch sản xuất & cảnh báo trễ

*(✅ Đã chốt 2026-11-07 — góp ý hội đồng.)* Sản xuất nằm ngoài hệ thống, nên lịch sản xuất là **màn hình theo dõi** các Đơn sản xuất, không lập kế hoạch năng lực của xưởng.

47. **Lịch sản xuất** — danh sách / dòng thời gian mọi Đơn sản xuất **đang mở** (`Draft` → `Partially Received`), xếp theo **ngày cần hàng**: đơn vị sản xuất, đơn bán và **đợt giao** (cửa sổ giao), khách, kho nhận, số thùng, trạng thái, **ngày hoàn thành dự kiến**, cờ trễ. Lọc theo đơn vị sản xuất, kho nhận, khoảng ngày, chỉ hiện dòng có cảnh báo. Kèm danh sách **đợt giao còn thiếu mà chưa có Đơn sản xuất đủ** — nơi Điều phối sản xuất bắt đầu lập Đơn sản xuất (§4.3 bước 6). Ai xem: Điều phối sản xuất, Sales Manager; Quản lý kho chỉ thấy kho mình. *(✅ Chốt lại 2026-11-29)* Sale không dùng màn này mà xem màn **"Tiến độ đơn của khách"** (bước 47a).

    47a. **Tiến độ đơn của khách** *(✅ Đã chốt 2026-11-29)* — màn **chỉ đọc** dành cho Sale, cùng dữ liệu với lịch sản xuất nhưng bày theo việc chăm sóc khách (BR-36):
    - mặc định **khách của tôi** — khách mình **đang** phụ trách hoặc đang lo thay hôm nay, không theo Sale phụ trách lúc lập chứng từ; các nhóm **Đang chờ hàng**, **Chờ khách duyệt mẫu**, **Có nguy cơ trễ**;
    - mỗi dòng: khách, đơn bán, đợt giao, SKU, số thùng cần / đã nhận, ngày cần hàng, ngày hoàn thành dự kiến, vòng mẫu (ảnh mẫu, ghi chú khách, số vòng miễn phí, cảnh báo vượt số vòng), cảnh báo trễ;
    - **không hiện**: **tên đơn vị sản xuất**, giá và ghi chú nội bộ của xưởng, chọn đơn vị sản xuất, kênh / email gửi xưởng, phiếu gửi nội bộ, bảng sức chứa kho — các thông tin của xưởng chỉ cho người có quyền xem việc gửi Đơn sản xuất (Điều phối sản xuất, Quản lý kho…); **không có** thao tác lập / gửi / huỷ / cập nhật tiến độ Đơn sản xuất — đó là việc của Điều phối sản xuất;
    - thao tác duy nhất của Sale: **mở chat** đúng khách để nhắc khách duyệt mẫu (thẻ do hệ thống tự đăng) / báo trễ, **mở đơn** để thoả thuận dời cửa sổ giao (§4.5). Sale không duyệt mẫu thay khách ([16](../16-sales-chat/README.md) BR-10).
48. **Cảnh báo trễ** — hệ thống tính lại khi dữ liệu liên quan đổi (lập / gửi / nhận Đơn sản xuất, ghi ngày hoàn thành dự kiến, dời cửa sổ giao, bàn giao) và **quét mỗi đêm**:

    | Mã | Khi nào | Báo cho |
    |----|---------|---------|
    | `AT_RISK` — nguy cơ trễ | Đơn sản xuất `Accepted` trở đi có **ngày hoàn thành dự kiến muộn hơn ngày cần hàng** | Điều phối sản xuất, Sale phụ trách khách (quy tắc chung), Sales Manager |
    | `PRODUCTION_LATE` — sản xuất trễ | Đã qua **ngày cần hàng** mà Đơn sản xuất chưa `Received` (còn `Sent` → `Partially Received`) | Điều phối sản xuất, Sale phụ trách khách (quy tắc chung), Sales Manager |
    | `PO_NEEDED` — cần lập Đơn sản xuất | Đợt giao còn thiếu thùng chưa được Đơn sản xuất đang mở nào phủ, và số ngày tới **ngày cần hàng mặc định** của đợt (hạn giao X − N ngày — *✅ 2026-12-04, D140*; trước đây tới ngày bắt đầu cửa sổ giao) ≤ **thời gian sản xuất chuẩn** (⚠️ mặc định 14 ngày — B44) | Điều phối sản xuất, Sale phụ trách khách (quy tắc chung), Sales Manager |
    | `DELIVERY_LATE` — đợt giao trễ | Đã qua **ngày kết thúc cửa sổ giao** mà đợt chưa bàn giao hết | Sale phụ trách khách (quy tắc chung), Sales Manager, Quản lý kho của kho xuất |

49. Cảnh báo hiện trong **hộp thông báo**, trên **lịch sản xuất**, màn **Tiến độ đơn của khách** của Sale (bước 47a) và **trang đơn** (nội bộ); **không chặn** thao tác nào. Cảnh báo **tự đóng** khi điều kiện không còn (Đơn sản xuất đã nhận đủ, ngày dự kiến được cập nhật sớm hơn, Đơn sản xuất đã lập, cửa sổ giao được dời, đợt đã bàn giao).
50. **Xử lý** — Điều phối sản xuất liên hệ đơn vị sản xuất, cập nhật ngày hoàn thành dự kiến, lập Đơn sản xuất khi có `PO_NEEDED`; Sale báo khách qua chat và — nếu khách đồng ý — **dời cửa sổ giao** (§4.5, mã `SELLER_DELAY` khi do bên bán). Khách không thấy cảnh báo nội bộ; khách thấy lịch giao hiệu lực và tình trạng từng đợt (§5.2).

### 4.13. Đơn sản xuất bù (hàng lỗi sau nhập kho)

*(✅ Đã chốt 2026-11-07.)* Thùng nhập theo Đơn sản xuất mà phát hiện lỗi sau khi nhận (khi cất, lấy, kiểm thùng, kiểm kê) được cách ly và ghi giảm ở [20](../../warehouse/20-inventory-control/README.md) §4.8. Phần đơn bán bị thiếu vì thùng lỗi được sản xuất lại bằng **Đơn sản xuất bù** — một Đơn sản xuất loại **bù**, đi cùng vòng đời §5.3.

51. **Báo hàng lỗi** — Quản lý kho cách ly thùng lỗi rồi ghi giảm bằng điều chỉnh `DAMAGED` có duyệt ([20](../../warehouse/20-inventory-control/README.md) §4.3, §4.8). Thùng đang giữ cho đơn phải được nhả trước khi cách ly, nên đợt giao của đơn quay lại thiếu (§5.5). Khi điều chỉnh được duyệt, hệ thống **báo Điều phối sản xuất**: thùng, SKU, lô (= mã Đơn sản xuất gốc), đơn bán đang thiếu (nếu có).

    > ⚠️ Giả định: hệ thống tự gửi thông báo (`WARN`) cho Điều phối sản xuất khi một điều chỉnh `DAMAGED` của thùng có lô là một Đơn sản xuất được duyệt; Quản lý kho không phải nhập thêm gì. Xem [open-questions B45](../../open-questions/README.md).
52. **Lập Đơn sản xuất bù** (`Draft`) — Điều phối sản xuất lập từ Đơn sản xuất gốc; hệ thống điền sẵn đơn bán, đơn vị sản xuất, kho nhận (= kho xuất), SKU và file in của snapshot:
    - đầu đơn ghi **loại = bù**, bắt buộc tham chiếu **Đơn sản xuất gốc** và **phiếu điều chỉnh ghi giảm**;
    - **đợt giao** = đợt sớm nhất còn thiếu của đơn bán; **số thùng** ≤ số thùng đã ghi giảm và ≤ phần thiếu của đợt đó; ngày cần hàng mặc định như bước 6;
    - cờ duyệt mẫu in **mặc định tắt** (SKU đã sản xuất), Điều phối sản xuất vẫn bật được;
    - cảnh báo sức chứa như Đơn sản xuất thường (BR-25).

    > ✅ Chốt lại 2026-11-19: Đơn sản xuất **không ghi tiền** (bỏ đơn giá gia công, kể cả giả định "đơn giá bù mặc định 0"); chi phí và đổi trả với đơn vị sản xuất thoả thuận ngoài hệ thống. Xem [open-questions B45](../../open-questions/README.md).
53. **Gửi, nhập kho** — như Đơn sản xuất thường (bước 7–13): Điều phối sản xuất gửi, không qua duyệt *(✅ Chốt lại 2026-11-20, BR-23)*, hệ thống gửi qua kênh kết nối; hàng về nhập theo Đơn sản xuất bù (lô = mã Đơn sản xuất bù) và giữ cho đơn bán liên quan. Truy xuất lô hiện liên kết tới Đơn sản xuất gốc ([20](../../warehouse/20-inventory-control/README.md) §4.7).
54. **Không lập bù** khi thùng lỗi là **hàng dư** (không đơn nào đang cần) hoặc đơn bán đã huỷ / đóng phần còn lại — chỉ ghi giảm. Lịch giao bị ảnh hưởng thì Sale báo khách và dời cửa sổ giao nếu khách đồng ý (§4.5, mã `SELLER_DELAY`).

    54a. **Giao bù thiếu tồn** *(✅ 10/12/2026 — GT-12)* — shipment giao bù của thẻ "Giao thiếu N thùng" (§4.16) mà tồn của SKU tại kho xuất không đủ → theo luồng thiếu hàng sẵn có: Điều phối sản xuất lập **Đơn sản xuất bù** cho số thùng còn thiếu, cùng đơn bán, SKU, kho nhận, gắn **đợt cũ** (đợt có thùng thiếu); tham chiếu **thẻ giao thiếu** — kèm phiếu ghi giảm khi thùng hư đã nhập lại rồi ghi giảm; thùng `MISSING` không có tồn để ghi giảm, chỉ có sự cố vận chuyển ([09](../../warehouse/09-shipping/README.md) BR-53). Bên bán chịu chi phí; hàng về thì shipment giao bù release cùng đợt sau còn lại.

    54b. **In bù theo khiếu nại thiếu tồn** *(✅ 10/12/2026 — KN-7, KN-8)* — Sale thực hiện hướng **in bù** của hồ sơ khiếu nại (§4.10 bước 41) mà tồn của SKU tại kho xuất không đủ → Điều phối sản xuất lập **Đơn sản xuất bù** cho số thùng còn thiếu, cùng đơn bán, SKU, kho nhận, gắn đợt của shipment bị khiếu nại; tham chiếu **hồ sơ khiếu nại** kèm phiếu ghi giảm các thùng lỗi đã xác nhận. Hàng về thì shipment giao bù theo khiếu nại được release (kèm đợt sau, hoặc riêng). Bên bán chịu chi phí; đòi đơn vị sản xuất ngoài hệ thống (KN-11).

### 4.14. Thiếu thùng sau khi release — khách chọn hướng trên thẻ chat

*(✅ Đã chốt 2026-11-28.)* Áp dụng khi đơn đang **treo `INVENTORY`** vì một số thùng của **đợt giao đang xuất** không còn — báo thiếu khi lấy hàng, thùng bị loại ở trạm kiểm thùng, kiểm kê thấy thiếu thùng đang giữ cho đơn, shipment `Ready to Dispatch` bị huỷ ([07](../../warehouse/07-picking/README.md) §4.4, [08](../../warehouse/08-packing/README.md) §4.2 bước 4, [09](../../warehouse/09-shipping/README.md) §5.1) — và **Quản lý kho không phân bổ lại được** đủ số thùng thiếu từ kho xuất ([07](../../warehouse/07-picking/README.md) §4.4 bước 11). Thùng của cùng SKU ở kho khác không dùng được và không chuyển kho (BR-22), nên **không có hướng "lấy từ kho khác"**.

> *(✅ 10/12/2026)* Thẻ này chỉ cho thiếu thùng **trước khi bàn giao** (đợt đang xuất). Thiếu **sau khi giao** — thùng khách từ chối trong tiêu chí, hoặc thiếu khi giao — đi thẻ khác: **"Giao thiếu N thùng"** (§4.16, §5.8, BR-41).

> ✅ Đã chốt 2026-11-28 (D49): thẻ **chỉ** dùng cho thiếu thùng **sau khi release** như trên. Thiếu hàng lúc đơn vừa `Confirmed` (§4.2 bước 5) vẫn đi Đơn sản xuất như cũ, và Đơn sản xuất bị **đóng thiếu** (§4.4 bước 16) vẫn do Điều phối sản xuất / Sale xử lý như cũ, không qua thẻ. Khi Sale thực hiện hướng khách chọn, **dòng lấy hàng `Short` bị huỷ** và **khoản giữ trên thùng thiếu được nhả**; thùng đó vẫn bị chặn tới khi chênh lệch kiểm kê được duyệt ([07](../../warehouse/07-picking/README.md) §4.4 bước 10, BR-09). Xem [open-questions D49](../../open-questions/README.md).

> ✅ Chốt lại 2026-11-29 (thay "bốn hướng" của 2026-11-28 — D46): thẻ chỉ còn **ba hướng** — **chờ sản xuất phần thiếu**, **giảm số thùng**, **giao một phần rồi đóng phần còn lại**. **Bỏ hướng "Huỷ đơn"** khỏi thẻ. Khách vẫn muốn huỷ thì gửi **yêu cầu huỷ** theo luồng thường (§4.8 — khách yêu cầu, Sale duyệt), hoặc Sale huỷ theo §4.8 bước 30 với căn cứ khách đồng ý; luồng huỷ và trường **Bên chịu phí** của mọi lần huỷ có phí **giữ nguyên** (D50). Xem [open-questions D46](../../open-questions/README.md).

55. **Gửi thẻ** — Sale đang được giao hội thoại của khách (người phụ trách / người thay — [16](../16-sales-chat/README.md) BR-12) bấm **"Gửi thẻ thiếu thùng"** trên trang đơn hoặc trong hội thoại. Hệ thống **lập thẻ từ dữ liệu đơn** — Sale không gõ số liệu ([16](../16-sales-chat/README.md) BR-15) — và gửi vào hội thoại của khách gắn ngữ cảnh đơn:

    | Phần | Nội dung |
    |------|----------|
    | **Đầu thẻ** | Tiêu đề **"Đơn thiếu N thùng"** (N = tổng số thùng thiếu của đợt); mã đơn; **đợt giao** (số đợt, cửa sổ giao hiệu lực) |
    | **Dòng thiếu** | Mỗi SKU thiếu: SKU riêng của khách (mã, tên), số thùng của đợt, số thùng đã có cho đợt, **số thùng thiếu**, số cái / thùng |
    | **Các hướng** | Mỗi hướng một nút, kèm **hệ quả tiền và ngày giao** (bước 56); hướng không làm được lúc gửi thì không hiện |
    | **Lời nhắn của Sale** | Tuỳ chọn, ≤ 500 ký tự; khách thấy |

    Thẻ **không** hiện: mã lý do treo, lý do báo thiếu, mã LPN, vị trí, phiếu kiểm kê, ghi chú nội bộ (§4.9 bước 36; [16](../16-sales-chat/README.md) BR-07).
56. **~~Bốn~~ Ba hướng & hệ quả cho khách** *(✅ Chốt lại 2026-11-29)* — số tiền trên thẻ do hệ thống tính lúc gửi, theo đúng quy tắc tiền của thao tác tương ứng ([15](../15-payment/README.md) §4.6):

    | Hướng | Nghĩa | Tiền | Ngày giao | Hiện khi |
    |-------|-------|------|-----------|----------|
    | **Chờ sản xuất phần thiếu** | Điều phối sản xuất lập Đơn sản xuất cho số thùng thiếu của đợt, kho nhận = kho xuất (§4.3); đợt giao chờ đủ hàng rồi giao | Không đổi | Thẻ ghi **ngày giao dự kiến**: ngày hoàn thành dự kiến của Đơn sản xuất đang mở phủ phần thiếu của đợt (nếu có); không có thì ngày gửi thẻ + **thời gian sản xuất chuẩn** (của đơn vị sản xuất đã làm cho đơn — dài nhất; chưa có thì mặc định cấu hình — như `PO_NEEDED`, §4.12, B44). Ngày đó sau cửa sổ giao hiện tại → chọn hướng này là **bằng chứng khách đồng ý dời cửa sổ giao** tới ngày đó (BR-28, bước 58) | Luôn hiện |
    | **Giảm số thùng** | Bỏ đúng **số thùng thiếu** của các dòng thiếu trong **đợt đang xuất**; phần còn lại của đợt và các đợt sau giữ nguyên; **không cần phụ lục hợp đồng** | **Số phải thu giảm** theo giá trị số thùng bỏ (số thùng × số cái / thùng × đơn giá / cái, kèm thuế VAT — [15](../15-payment/README.md) §4.6 bước 19); không phí | Đợt giao đi trong cửa sổ hiện tại với số thùng còn lại | **Luôn hiện** (✅ 2026-11-28, D51 — tên nút "Giảm số thùng"; khách tự chọn) |
    | **Giao một phần rồi đóng phần còn lại** | Giao trước các thùng đã có của đợt (§4.5 bước 18), rồi **đóng phần còn lại của đơn** (§4.8 bước 33) | Giảm theo giá trị các thùng bị đóng; phí chỉ khi phần bị đóng có hàng đơn vị sản xuất đã làm (§4.8 bước 33) | Phần có sẵn đi trong cửa sổ hiện tại. **Mọi đợt sau chưa giao cũng bị đóng** (§5.5) — thẻ ghi rõ khi đơn còn đợt sau | Quyết định giao một phần chưa bị khoá (BR-15) |

    > ✅ Đã chốt 2026-11-28 (D45): **"giảm số thùng"** chỉ bỏ đúng **số thùng thiếu của đợt đang xuất**, **không cần phụ lục hợp đồng** (như đổi SKU — §4.7 bước 25; hợp đồng đã ký giữ nguyên), **số phải thu giảm** như bước 19 của [15](../15-payment/README.md) §4.6 cho riêng số thùng bỏ. Hướng này **luôn bật** (không có cấu hình tắt). Xem [open-questions D45](../../open-questions/README.md).

    > ✅ Đã chốt 2026-11-28 (D51): hướng **"Giảm số thùng"** **luôn hiện** trên thẻ và khách tự chọn — kể cả khi đợt không còn thùng nào đã có hoặc đã có Đơn sản xuất đang mở phủ phần thiếu. ✅ Đã chốt 2026-11-28 (D52): chọn mà **đợt thành rỗng** (không còn thùng nào đã có) thì **đóng đợt đó** như "đóng phần còn lại" riêng cho đợt — giảm số phải thu tương ứng, các đợt khác giữ nguyên; là đợt cuối và không còn gì phải giao thì đơn kết thúc theo luật đóng phần còn lại (bước 33); Đơn sản xuất đang mở cho phần đó bị huỷ theo luật hiện tại. Xem [open-questions D52](../../open-questions/README.md).

    > ✅ Đã chốt 2026-11-28 (D46) *(✅ Chốt lại 2026-11-29: hướng huỷ đơn đã bỏ khỏi thẻ; phần "Bên chịu phí" dưới đây giữ nguyên, áp cho mọi lần huỷ có phí — D50)*: khách chọn **huỷ đơn** vì bên bán thiếu hàng thì **giữ quy tắc phí hiện hành** của §4.8 bước 30 (sau khi đã có Đơn sản xuất `In Production` nhân viên có thể tính phí theo thoả thuận), và phí có thêm trường **"Bên chịu phí"** — **Khách** hoặc **Công ty**. Ý chủ dự án: *"Tôi nghĩ có tính phí nhưng bên nào sẽ chịu phí chứ nhỉ? ý là phải có trường đó ví dụ bên mình chịu phí thì kế toán sẽ xử lý vì khi production thì có nhiều cái liên quan đâu chỉ vấn đề đúng sai"*. Khách chịu → như hiện nay; Công ty chịu → khách không bị tính phí, số phí ghi nhận là **chi phí của công ty** để Kế toán xử lý (bước 58, [15](../15-payment/README.md) §4.6 bước 18). ✅ Đã chốt 2026-11-28 (D50): trường **Bên chịu phí** áp cho **mọi** lần huỷ có phí và cả phí đóng phần còn lại (bước 30, 33), do Sale chọn, bắt buộc, không chọn sẵn; Kế toán thấy nhãn **"Phí do công ty chịu"** ở phần tiền của đơn và lọc được đơn theo trường này — xem [open-questions D50](../../open-questions/README.md).

    > ✅ Đã chốt 2026-11-28 (D48): hướng **"chờ sản xuất"** mang **ngày giao dự kiến** (từ Đơn sản xuất hoặc thời gian sản xuất chuẩn, như bảng trên); khách chọn hướng này là **bằng chứng hợp lệ của BR-28** để dời cửa sổ giao **tới đúng ngày đó** — Sale xác nhận khi thực hiện (bước 58), lịch sử dời cửa sổ ghi **thẻ** làm bằng chứng. Dời tới ngày khác (ví dụ Đơn sản xuất báo trễ hơn sau đó) vẫn cần bằng chứng như BR-28. Xem [open-questions D48](../../open-questions/README.md).
57. **Khách chọn** — khách (chủ sở hữu đơn) bấm một hướng trên thẻ — trong chat, hoặc trên trang đơn ở cổng (§5.2) — xem lại hệ quả tiền / ngày, xác nhận, kèm lời nhắn tuỳ chọn (≤ 500 ký tự). Thẻ → **Khách đã chọn** (`Answered`). Mỗi thẻ chọn **một lần**; muốn đổi thì nhắn Sale, Sale gửi thẻ mới (thẻ cũ → `Superseded`). Sale **không chọn thay khách** dựa trên tin nhắn chữ ([16](../16-sales-chat/README.md) BR-15). Hệ thống báo **Sale phụ trách khách** (quy tắc chung — [00 §6](../../00-system-overview/README.md)).

    **Lựa chọn trên thẻ là bằng chứng khách đồng ý** cho hướng đó: hệ thống lưu ai bấm, lúc nào, hướng nào và nội dung thẻ lúc đó (số thùng, số tiền); Sale không phải đính thêm file hay tin nhắn.
58. **Sale thực hiện** — Sale bấm **Thực hiện** trên thẻ hoặc trên trang đơn (mọi Sale có quyền tương ứng; người khác người phụ trách / người thay thì ghi "làm hộ" — BR-32). Hệ thống chạy **đúng thao tác hiện có** của hướng, với đúng điều kiện của thao tác đó; ghi chú của thao tác tự điền "Theo lựa chọn của khách trên thẻ thiếu thùng" kèm mã thẻ:

    | Hướng | Hệ thống làm khi Sale bấm Thực hiện | Bước tiếp theo |
    |-------|-------------------------------------|----------------|
    | Chờ sản xuất phần thiếu | Huỷ các dòng lấy hàng thiếu của đợt (khoản giữ trên thùng thiếu được nhả; thùng đó vẫn chờ kiểm kê — [07](../../warehouse/07-picking/README.md) BR-09) → số thùng thiếu thành **phần thiếu của đợt giao**; **gỡ treo** `INVENTORY` (§4.9 bước 36); báo **Điều phối sản xuất** lập Đơn sản xuất cho đợt (§4.3 bước 6) và **Quản lý kho** của kho xuất. Ngày giao dự kiến trên thẻ sau cửa sổ giao hiện tại → hộp xác nhận có thêm **dời cửa sổ giao** tới ngày đó (mã `SELLER_DELAY`, bằng chứng = thẻ, đúng điều kiện BR-28); Sale xác nhận thì dời cùng lúc, lịch sử dời cửa sổ ghi mã thẻ. Dời bị từ chối theo BR-28 → không đổi gì | Thùng đã lấy / đã giữ của đợt chờ tại kho (khu xuất hàng hoặc khu chờ xuất). Hàng về → Quản lý kho phân bổ bổ sung vào cùng task ([07](../../warehouse/07-picking/README.md) §4.3 bước 7) |
    | Giảm số thùng | Huỷ các dòng lấy hàng thiếu của đợt như trên; **bỏ số thùng thiếu** khỏi các dòng đơn và đợt giao (hợp đồng đã ký giữ nguyên, không phụ lục); **giảm số phải thu** của các đợt thanh toán theo giá trị số thùng bỏ như [15](../15-payment/README.md) §4.6 bước 19, không phí — tiền đã thu vượt thành số tiền phải hoàn; **gỡ treo** `INVENTORY`; báo Quản lý kho của kho xuất | Đợt giao đi với số thùng còn lại trong cửa sổ hiện tại; task đi tiếp với các thùng đã có. Thẻ → `Executed` ngay |
    | Giao một phần rồi đóng phần còn lại | Huỷ các dòng lấy hàng thiếu như trên; **bật cho phép giao một phần** (§4.5 bước 18 — không đổi nếu đã bật); **gỡ treo** `INVENTORY`; báo Quản lý kho của kho xuất | Kho hoàn tất kiểm thùng **một phần** → đơn `Partially Fulfilled` ([08](../../warehouse/08-packing/README.md) §4.4); hệ thống báo Sale; Sale bấm **Đóng phần còn lại** trên thẻ / trang đơn (§4.8 bước 33) |

    Thao tác bị từ chối (đơn đã đổi trạng thái, hướng không còn làm được) thì không đổi gì, thẻ giữ `Answered` và Sale thấy lý do. Thẻ → **Đã thực hiện** (`Executed`) khi thao tác cuối của hướng xong (hướng giao một phần: khi đã đóng phần còn lại); khách thấy "Sale đã thực hiện: …".
59. **Khách không trả lời** — thẻ **không tự hết hạn theo thời gian**; Sale nhắc khách trong hội thoại (như nhắc duyệt mẫu in), cảnh báo `DELIVERY_LATE` vẫn chạy khi đợt quá cửa sổ giao (§4.12). Sale vẫn xử lý được **không qua thẻ** bằng các thao tác hiện có (gỡ treo, giao một phần, đóng phần còn lại, huỷ đơn theo §4.8 — nay là đường duy nhất để huỷ khi thiếu thùng; Điều phối sản xuất lập Đơn sản xuất), với ghi chú của thao tác nêu căn cứ khách đồng ý (gọi điện, email…); khi đó thẻ đang mở → `Expired`.

    > ✅ Đã chốt 2026-11-28 (D47): **không có thời hạn** trả lời, không nhắc tự động, không có hướng mặc định khi khách im lặng; **Sale nhắc trong chat**; Sale được xử lý **không qua thẻ** kèm ghi chú căn cứ → thẻ `Expired`. Xem [open-questions D47](../../open-questions/README.md).
60. **Thẻ hết hiệu lực / bị thay** — hệ thống chuyển thẻ `Sent` / `Answered` sang **`Expired`** khi tình huống không còn: Quản lý kho phân bổ lại được đủ thùng (tìm thấy thùng, hàng nhập về) và đơn tự gỡ treo; đơn bị huỷ hoặc đóng phần còn lại bằng đường khác; Sale đã xử lý không qua thẻ (bước 59). Sale gửi **thẻ mới** cho cùng đợt (số thùng thiếu đổi, hoặc khách muốn chọn lại trước khi Sale thực hiện) → thẻ cũ **`Superseded`**. Mỗi đợt giao của đơn chỉ có **một thẻ đang hiệu lực** (`Sent` / `Answered`); một thẻ gồm **mọi SKU thiếu** của đợt.

### 4.15. Giao thất bại — ca giao thất bại (Sale quyết định)

> ✅ **Viết lại 10/12/2026 (chủ dự án — [open-questions §M](../../open-questions/README.md) GT-1, GT-3 … GT-9, ⚠️ GT-15)** — thay bản 2026-12-01 ([D58](../../open-questions/README.md)) và các chốt lại 2026-12-02 / 2026-12-03 ([D115, D116, D117](../../open-questions/README.md)). Không còn chia "lỗi do bên vận chuyển" (`LOST`, `DAMAGED` — tất toán ngay) với "hàng hoàn không do lỗi bên vận chuyển": xe và tài xế là của công ty (XR-0), với khách chỉ có hai **nhóm lỗi** — do khách / do bên bán (GT-1). Không treo đơn `DELIVERY_FAILED` (GT-9); hàng xe chở về vào `QUARANTINE` như hàng hoàn khác (GT-8); giao lại đi lại đủ bước từ release, lấy hàng. Đơn và ca đã xử lý theo luật cũ giữ nguyên, không mở lại.

61. **Tại điểm giao** — tài xế ghi shipment **`Delivery Failed`** trên app kèm **lý do** và **1–5 ảnh bằng chứng** ([09](../../warehouse/09-shipping/README.md) BR-50): `CUSTOMER_ABSENT` (khách vắng / đóng cửa), `REFUSED` (khách từ chối nhận cả shipment), `WRONG_ADDRESS` (sai / không tìm được địa chỉ), `VEHICLE_ISSUE` (xe hỏng / sự cố, không tới được), `LATE` (tới trễ lịch hẹn, khách không nhận), `OTHER` (ghi chú bắt buộc). Lý do tài xế chọn chỉ là **thông tin ban đầu**; nhóm lỗi do Sale ghi (bước 64). Xe **chờ giao lại trong 1–2 ngày** hoặc **chở hàng về kho xuất** — chờ ở đâu, bao lâu hay chở về do Quản lý kho quyết với tài xế qua điện thoại, **ngoài app** ([09](../../warehouse/09-shipping/README.md) BR-54 — GT-3). `LOST`, `DAMAGED` **không còn** là lý do thất bại: mất / hư là kết quả từng thùng kèm **sự cố vận chuyển** ([09](../../warehouse/09-shipping/README.md) BR-53), phần thiếu đó đi §4.16 (GT-2).

    > ⚠️ Giả định: khách từ chối thùng **ngoài tiêu chí từ chối** ([09](../../warehouse/09-shipping/README.md) BR-52) → tài xế ghi `CUSTOMER_OTHER` (lỗi do khách); các thùng đó xử lý như **giao thất bại do khách** — một ca giao thất bại cho **riêng số thùng đó**, phần còn lại của shipment là `Delivered with Exceptions` như thường. Xem [open-questions GT-15](../../open-questions/README.md).

62. **Mở ca** — ngay khi shipment `Delivery Failed` (hoặc có thùng `CUSTOMER_OTHER`), **không chờ hàng về**, hệ thống mở **ca giao thất bại** ở **"Chờ Sale quyết định"** (§5.7), gắn **cờ "Giao thất bại — chờ xử lý"** cho đợt giao của shipment (BR-42) và báo **Sale phụ trách khách** (quy tắc chung — [00 §6](../../00-system-overview/README.md)). **Đơn không đổi trạng thái, không treo** — giữ `Shipped` / `Partially Fulfilled` (GT-9). Hệ thống đăng **thẻ "Giao không thành công"** vào hội thoại về đơn ([16](../16-sales-chat/README.md) §4.6 bước 15) và cập nhật thẻ theo ca — chỉ có mã shipment, trạng thái ca, lý do, cách giao lại, phí; không có ghi chú nội bộ, không có nút. Khách thấy **"giao thất bại"** ở đợt đó (§5.2).
63. **Giao lại tại chỗ hoặc chở về** (GT-3, GT-8):
    - **Xe chờ và giao lại được** (chuyến chưa `Completed`): tài xế ghi **lần giao mới trên cùng shipment** (mốc tới nơi lần nữa, rồi `Delivered` / `Delivered with Exceptions` / `Delivery Failed`); mọi lần giao lưu lịch sử ([09](../../warehouse/09-shipping/README.md) BR-54). Giao lại thành công → ca **tự đóng** ("Đã giao lại tại chỗ"), cờ của đợt gỡ (khi đợt không còn ca nào mở), không phí; thùng thiếu do bên bán của lần giao đó đi §4.16. Thất bại lần nữa → ca giữ nguyên, **hạn không reset** (bước 66).
    - **Xe chở về**: kho nhập **phiếu nhập Hàng hoàn** ([03](../../warehouse/03-receipt/README.md) §4.2) vào khu `QUARANTINE` → shipment `Returned`; Quản lý kho **gỡ cách ly** (cất lại, dùng cho chính khách) hoặc **ghi giảm có duyệt** ([20](../../warehouse/20-inventory-control/README.md) §4.3) — ghi giảm thùng hư tham chiếu sự cố vận chuyển (BR-18). Phiếu **chỉ nhập hàng**: không đóng số lượng trên đơn, không giảm đợt thanh toán, không hoàn tiền. Thùng gỡ cách ly và cất xong được **giữ cho ca** (cho lần giao lại, hoặc giữ hàng chờ khách) trong lúc ca còn mở ([20](../../warehouse/20-inventory-control/README.md) §4.4).
64. **Sale liên hệ khách, ghi nhóm lỗi và một quyết định** — mọi Sale có quyền tương ứng làm được; người khác người phụ trách / người thay thì ghi "làm hộ" (BR-32). Quyết định không cần file bằng chứng; hệ thống không tự nhắn khách ngoài thẻ "Giao không thành công" (bước 62). Sale ghi **nhóm lỗi** (GT-1) kèm **ghi chú căn cứ**:
    - **Do khách** — vắng / từ chối dù đã hẹn, địa chỉ sai do khách, không có người nhận, từ chối thùng ngoài tiêu chí;
    - **Do bên bán** — gồm xe và tài xế của công ty: xe hỏng, tới lệch lịch hẹn, sai hàng, mất / hư trên đường.

    Quyết định (GT-6, GT-7):

    | Quyết định | Chọn được khi | Hàng | Hợp đồng, đợt giao, đợt thanh toán | Phí |
    |------------|---------------|------|------------------------------------|-----|
    | **1. Giao lại riêng** | Mọi nhóm lỗi; **hàng hoàn đã nhập kho** (shipment `Returned`) | **Shipment mới** của cùng đơn, **cùng đợt giao**, cho số thùng giao thất bại; đi lại đủ bước release → lấy hàng → kiểm thùng → kế hoạch xếp xe → phân xe & tài xế → bàn giao ([07](../../warehouse/07-picking/README.md), [08](../../warehouse/08-packing/README.md), [09](../../warehouse/09-shipping/README.md)); **lịch hẹn nhận hàng mới** ([09](../../warehouse/09-shipping/README.md) BR-43) | Giữ nguyên — không phụ lục, không đơn mới | Phí giao thất bại (bước 65) |
    | **2. Giao kèm đợt sau** | Mọi nhóm lỗi; hàng hoàn đã nhập kho; đơn còn một **đợt sau chưa release**, **cùng kho xuất và cùng địa chỉ giao** — **không** bắt cùng một xe, **không** bắt đợt sau release được ngay | Hàng giao lại là shipment **của đợt cũ**, release **cùng lần release của đợt sau** (ngoại lệ của cờ — BR-42), theo lịch hẹn của đợt sau; vẫn **tính cho đợt của chính nó**, không chuyển số lượng giữa các đợt | Giữ nguyên; mỗi đợt giữ đợt thanh toán và hoá đơn của mình | Như trên |
    | **3. Giao lại tới địa chỉ mới** | Mọi nhóm lỗi; khách đồng ý **phụ lục đổi địa chỉ giao** ([14](../14-cart-and-order/README.md) BR-35; §4.7 bước 25a — ngoại lệ mốc bàn giao, BR-34) | Phụ lục có hiệu lực rồi làm như 1 hoặc 2, tới địa chỉ mới, lịch hẹn mới | Phụ lục lưu kèm hợp đồng; phụ phí vận chuyển của phụ lục (nếu có) là khoản thu riêng ([15](../15-payment/README.md) BR-24) | Như trên |
    | **4. Giữ hàng chờ khách nhận** | Chỉ **do khách** (buộc nhận — LTM 2005 Đ50, Đ56, Đ61, Đ297 khoản 5); hàng hoàn đã nhập kho | Hàng giữ ở kho xuất cho đơn; phần đó coi như **đã sẵn sàng giao**; ca → **"Chờ khách hẹn lại"** (không hạn). Khách hẹn lại → Sale ghi quyết định 1, 2 hoặc 3 | **Đợt thanh toán gắn đợt giao vẫn đến hạn**, tính từ ngày Sale ghi quyết định ([15](../15-payment/README.md) BR-34) | Thu khi khách hẹn lại và Sale chọn 1 / 2 / 3 (bước 65) |
    | **5. Chấm dứt** | Chỉ **do khách**; có **căn cứ**: **thoả thuận** với khách (`AGREED` — lúc nào cũng được) hoặc **thông báo** (`NOTICE` — chỉ khi **đã quá hạn trả lời**, bước 66, và công ty đã gửi thông báo chấm dứt ngoài hệ thống theo điều khoản). Ghi được từ khi ca mở, kể cả khi hàng chưa về | **Toàn bộ phần chưa giao** của đơn bị đóng — như đóng phần còn lại (§4.8 bước 33; mọi đợt chưa giao xong → Đã đóng, §5.5); chỉ huỷ việc mà hàng **chưa rời kho**, hàng đã giao giữ nguyên. Hàng hoàn (khi về) thành **tồn tự do của SKU riêng của khách** (BR-07) | Đợt thanh toán **giảm như đóng phần còn lại** ([15](../15-payment/README.md) §4.6 bước 19a) | **Phí huỷ** theo **điều khoản huỷ** của hợp đồng ([14](../14-cart-and-order/README.md) §4.3 bước 13), bù chi phí hàng in riêng; Sale nhập, 0 được, kèm **Bên chịu phí** (D50); trừ vào tiền đã trả, thừa hoàn, thiếu thành khoản phí huỷ; phí huỷ không xuất hoá đơn ([21](../21-e-invoice/README.md) BR-12) |

    **Do bên bán**: chỉ quyết định 1, 2, 3; phí = 0. Hàng giao thất bại ở **đợt cuối** (không còn đợt sau) → không có quyết định 2. Mỗi lần giao lại có **lịch hẹn nhận hàng mới** ([09](../../warehouse/09-shipping/README.md) BR-43). Trong lúc hàng chưa về kho, Sale chỉ **chấm dứt** được (khi do khách).
65. **Phí giao thất bại / giao lại** (GT-5) — Sale **nhập số** khi ghi quyết định 1 / 2 / 3: VND **chưa gồm thuế GTGT**, ≥ 0, **không vượt tổng chi phí phát sinh** (Sale tự đối chiếu — hệ thống không tính chi phí chuyến xe và không gợi ý số, XR-6), **giảm được** sau khi ghi; đính chứng từ (tuỳ chọn).
    - **> 0 chỉ khi** nhóm lỗi **do khách** **và** hợp đồng có **điều khoản giao thất bại** ([14](../14-cart-and-order/README.md) BR-37); hợp đồng ký trước khi có điều khoản: phí phải bằng 0, muốn thu thì lập phụ lục ký ngoài hệ thống. **Do bên bán: phí = 0.**
    - **Đến hạn khi Sale ghi quyết định** ([15](../15-payment/README.md) BR-35) — không chờ giao lại xong, không phụ thuộc kết quả lần giao lại; thuế GTGT nhóm `STANDARD` ngày quyết định, cố định trên ca.

    > ⚠️ Giả định: cách lập hoá đơn cho khoản phí (và cho phần đến hạn khi giữ hàng chờ khách) chốt ở đợt 4; tạm giữ quy tắc hiện có — dòng phí lên **đúng một lần**, trên hoá đơn của shipment giao lại, không có thì hoá đơn hàng kế tiếp của đơn, không còn lần giao nào thì hoá đơn phần phí còn lại ([21](../21-e-invoice/README.md) BR-16). Xem [open-questions GT-17](../../open-questions/README.md).
66. **Hạn khách trả lời** (GT-4) — **N ngày** in trên hợp đồng (mặc định **7** — [14](../14-cart-and-order/README.md) BR-37, BR-50), tính từ **ngày giao thất bại lần đầu** của shipment, **không reset** (kể cả xe lỡ chuyến, giao lại tại chỗ thất bại lần nữa, shipment giao lại thất bại). Quá hạn mà ca còn **"Chờ Sale quyết định"** → hệ thống **nhắc Sale phụ trách khách** (quy tắc chung); hệ thống **không tự chấm dứt**, không tự nhắn khách. Sale xử lý theo bước 64: do khách → **giữ hàng chờ khách nhận** hoặc **chấm dứt** với căn cứ thông báo; do bên bán → giao lại. Trong lúc chờ, các đợt chưa trả vẫn là khoản khách nợ và tính vào **dư nợ** khi kiểm tín dụng ([15](../15-payment/README.md) BR-10).
67. **Sau quyết định, đóng ca:**
    - **Giao lại (1 / 2 / 3)** → ca **"Đang giao lại"**; Quản lý kho release shipment giao lại (riêng, hoặc cùng lần release của đợt sau). Shipment giao lại `Delivered` / `Delivered with Exceptions` → ca **"Đã giao lại"** (đóng); thùng thiếu do bên bán của lần đó đi §4.16. Shipment giao lại **thất bại lần nữa** → ca quay về **"Chờ Sale quyết định"**, hạn không reset; Sale ghi nhóm lỗi và quyết định mới (khoản phí đã đến hạn của lần trước giữ nguyên).
    - **Rút quyết định giao lại** trước khi release → ca về "Chờ Sale quyết định"; khoản phí đã ghi giữ nguyên, Sale giảm được (bước 65); nhả phần hàng giữ vượt nhu cầu của ca.
    - **Không giao lại một phần**: tồn của SKU tại kho xuất (thùng hoàn về đã gỡ cách ly và cất, cùng thùng khác của SKU) chưa đủ — ví dụ thùng bị ghi giảm — thì shipment giao lại chờ đủ hàng; thùng ghi giảm thuộc lô Đơn sản xuất thì Điều phối sản xuất được báo để lập Đơn sản xuất bù (§4.13); do khách mà không đủ được thì Sale chấm dứt.
    - **Giữ hàng chờ khách** → ca **"Chờ khách hẹn lại"**; cờ của đợt **giữ** (đợt sau vẫn không release, trừ khi khách hẹn lại và Sale chọn giao kèm đợt sau).
    - **Chấm dứt** → ca **"Đã chấm dứt"** (đóng); đơn đi như đóng phần còn lại: đã giao một phần thì theo các shipment đã giao; **chưa giao được gì** thì đơn `Returned` → `Refunded` khi đã hoàn đủ; hợp đồng `Completed` / `Liquidated` khi tiền xử lý xong ([14](../14-cart-and-order/README.md) §5.2).
    - **Đóng phần còn lại thông thường** (§4.8 bước 33) bị chặn khi đơn có ca đang mở: do khách → Sale dùng **chấm dứt** trên ca; do bên bán → giao lại.
    - Một shipment giao thất bại một ca; một đơn có thể có nhiều ca, mỗi ca quyết riêng; cờ của một đợt gỡ khi **mọi ca của đợt** đã đóng.

### 4.16. Giao thiếu sau khi giao — thẻ "Giao thiếu N thùng"

> ✅ **Đã chốt 10/12/2026 (chủ dự án — [open-questions §M](../../open-questions/README.md) GT-2, GT-11 … GT-14; ⚠️ GT-18 … GT-21)** — thay giả định tạm [GN-8](../../open-questions/README.md) (✅ giải quyết). Khác **thẻ "Đơn thiếu N thùng"** (§4.14, §5.6 — thiếu **trước khi bàn giao**): thẻ này cho thùng **đã lên xe** mà khách không nhận được vì **lỗi bên bán**. Dùng lại cơ chế **thẻ hành động trong chat** ([16](../16-sales-chat/README.md)): khách chọn trên thẻ, lựa chọn là bằng chứng, **Sale bấm Thực hiện**. **Bên bán chịu mọi chi phí**, không thu phí.

> ⚠️ Giả định: hợp đồng ký **trước 10/12/2026** không in ngưỡng thiếu nhỏ và hạn chọn hướng → **không áp ngưỡng** (mọi lần thiếu đều qua thẻ) và **quá hạn không mặc định bớt**, chỉ nhắc Sale (LTM 2005 Đ297). Hệ thống **tự lập** thẻ khi ghi kết quả giao. Xem [open-questions GT-27, GT-28](../../open-questions/README.md).

68. **Phát sinh** — shipment `Delivered with Exceptions` có thùng **thiếu do bên bán**: thùng bị khách **từ chối trong tiêu chí** (`WET`, `TORN`, `CRUSHED`, `WRONG_ITEM` — [09](../../warehouse/09-shipping/README.md) BR-52) hoặc **thiếu** (`MISSING`). Thùng từ chối **ngoài tiêu chí** (`CUSTOMER_OTHER`) không vào thẻ mà đi ca giao thất bại (§4.15, ⚠️ GT-15). Thùng mất / hư có **sự cố vận chuyển** ([09](../../warehouse/09-shipping/README.md) BR-53); trách nhiệm tài xế, bảo hiểm xử lý ngoài hệ thống — với khách vẫn là lỗi bên bán (GT-2). Đơn và đợt theo BR-40: đợt **Đang giao**, đơn chưa `Delivered`. Thẻ **không chặn** release đợt sau.
69. **Lập thẻ** — hệ thống lập thẻ từ kết quả giao (Sale không gõ số liệu — [16](../16-sales-chat/README.md) BR-15), đăng vào hội thoại về đơn và báo Sale phụ trách khách (quy tắc chung):

    | Phần | Nội dung |
    |------|----------|
    | **Đầu thẻ** | Tiêu đề **"Giao thiếu N thùng"** (N = tổng số thùng thiếu do bên bán của shipment); mã đơn, đợt giao, mã chuyến, ngày giao |
    | **Dòng thiếu** | Mỗi SKU: số thùng của shipment, số thùng khách đã nhận, **số thùng thiếu**, lý do (bị từ chối — lý do; hoặc thiếu) |
    | **Ngưỡng** | Ngưỡng thiếu nhỏ của hợp đồng và kết quả: **≤ ngưỡng — bớt theo hợp đồng** hoặc **trên ngưỡng — khách chọn** |
    | **Các hướng** | **Giao bù kèm đợt N** / **Bớt**, kèm hệ quả tiền và ngày; hướng không làm được thì không hiện |
    | **Hạn chọn** | Ngày giao + N ngày; quá hạn mặc định **bớt** |

    Thẻ không hiện mã LPN, sự cố vận chuyển, ghi chú nội bộ ([16](../16-sales-chat/README.md) BR-07).
70. **Ngưỡng thiếu nhỏ** (GT-14) — ghi trên **điều khoản giao nhận** của hợp đồng ([14](../14-cart-and-order/README.md) BR-50). Số thùng thiếu **≤ ngưỡng** → **bắt buộc bớt** (khách đã đồng ý qua hợp đồng): không giao bù, không hỏi khách; thẻ chỉ báo, hướng **bớt chọn sẵn**. **Trên ngưỡng** → khách chọn **giao bù** hoặc **bớt**.

    > ⚠️ Giả định: ngưỡng mặc định **≤ 2% số thùng của shipment**, làm tròn xuống (shipment 100 thùng → ngưỡng 2; 40 thùng → 0); ngưỡng 0 thì mọi lần thiếu đều cho khách chọn. Xem [open-questions GT-18](../../open-questions/README.md).
71. **Hai hướng:**

    | Hướng | Nghĩa | Tiền | Hiện khi |
    |-------|-------|------|----------|
    | **Giao bù** (GT-12) | Số thùng thiếu thành **shipment giao bù của đợt cũ**, release **cùng đợt sau** (đợt chưa release, cùng kho xuất, cùng địa chỉ) — **không chạy chuyến riêng**; lấy từ tồn của SKU tại kho xuất, thiếu tồn thì theo luồng thiếu hàng sẵn có — **Đơn sản xuất bù** (§4.13 bước 54a); đi theo lịch hẹn của đợt sau | Không phí. Đợt `AFTER_DELIVERY` gắn đợt cũ **tách theo giá trị**: phần thùng đã nhận đến hạn theo ngày giao (như giao đủ); phần còn lại đến hạn khi **shipment giao bù `Delivered`** ([15](../15-payment/README.md) BR-34 — GT-13) | Trên ngưỡng **và** đơn còn đợt sau chưa release |
    | **Bớt** | Giảm số thùng của **dòng đơn** và **đợt giao** đúng số thiếu; không phụ lục; thùng thiếu chưa vào hoá đơn ([21](../21-e-invoice/README.md) BR-01) nên **không cần hoá đơn điều chỉnh** | Giá trị đơn và đợt thanh toán giảm tương ứng — phần còn lại của đợt `AFTER_DELIVERY` giảm ([15](../15-payment/README.md) BR-34; chi tiết tiền ở đợt 4) | Luôn hiện |

    > ⚠️ Giả định: khách **đã trả trước** tiền phần bớt → giữ làm **khoản trừ cho đơn sau** hoặc hoàn; chốt ở đợt 4. Xem [open-questions GT-21](../../open-questions/README.md).

    Không còn đợt sau (thiếu ở đợt cuối, hoặc mọi đợt sau đã release) → chỉ còn **bớt** (chọn sẵn); Sale giải thích cho khách theo hợp đồng.

    > ⚠️ Giả định: khách nhất quyết đòi giao bù khi không còn đợt sau → Sale xử lý **ngoài luồng** (phụ lục / đơn mới); hệ thống không hỗ trợ chuyến giao bù riêng. Xem [open-questions GT-20](../../open-questions/README.md).
72. **Khách chọn, hạn chọn** (GT-11) — khách (chủ sở hữu đơn) bấm một hướng trên thẻ — trong chat hoặc trên trang đơn (§5.2) — và xác nhận; thẻ → **Chờ Sale thực hiện**; lựa chọn là **bằng chứng khách đồng ý** (ai, lúc nào, hướng nào, nội dung thẻ lúc đó). Hạn chọn **N ngày tính từ ngày giao**; quá hạn mà khách chưa chọn → **bớt chọn sẵn**. Đợt sau được release **trước khi** khách chọn, hoặc trước khi Sale thực hiện giao bù → hướng giao bù chuyển sang **đợt kế tiếp** nếu còn (khách được báo), không còn thì chỉ còn bớt; hạn không đổi.

    > ⚠️ Giả định: hạn chọn mặc định **7 ngày**, in trên hợp đồng ([14](../14-cart-and-order/README.md) BR-50). Xem [open-questions GT-19](../../open-questions/README.md).
73. **Sale thực hiện** — Sale bấm **Thực hiện** hướng đã có (khách chọn, hoặc bớt chọn sẵn khi ≤ ngưỡng / quá hạn / không còn đợt sau); người khác người phụ trách / người thay thì ghi "làm hộ" (BR-32):
    - **Bớt** → giảm số thùng dòng đơn và đợt, giảm đợt thanh toán; đợt **Đã giao** nếu mọi thùng còn lại đã nhận; đơn `Delivered` khi mọi đợt đã giao. Thẻ → **Đã thực hiện**.
    - **Giao bù** → hệ thống tạo **shipment giao bù** của đợt cũ, gắn vào đợt sau; Quản lý kho của kho xuất được báo và release shipment này **cùng lần release của đợt sau** (không bắt cùng một xe); thiếu tồn thì Điều phối sản xuất được báo (§4.13 bước 54a). Thẻ → **Đã thực hiện**; đợt cũ giữ **Đang giao** tới khi shipment giao bù `Delivered`. Shipment giao bù giao thất bại → ca giao thất bại (§4.15); lại giao thiếu → thẻ mới.

    Thao tác bị từ chối (đơn đã đổi trạng thái, đợt sau vừa release) thì không đổi gì, Sale thấy lý do. Quản lý kho **sửa** kết quả giao trước khi Sale thực hiện: số thùng thiếu đổi → thẻ cũ **Đã thay**, hệ thống lập thẻ mới (hạn vẫn tính từ ngày giao); hết thiếu → thẻ **Hết hiệu lực**.

---

## 5. Trạng thái / Vòng đời (Lifecycle)

### 5.1. Trạng thái đơn (nội bộ)

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Draft` | Sale vừa tạo đơn từ báo giá, đang lập hợp đồng. *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D123](../../open-questions/README.md))* Dòng đơn đổi được ở trạng thái này qua **báo giá bổ sung** khách đã chấp nhận ([14](../14-cart-and-order/README.md) BR-46) *(2026-12-04, D138)* Đơn về `Draft` vì hợp đồng đã gửi được soạn lại (bản ≥ 2) **vẫn hiện cho khách** trên cổng, nhóm trạng thái "Đang cập nhật hợp đồng" (`CONTRACT_UPDATING`), không có nút huỷ / đổi địa chỉ; đơn `Draft` chưa gửi hợp đồng lần nào vẫn ẩn. Còn yêu cầu xin gộp đang chờ trên báo giá gốc thì hợp đồng không gửi / không ký được ([14](../14-cart-and-order/README.md) BR-44). | → `Pending Contract`, → `Draft` (áp báo giá bổ sung), → `Cancelled` | Sale / Hệ thống (áp bổ sung) |
| `Pending Contract` | Hợp đồng đã gửi, chờ khách / công ty ký; khách ký → `Customer Signed` vẫn giữ đơn ở đây. Khách yêu cầu chỉnh sửa từ `Sent` đưa hợp đồng về nháp bản sửa mới, đơn vẫn ở đây ([14](../14-cart-and-order/README.md) §4.3; ✅ Đã chốt 2026-11-28). *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D124](../../open-questions/README.md))* Khách chấp nhận **báo giá bổ sung** thì hợp đồng về nháp bản +1 và **đơn về `Draft`** ([14](../14-cart-and-order/README.md) BR-47) | → `Pending Payment`, → `Confirmed`, → `On Hold` (tín dụng), → `Draft` (khách chấp nhận báo giá bổ sung), → `Draft` (huỷ hợp đồng để lập lại), → `Cancelled` | Người ký công ty / Sale (ghi nhận file hai bên đã ký, huỷ) / Hệ thống |
| `Pending Payment` | Hợp đồng đã ký, chờ đợt `ON_SIGNING` | → `Confirmed`, → `Cancelled` | Hệ thống ([15](../15-payment/README.md)) / Sale |
| `Confirmed` | Hợp đồng đã ký, đủ điều kiện theo hợp đồng; hệ thống chọn kho xuất theo báo giá (không được thì Sale chọn — *2026-12-06, D149*), kiểm tồn & giữ hàng tại kho xuất; Đơn sản xuất (nếu thiếu) đang lập (chưa gửi) | → `Ready to Fulfill`, → `Awaiting Stock`, → `On Hold`, → `Cancelled` | Sale / Hệ thống |
| `Awaiting Stock` | Thiếu thành phẩm; có Đơn sản xuất đang mở (đã gửi) | → `Ready to Fulfill`, → `Partially Fulfilled` (giao trước phần có sẵn), → `On Hold`, → `Cancelled` | Hệ thống (nhận đủ hàng) / Sale |
| `Ready to Fulfill` | Quản lý kho đã release đợt kế tiếp đủ hàng — **đã xuất kho** (*(✅ Chủ dự án chốt 2026-12-03 — [open-questions D114](../../open-questions/README.md))*) | → `Picking`, → `On Hold`, → `Cancelled` | Hệ thống / Quản lý kho → 07 |
| `Picking` | Kho đang lấy nguyên thùng (về khu chờ xuất hoặc khu xuất hàng) | → `Packed` (hoàn tất kiểm thùng đủ), → `Partially Fulfilled` (hoàn tất kiểm thùng một phần — 08 §4.4), → `On Hold`, → `Cancelled` | 07 / 08 |
| `Packed` | Đã kiểm đủ thùng & dán nhãn giao hàng; **huỷ được tới khi xe đầu tiên chở hàng của đơn bàn giao** (thùng về kệ, nhãn vô hiệu — BR-12), từ đó không huỷ được; bàn giao bị chặn nếu đợt `BEFORE_DELIVERY` chưa thu đủ | → `Shipped`, → `Partially Fulfilled`, → `On Hold`, → `Cancelled` (trước khi xe đầu tiên chở hàng của đơn bàn giao) | 08 / 09 |
| `Partially Fulfilled` | Giao một phần: đã **hoàn tất kiểm thùng một phần** (08 §4.4 — kể cả khi phần đã kiểm chưa bàn giao) hoặc đã bàn giao một phần (từ kho xuất); phần còn lại chờ hoặc bị đóng *(✅ Đã chốt 2026-11-12)* | → `Packed` (phần còn lại kiểm đủ khi **chưa có thùng nào bàn giao**), → `Shipped`, → `Delivered`, → `Returned` (Sale chấm dứt ca giao thất bại khi chưa giao được gì — §4.15), → `On Hold` (treo tay). *(✅ 10/12/2026 — GT-9)* Shipment giao thất bại **không** đổi trạng thái đơn, không treo đơn; → `Delivery Failed`, → `Partially Refunded` (hoàn tiền shipment hoàn về — 2026-11-19) chỉ còn ở dữ liệu cũ | 07 / 08 / 09 / 15 / Sale (chấm dứt) |
| `On Hold` | Tạm giữ (§4.9) | → trạng thái trước khi treo; → `Pending Payment` / `Confirmed` (kế toán duyệt tín dụng); → `Cancelled`. *(✅ 10/12/2026 — GT-9: không còn treo `DELIVERY_FAILED`)* | Hệ thống / Sale / Kế toán |
| `Shipped` | Đã bàn giao lên xe của công ty — chuyến đã phân xe và tài xế ([09](../../warehouse/09-shipping/README.md) BR-23) *(✅ 10/12/2026 — XR-2)*; mốc hành trình tài xế bấm trên app, không đổi trạng thái. *(✅ 10/12/2026 — GT-9)* Shipment giao thất bại / giao có ngoại lệ **không** đổi trạng thái đơn (cờ của đợt — BR-42; thẻ giao thiếu — BR-41) | → `Delivered`, → `Partially Fulfilled`, → `Returned` (Sale chấm dứt ca giao thất bại khi chưa giao được gì) | 09 (tài xế, Quản lý kho) / Sale (chấm dứt) |
| `Delivery Failed` | *Chỉ còn ở dữ liệu cũ* *(✅ 10/12/2026 — GT-9)*: giao không thành công theo luật trước 10/12/2026. Từ 10/12/2026 shipment `Delivery Failed` không đưa đơn tới đây — đơn giữ `Shipped` / `Partially Fulfilled`, đợt mang cờ "Giao thất bại — chờ xử lý" (§4.15) | (dữ liệu cũ) → `Delivered`, → `Returned`, → `Partially Fulfilled` | — |
| `Delivered` | *(✅ 10/12/2026)* Mọi thùng của đơn đã được khách nhận, hoặc phần thiếu đã xử lý xong bằng bớt / giao bù (BR-40, BR-41) — lần giao `Delivered with Exceptions` còn thùng từ chối / thiếu chưa xử lý thì đơn **chưa** `Delivered`. *(✅ 10/12/2026 — KN-1)* Hồ sơ khiếu nại **không** đổi trạng thái đơn; còn hồ sơ chưa đóng thì đơn không tự `Completed` (BR-20, BR-44) | → `Completed` (tự động, §4.6), → `Shipped` (chỉ khi **Quản lý kho sửa** kết quả một shipment thành chưa giao đủ, kèm lý do, đơn chưa hoàn tất — BR-27, ⚠️ dưới bảng) | 09 (tài xế, Quản lý kho) / Hệ thống (hoàn tất) |
| `Returned` | Sale **chấm dứt** ca giao thất bại khi chưa giao được gì (§4.15 — ⚠️ [open-questions GT-34](../../open-questions/README.md)). *(✅ 10/12/2026)* Hàng giao thất bại xe chở về **không** đưa đơn tới đây khi nhập kho; thùng khiếu nại khách gửi về cũng **không** (hồ sơ khiếu nại không đổi trạng thái đơn — KN-1). Hàng trả theo RMA của luồng trả hàng cũ và RTO "do lỗi của bên vận chuyển" chỉ còn ở dữ liệu cũ | → `Refunded`, → `Partially Refunded` | Sale (chấm dứt); 03 / 15 (dữ liệu cũ) |
| `Refunded` / `Partially Refunded` | Đã hoàn tiền (sau `Returned`). ⚠️ Khiếu nại **bớt** có hoàn tiền có đưa đơn tới đây không — chốt ở đợt 4; tạm giữ như hiện tại, hồ sơ khiếu nại không đổi trạng thái đơn ([open-questions KN-18](../../open-questions/README.md)) | → `Closed` (tự động sau 30 ngày) | 15 |
| `Completed` | Hoàn tất: hết thời hạn khiếu nại của lần giao cuối, không còn hồ sơ khiếu nại chưa đóng *(✅ 10/12/2026 — KN-3)*, mọi đợt đã thu, mọi lần giao đã có hoá đơn phát hành; **không mở được hồ sơ khiếu nại mới** (BR-19) | → `Closed` (tự động sau 30 ngày) | Hệ thống |
| `Cancelled` | Huỷ trước khi xe đầu tiên chở hàng của đơn bàn giao | *(cuối)* | Sale / Kế toán (từ chối tín dụng) |
| `Closed` | Đóng hoàn toàn | *(cuối)* | Hệ thống |

```mermaid
stateDiagram-v2
    state "Pending Contract" as PendingContract
    state "Pending Payment" as PendingPayment
    state "Awaiting Stock" as AwaitingStock
    state "Ready to Fulfill" as ReadyToFulfill
    state "Partially Fulfilled" as PartiallyFulfilled
    state "On Hold" as OnHold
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
    Picking --> Packed: Kiểm đủ thùng
    Picking --> PartiallyFulfilled: Đã kiểm thùng một phần
    Packed --> PartiallyFulfilled: Bàn giao một phần
    PartiallyFulfilled --> Packed: Phần còn lại kiểm đủ, chưa bàn giao gì
    Packed --> Shipped: Bàn giao (đợt BEFORE_DELIVERY đã thu)
    Packed --> Cancelled: Huỷ trước khi xe đầu tiên chở hàng của đơn bàn giao
    PartiallyFulfilled --> Shipped
    Shipped --> PartiallyFulfilled
    Shipped --> Delivered: Mọi thùng đã nhận / phần thiếu đã bớt, giao bù
    Delivered --> Shipped: Quản lý kho sửa kết quả giao (có lý do)
    PartiallyFulfilled --> Delivered
    PartiallyFulfilled --> Returned: Chấm dứt ca giao thất bại, chưa giao được gì
    Shipped --> Returned: Chấm dứt ca giao thất bại, chưa giao được gì
    Delivered --> Completed: Tự động hết hạn khiếu nại, không còn hồ sơ mở, mọi đợt đã thu, đủ hoá đơn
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

> Treo tay được từ `Confirmed`, `Awaiting Stock`, `Ready to Fulfill`, `Picking`, `Partially Fulfilled`, `Packed`. Gỡ treo quay về đúng trạng thái trước đó. Sơ đồ chỉ vẽ nhánh treo tín dụng để dễ đọc. *(✅ 10/12/2026 — GT-9)* Giao thất bại không treo đơn và không đưa đơn tới `Delivery Failed` (trạng thái chỉ còn ở dữ liệu cũ, không vẽ); đợt giao mang cờ "Giao thất bại — chờ xử lý" (§5.5, BR-42); `Returned` chỉ còn cho chấm dứt ca giao thất bại khi chưa giao được gì (⚠️ GT-34) và dữ liệu cũ (RMA của luồng trả hàng cũ, hoàn tiền shipment hoàn về theo luật cũ). *(✅ 10/12/2026 — KN-1)* **Bỏ `Return Requested`**: khiếu nại sau nhận là **hồ sơ khiếu nại** riêng (§4.10, §5.9), không đổi trạng thái đơn; `Return Requested` chỉ còn ở dữ liệu cũ, không vẽ, không còn chuyển vào.

> ⚠️ Giả định: Quản lý kho sửa được kết quả giao tài xế ghi (`Delivered` ↔ `Delivered with Exceptions` / `Delivery Failed`) khi ghi sai và đơn **chưa hoàn tất**, bắt buộc lý do (*cập nhật 10/12/2026 — XR-3; trước đây "khi bên vận chuyển báo sai"*); đơn `Delivered` quay về `Shipped` khi có shipment bị sửa thành chưa giao đủ; mốc giao hàng của đợt `AFTER_DELIVERY` ([15](../15-payment/README.md)) tính lại theo kết quả mới ([09](../../warehouse/09-shipping/README.md) §4.3 bước 5, §5.1). Xem [open-questions E17](../../open-questions/README.md).

### 5.1a. Thanh tiến trình trên trang đơn (nội bộ) *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D114](../../open-questions/README.md))*

Trang đơn trong back office vẽ tiến độ theo **các bước dưới đây**, mỗi bước khớp đúng trạng thái thật (§5.1):

| Bước hiển thị | Trạng thái |
|---------------|------------|
| Chờ ký hợp đồng | `Pending Contract` |
| Chờ thanh toán | `Pending Payment` |
| Đã xác nhận (chọn kho xuất, giữ hàng) | `Confirmed` |
| Chờ hàng / đang sản xuất | `Awaiting Stock` |
| Đã xuất kho | `Ready to Fulfill` (Quản lý kho đã release) |
| Lấy hàng | `Picking` |
| Kiểm thùng | `Packed`, `Partially Fulfilled` *(chốt lại 2026-12-03, [D116](../../open-questions/README.md): tách khỏi "Lấy hàng")*; *(✅ 10/12/2026 — GT-6, thay phần giao lại của D116)* đơn có shipment giao lại / giao bù đứng ở bước của shipment đó ("Lấy hàng", "Kiểm thùng") kèm ghi chú "Giao hàng lại" / "Giao bù" |
| Đang vận chuyển | `Shipped` |
| Đã giao | `Delivered` |
| Hoàn tất | `Completed`, `Closed` |

Đơn `Draft` chưa tới bước nào. Trạng thái rẽ nhánh (treo, giao thất bại, chấm dứt — `Returned`, hoàn tiền, huỷ) **giữ các bước đã qua** theo trạng thái trước đó, không lùi về hai bước đầu. *(✅ 10/12/2026 — KN-1)* Hồ sơ khiếu nại — kể cả shipment giao bù theo khiếu nại — **không** đổi bước trên thanh tiến trình; trang đơn hiện các hồ sơ và trạng thái từng hồ sơ (§5.9).

### 5.2. Trạng thái đơn khách thấy trên cổng

| Khách thấy | Gồm trạng thái nội bộ |
|------------|------------------------|
| Chờ ký hợp đồng | `Pending Contract` |
| Chờ thanh toán | `Pending Payment` |
| Đang xem xét | `On Hold` (hiện "chờ duyệt tín dụng" nếu treo vì tín dụng chưa quyết) |
| Đã xác nhận | `Confirmed` |
| Đang chờ hàng | `Awaiting Stock` |
| Đang chuẩn bị | `Ready to Fulfill`, `Picking`, `Partially Fulfilled`, `Packed` |
| Đang giao | `Shipped`, `Delivery Failed` (dữ liệu cũ) |
| Đã giao | `Delivered`, `Completed`; `Closed` nếu từng hoàn tất |
| Đã huỷ | `Cancelled` |
| Trả hàng | `Returned`, `Refunded`, `Partially Refunded`; `Closed` nếu chưa từng hoàn tất |

Đơn `Draft` không hiện cho khách. *(✅ 10/12/2026 — KN-1)* Khiếu nại **không** đổi nhóm trạng thái đơn khách thấy: khách thấy **"đang khiếu nại"** theo từng hồ sơ (dưới); đơn cũ còn ở `Return Requested` (dữ liệu cũ) hiện trong nhóm "Trả hàng". Ngoài trạng thái, cổng hiển thị cho khách:

- **hợp đồng** của đơn (bản gửi ký / bản đã ký — [14](../14-cart-and-order/README.md));
- **lịch giao** *(✅ Đã chốt 2026-11-07)* — các đợt giao với **cửa sổ giao hiệu lực** (đánh dấu đợt đã dời kèm cửa sổ ban đầu), số thùng từng SKU, **tình trạng từng đợt** (chờ hàng / sẵn sàng / đang giao / đã giao / đã đóng — §5.5); *(✅ 2026-11-29)* **ngày giao xong** của đợt đã giao, và dưới mỗi đợt là **các đợt thanh toán gắn đợt đó** — "trả trước khi nhận đợt này: đã trả / chưa trả đủ", "trả sau khi nhận: hạn ngày …" (BR-37; [15](../15-payment/README.md) §4.8); khách **không** thấy số thùng đang giữ cho đợt hay số tiền còn phải thu trước bàn giao tính theo đợt (chỉ nhân viên);
- **địa chỉ giao** hiện hành — sau phụ lục đổi địa chỉ là địa chỉ mới (§4.7 bước 25a, *✅ 2026-11-29*);
- **các đợt thanh toán** và thông tin chuyển khoản từng đợt ([15](../15-payment/README.md));
- **tình trạng giao** của đơn và **từng đợt**: chưa giao / đang giao / giao một phần / **giao thất bại** / đã giao / đã trả; *(✅ 10/12/2026 — GT-9)* đợt có ca giao thất bại chưa đóng hiện **"giao thất bại"** theo đợt (trạng thái đơn không đổi) — hệ thống không tự nhắn khách ngoài thẻ "Giao không thành công", Sale liên hệ khách (§4.15); *(✅ 10/12/2026 — GN-3)* lần giao `Delivered with Exceptions` hiện **"đã giao, có ngoại lệ"** kèm số thùng đã nhận / bị từ chối / thiếu và nội dung bảo lưu ([09](../../warehouse/09-shipping/README.md) BR-46), rồi hướng xử lý phần thiếu (chờ chọn / giao bù kèm đợt N / đã bớt — §4.16); đơn hiện **giao một phần**;
- **theo dõi giao hàng** *(✅ Đã chốt 2026-11-05; ✅ viết lại 10/12/2026 — XR-2, XR-4)* — từ khi xe rời kho, **theo từng chuyến** chở hàng của đơn (đơn đi nhiều chuyến thì hiện từng chuyến): **mã chuyến**, **biển số xe**, **tên tài xế** và **các mốc hành trình** tài xế bấm trên app — xe đã rời kho, đã tới nơi giao — kèm thời điểm, cùng kết quả giao; không có vị trí GPS; không còn mã vận đơn (chuyến cũ giữ dữ liệu cũ, chỉ đọc). Khách **không xem file biên bản giao nhận (POD)** — cần thì xin Sale qua [chat](../16-sales-chat/README.md) (BR-27);
- **hoá đơn** *(✅ Đã chốt 2026-11-06)* — các hoá đơn đã phát hành của đơn, mỗi lần giao thành công một hoá đơn, kèm hoá đơn điều chỉnh / thay thế (nếu có): số, ký hiệu, ngày lập, tổng có thuế, tải **XML / PDF** ([21](../21-e-invoice/README.md) §5.2);
- **tình trạng hàng** từng dòng: có sẵn / đang chờ sản xuất / **chờ duyệt mẫu in** / đã nhập kho;
- **thiếu thùng** *(✅ Đã chốt 2026-11-28)* — khi có thẻ "Đơn thiếu N thùng" đang hiệu lực (§4.14): đợt giao, SKU và số thùng thiếu, ba hướng (*✅ Chốt lại 2026-11-29*, không có huỷ đơn) kèm hệ quả tiền / ngày, nút chọn (cùng thao tác như trên thẻ trong chat); sau khi chọn: hướng đã chọn và "Sale đã thực hiện" khi xong. Không hiện mã lý do treo hay ghi chú nội bộ;
- **giao thiếu** *(✅ 10/12/2026)* — khi có thẻ "Giao thiếu N thùng" (§4.16): shipment, SKU và số thùng thiếu, ngưỡng, hướng (giao bù kèm đợt N / bớt) kèm hệ quả tiền, hạn chọn, nút chọn (cùng thao tác như trên thẻ trong chat); sau đó hướng đã chọn / chọn sẵn và "Sale đã thực hiện";
- **khiếu nại** *(✅ 10/12/2026 — KN-1, KN-7, KN-8; ⚠️ KN-16)* — các hồ sơ khiếu nại của đơn, mỗi hồ sơ: shipment, SKU, số thùng, loại lỗi, **trạng thái hồ sơ** (§5.9 — "đang khiếu nại" khi chưa đóng), đề xuất của Sale kèm nút **Đồng ý / Không đồng ý** (cùng thao tác như trên thẻ "Khiếu nại" trong chat), **mã RMA** và **địa chỉ kho xuất** để gửi thùng về, kết quả (in bù / bớt / phần bị từ chối kèm lý do); trạng thái đơn không đổi;
- **các thao tác khách được làm lúc này**: duyệt mẫu in / yêu cầu in lại (theo từng SKU), **chọn hướng xử lý thiếu thùng**, **chọn giao bù / bớt**, gửi yêu cầu huỷ, **gửi hồ sơ khiếu nại** (trong thời hạn khiếu nại của shipment, đơn chưa `Completed` / `Closed` — BR-45), bổ sung ảnh / video, đồng ý / không đồng ý đề xuất, rút hồ sơ *(✅ 10/12/2026 — thay "gửi yêu cầu trả hàng")*, mở chat với Sale.

### 5.3. Đơn sản xuất (Production Order)

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Draft` | Điều phối sản xuất đang lập cho phần thiếu của một đơn `Confirmed` — hoặc Đơn sản xuất bù (§4.13) | → `Sent` (gửi — hệ thống kiểm file in, xuất phiếu, gửi qua kênh kết nối), → `Cancelled` | Điều phối sản xuất |
| `Pending Approval` | *Chỉ còn trong lịch sử* (✅ Chốt lại 2026-11-20): chờ Sales Manager duyệt, khi còn bước duyệt. Không còn chuyển vào hay ra; các Đơn sản xuất đang chờ duyệt lúc bỏ bước duyệt được đưa về `Draft` | — | — |
| `Sent` | Đã gửi đơn vị sản xuất, chờ xác nhận nhận đơn | → `Accepted`, → `In Production` (hàng về khi không cần duyệt mẫu in), → `Cancelled` | Điều phối sản xuất / Hệ thống (nhập kho) |
| `Accepted` | Đơn vị sản xuất đã xác nhận nhận đơn và ngày hoàn thành dự kiến | → `Sample Pending` (cần duyệt mẫu in — Điều phối sản xuất tải mẫu vòng 1), → `In Production` (không cần duyệt mẫu in), → `Cancelled` | Điều phối sản xuất / Hệ thống (nhập kho) |
| `Sample Pending` | Đang duyệt mẫu in: các vòng mẫu, chờ khách duyệt từng SKU; chưa in hàng loạt | → `In Production` (khách đã duyệt mẫu **mọi SKU**), → `Cancelled` (bắt buộc lý do) | Khách / Điều phối sản xuất (vòng mẫu, huỷ) |
| `In Production` | Đang sản xuất hàng loạt; không huỷ được | → `Partially Received`, → `Received`, → `Closed` (đơn vị sản xuất dừng hẳn khi chưa giao gì) | Điều phối sản xuất / Hệ thống (nhập kho) |
| `Partially Received` | Đã nhập kho một phần (một số thùng) | → `Received`, → `Closed` (đóng thiếu) | Hệ thống (nhập kho) / Điều phối sản xuất (đóng thiếu) |
| `Received` | Đã nhập đủ mọi dòng | *(cuối)* | Hệ thống |
| `Cancelled` | Huỷ trước khi in hàng loạt, bắt buộc lý do | *(cuối)* | Điều phối sản xuất (hệ thống khi huỷ đơn bán / đóng phần còn lại) |
| `Closed` | Đóng thiếu, hoặc dừng khi chưa nhận gì; bắt buộc lý do | *(cuối)* | Điều phối sản xuất (hệ thống khi đóng phần còn lại) |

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

### 5.4. Yêu cầu huỷ (Cancellation request)

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Pending` | Khách đã gửi, chờ quyết | → `Approved`, → `Rejected`, → `Expired` | Khách tạo |
| `Approved` | Đã duyệt; đơn bị huỷ (kèm phí nếu có) | *(cuối)* | Sale |
| `Rejected` | Từ chối, có lý do | *(cuối)* | Sale |
| `Expired` | Đơn đã tới mức không huỷ được, hoặc đã bị huỷ theo đường khác | *(cuối)* | Hệ thống |

```mermaid
stateDiagram-v2
    [*] --> Pending: Khách gửi yêu cầu
    Pending --> Approved: Duyệt → huỷ đơn
    Pending --> Rejected: Từ chối + lý do
    Pending --> Expired: Xe đầu tiên chở hàng của đơn đã bàn giao / đơn đã huỷ
    Approved --> [*]
    Rejected --> [*]
    Expired --> [*]
```

### 5.5. Đợt giao (Delivery batch) — trạng thái hiển thị

Đợt giao là một phần của **lịch giao** trong hợp đồng ([14](../14-cart-and-order/README.md) BR-23), **không phải chứng từ riêng**: trạng thái dưới đây do hệ thống **tính ra** từ hàng đã giữ, shipment và kết quả giao, không ai chuyển tay *(✅ Đã chốt 2026-11-07)*.

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| Chờ hàng (`Awaiting Stock`) | Thùng giữ cho đợt chưa đủ (đợt sớm hơn được tính trước) | → Sẵn sàng; → Đã đóng | Hệ thống (giữ hàng, nhập kho theo Đơn sản xuất) |
| Sẵn sàng (`Ready`) | Đã giữ đủ thùng cho đợt, chưa bàn giao thùng nào | → Đang giao; → Chờ hàng (thùng bị loại / hàng giữ bị nhả) | Hệ thống |
| Đang giao (`In Delivery`) | Đã bàn giao ít nhất một thùng của đợt, chưa giao thành công hết | → Đã giao; → Đã đóng (đóng phần còn lại) | Hệ thống (09) |
| Đã giao (`Delivered`) | Mọi thùng của đợt đã giao thành công — *(✅ 10/12/2026)* tức **khách đã nhận**, hoặc phần thiếu đã xử lý xong bằng **bớt** / **giao bù** (shipment giao bù `Delivered`); thùng bị từ chối / thiếu chưa xử lý giữ đợt ở **Đang giao** (BR-40, BR-41) | *(cuối)* | Hệ thống (09) |
| Đã đóng (`Closed`) | Phần chưa giao của đợt bị đóng (đóng phần còn lại / huỷ đơn) | *(cuối)* | Hệ thống theo thao tác của Sale |

Cờ **Trễ** (`DELIVERY_LATE` — §4.12) gắn thêm cho đợt chưa bàn giao hết khi đã qua ngày kết thúc cửa sổ giao.

*(✅ 10/12/2026 — GT-9, BR-42; thay đoạn 2026-12-01 về chuyến hoàn về không do lỗi bên vận chuyển)* **Cờ "Giao thất bại — chờ xử lý"** gắn cho đợt từ khi một shipment của đợt `Delivery Failed` (hoặc có thùng khách từ chối ngoài tiêu chí — ⚠️ GT-15) tới khi **mọi ca giao thất bại** của đợt đóng — đã giao lại (kể cả tại chỗ) hoặc đã chấm dứt; ca "Chờ khách hẹn lại" chưa đóng nên cờ giữ. Trong lúc có cờ: đợt giữ **Đang giao**; **các đợt sau của đơn không release**, trừ đợt sau mà chính ca quyết **giao kèm** (release cùng hàng giao lại); khách thấy "giao thất bại" ở đợt đó (§5.2). Hàng giao lại đi kèm đợt sau vẫn tính cho đợt của nó và không làm đợt sau thành giao một phần. Đợt **giao có ngoại lệ** (thùng thiếu do bên bán) giữ **Đang giao**, hiện "đã giao, có ngoại lệ", **không** mang cờ và **không** chặn đợt sau, tới khi bớt xong hoặc shipment giao bù `Delivered` (§4.16; đợt `AFTER_DELIVERY` tách theo giá trị — [15](../15-payment/README.md) BR-34). Chấm dứt → các đợt chưa giao xong **Đã đóng**.

**Ba cách xem đợt giao và đợt thanh toán gắn kèm** *(✅ Đã chốt 2026-11-29)* — cùng trạng thái trên, cùng các đợt thanh toán gắn đợt giao ([15](../15-payment/README.md) §4.8, BR-37):

| Người xem | Thấy gì |
|-----------|---------|
| **Khách** (trang đơn trên cổng — §5.2) | Nhãn trạng thái và ngày giao xong của từng đợt giao; dưới mỗi đợt: các đợt thanh toán gắn đợt đó, đã trả chưa, hạn trả. Không có số thùng đang giữ, không có số tiền còn phải thu trước bàn giao tính theo đợt |
| **Sale** (tab giao hàng của đơn) | Cột **"Thanh toán của đợt"**: đợt `BEFORE_DELIVERY` chưa thu đủ thì ghi **"đang chặn bàn giao"**, nêu đợt thanh toán và số còn thiếu ([15](../15-payment/README.md) BR-08) |
| **Kế toán** (danh sách đợt thanh toán) | Đợt thanh toán gắn đợt giao hiện **"Đợt giao N: đã giao ngày … / chưa giao"**; lọc được **"đã giao, chưa thu"** |

### 5.6. Thẻ "Đơn thiếu N thùng" (Shortage choice card) *(✅ Đã chốt 2026-11-28)*

Thẻ thuộc đơn bán (§4.14), hiện trong hội thoại của khách ([16](../16-sales-chat/README.md)) và trên trang đơn. Mỗi đợt giao của đơn chỉ có một thẻ `Sent` / `Answered`.

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Sent` — Chờ khách chọn | Sale đã gửi; khách chưa chọn | → `Answered`, → `Superseded`, → `Expired` | Sale gửi |
| `Answered` — Khách đã chọn | Khách đã chọn một hướng (bằng chứng); chờ Sale thực hiện | → `Executed`, → `Superseded`, → `Expired` | Khách |
| `Executed` — Đã thực hiện | Thao tác cuối của hướng đã chạy (hướng giao một phần: đã đóng phần còn lại) | *(cuối)* | Sale |
| `Superseded` — Đã thay bằng thẻ mới | Sale gửi thẻ mới cho cùng đợt (số thùng thiếu đổi, hoặc khách chọn lại) | *(cuối)* | Hệ thống (khi Sale gửi thẻ mới) |
| `Expired` — Hết hiệu lực | Không còn thiếu (phân bổ lại được), đơn đã huỷ / đóng phần còn lại bằng đường khác, hoặc Sale đã xử lý không qua thẻ | *(cuối)* | Hệ thống |

```mermaid
stateDiagram-v2
    [*] --> Sent: Sale gửi thẻ
    Sent --> Answered: Khách chọn một hướng
    Answered --> Executed: Sale bấm Thực hiện, thao tác cuối xong
    Sent --> Superseded: Sale gửi thẻ mới cho cùng đợt
    Answered --> Superseded: Sale gửi thẻ mới cho cùng đợt
    Sent --> Expired: Hết thiếu / đơn huỷ, đóng / Sale xử lý không qua thẻ
    Answered --> Expired: Hết thiếu / đơn huỷ, đóng / Sale xử lý không qua thẻ
    Executed --> [*]
    Superseded --> [*]
    Expired --> [*]
```

### 5.7. Ca giao thất bại (Delivery failure case) *(✅ Viết lại 10/12/2026 — GT-1, GT-3 … GT-9; thay bản 2026-12-01, [open-questions D58](../../open-questions/README.md))*

Ca thuộc đơn bán (§4.15), mở cho **một shipment `Delivery Failed`** (tài xế ghi) — hoặc cho riêng số thùng khách từ chối ngoài tiêu chí (⚠️ GT-15). Một đơn có thể có nhiều ca. Trong lúc đợt còn ca chưa đóng, đợt mang cờ **"Giao thất bại — chờ xử lý"** (BR-42); đơn không đổi trạng thái. Sale thấy ca trong mục "giao thất bại chưa quyết" của trang việc ([00 §2.6](../../00-system-overview/README.md)) và trên trang đơn.

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Open` — Chờ Sale quyết định | Shipment vừa giao thất bại; xe đang chờ giao lại tại chỗ hoặc chở hàng về; Sale ghi nhóm lỗi và quyết định. Quá **N ngày từ ngày giao thất bại lần đầu** (không reset) → nhắc Sale; không tự hết hạn | → `Redelivered` (giao lại tại chỗ thành công — tự đóng), → `Redelivery` (giao lại 1 / 2 / 3 — chỉ sau khi hàng hoàn đã nhập kho), → `Awaiting Customer` (do khách, giữ hàng chờ khách), → `Cancelled` (do khách, chấm dứt) | Hệ thống mở (khi tài xế ghi `Delivery Failed`) / Sale |
| `Redelivery` — Đang giao lại | Sale đã ghi nhóm lỗi và **giao lại riêng / giao kèm đợt sau / giao lại tới địa chỉ mới**, kèm **phí giao thất bại** (chưa thuế; 0 khi do bên bán; **đến hạn lúc ghi**); shipment giao lại chờ release, lấy hàng, kiểm thùng, xếp xe, bàn giao theo lịch hẹn mới | → `Redelivered`; → `Open` (shipment giao lại thất bại lần nữa, hoặc Sale rút quyết định trước khi release); → `Cancelled` (do khách, chấm dứt trước khi bàn giao — hàng chưa rời kho thì cất lại) | Sale / Hệ thống |
| `Awaiting Customer` — Chờ khách hẹn lại | Do khách, Sale ghi **giữ hàng chờ khách nhận**: hàng giữ ở kho cho đơn, đợt thanh toán gắn đợt giao đến hạn từ ngày quyết định ([15](../15-payment/README.md) BR-34); không hạn | → `Redelivery` (khách hẹn lại, Sale chọn 1 / 2 / 3, nhập phí), → `Cancelled` | Sale |
| `Redelivered` — Đã giao lại | Giao lại tại chỗ thành công, hoặc shipment giao lại `Delivered` / `Delivered with Exceptions` (thùng thiếu do bên bán của lần đó đi thẻ "Giao thiếu N thùng" — §4.16) | *(cuối)* | Hệ thống (theo kết quả giao) |
| `Cancelled` — Đã chấm dứt | Do khách, Sale ghi **chấm dứt** kèm **căn cứ** (thoả thuận / thông báo sau khi quá hạn): phần chưa giao của đơn bị đóng, phí huỷ theo điều khoản huỷ (0 được, có bên chịu phí) trừ vào tiền đã trả, thừa hoàn, thiếu thành khoản phí huỷ ([15](../15-payment/README.md) §4.6 bước 19a); hàng hoàn thành tồn tự do của SKU riêng của khách | *(cuối)* | Sale |

```mermaid
stateDiagram-v2
    state "Awaiting Customer" as AwaitingCustomer

    [*] --> Open: Tài xế ghi shipment Delivery Failed, gắn cờ cho đợt
    Open --> Open: Quá N ngày từ ngày giao thất bại lần đầu, nhắc Sale
    Open --> Redelivered: Giao lại tại chỗ thành công, tự đóng
    Open --> Redelivery: Hàng đã nhập kho, Sale ghi nhóm lỗi, giao lại riêng / kèm đợt sau / địa chỉ mới, nhập phí
    Open --> AwaitingCustomer: Do khách, giữ hàng chờ khách nhận
    Open --> Cancelled: Do khách, chấm dứt (thoả thuận / thông báo sau hạn)
    AwaitingCustomer --> Redelivery: Khách hẹn lại, Sale chọn cách giao lại, nhập phí
    AwaitingCustomer --> Cancelled: Chấm dứt
    Redelivery --> Redelivered: Shipment giao lại Delivered / Delivered with Exceptions
    Redelivery --> Open: Shipment giao lại thất bại lần nữa / Sale rút quyết định trước release
    Redelivery --> Cancelled: Do khách, chấm dứt trước khi bàn giao
    Redelivered --> [*]
    Cancelled --> [*]
```

Khoản phí giao thất bại **đến hạn khi Sale ghi quyết định** ([15](../15-payment/README.md) BR-35), không phụ thuộc kết quả lần giao lại; Sale giảm được sau khi ghi. Ca và đơn đã xử lý theo bản 2026-12-01 (trạng thái `Redelivered` khi bàn giao, phí đến hạn khi `Delivered`, treo `DELIVERY_FAILED`) giữ nguyên.

### 5.8. Thẻ "Giao thiếu N thùng" (Delivery shortfall card) *(✅ Đã chốt 10/12/2026 — GT-11 … GT-14)*

Thẻ thuộc đơn bán (§4.16), một thẻ cho mỗi shipment `Delivered with Exceptions` có thùng thiếu do bên bán; hiện trong hội thoại của khách ([16](../16-sales-chat/README.md)) và trên trang đơn (§5.2). Khác thẻ "Đơn thiếu N thùng" (§5.6 — thiếu trước khi bàn giao).

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Sent` — Chờ khách chọn | Thiếu **trên ngưỡng**, đơn còn đợt sau để giao bù, còn hạn chọn; khách chưa chọn | → `Answered`, → `Superseded`, → `Expired` | Hệ thống lập |
| `Answered` — Chờ Sale thực hiện | Đã có hướng: khách chọn (bằng chứng), hoặc **bớt chọn sẵn** — thiếu ≤ ngưỡng (ngay khi lập), quá hạn chọn, không còn đợt sau | → `Executed`, → `Superseded`, → `Expired` | Khách / Hệ thống |
| `Executed` — Đã thực hiện | Sale đã thực hiện: bớt xong, hoặc shipment giao bù đã tạo và gắn đợt sau (kết quả giao bù theo dõi trên shipment và đợt — §5.5) | *(cuối)* | Sale |
| `Superseded` — Đã thay | Kết quả giao được Quản lý kho sửa, số thùng thiếu đổi → thẻ mới | *(cuối)* | Hệ thống |
| `Expired` — Hết hiệu lực | Kết quả giao được sửa không còn thiếu do bên bán; đơn bị đóng phần còn lại / chấm dứt bằng đường khác | *(cuối)* | Hệ thống |

```mermaid
stateDiagram-v2
    [*] --> Sent: Trên ngưỡng, còn đợt sau, hệ thống lập thẻ
    [*] --> Answered: Thiếu ≤ ngưỡng hoặc không còn đợt sau, bớt chọn sẵn
    Sent --> Answered: Khách chọn giao bù / bớt, hoặc quá hạn, bớt chọn sẵn
    Answered --> Executed: Sale bấm Thực hiện
    Sent --> Superseded: Sửa kết quả giao, số thùng thiếu đổi
    Answered --> Superseded: Sửa kết quả giao, số thùng thiếu đổi
    Sent --> Expired: Hết thiếu / đơn đóng bằng đường khác
    Answered --> Expired: Hết thiếu / đơn đóng bằng đường khác
    Executed --> [*]
    Superseded --> [*]
    Expired --> [*]
```

### 5.9. Hồ sơ khiếu nại (Claim) *(✅ Đã chốt 10/12/2026 — KN-1 … KN-11)*

Hồ sơ thuộc đơn bán (§4.10), gắn **một shipment đã giao**, SKU và danh sách thùng (LPN) khách đã nhận; hiện trên trang đơn (§5.2) và qua **thẻ "Khiếu nại"** trong hội thoại của khách ([16](../16-sales-chat/README.md) BR-25). Một đơn có thể có nhiều hồ sơ, xử lý song song. Hồ sơ **không đổi trạng thái đơn**; đơn không tự hoàn tất khi còn hồ sơ chưa đóng (BR-20, BR-44).

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Submitted` — Chờ Sale xem xét | Khách (hoặc Sale gửi thay — "làm hộ") đã gửi trong thời hạn khiếu nại, đủ chứng cứ; hoặc khách vừa bổ sung; hoặc khách không đồng ý đề xuất | → `Info Requested`, → `Proposed`, → `Rejected`, → `Withdrawn` | Khách / Sale (gửi thay) |
| `Info Requested` — Chờ khách bổ sung | Sale yêu cầu thêm ảnh / video; thời gian chờ không tính vào hạn khiếu nại | → `Submitted` (khách bổ sung), → `Withdrawn` | Sale |
| `Proposed` — Chờ khách đồng ý | Sale chấp nhận, gửi đề xuất — hướng (in bù / bớt) và số thùng — trên thẻ "Khiếu nại" | → `Awaiting Return` (khách Đồng ý — hệ thống cấp mã RMA), → `Submitted` (khách Không đồng ý), → `Withdrawn` | Sale / Khách |
| `Awaiting Return` — Chờ khách gửi hàng về | Đã có mã RMA; khách tự gửi các thùng lỗi về kho xuất; không có hạn (⚠️ KN-15) | → `Received`, → `Withdrawn` | Khách / Hệ thống (cấp RMA) |
| `Received` — Kho đã nhận, đang kiểm | Kho xác nhận phiếu nhập Hàng hoàn tham chiếu hồ sơ (chỉ thùng trong hồ sơ, vào `QUARANTINE`); Quản lý kho kiểm từng thùng | → `Resolved` | Quản lý kho (nhận, kiểm) |
| `Resolved` — Đã giải quyết | Sale thực hiện in bù / bớt cho các thùng đã về và được xác nhận lỗi; thùng không lỗi bị từ chối kèm lý do (kể cả khi mọi thùng đều không lỗi) | *(cuối)* | Sale |
| `Rejected` — Đã từ chối | Sale từ chối cả hồ sơ, kèm lý do gửi khách (⚠️ KN-13) | *(cuối)* | Sale |
| `Withdrawn` — Khách đã rút | Khách rút trước khi kho nhận hàng | *(cuối)* | Khách |

```mermaid
stateDiagram-v2
    state "Info Requested" as InfoRequested
    state "Awaiting Return" as AwaitingReturn

    [*] --> Submitted: Khách gửi / Sale gửi thay, trong thời hạn
    Submitted --> InfoRequested: Sale yêu cầu bổ sung ảnh / video
    InfoRequested --> Submitted: Khách bổ sung
    Submitted --> Rejected: Sale từ chối, có lý do
    Submitted --> Proposed: Sale chấp nhận, đề xuất hướng và số thùng
    Proposed --> AwaitingReturn: Khách Đồng ý, hệ thống cấp mã RMA
    Proposed --> Submitted: Khách Không đồng ý
    AwaitingReturn --> Received: Kho nhận phiếu Hàng hoàn, Quản lý kho kiểm từng thùng
    Received --> Resolved: Sale in bù / bớt thùng lỗi đã xác nhận, từ chối thùng không lỗi
    Submitted --> Withdrawn: Khách rút
    InfoRequested --> Withdrawn: Khách rút
    Proposed --> Withdrawn: Khách rút
    AwaitingReturn --> Withdrawn: Khách rút
    Resolved --> [*]
    Rejected --> [*]
    Withdrawn --> [*]
```

Hồ sơ đóng (`Resolved`) khi Sale thực hiện; kết quả giao của **shipment giao bù** theo khiếu nại theo dõi trên chính shipment đó (§4.10 bước 41). Đơn đã ở `Return Requested` / `Returned` theo luồng trả hàng cũ giữ nguyên, không chuyển thành hồ sơ.

---

## 6. Ràng buộc nghiệp vụ (Business Rules) & Edge case

### Business rules

- **BR-01:** Trạng thái đơn là **hợp nhất** từ các module thực thi. Chỉ chuyển theo bảng §5.1 (cả ứng dụng lẫn cơ sở dữ liệu cùng chặn).
- **BR-02:** Đơn chỉ được chọn kho xuất, giữ hàng và chuyển cho kho khi `Confirmed`: hợp đồng `Signed`, mọi đợt `ON_SIGNING` đã thu đủ, không bị treo tín dụng. *(✅ Đã chốt 2026-11-28)* `Customer Signed` mới là khách đã ký, chờ công ty ký; chưa xác nhận đơn, chưa sinh đợt thanh toán. Công ty ký sau hoặc Sale ghi nhận file hai bên đã ký mới đưa hợp đồng tới `Signed` ([14](../14-cart-and-order/README.md) BR-14, BR-15).
- **BR-03:** Không release cho kho khi đơn `On Hold` hoặc chưa giữ đủ thùng cho phần sẽ xuất. Release do Quản lý kho của kho xuất thực hiện. *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D113](../../open-questions/README.md))* Nút **Xuất kho** chỉ hiện khi đợt kế tiếp đã giữ đủ thùng; đợt chuyển sang đủ hàng thì Quản lý kho của kho xuất được báo. *(✅ 10/12/2026 — GT-9, thay quy tắc 2026-12-01 của BR-38)* Cũng không release **các đợt sau** khi một đợt của đơn mang cờ **"Giao thất bại — chờ xử lý"** (BR-42), trừ đợt sau mà ca quyết giao kèm.
- **BR-04:** Đơn `Awaiting Stock` phải luôn có ít nhất một **Đơn sản xuất** đang mở đã gửi (`Sent` / `Accepted` / `Sample Pending` / `In Production` / `Partially Received`) cho phần thiếu **của đợt giao kế tiếp**.
- **BR-05:** **Đơn sản xuất chỉ phát sinh từ đơn bán**, do **Điều phối sản xuất lập** (quyền "Lập Đơn sản xuất" — [00 §2.3](../../00-system-overview/README.md)) cho phần thiếu sau khi đã kiểm tồn SKU riêng tại kho xuất (hàng dư, hàng trả). Đầu đơn có đơn bán liên quan, **đúng một đợt giao** của lịch giao (một đợt có thể có nhiều Đơn sản xuất), khách, đơn vị sản xuất (từ danh mục), **kho nhận = kho xuất của đơn bán**, ngày cần hàng, người lập, người gửi. Dòng là SKU riêng của khách của đơn, **số thùng** nguyên ≥ 1 (kèm số cái / thùng, tổng số cái, quy cách thùng), yêu cầu đóng thùng / dán nhãn, và bắt buộc đính kèm **design snapshot và file mô tả thiết kế** chốt khi bản thiết kế được duyệt ([12](../12-product-design/README.md)). Đơn sản xuất **bù** (BR-31) cũng gắn đơn bán và theo cùng quy tắc.
- **BR-06:** Đơn sản xuất chỉ **huỷ** khi chưa in hàng loạt (`Draft` / `Sent` / `Accepted` / `Sample Pending`); chỉ **đóng** từ `In Production` (dừng hẳn, chưa nhận gì) hoặc `Partially Received` (đóng thiếu); cả hai bắt buộc lý do, do Điều phối sản xuất thực hiện (hệ thống tự huỷ / đóng khi đơn bán bị huỷ / đóng phần còn lại). `Received` do hệ thống chuyển khi nhập đủ.
- **BR-07:** Hàng nhập theo Đơn sản xuất được **giữ cho đơn liên quan**. Đơn đó đã huỷ / đóng phần còn lại thì các thùng thành **hàng dư** — tồn khả dụng của SKU riêng tại kho đó, chỉ khách sở hữu được báo giá / đặt.
- **BR-08:** Quản lý kho quyết định dùng **khu chờ xuất** cho đơn; tồn tại `STAGING` đã gắn đơn, không khả dụng cho đơn khác. Lấy về `STAGING` chưa trừ tồn (phân bổ vẫn `Held`); chỉ khi **chuyển cả tác vụ sang khu xuất hàng** mới trừ tồn (`Consumed`). Đơn `Awaiting Stock` chỉ tạo tác vụ lấy hàng đích `STAGING`, hoặc khi được giao một phần.
- **BR-09:** Huỷ đơn sau khi đã có tác vụ kho phải **đảo ngược có kiểm soát** (put-back nguyên thùng kể cả ở `STAGING`, huỷ nhãn giao hàng, huỷ Đơn sản xuất chưa in hàng loạt, nhả giữ hàng), không để tồn / tiền "treo".
- **BR-10:** Mọi thay đổi đơn ảnh hưởng tiền phải sinh dòng tương ứng ở [Payment](../15-payment/README.md); tổng thu − tổng hoàn = giá trị thực nhận của đơn.
- **BR-11:** **Không tính phí huỷ khi đơn vị sản xuất chưa in hàng loạt** (chưa có Đơn sản xuất nào của đơn tới `In Production`): hoàn toàn bộ. Sau đó chỉ **nhân viên** huỷ được, có thể tính phí theo % tiền đã thu, hoặc số tiền thoả thuận ≤ tổng đơn kèm lý do và chi tiết. Tiền khách trả trước khi nhận hàng (kể cả đợt `ON_SIGNING`) là **khoản thanh toán trước**, không phải tiền đặt cọc; quy tắc này được in thành điều khoản huỷ trong hợp đồng — sau mốc in hàng loạt là thoả thuận chấm dứt khi bên bán đồng ý, không phải chế tài phạt ([14](../14-cart-and-order/README.md) §4.3 bước 13; *✅ Đã chốt 2026-11-25*).
- **BR-12:** **Mốc huỷ là xe đầu tiên chở hàng của đơn bàn giao** *(✅ 04/12/2026 — XUAT3-HUY, thay LC-HUY-0212 "trước xếp" (02/12/2026 tối) và "thùng đầu tiên dán nhãn giao hàng"; nhãn không còn khoá đơn)*. Khách gửi yêu cầu huỷ và Sale huỷ được cho tới khi **xe đầu tiên chở hàng của đơn được bàn giao** ([09](../../warehouse/09-shipping/README.md) §4.2 bước 8–9); từ đó không huỷ, sau khi nhận hàng chỉ còn khiếu nại lỗi trong phạm vi (§4.10, BR-45 — *cập nhật 10/12/2026*) — khớp [08](../../warehouse/08-packing/README.md) BR-04, không có ngoại lệ. Huỷ sau khi đã kiểm thùng: thùng về kệ, nhãn vô hiệu. Kế hoạch đã chốt mà chưa xe nào bàn giao: huỷ đơn **mở lại cả kế hoạch** và huỷ các chuyến (giữ như hiện tại); đã có xe bàn giao: lô rời kế hoạch và chuyến ngay ([09](../../warehouse/09-shipping/README.md) §4.2 bước 9). Đổi địa chỉ khi đơn đã trên chuyến: "Cần in lại nhãn" và in lại bộ chứng từ. Đơn đã có xe bàn giao: nút Huỷ / Đổi địa chỉ bị ẩn, hiện một dòng "Đơn đã bàn giao, không huỷ hay đổi địa chỉ được" *(✅ LC-SAUXEP-0212; chữ "đã bàn giao" từ 04/12/2026)*.
- **BR-13:** Huỷ luôn có **mã lý do**. Khách chỉ dùng `CUSTOMER_REQUEST` / `DUPLICATE_ORDER` / `OTHER`. `OTHER` bắt buộc ghi chú.
- **BR-14:** Mỗi đơn chỉ có **một yêu cầu huỷ đang chờ**. Yêu cầu không còn quyết được thì tự `Expired`, không treo vô thời hạn.
- **BR-15:** Đơn chỉ giao **thiếu trong một đợt giao** khi Sale **cho phép giao một phần** cho đơn đó; quyết định khoá từ khi `Shipped`. Giao nhiều đợt theo **lịch giao** của hợp đồng không cần quyết định này (BR-29).
- **BR-16:** **Mọi đơn giao nguyên chuyến** — bằng **xe tải và tài xế của công ty** (*✅ 10/12/2026 — XR-0; trước đây thuê nguyên xe ngoài*), đi qua kế hoạch xếp hàng 3D ([09](../../warehouse/09-shipping/README.md)); không có bước chọn cách giao, khách không chọn hình thức giao hay xe. Địa chỉ giao chỉ đổi được tới khi xe đầu tiên chở hàng của đơn bàn giao ([08](../../warehouse/08-packing/README.md) BR-04) *(✅ Đã chốt 2026-11-05)*.
- **BR-17:** Treo tay bắt buộc mã lý do (`OTHER` kèm ghi chú). Gỡ treo bắt buộc ghi chú. Treo vì tín dụng chỉ gỡ qua kế toán. Treo vì thanh toán chỉ gỡ khi tiền đã đủ lại. *(✅ 10/12/2026 — GT-9)* Không còn treo `DELIVERY_FAILED` (trước đây hệ thống đặt khi hàng hoàn không do lỗi bên vận chuyển về kho và tạm dừng các treo khác — 2026-12-01, D115): giao thất bại dùng cờ của đợt (BR-42).
- **BR-18:** **Hàng hoàn nhập qua phiếu Hàng hoàn** *(✅ cập nhật 10/12/2026 — GT-8; KN-8)*. Thùng khiếu nại khách gửi về và hàng xe chở về sau khi giao (thùng bị từ chối, hàng giao thất bại) **luôn** nhập lại kho xuất qua [Receipt](../../warehouse/03-receipt/README.md) bằng **phiếu nhập loại Hàng hoàn** — tham chiếu shipment, hoặc **hồ sơ khiếu nại / mã RMA** (*thay "yêu cầu trả"*); chỉ nhận thùng thuộc đơn, với thùng khiếu nại **chỉ thùng trong hồ sơ** ([03](../../warehouse/03-receipt/README.md) BR-14) — vào khu `QUARANTINE`; Quản lý kho gỡ cách ly (dùng cho chính khách) hoặc ghi giảm có duyệt ([20](../../warehouse/20-inventory-control/README.md) §4.3) — ghi giảm thùng hư tham chiếu **sự cố vận chuyển** ([09](../../warehouse/09-shipping/README.md) BR-53), thùng khiếu nại lỗi thật tham chiếu **hồ sơ khiếu nại**. Thùng `MISSING` không có tồn để nhập, chỉ ghi sự cố. Phiếu Hàng hoàn **chỉ nhập hàng**, không hoàn tiền: hàng giao thất bại — Sale quyết định theo BR-43 *(thay quy tắc 2026-12-01 "hàng hoàn không do lỗi bên vận chuyển")*; thùng khiếu nại — Sale giải quyết theo BR-47. Sản phẩm in theo thiết kế chỉ được khiếu nại trong phạm vi BR-45 — không trả vì đổi ý.
- **BR-19:** Đơn `Completed` / `Closed` là bất biến về nội dung và **không mở được hồ sơ khiếu nại mới** *(✅ 10/12/2026 — KN-3; thay "khiếu nại sau đó xử lý bằng chứng từ mới")*: đơn chỉ tự hoàn tất khi đã hết thời hạn khiếu nại của lần giao cuối và không còn hồ sơ chưa đóng (BR-20). Hồ sơ gửi trước mốc hết hạn vẫn được nhận, đơn chờ hồ sơ đóng (⚠️ [open-questions KN-20](../../open-questions/README.md)).
- **BR-20:** **Thời hạn khiếu nại & tự hoàn tất** *(✅ Đã chốt 2026-11-25; ✅ cập nhật 10/12/2026 — [open-questions §N](../../open-questions/README.md) KN-1, KN-3)*. Thời hạn khiếu nại ghi trên **từng hợp đồng** — **một mức**, mặc định theo cấu hình (**7 ngày**), không để trống; PDF hợp đồng in đúng số ngày này trong **điều khoản khiếu nại** ([14](../14-cart-and-order/README.md) §4.3 bước 13, BR-51); tính từ **ngày giao của từng shipment** (⚠️ [open-questions KN-12](../../open-questions/README.md) — đơn nhiều đợt có nhiều mốc). Quá hạn, hệ thống **chặn** gửi hồ sơ khiếu nại cho thùng của shipment đó — cả khách lẫn Sale (BR-45). Mỗi đêm (00:30) đơn `Delivered` tự `Completed` khi: hết thời hạn khiếu nại của **lần giao cuối** (kể cả shipment giao bù theo khiếu nại — ⚠️ KN-19); mọi đợt đã thu đủ; **không còn hồ sơ khiếu nại chưa đóng** (§5.9 — *thay "không có yêu cầu trả"*); mọi lần giao thành công đã có hoá đơn (§4.6 bước 21). Đơn **không tự hoàn tất** khi còn hồ sơ mở; tự đóng sau **30 ngày**.
- **BR-21:** **Chỉ xuất nguyên thùng, tính theo số thùng.** Giữ hàng, phân bổ, lấy hàng, put-back đều theo thùng (LPN); không mở thùng, không lấy lẻ. Mọi thùng đúng số cái chuẩn của SKU, nên phân bổ cho dòng đơn N thùng = **chọn đủ N thùng** của SKU tại kho xuất (ưu tiên **FIFO** theo ngày nhập); thiếu thùng thì phần thiếu đi Đơn sản xuất (§4.2).
- **BR-22:** **Mỗi đơn bán có đúng một kho xuất**, ~~Sale chọn khi `Confirmed`~~ *(✅ Chủ dự án chốt 2026-12-06 — [open-questions D149](../../open-questions/README.md))* khi đơn `Confirmed` **hệ thống tự chọn kho dự kiến xuất của báo giá gốc** (kể cả khi kho khác nhiều hàng hơn; người chọn ghi là Sale phụ trách của báo giá, rồi người lập, rồi người gửi); báo giá không có kho, kho không còn hoạt động hoặc bị từ chối thì Sale chọn tay và được báo; đơn `Confirmed` trước thay đổi không chọn bù. Khi Sale chọn, hệ thống gợi ý, **ưu tiên kho đang có đủ hàng** của các SKU trong đơn, rồi tới kho còn chỗ cho phần phải sản xuất *(✅ Đã chốt 2026-11-05)*. Chỉ giữ hàng có sẵn **tại kho xuất**; hàng dư của khách ở kho khác không dùng cho đơn đó. **Mọi Đơn sản xuất của đơn có kho nhận = kho xuất**; đơn vị sản xuất phải giao đúng kho nhận. **Không bao giờ tách giao từ hai kho**; đơn vẫn giao nhiều đợt (giao một phần) từ cùng kho xuất. Kho xuất chỉ đổi được khi đơn chưa có hàng giữ và chưa có Đơn sản xuất từ `Sent` trở đi (✅ đã chốt 2026-11-05, §4.2). *(✅ 2026-11-29)* Sale chọn qua **hộp chọn kho gọn** (không bảng m³); đổi kho thì ước tính tải hiện hành của đơn hết hiệu lực (BR-35). *(✅ 2026-12-06)* Hộp chọn chọn sẵn kho của báo giá, nhắc "Phí đã tính theo kho X"; đổi kho không cần lý do, phí vận chuyển không đổi.
- **BR-23:** **Điều phối sản xuất gửi Đơn sản xuất, không có bước duyệt** *(✅ Chốt lại 2026-11-20 — thay "chỉ gửi sau khi được duyệt; người duyệt ≠ người lập; quyền Duyệt Đơn sản xuất mặc định gán Sales Manager; trả lại bắt buộc lý do")*. Điều phối sản xuất gửi Đơn sản xuất `Draft` thẳng cho đơn vị sản xuất → `Sent`, kể cả đơn mình lập. Khi gửi, hệ thống làm đủ những gì bước duyệt cũ làm: kiểm lại file mô tả thiết kế (không khớp → chặn), xuất phiếu và gửi qua kênh kết nối, cảnh báo sức chứa (BR-25), đơn bán → `Awaiting Stock`, báo Quản lý kho của kho nhận; và **báo Sales Manager** mỗi lần gửi. Đơn vị sản xuất ở ngoài hệ thống, không duyệt / nhận / từ chối gì trong hệ thống: Điều phối sản xuất thoả thuận trước rồi gửi, ghi nhận nhận đơn bằng tay (§4.3 bước 8). Đơn vị sản xuất rút lui sau khi đã gửi → **huỷ** kèm lý do và lập Đơn sản xuất mới; không quay về `Draft` (phiếu đã gửi là duy nhất, mã Đơn sản xuất là mã lô in trên QR — một lô không thể mang hai đơn vị sản xuất).
  **Vì sao bỏ bước duyệt.** Kiểm tra "bốn mắt" để chặn các rủi ro dưới đây; nay mỗi rủi ro đã được **dữ liệu chặn**, chặt hơn một người đọc lại:
  - *Đặt sản xuất nhiều hơn cần* — số thùng không vượt phần đợt giao còn thiếu sau khi trừ hàng đã giữ và các Đơn sản xuất đang mở (§4.3 bước 6, §4.12).
  - *Sai thiết kế / sai file in* — dòng mang design snapshot khách đã chốt; mọi file in được kiểm lại checksum lúc gửi ([12](../12-product-design/README.md)).
  - *Không có nhu cầu thật* — chỉ lập từ đợt giao của đơn bán đã ký hợp đồng (BR-05).
  - *Cam kết tiền không đúng thẩm quyền* — Đơn sản xuất không ghi tiền (✅ chốt lại 2026-11-19, BR-31).
  - *Hàng về trễ* — cảnh báo `AT_RISK` so ngày hoàn thành dự kiến với ngày cần hàng (§4.12, BR-30).

  Người duyệt không còn gì để kiểm: chỉ là con dấu và thêm độ trễ (càng tệ mỗi lần đơn vị sản xuất đổi ý). Kiểm soát chuyển từ **trước** (cửa duyệt) sang **sau** (truy vết): ai gửi gì cho đơn vị sản xuất nào, lúc nào (nhật ký, lịch sử trạng thái, phiếu đúng như đã gửi); Sales Manager được báo mỗi lần gửi và xem được mọi Đơn sản xuất. `Pending Approval` và người duyệt chỉ còn trong lịch sử (§5.3). Xem [open-questions B46](../../open-questions/README.md).
- **BR-24:** **Duyệt mẫu in — theo từng SKU** *(✅ Chủ dự án chốt lại 2026-12-03 — [open-questions D137](../../open-questions/README.md))*. Cờ "cần duyệt mẫu in" do Điều phối sản xuất bật / tắt theo từng Đơn sản xuất; **mặc định bật** khi có SKU sản xuất lần đầu; tắt khi mặc định bật thì bắt buộc lý do. Vòng mẫu thuộc cả Đơn sản xuất; mỗi ảnh / video **bắt buộc gắn một dòng / SKU**; khách **trả lời từng SKU** (Duyệt / Yêu cầu in lại kèm ghi chú), chỉ khi vòng đã có ít nhất một ảnh / video của SKU đó; trả lời cả vòng một lần thì áp cho mọi SKU còn chờ; mỗi SKU trong vòng nhận đúng một câu trả lời, đã ghi thì không đổi. Vòng đóng khi mọi SKU của nó đã có câu trả lời; kết quả chung của vòng do hệ thống suy ra (duyệt khi mọi SKU được duyệt, yêu cầu in lại khi có SKU bị gửi lại). SKU đã duyệt giữ nguyên; vòng sau gồm **đúng các SKU bị gửi lại**. Có cờ thì Đơn sản xuất chỉ sang `In Production` khi **mọi SKU** của nó đã được khách duyệt, và chưa nhập kho theo đơn đó được trước khi đó. Mỗi vòng mẫu ghi số vòng, các SKU, ảnh / video (gắn SKU), ngày gửi mẫu vật, câu trả lời từng SKU, kết quả chung, lý do in lại của vòng (`PRINT_DEFECT` / `CUSTOMER_CHANGE`). **Số lần in mẫu miễn phí** của hợp đồng ([14](../14-cart-and-order/README.md)) đếm theo vòng của Đơn sản xuất; vòng in lại `PRINT_DEFECT` không tính; vượt số lần miễn phí → **cảnh báo** Điều phối sản xuất và Sale, không chặn. Điều phối sản xuất tải mẫu, mở vòng và phân loại lý do, làm việc từ **hàng đợi việc mẫu** (§4.3 bước 9a). Khi mở vòng, khi thêm ảnh / video và khi nhắc, hệ thống báo khách bằng **thông báo trong app** và **email** kèm link trang "Mẫu in chờ duyệt"; **thẻ duyệt mẫu in** do **hệ thống tự đăng** vào chat ([16](../16-sales-chat/README.md) BR-10), không phải Sale gửi. Vòng chờ khách quá **N ngày** (cấu hình, mặc định 2) thì hệ thống **tự nhắc khách**, tối đa một lần mỗi ngày cho mỗi vòng; Sale nhắc thêm khi cần. Vòng có từ trước khi duyệt theo SKU: mọi SKU của Đơn sản xuất coi như trong vòng với câu trả lời của vòng; ảnh / video cũ là ảnh chung, coi như thể hiện mọi SKU của vòng (Đơn sản xuất một SKU: gắn vào SKU đó).
- **BR-25:** **Cảnh báo sức chứa.** Khi Sale chọn kho xuất hoặc Điều phối sản xuất lập Đơn sản xuất, **và khi Điều phối sản xuất gửi** (tính lại tại thời điểm gửi — *✅ Chốt lại 2026-11-20; trước đây khi Sales Manager duyệt*), hệ thống hiện **còn trống dự kiến**, **chờ duyệt** và **còn trống nếu duyệt hết** của kho ([06](../../warehouse/06-warehouse-map-slotting/README.md) §4.6); thể tích Đơn sản xuất (số thùng × thể tích thùng) vượt → **cảnh báo**, không chặn. *(✅ Chốt lại 2026-11-29)* Với **Sale**, hệ thống không hiện các con số m³ mà chỉ hiện cảnh báo "Kho có thể không đủ chỗ — hỏi Điều phối sản xuất trước khi chọn" trong hộp chọn kho (§4.2 bước 2); Sale không xem bảng sức chứa kho. Đơn sản xuất được gửi thì thông báo Quản lý kho của kho nhận. Hàng về mà kho đầy → nhận vào khu tạm `OVERFLOW`, cất lên bin khi có chỗ.
- **BR-26:** **Ngày giao khách yêu cầu** của dòng đơn cố định từ lúc đơn được tạo (chép từ báo giá — [14](../14-cart-and-order/README.md) BR-19); hệ thống không có thao tác đổi ngày này trên đơn đã tạo. Khi Điều phối sản xuất lập Đơn sản xuất, **ngày cần hàng** mặc định = **hạn giao X** của đợt giao mà Đơn sản xuất gắn **trừ N ngày** — N cấu hình (`stockflow.order.production.need-by-lead-days`), mặc định **3**; kết quả sớm hơn hôm nay thì lấy **hôm nay** (*✅ Chủ dự án chốt 2026-12-04 — [open-questions D140](../../open-questions/README.md); 2026-11-07 tới 2026-12-04: ngày bắt đầu cửa sổ giao*). Cùng cách tính dùng khi Đơn sản xuất `Draft` lấy lại ngày cần hàng sau khi đợt được dời hạn giao (BR-28) và cho cảnh báo `PO_NEEDED` (BR-30). ✅ Đã chốt 2026-11-05: người lập (nay Điều phối sản xuất) chỉnh được ngày cần hàng khi Đơn sản xuất còn `Draft` — xem [open-questions B33](../../open-questions/README.md). Đơn vị sản xuất trễ so với ngày cần hàng → **cảnh báo trễ** (BR-30); Sale báo khách và dời cửa sổ giao nếu khách đồng ý (BR-28) *(Quyết định PROD-DUE 02/11/2026)*.
- **BR-27:** **Kết quả giao & theo dõi giao hàng** *(✅ Đã chốt 2026-11-05; ✅ viết lại 10/12/2026 — [open-questions §M](../../open-questions/README.md) XR-2, XR-3, XR-4)*. Kết quả giao của từng shipment (`Delivered` / `Delivered with Exceptions` / `Delivery Failed`) do **tài xế ghi trên app** tại điểm giao: **POD** (1–5 ảnh / PDF, bắt buộc khi có thùng nhận), từng thùng nhận / từ chối / thiếu, nội dung bảo lưu; giao thất bại thì lý do và 1–5 ảnh ([09](../../warehouse/09-shipping/README.md) BR-50). **Quản lý kho** xem lại và **sửa** khi sai — bắt buộc lý do và 1–5 file chứng cứ, cả hai chiều ([09](../../warehouse/09-shipping/README.md) BR-28) — hoặc **nhập thay** khi tài xế không dùng được app, ghi rõ "nhập thay" (⚠️ [open-questions GT-16](../../open-questions/README.md)). Hàng xe chở về → shipment `Returned` khi kho nhập phiếu Hàng hoàn. **Mốc hành trình** do tài xế bấm — rời kho, tới nơi, về kho ([09](../../warehouse/09-shipping/README.md) BR-51) — chỉ ghi nhận, **không đổi trạng thái đơn**. Khách thấy, theo từng chuyến, **mã chuyến, biển số, tên tài xế, các mốc hành trình** kèm thời điểm (§5.2) — trên trang đơn và trong thông báo "xe đã rời kho"; không còn tên hãng hay mã vận đơn (chuyến cũ giữ dữ liệu cũ, chỉ đọc); khách không xem file POD.
- **BR-28:** **Dời cửa sổ giao** *(✅ Đã chốt 2026-11-07)*. *(✅ Chủ dự án chốt 2026-12-04 — [open-questions D140](../../open-questions/README.md))* Đợt giao là **giao chậm nhất ngày X**, nên dời cửa sổ giao là **dời hạn giao X** (ngày bắt đầu = ngày kết thúc = X); vẫn cần **bằng chứng khách đồng ý** như dưới đây; Đơn sản xuất `Draft` của đợt lấy lại ngày cần hàng = hạn giao mới − N ngày (BR-26). Chỉ **Sale**, chỉ cho đợt giao **chưa có thùng nào bàn giao**; hạn giao mới không ở quá khứ và giữ thứ tự với các đợt khác (không sớm hơn đợt trước, không muộn hơn đợt sau). Bắt buộc **mã lý do** (`CUSTOMER_REQUEST` / `SELLER_DELAY`), ghi chú và **bằng chứng khách đồng ý** (file hoặc tin nhắn trong chat; *✅ 2026-11-28:* hoặc lựa chọn **chờ sản xuất** của khách trên thẻ thiếu thùng, khi dời tới đúng ngày giao dự kiến của thẻ — §4.14, D48). Không đổi SKU, số thùng, số đợt. Mỗi lần dời ghi lịch sử; khách thấy lịch giao hiệu lực. *(✅ 2026-11-29)* Cùng cơ chế bằng chứng dùng cho **phụ lục đổi địa chỉ giao** (BR-34). Bản hợp đồng đã ký không đổi ([14](../14-cart-and-order/README.md) BR-14, BR-23). Phạt chậm giao xử lý ngoài hệ thống (⚠️ [open-questions D37](../../open-questions/README.md)).
- **BR-29:** **Giao theo lịch giao.** Hàng giữ cho đơn được tính cho đợt giao sớm nhất trước; Quản lý kho release theo đợt; **ngày bắt đầu cửa sổ giao không phải điều kiện bàn giao** — không chặn, không cảnh báo ([09](../../warehouse/09-shipping/README.md) BR-04, *Quyết định 02/12/2026 (tối)*) — release, lấy hàng, kiểm thùng làm trước được. Khách đồng ý nhận sớm thì dời cửa sổ giao (BR-28). Mọi đợt giao từ cùng kho xuất (BR-22), về cùng địa chỉ ([14](../14-cart-and-order/README.md) BR-23). Trạng thái đơn không thêm mới: giữa đợt đầu và đợt cuối đơn ở `Partially Fulfilled` (§4.5); tình trạng từng đợt là trạng thái hiển thị (§5.5).
- **BR-30:** **Lịch sản xuất & cảnh báo trễ** *(✅ Đã chốt 2026-11-07)*. Hệ thống sinh cảnh báo `AT_RISK`, `PRODUCTION_LATE`, `PO_NEEDED`, `DELIVERY_LATE` theo §4.12 (tính lại khi dữ liệu đổi và quét mỗi đêm), báo Điều phối sản xuất, Sale phụ trách khách của đơn (quy tắc chung — *cập nhật 2026-11-28*) và Sales Manager (`DELIVERY_LATE` báo Sale phụ trách khách, Sales Manager và Quản lý kho của kho xuất — không báo Điều phối sản xuất); cảnh báo **không chặn** thao tác và tự đóng khi điều kiện không còn. `PO_NEEDED` dùng **thời gian sản xuất chuẩn** của danh mục đơn vị sản xuất (⚠️ mặc định 14 ngày — [open-questions B44](../../open-questions/README.md)), đếm tới **ngày cần hàng mặc định** của đợt = hạn giao X − N ngày (*✅ 2026-12-04 — [open-questions D140](../../open-questions/README.md)*, BR-26).
- **BR-31:** **Đơn sản xuất bù** *(✅ Đã chốt 2026-11-07)*. Thùng thuộc lô một Đơn sản xuất bị ghi giảm `DAMAGED` (đã duyệt) sau khi nhập kho → hệ thống báo Điều phối sản xuất. Điều phối sản xuất lập Đơn sản xuất **loại bù** cho **đơn bán còn thiếu do thùng lỗi**: bắt buộc tham chiếu **Đơn sản xuất gốc** và **phiếu điều chỉnh ghi giảm** (*✅ 10/12/2026 — GT-12:* giao bù thiếu tồn tham chiếu **thẻ "Giao thiếu N thùng"**, kèm phiếu ghi giảm khi có — thùng `MISSING` không có — §4.13 bước 54a; *✅ 10/12/2026 — KN-7:* in bù theo khiếu nại thiếu tồn tham chiếu **hồ sơ khiếu nại** kèm phiếu ghi giảm các thùng lỗi đã xác nhận — §4.13 bước 54b); cùng đơn bán, SKU, kho nhận; số thùng ≤ số thùng đã ghi giảm và ≤ phần còn thiếu của đợt giao. Gửi, nhập kho như Đơn sản xuất thường (BR-23). Không lập bù khi thùng lỗi là hàng dư hoặc đơn bán đã huỷ / đóng phần còn lại (§4.13). Đơn sản xuất không ghi tiền (✅ chốt lại 2026-11-19); ⚠️ cách báo là giả định — [open-questions B45](../../open-questions/README.md).
- **BR-32:** **Việc vận hành làm hộ** *(✅ Đã chốt 2026-11-28 — chế độ chặt chỉ chặn báo giá, hợp đồng, chat)*. Chọn kho xuất, treo / gỡ treo đơn, duyệt / từ chối yêu cầu huỷ, cho phép giao một phần, quyết định khi giao thất bại, đổi địa chỉ giao (*✅ 2026-11-29:* bằng phụ lục — BR-34) **không bị chặn** theo Sale phụ trách khách: mọi Sale có quyền tương ứng vẫn làm được. Khi người làm **không phải** người phụ trách hay người đang lo thay của khách ([18](../18-customer-information/README.md) BR-20), đơn ghi một dòng **"làm hộ"** trong lịch sử (ai, việc gì, lúc nào) và **người phụ trách được báo** trong ứng dụng ([00 §6](../../00-system-overview/README.md)). Khách chưa có người phụ trách đang làm thì không có ai để báo; dòng lịch sử vẫn ghi người làm.
- **BR-33:** **Thiếu thùng sau khi release — khách chọn trên thẻ, Sale thực hiện** *(✅ Đã chốt 2026-11-28)*. Đơn treo `INVENTORY` vì thiếu thùng mà kho xuất không phân bổ lại được thì Sale gửi **thẻ "Đơn thiếu N thùng"** do hệ thống lập từ đơn (§4.14); thẻ chỉ nêu đợt giao, SKU, số thùng thiếu và ~~bốn~~ **ba** hướng — **chờ sản xuất phần thiếu**, **giảm số thùng** (chỉ bỏ số thùng thiếu của đợt, không phụ lục — D45), **giao một phần rồi đóng phần còn lại** ~~, **huỷ đơn**~~ *(✅ Chốt lại 2026-11-29: bỏ hướng huỷ đơn; khách muốn huỷ thì gửi yêu cầu huỷ theo §4.8)* — kèm hệ quả tiền / ngày, chỉ hiện hướng làm được lúc gửi (giao một phần: chưa khoá — BR-15). Không có hướng lấy từ kho khác (BR-22). **Chỉ khách** (chủ sở hữu đơn) chọn, một lần mỗi thẻ; lựa chọn là **bằng chứng khách đồng ý**. **Chỉ Sale thực hiện**, bằng đúng thao tác hiện có với đúng điều kiện của nó (gỡ treo, cho phép giao một phần, đóng phần còn lại; Điều phối sản xuất lập Đơn sản xuất); người khác người phụ trách / người thay thực hiện thì ghi "làm hộ" (BR-32). Mỗi đợt giao chỉ một thẻ đang hiệu lực; thẻ tự `Expired` khi hết thiếu, đơn huỷ / đóng phần còn lại bằng đường khác, hoặc Sale xử lý không qua thẻ. Thẻ không hết hạn theo thời gian; Sale nhắc trong chat và vẫn xử lý được không qua thẻ, kèm ghi chú (D47). Hướng chờ sản xuất mang ngày giao dự kiến và là bằng chứng dời cửa sổ giao tới ngày đó (D48). Huỷ đơn không qua thẻ mà theo §4.8; huỷ có phí thì phí có bên chịu phí — khách / công ty (D46, D50).
- **BR-34:** **Phụ lục đổi địa chỉ giao** *(✅ Đã chốt 2026-11-29 — thay "Sale đổi thẳng địa chỉ giao, phí vận chuyển không tính lại")*. Sau khi hợp đồng `Signed`, địa chỉ giao chỉ đổi bằng **phụ lục** ghi địa chỉ mới và **phụ phí vận chuyển** (VND ≥ 0) do Sale nhập theo thoả thuận (§4.7 bước 25a). Phụ lục **chỉ có hiệu lực khi có bằng chứng khách đồng ý** — cùng cơ chế như dời cửa sổ giao (BR-28). Phụ phí > 0 là **khoản thu riêng** ([15](../15-payment/README.md) BR-24); **hợp đồng đã ký không sửa**. Phụ phí Sale nhập là số **chưa gồm thuế GTGT**; phụ phí **chịu thuế GTGT và được xuất hoá đơn như dòng phí vận chuyển** của đơn (nhóm `STANDARD`; trên hoá đơn gốc đầu tiên — [21](../21-e-invoice/README.md) BR-15), không như phí huỷ *(✅ chốt lại 2026-11-29)*. Không lập được từ khi xe đầu tiên chở hàng của đơn bàn giao ([08](../../warehouse/08-packing/README.md) BR-04) — *✅ 10/12/2026 (GT-6):* trừ khi đơn có **ca giao thất bại đang mở**, khi đó phụ lục lập được để **giao lại tới địa chỉ mới** (BR-43), địa chỉ mới áp cho hàng giao lại và mọi đợt chưa bàn giao; nhãn đã in thì in lại. Mỗi phụ lục ghi lịch sử (địa chỉ cũ / mới, phụ phí, bằng chứng, người, thời điểm); người khác người phụ trách / người thay làm thì ghi "làm hộ" (BR-32). Xem [14](../14-cart-and-order/README.md) BR-35.
- **BR-35:** **Ước tính tải do Quản lý kho của kho xuất** *(✅ Đã chốt 2026-11-29 — thay "Sale / Quản lý kho ước tính tải")*. Ước tính tải theo đơn ([09](../../warehouse/09-shipping/README.md) §4.0) chỉ do **Quản lý kho của kho xuất** của đơn lập, cho **cả đơn** hoặc **một đợt giao**; chỉ để tham khảo, không chặn bước nào. Sale **không** ước tính tải, không dùng "ước tính thử" và không xem bảng sức chứa kho; Sale vẫn **chọn kho xuất** (BR-22). Sale **đổi kho xuất** (khi còn được đổi) thì ước tính hiện hành **hết hiệu lực** — màn đơn ghi "ước tính cũ theo kho X, cần ước tính lại" — và Quản lý kho của kho mới ước tính lại.
- **BR-36:** **"Tiến độ đơn của khách" cho Sale** *(✅ Đã chốt 2026-11-29)*. Sale theo dõi sản xuất trên một màn **chỉ đọc** (§4.12 bước 47a), mặc định khách mình phụ trách / đang lo thay; Sale thấy tóm tắt tiến độ, vòng mẫu, cảnh báo trễ, **không** thấy tên xưởng, giá, ghi chú nội bộ của xưởng, thông tin gửi xưởng (kênh, email, phiếu gửi), bảng sức chứa, và không có thao tác nào trên Đơn sản xuất. Điều phối sản xuất giữ màn lịch sản xuất của mình (§4.12 bước 47).
- **BR-37:** **Đợt giao & đợt thanh toán theo người xem** *(✅ Đã chốt 2026-11-29)*. Cùng trạng thái đợt giao (§5.5) và cùng các đợt thanh toán gắn đợt giao: **khách** thấy trạng thái, ngày giao xong của từng đợt kèm các đợt thanh toán gắn đợt đó; **Sale** thấy đợt thanh toán nào đang **chặn bàn giao** của đợt; **Kế toán** thấy đợt giao gắn kèm **đã giao ngày nào / chưa giao** và lọc **"đã giao, chưa thu"** ([15](../15-payment/README.md) BR-23). Không thêm trạng thái mới.
- **BR-38:** ~~Hàng hoàn không do lỗi bên vận chuyển — Sale quyết định~~ *(Bỏ 10/12/2026 — thay bằng BR-42, BR-43; [open-questions §M](../../open-questions/README.md) GT-1 … GT-9. Bản 2026-12-01 ([D58](../../open-questions/README.md), D115 … D117) — ca mở khi bên vận chuyển báo hoàn hàng, đơn treo `DELIVERY_FAILED`, `LOST` / `DAMAGED` tất toán ngay, phí giao lại đến hạn khi chuyến giao lại `Delivered` — không còn áp dụng; ca và đơn đã xử lý theo bản đó giữ nguyên.)*
- **BR-39:** **Đổi địa chỉ giao thay cả toạ độ** *(✅ Đã chốt 2026-12-01; đổi số từ BR-32 khi đưa `main` vào `develop`, 2026-12-02)*. Đổi địa chỉ giao (§4.7, trong giới hạn của BR-16) chọn một địa chỉ có sẵn trong sổ địa chỉ của khách và ghi **địa chỉ đó cùng toạ độ của nó** (mục sổ địa chỉ có toạ độ khi được lưu từ một gợi ý — [18](../18-customer-information/README.md) BR-29); toạ độ của địa chỉ cũ **không được giữ lại**. Mục sổ địa chỉ không có toạ độ (gõ tay) thì đơn không còn toạ độ. Lịch sử đổi địa chỉ giữ địa chỉ cũ như trước.
- **BR-40:** **Giao có ngoại lệ trên đơn** *(✅ Đã chốt 10/12/2026 — [open-questions §L](../../open-questions/README.md) GN-3, GN-4; ✅ bổ sung 10/12/2026 — [§M](../../open-questions/README.md) GT-2, GT-8, GT-11 … GT-14; GN-8 đã giải quyết)*. Số đã giao của dòng đơn và đợt giao chỉ tính **thùng khách đã nhận** (shipment `Delivered`, hoặc thùng `RECEIVED` của shipment `Delivered with Exceptions` — [09](../../warehouse/09-shipping/README.md) BR-46). Thùng **bị từ chối** hoặc **thiếu** là phần bên bán còn nợ: đợt giao giữ **Đang giao**, đơn không `Delivered` (giữ `Shipped`, hoặc `Partially Fulfilled` khi còn đợt chưa giao), không tự hoàn tất. Không có dung sai số lượng ([09](../../warehouse/09-shipping/README.md) BR-47). Phần nợ xử lý theo nhóm: thùng từ chối **trong tiêu chí** (`WET` / `TORN` / `CRUSHED` / `WRONG_ITEM` — [09](../../warehouse/09-shipping/README.md) BR-52) hoặc **thiếu** (`MISSING`) là lỗi bên bán — kể cả mất / hư trên đường (sự cố vận chuyển — [09](../../warehouse/09-shipping/README.md) BR-53) — đi **thẻ "Giao thiếu N thùng"**: giao bù kèm đợt sau hoặc bớt (BR-41); thùng từ chối **ngoài tiêu chí** (`CUSTOMER_OTHER`) đi **ca giao thất bại** cho riêng số thùng đó (BR-43; ⚠️ [open-questions GT-15](../../open-questions/README.md)). **Bỏ** luật "tất toán ngay" cho mất / hư (GT-2). Đợt **Đã giao** khi mọi thùng đã nhận, hoặc phần thiếu đã xử lý xong bằng bớt / giao bù (shipment giao bù `Delivered`). Thùng bị từ chối theo xe về kho xuất, nhập phiếu Hàng hoàn (BR-18).
- **BR-41:** **Thẻ "Giao thiếu N thùng" — giao bù hoặc bớt** *(✅ Đã chốt 10/12/2026 — [open-questions §M](../../open-questions/README.md) GT-2, GT-11 … GT-14)*. Shipment `Delivered with Exceptions` có thùng thiếu do bên bán (BR-40) → hệ thống lập **thẻ "Giao thiếu N thùng"** — một thẻ mỗi shipment, khác thẻ "Đơn thiếu N thùng" của thiếu trước khi bàn giao (BR-33) (§4.16, §5.8). **Ngưỡng thiếu nhỏ** ghi trên điều khoản giao nhận của hợp đồng ([14](../14-cart-and-order/README.md) BR-50; ⚠️ mặc định ≤ 2% số thùng của shipment, làm tròn xuống — [open-questions GT-18](../../open-questions/README.md)): số thùng thiếu ≤ ngưỡng → **bắt buộc bớt**, không hỏi khách; trên ngưỡng → khách chọn **giao bù** hoặc **bớt**. **Giao bù** chỉ đi **kèm đợt sau** (đợt chưa release, cùng kho xuất, cùng địa chỉ): shipment giao bù của đợt cũ, release cùng đợt sau, không chạy chuyến riêng; thiếu tồn thì Đơn sản xuất bù (§4.13); không còn đợt sau → chỉ bớt (⚠️ khách vẫn đòi giao bù — xử lý ngoài luồng, [open-questions GT-20](../../open-questions/README.md)); đợt sau release trước khi chọn / thực hiện → giao bù chuyển sang đợt kế tiếp nếu còn. **Bớt** = giảm số thùng của dòng đơn và đợt giao đúng số thiếu; giá trị đơn và đợt thanh toán giảm tương ứng; không cần hoá đơn điều chỉnh ([21](../21-e-invoice/README.md) BR-01); tiền đã trả trước cho phần bớt: ⚠️ [open-questions GT-21](../../open-questions/README.md). **Hạn chọn** N ngày tính từ ngày giao (⚠️ mặc định 7 — [open-questions GT-19](../../open-questions/README.md)); quá hạn mặc định **bớt**. Chỉ khách (chủ sở hữu đơn) chọn, lựa chọn là bằng chứng; **chỉ Sale thực hiện** (ghi "làm hộ" khi không phải người phụ trách — BR-32). Đợt `AFTER_DELIVERY` gắn đợt cũ tách theo giá trị: phần thùng đã nhận đến hạn theo ngày giao; phần còn lại đến hạn khi shipment giao bù `Delivered`, hoặc giảm khi bớt ([15](../15-payment/README.md) BR-34 — GT-13). **Bên bán chịu mọi chi phí**, không thu phí. Thẻ đang mở **không chặn** release đợt sau.
- **BR-42:** **Giao thất bại không treo đơn — cờ "Giao thất bại — chờ xử lý"** *(✅ Đã chốt 10/12/2026 — [open-questions §M](../../open-questions/README.md) GT-9; thay treo `DELIVERY_FAILED` và cơ chế tạm dừng / khôi phục các treo khác — 2026-12-01, D115)*. Shipment `Delivery Failed` (hoặc có thùng `CUSTOMER_OTHER` — ⚠️ GT-15) **không** đổi trạng thái đơn: đơn giữ `Shipped` / `Partially Fulfilled`, không `On Hold`. Đợt giao của shipment mang **cờ "Giao thất bại — chờ xử lý"** từ lúc đó tới khi **mọi ca giao thất bại của đợt** đã đóng (BR-43). Trong lúc có cờ, **không release các đợt sau** của đơn (BR-03), trừ đợt sau mà chính ca quyết **giao kèm** (release cùng hàng giao lại). Khách thấy **"giao thất bại"** ở đợt đó (§5.2); Sale, Quản lý kho thấy cờ trên đợt (§5.5). Treo tay của đơn (§4.9) vẫn chạy độc lập.
- **BR-43:** **Ca giao thất bại — Sale ghi nhóm lỗi và quyết định** *(✅ Đã chốt 10/12/2026 — [open-questions §M](../../open-questions/README.md) GT-1, GT-3 … GT-7; thay BR-38)*. Ca mở **ngay khi** shipment `Delivery Failed` (tài xế ghi), không chờ hàng về; **giao lại tại chỗ** thành công (lần giao mới trên cùng shipment, chuyến chưa `Completed` — [09](../../warehouse/09-shipping/README.md) BR-54) → ca tự đóng, không phí. Sale ghi **nhóm lỗi** — **do khách** / **do bên bán** (gồm xe và tài xế của công ty) — kèm ghi chú căn cứ; lý do tài xế chọn chỉ là thông tin ban đầu. Quyết định: (1) **giao lại riêng** — shipment mới cùng đơn, cùng đợt, đi đủ bước từ release, chỉ sau khi hàng hoàn đã nhập kho; (2) **giao kèm đợt sau** — chỉ cần cùng kho xuất và cùng địa chỉ, không bắt cùng xe, release cùng đợt sau, vẫn tính cho đợt của mình; (3) **giao lại tới địa chỉ mới** qua phụ lục đổi địa chỉ ([14](../14-cart-and-order/README.md) BR-35; BR-34) rồi 1 hoặc 2; (4) **giữ hàng chờ khách nhận** — chỉ do khách: hàng giữ ở kho cho đơn, đợt thanh toán gắn đợt giao vẫn đến hạn từ ngày quyết định ([15](../15-payment/README.md) BR-34), ca chờ khách hẹn lại không hạn, khách hẹn lại thì Sale chọn 1 / 2 / 3; (5) **chấm dứt** phần chưa giao theo điều khoản huỷ — chỉ do khách, căn cứ thoả thuận hoặc đã quá hạn trả lời (sau thông báo ngoài hệ thống), phí huỷ bù chi phí hàng in riêng (0 được, có bên chịu phí — D50), hàng thành tồn tự do của SKU riêng của khách. Do bên bán: chỉ 1 / 2 / 3. Mỗi lần giao lại có **lịch hẹn nhận hàng mới** ([09](../../warehouse/09-shipping/README.md) BR-43). **Phí giao thất bại / giao lại**: Sale nhập (VND chưa thuế, ≥ 0, không vượt tổng chi phí phát sinh, giảm được, chứng từ tuỳ chọn), hệ thống không gợi ý (XR-6); > 0 chỉ khi do khách và hợp đồng có điều khoản giao thất bại ([14](../14-cart-and-order/README.md) BR-37); do bên bán = 0; **đến hạn khi Sale ghi quyết định** ([15](../15-payment/README.md) BR-35); hoá đơn: ⚠️ [open-questions GT-17](../../open-questions/README.md). **Hạn khách trả lời**: N ngày in trên hợp đồng (mặc định 7) từ **ngày giao thất bại lần đầu**, **không reset**; quá hạn nhắc Sale, hệ thống không tự chấm dứt. **Không giao lại một phần**: thiếu tồn thì chờ đủ. Shipment giao lại thất bại lần nữa → ca quay về chờ quyết định. Đóng phần còn lại thông thường bị chặn khi đơn có ca đang mở. Hàng xe chở về nhập phiếu Hàng hoàn, chỉ nhập hàng (BR-18). Chi tiết §4.15, §5.7.
- **BR-44:** **Hồ sơ khiếu nại (Claim) — chứng từ riêng, không đổi trạng thái đơn** *(✅ Đã chốt 10/12/2026 — [open-questions §N](../../open-questions/README.md) KN-1, KN-6; thay "yêu cầu trả hàng" và trạng thái đơn `Return Requested`)*. Khiếu nại sau nhận là **hồ sơ khiếu nại** (§4.10, §5.9), gắn **một shipment đã giao** của đơn, **SKU** và **danh sách thùng (LPN)** bị lỗi — chỉ thùng khách đã nhận (shipment `Delivered`, hoặc thùng `RECEIVED` của shipment `Delivered with Exceptions` — BR-40). Một đơn có **nhiều hồ sơ**, xử lý song song. **Đơn không đổi trạng thái** khi có hồ sơ; **bỏ trạng thái đơn `Return Requested`** (dữ liệu cũ giữ). Khách gửi trên cổng (trang đơn, lối từ chat); **Sale gửi thay** (khách báo qua chat, điện thoại) — hồ sơ ghi "làm hộ". Hệ thống báo **Sale phụ trách khách** (quy tắc chung) và **Quản lý kinh doanh**. **Sale tự quyết mọi hồ sơ** — không ngưỡng giá trị, không cần Quản lý kinh doanh duyệt, không có hạn xử lý; mọi Sale làm được, làm cho khách không do mình phụ trách thì ghi "làm hộ" (BR-32). Từ chối kèm **lý do** gửi khách (⚠️ [open-questions KN-13](../../open-questions/README.md)). Mọi bước của hồ sơ hiện trên **thẻ "Khiếu nại"** trong chat ([16](../16-sales-chat/README.md) BR-25) và trên trang đơn (§5.2). Đơn **không tự hoàn tất** khi còn hồ sơ chưa đóng (BR-20).
- **BR-45:** **Phạm vi & thời hạn khiếu nại** *(✅ Đã chốt 10/12/2026 — [open-questions §N](../../open-questions/README.md) KN-2, KN-3)*. Chỉ khiếu nại lỗi **bên trong thùng khách đã nhận**, loại lỗi bắt buộc: `PRINT_DEFECT` (in sai so với **mẫu in khách đã duyệt** — màu lệch rõ, lem, mờ, lệch vị trí), `PRODUCTION_DEFECT` (rò, bong keo, biến dạng, mùi lạ), `SHORT_COUNT` (thiếu cái trong thùng còn niêm phong), `MIXED_SKU` (lẫn SKU / nhãn sai bên trong thùng), `CONCEALED_DAMAGE` (hư bên trong mà thùng ngoài nguyên vẹn — lỗi đóng gói). **Không nhận**: nội dung giống bản khách đã duyệt (kể cả lỗi chính tả trong file của khách), đổi ý, hư / thiếu **bên ngoài** mà biên bản giao nhận không ghi bảo lưu (GN-2 — [09](../../warehouse/09-shipping/README.md) BR-45), hư do khách bảo quản / sử dụng sai. Thùng bị từ chối / thiếu lúc giao đi BR-41 / BR-43, không đi khiếu nại. **Một thời hạn khiếu nại** in trên hợp đồng ([14](../14-cart-and-order/README.md) BR-51), mặc định **7 ngày** từ ngày giao của shipment (BR-20, ⚠️ KN-12); quá hạn hệ thống **chặn** gửi hồ sơ (khách và Sale); đơn `Completed` / `Closed` không mở được hồ sơ mới (BR-19).
- **BR-46:** **Chứng cứ khiếu nại** *(✅ Đã chốt 10/12/2026 — [open-questions §N](../../open-questions/README.md) KN-5)*. Hồ sơ bắt buộc: **thùng lỗi** (chọn từ các thùng khách đã nhận của shipment, hoặc quét / nhập mã LPN), **loại lỗi** (BR-45), **số cái lỗi ước tính** (chỉ là thông tin), **1–10 ảnh / video** (ảnh nhãn thùng và ảnh lỗi). **Chỉ thẩm định qua ảnh / video** — không yêu cầu gửi mẫu, không cử người tới tận nơi. Sale được **yêu cầu bổ sung** ảnh / video (`Info Requested`); hồ sơ đã gửi trong hạn thì thời gian bổ sung **không tính** vào hạn khiếu nại.
- **BR-47:** **Hướng giải quyết, thu hồi, theo thùng** *(✅ Đã chốt 10/12/2026 — [open-questions §N](../../open-questions/README.md) KN-4, KN-7 … KN-11)*. **Không có ngưỡng lỗi** chấp nhận: mọi lỗi trong phạm vi được giải quyết theo số thùng lỗi. Khi chấp nhận, Sale chọn một trong **hai hướng** — bỏ "giảm giá, khách giữ hàng" và "đổi hàng": (1) **in bù / giao bù** số thùng chấp nhận — còn tồn của SKU tại kho xuất thì giao theo luồng thường, thiếu thì **Đơn sản xuất bù** tham chiếu hồ sơ (§4.13 bước 54b); đi **kèm đợt sau** nếu đơn còn đợt chưa release, không thì **shipment giao bù riêng** (khác BR-41 — khiếu nại cho phép chuyến riêng); mặc định khi khách đòi hàng; hoá đơn không đổi (⚠️ KN-17); (2) **bớt** — không giao bù, số thùng chấp nhận trừ khỏi phần đã giao của đơn; tiền hoàn hoặc trừ đơn sau, thùng đã có hoá đơn thì hoá đơn điều chỉnh giảm do bên bán lập (NĐ 254/2026 + TT 91/2026 — [21](../21-e-invoice/README.md)); chi tiết tiền ở đợt 4 (⚠️ [open-questions KN-17, KN-18](../../open-questions/README.md)). Sale gửi **đề xuất** (hướng + số thùng) trên thẻ "Khiếu nại"; **chỉ khách** bấm **Đồng ý / Không đồng ý**, lựa chọn là bằng chứng; không đồng ý → Sale đề xuất lại. **Luôn thu hồi** thùng lỗi trước khi giải quyết: khách đồng ý → hệ thống cấp **mã RMA**; **khách tự gửi** thùng lỗi về **kho xuất của đơn**; kho nhập **phiếu Hàng hoàn** tham chiếu hồ sơ / RMA, chỉ thùng trong hồ sơ, vào `QUARANTINE` (BR-18); **Quản lý kho kiểm từng thùng** — lỗi thật ghi giảm có duyệt ([20](../../warehouse/20-inventory-control/README.md) §4.3), không thấy lỗi gỡ cách ly (tồn SKU của chính khách). **Giải quyết chỉ sau khi hàng về**, cho **số thùng đã về và được Quản lý kho xác nhận lỗi**; thùng không lỗi → Sale từ chối phần đó kèm lý do. **Luôn tính theo nguyên thùng** — hồ sơ, thu hồi, in bù và bớt đều theo thùng, kể cả thiếu cái trong thùng hay thùng đã dùng một phần (trả cả phần còn lại); số cái lỗi chỉ là thông tin. **Không truy xuất / khoá lô** từ khiếu nại — chỉ xử lý đúng các thùng trong hồ sơ. **Đòi đơn vị sản xuất** hoàn toàn ngoài hệ thống. Chi phí gửi trả: ⚠️ [open-questions KN-14](../../open-questions/README.md); khách không gửi / gửi thiếu: ⚠️ [open-questions KN-15](../../open-questions/README.md).

### Edge case

| Tình huống | Hướng xử lý |
|------------|-------------|
| Người phụ trách khách nghỉ phép, đơn cần chọn kho / treo gấp | Người thay làm; không có người thay thì Sale khác hoặc Manager làm hộ — ghi "làm hộ", người phụ trách được báo (BR-32) *(✅ 2026-11-28)* |
| Khách được chuyển cho Sale khác khi đơn đang chạy | Cảnh báo trễ, yêu cầu huỷ, hồ sơ khiếu nại về sau đi tới người phụ trách mới; doanh số đơn đã ký vẫn thuộc Sale phụ trách lúc lập ([14](../14-cart-and-order/README.md) BR-26) |
| Đơn `Confirmed` thiếu thành phẩm | Giữ phần có sẵn tại kho xuất (nguyên thùng); Điều phối sản xuất lập và gửi Đơn sản xuất cho phần thiếu → `Awaiting Stock`; Sale báo khách ngày giao mới nếu trễ hợp đồng |
| SKU riêng còn hàng dư từ đơn trước / hàng trả **tại kho xuất** | Giữ các thùng đó cho đơn trước; Đơn sản xuất chỉ cho phần còn thiếu |
| Hàng dư của SKU nằm ở **kho khác** kho xuất | Không dùng cho đơn này (không chuyển kho); *(✅ 2026-12-06, D149)* hệ thống vẫn chọn kho của báo giá — Sale xem gợi ý theo kho trên form báo giá khi chọn kho dự kiến xuất; sau khi `Confirmed`, Sale chỉ đổi được kho khi đơn chưa có hàng giữ và chưa gửi Đơn sản xuất |
| Kho dự kiến xuất của báo giá ngừng hoạt động trước khi đơn `Confirmed`, hoặc báo giá không có kho *(✅ 2026-12-06)* | Hệ thống không chọn; đơn vẫn `Confirmed`; Sale phụ trách được báo và chọn kho xuất tay (§4.2 bước 2, BR-22) |
| Kho xuất được chọn không đủ chỗ cho hàng sắp về | Hệ thống cảnh báo (không chặn); Sale chọn kho khác (khi còn đổi được) hoặc Điều phối sản xuất vẫn lập; hàng về mà kho đầy thì nhận vào `OVERFLOW` |
| Cần đổi kho xuất sau khi đã giữ hàng / Đơn sản xuất đã gửi | Không đổi được (✅ đã chốt 2026-11-05, §4.2); đơn giao từ kho xuất đã chọn |
| Sale đổi kho xuất (còn được đổi) khi Quản lý kho của kho cũ đã ước tính tải *(✅ 2026-11-29)* | Ước tính cũ hết hiệu lực; màn đơn ghi "ước tính cũ theo kho X, cần ước tính lại"; Quản lý kho của kho mới ước tính lại nếu cần (BR-35) |
| Sale chọn kho khác kho gợi ý trong khi kho gợi ý đang có hàng của khách | Hệ thống hỏi xác nhận, vì các thùng đó không dùng cho đơn này (§4.2 bước 2) |
| Kho được chọn có thể không đủ chỗ cho phần phải sản xuất | Hộp chọn kho cảnh báo "Kho có thể không đủ chỗ — hỏi Điều phối sản xuất trước khi chọn"; không chặn (BR-25) |
| Quản lý kho của kho khác mở đơn để ước tính tải | Không làm được — chỉ Quản lý kho của kho xuất (BR-35) |
| Số thùng của đơn đổi sau khi đã ước tính (giao một phần, đổi SKU, giảm thùng thiếu) | Ước tính cũ không còn đúng; màn hiện người và thời điểm ước tính, Quản lý kho bấm ước tính lại — bản mới thay bản cũ ([09](../../warehouse/09-shipping/README.md) §4.0) |
| Đơn vị sản xuất rút lui sau khi đã gửi | Điều phối sản xuất **huỷ** Đơn sản xuất kèm lý do (bước 13) và lập Đơn sản xuất mới cho đơn vị sản xuất khác; không quay về `Draft` (BR-23, ✅ Chốt lại 2026-11-20) |
| Người lập Đơn sản xuất tự gửi | Được — không có bước duyệt; Sales Manager được báo và xem lại sau (BR-23, ✅ Chốt lại 2026-11-20) |
| Đơn vị sản xuất không xác nhận nhưng đã giao hàng (không cần duyệt mẫu) | Kho nhập theo Đơn sản xuất; hệ thống chuyển `In Production` trước rồi ghi nhận |
| Đơn sản xuất cần duyệt mẫu mà hàng đã về khi mẫu chưa duyệt | Không nhập theo đơn đó; Điều phối sản xuất liên hệ đơn vị sản xuất, Sale liên hệ khách để chốt mẫu trước |
| Khách yêu cầu in lại nhiều lần | Mỗi lần mở vòng mới; vượt số lần in mẫu miễn phí của hợp đồng (không tính vòng `PRINT_DEFECT`) → cảnh báo Điều phối sản xuất và Sale, không chặn; phí phát sinh xử lý bằng phụ lục ngoài hệ thống (phạm vi sau) |
| Mẫu in bị lỗi do đơn vị sản xuất | Điều phối sản xuất ghi lý do `PRINT_DEFECT`, mở vòng mới; vòng này không tính vào số lần miễn phí |
| Khách duyệt một số SKU, gửi lại SKU khác trong cùng vòng *(✅ 2026-12-03)* | SKU đã duyệt giữ nguyên; vòng đóng khi mọi SKU đã có câu trả lời, kết quả chung "yêu cầu in lại"; Điều phối sản xuất mở vòng mới chỉ gồm các SKU bị gửi lại; Đơn sản xuất sang `In Production` khi SKU cuối cùng được duyệt (BR-24) |
| Vòng chưa có ảnh / video của một SKU *(✅ 2026-12-03)* | Khách chưa trả lời được SKU đó, vòng chưa đóng; Điều phối sản xuất tải thêm ảnh / video gắn SKU đó, khách được báo lại (BR-24) |
| Khách không trả lời vòng mẫu *(✅ 2026-12-03)* | Đơn sản xuất ở lại `Sample Pending`, hiện ở nhóm "Chờ khách" của hàng đợi việc mẫu kèm số ngày chờ; quá N ngày (mặc định 2) hệ thống tự nhắc khách, tối đa một lần mỗi ngày cho mỗi vòng (§4.3 bước 9a) |
| Khách muốn sửa thiết kế khi đang duyệt mẫu | Khách tự tạo bản sửa trên app, gửi duyệt ([12](../12-product-design/README.md)); duyệt xong sinh SKU mới; Sale đổi SKU dòng đơn (bước 25); Điều phối sản xuất huỷ Đơn sản xuất `Sample Pending`, lập Đơn sản xuất mới (cờ duyệt mẫu mặc định bật) |
| SKU đặt lại (đã từng sản xuất) | Cờ duyệt mẫu in mặc định tắt; Điều phối sản xuất vẫn bật được nếu cần |
| Đơn vị sản xuất giao về sai kho (không phải kho nhận) | Kho đó không nhập theo Đơn sản xuất này; đơn vị sản xuất giao lại đúng kho nhận |
| Đơn vị sản xuất giao thùng có số cái khác số chuẩn | Kho không nhận thùng đó, trả lại đơn vị sản xuất ([03](../../warehouse/03-receipt/README.md)); phần tương ứng của Đơn sản xuất vẫn mở, đơn tiếp tục chờ hàng |
| Đơn vị sản xuất giao thiếu và không giao nốt | Điều phối sản xuất đóng thiếu Đơn sản xuất (`Closed`), lập Đơn sản xuất mới cho phần còn thiếu; hoặc Sale cho giao phần đã có (nếu được giao một phần) rồi đóng phần còn lại |
| Đơn vị sản xuất trễ so với ngày cần hàng | Hệ thống báo `AT_RISK` (ngày dự kiến muộn) hoặc `PRODUCTION_LATE` (đã qua ngày cần hàng) (BR-30); Điều phối sản xuất cập nhật ngày dự kiến; Sale báo khách qua chat, dời cửa sổ giao với mã `SELLER_DELAY` nếu khách đồng ý (BR-28) |
| Đợt giao sắp tới còn thiếu mà chưa lập Đơn sản xuất | Cảnh báo `PO_NEEDED` khi còn ≤ thời gian sản xuất chuẩn tới ngày cần hàng mặc định của đợt (hạn giao − N ngày — D140) (BR-30); Điều phối sản xuất lập Đơn sản xuất cho đợt đó |
| Hàng của đợt sau xong sớm, khách chưa muốn nhận | Giữ tại kho (bin hoặc `STAGING`); bàn giao không bị chặn và không cảnh báo theo ngày bắt đầu cửa sổ giao (BR-29) |
| Khách đồng ý nhận đợt giao sớm hơn cửa sổ | Sale dời cửa sổ giao, mã `CUSTOMER_REQUEST`, đính bằng chứng khách đồng ý (BR-28); bàn giao không phụ thuộc ngày bắt đầu cửa sổ giao |
| Khách xin lùi một đợt giao | Sale dời cửa sổ giao (`CUSTOMER_REQUEST`), giữ thứ tự với các đợt sau (dời cả đợt sau nếu cần); hàng đã có giữ tại kho |
| Khách xin dời đợt giao đã bàn giao một phần | Không dời được (BR-28); phần còn lại của đợt đi theo giao một phần nếu được cho phép |
| Đợt giao quá ngày kết thúc cửa sổ mà chưa bàn giao | Cảnh báo `DELIVERY_LATE` cho Sale, Sales Manager, Quản lý kho; Sale xử lý với khách (dời cửa sổ giao `SELLER_DELAY` kèm bằng chứng, phạt chậm giao nếu có xử lý ngoài hệ thống) |
| Khách muốn đổi số thùng giữa các đợt sau khi ký | Không sửa trong hệ thống (phụ lục — phạm vi sau); chỉ dời cửa sổ giao |
| Đóng phần còn lại khi còn nhiều đợt chưa giao | Mọi đợt chưa giao xong → Đã đóng (§5.5); đợt thanh toán gắn các đợt đó được giảm trước ([15](../15-payment/README.md) §4.6) |
| Hàng nhập theo Đơn sản xuất phát hiện lỗi sau khi nhận | Quản lý kho cách ly khu `QUARANTINE`, ghi giảm `DAMAGED` có duyệt ([20](../../warehouse/20-inventory-control/README.md) §4.8); hệ thống báo Điều phối sản xuất → lập **Đơn sản xuất bù** cho phần đơn còn thiếu (§4.13, BR-31); thoả thuận chi phí / đổi trả với đơn vị sản xuất ngoài hệ thống; Sale báo khách nếu lịch giao bị ảnh hưởng |
| Thùng lỗi là hàng dư (không đơn nào đang cần) hoặc đơn bán đã huỷ / đóng phần còn lại | Chỉ ghi giảm; không lập Đơn sản xuất bù (BR-31) |
| Hàng của Đơn sản xuất bù lại bị lỗi | Ghi giảm thùng lỗi; Điều phối sản xuất lập Đơn sản xuất bù mới, tham chiếu Đơn sản xuất bù vừa lỗi làm Đơn sản xuất gốc |
| Khách huỷ khi Đơn sản xuất chưa in hàng loạt (kể cả đang duyệt mẫu) | Huỷ Đơn sản xuất, nhả giữ hàng, **hoàn toàn bộ** (kể cả dòng phí khuôn / bản in — ✅ đã chốt 2026-11-05, §4.8) |
| Khách huỷ khi đơn vị sản xuất đã in hàng loạt | Sale từ chối, hoặc duyệt có phí; hàng làm xong nhập về xử lý theo BR-07 |
| Đơn đủ hàng nhưng đợt `BEFORE_DELIVERY` chưa trả | Lấy hàng về `STAGING` chờ, hoặc kiểm thùng & dán nhãn rồi chờ; bàn giao bị chặn tới khi đợt `Paid` |
| Khách xin đổi địa chỉ sau khi ký, chưa xe đầu tiên chở hàng của đơn bàn giao *(✅ 2026-11-29; mốc cập nhật 02/12/2026 tối)* | Sale lập phụ lục đổi địa chỉ (phụ phí có thể 0), đính bằng chứng khách đồng ý → địa chỉ đổi; phụ phí > 0 cộng thuế GTGT thu riêng, lên hoá đơn gốc đầu tiên của đơn; hợp đồng giữ nguyên (§4.7 bước 25a, BR-34); **nhãn đã in thì hệ thống tự phát nhãn +1, kho in lại** |
| Sale lập phụ lục đổi địa chỉ nhưng chưa có bằng chứng khách đồng ý | Địa chỉ không đổi (BR-34); Sale xin khách xác nhận trong chat hoặc bằng văn bản |
| Khách xin đổi địa chỉ khi xe đầu tiên chở hàng của đơn đã bàn giao, đơn chưa `Shipped` | Không đổi được ([08](../../warehouse/08-packing/README.md) BR-04, BR-34); Sale trao đổi với khách |
| Khách đổi địa chỉ khi đơn đã `Shipped` | Không đổi trên xe đang đi (BR-34). Giao không được tại địa chỉ cũ → tài xế ghi `Delivery Failed` (`WRONG_ADDRESS`), mở ca giao thất bại; Sale ghi nhóm lỗi và có thể **giao lại tới địa chỉ mới** qua phụ lục đổi địa chỉ (§4.15 bước 64 — *✅ 10/12/2026, GT-6*) |
| Giao thất bại, xe chờ và **giao lại tại chỗ** thành công *(✅ 10/12/2026 — GT-3)* | Tài xế ghi lần giao mới trên cùng shipment (chuyến chưa `Completed`); ca **tự đóng**, cờ của đợt gỡ, không phí; lịch sử giữ mọi lần giao (§4.15 bước 63) |
| Giao lại tại chỗ thất bại lần nữa | Ca vẫn mở; hạn trả lời **không reset** — tính từ lần thất bại đầu (GT-4); Quản lý kho quyết với tài xế chờ tiếp hay chở về (ngoài app) |
| Xe **chở hàng về kho** sau giao thất bại | Kho nhập phiếu Hàng hoàn vào `QUARANTINE` → shipment `Returned`; Quản lý kho gỡ cách ly hoặc ghi giảm (thùng hư tham chiếu sự cố vận chuyển); phiếu chỉ nhập hàng, không động tiền; ca vẫn chờ Sale (§4.15 bước 63 — GT-8) |
| Sale muốn ghi giao lại (1 / 2 / 3) khi hàng chưa về kho | Không được: giao lại chỉ sau khi hàng hoàn đã nhập kho (shipment `Returned`); trong lúc đó Sale chỉ chấm dứt được, khi do khách (§4.15 bước 64) |
| Quá hạn khách trả lời (N ngày từ ngày giao thất bại lần đầu) *(✅ 10/12/2026 — GT-4)* | Hệ thống nhắc Sale; không tự chấm dứt, không tự nhắn khách. Do khách → Sale ghi **giữ hàng chờ khách nhận** (đợt thanh toán của đợt đến hạn) hoặc **chấm dứt** căn cứ thông báo (công ty gửi thông báo ngoài hệ thống); do bên bán → Sale giao lại (§4.15 bước 66) |
| Sale muốn chấm dứt theo **thông báo** khi chưa quá hạn | Không được: trước hạn chỉ chấm dứt theo **thoả thuận** với khách (§4.15 bước 64) |
| Nhóm lỗi do bên bán (xe hỏng, tới lệch lịch hẹn, sai hàng) | Chỉ giao lại riêng / kèm đợt sau / tới địa chỉ mới; phí = 0; không có giữ hàng chờ khách, không có chấm dứt (§4.15 bước 64) |
| Khách vắng / từ chối dù đã hẹn, rồi hẹn lại | Sale ghi **do khách**, giao lại riêng hoặc kèm đợt sau với **lịch hẹn mới**; nhập phí giao thất bại theo điều khoản (0 nếu không thu) — **đến hạn ngay khi ghi quyết định** (§4.15 bước 65) |
| Hợp đồng ký trước khi có điều khoản giao thất bại | Vẫn theo luồng ca; phí giao thất bại phải bằng 0, muốn thu thì lập phụ lục ký ngoài hệ thống (§4.15 bước 65) |
| Khách muốn hàng giao lại đi cùng đợt sau | Được khi đợt sau **chưa release**, cùng kho xuất, cùng địa chỉ — không bắt cùng một xe; hàng giao lại release cùng đợt sau, vẫn tính cho đợt của nó, mỗi đợt giữ đợt thanh toán và hoá đơn riêng (GT-6) |
| Đợt sau đã release trước khi Sale ghi giao kèm | Không kèm đợt đó được; kèm đợt kế tiếp (nếu còn) hoặc giao lại riêng |
| Giao thất bại ở **đợt cuối** (không còn đợt sau) | Không có giao kèm đợt sau; giao lại riêng / tới địa chỉ mới, hoặc — khi do khách — giữ hàng chờ khách / chấm dứt |
| Đơn có hai shipment giao thất bại | Mỗi shipment một ca, quyết riêng; cờ của một đợt gỡ khi mọi ca của đợt đã đóng (§4.15 bước 67) |
| Shipment giao lại thất bại lần nữa | Ca quay về "Chờ Sale quyết định"; hạn không reset; phí đã đến hạn của lần trước giữ nguyên; Sale ghi nhóm lỗi và quyết định mới (§4.15 bước 67) |
| Sale quyết giao lại rồi khách đổi ý trước khi release | Sale rút quyết định → ca về chờ; khoản phí đã ghi Sale giảm được (về 0 nếu không thu); hàng giữ vượt nhu cầu được nhả (§4.15 bước 67) |
| Sale quyết giao lại rồi khách (lỗi do khách) muốn huỷ trước khi shipment giao lại bàn giao | Sale chấm dứt — kể cả khi đã lấy hàng (hàng chưa rời kho được cất lại) (§5.7) |
| Giữ hàng chờ khách nhận mà khách không hẹn lại | Ca ở "Chờ khách hẹn lại", không hạn; đợt thanh toán đã đến hạn theo dõi công nợ ([15](../15-payment/README.md)); đợt sau vẫn không release; Sale chấm dứt khi có căn cứ (§4.15 bước 64) |
| Shipment giao lại thiếu hàng (thùng hoàn về bị ghi giảm) | Không giao lại một phần; chờ tồn của SKU đủ — thùng ghi giảm thuộc lô Đơn sản xuất thì Điều phối sản xuất được báo để lập Đơn sản xuất bù (§4.13); do khách mà không đủ được thì Sale chấm dứt (§4.15 bước 67) |
| Khách báo huỷ khi xe đang chở hàng về (lỗi do khách) | Sale chấm dứt ngay, căn cứ thoả thuận; khi về, phiếu Hàng hoàn chỉ nhập hàng, thùng thành tồn tự do của SKU riêng của khách |
| Khách (lỗi do khách) muốn huỷ sau khi hàng về kho | Sale ghi **chấm dứt**: đóng toàn bộ phần chưa giao; phí huỷ theo điều khoản huỷ (0 được, có bên chịu phí) trừ vào tiền đã trả, thừa hoàn, thiếu thành khoản phí huỷ; đợt đã giao giữ nguyên ([15](../15-payment/README.md) §4.6 bước 19a) |
| Sale chấm dứt khi đơn đã có đợt bàn giao / đã giao | Đợt đó vẫn là đã giao, thùng không cất lại tồn; chỉ việc mà hàng chưa rời kho bị huỷ (§4.15 bước 64) |
| Khách từ chối thùng **ngoài tiêu chí** (ví dụ thùng móp vỏ mà ly còn tốt) | Tài xế ghi `CUSTOMER_OTHER`; ⚠️ ca giao thất bại do khách cho riêng số thùng đó; các thùng khác của shipment tính đã nhận (§4.15 bước 61 — [open-questions GT-15](../../open-questions/README.md)) |
| Giao có ngoại lệ, số thùng thiếu do bên bán **≤ ngưỡng** *(✅ 10/12/2026 — GT-14)* | Bắt buộc bớt; thẻ "Giao thiếu N thùng" chỉ báo, bớt chọn sẵn; Sale Thực hiện (§4.16 bước 70) |
| Thiếu trên ngưỡng, khách không chọn trong hạn | Quá hạn (N ngày từ ngày giao) → bớt chọn sẵn; Sale Thực hiện (§4.16 bước 72 — GT-11) |
| Thiếu trên ngưỡng mà **không còn đợt sau** (đợt cuối, hoặc các đợt sau đã release) | Chỉ còn bớt; Sale giải thích theo hợp đồng (GT-12) |
| Khách nhất quyết đòi giao bù khi không còn đợt sau | ⚠️ Sale xử lý ngoài luồng (phụ lục / đơn mới); hệ thống không hỗ trợ chuyến giao bù riêng ([open-questions GT-20](../../open-questions/README.md)) |
| Đợt sau đã release trước khi khách chọn giao bù, hoặc trước khi Sale thực hiện | Hướng giao bù chuyển sang đợt kế tiếp nếu còn (khách được báo), không còn thì chỉ còn bớt; hạn chọn không đổi (§4.16 bước 72) |
| Khách đã trả trước tiền phần bớt | ⚠️ Giữ làm khoản trừ cho đơn sau hoặc hoàn — chốt ở đợt 4 ([open-questions GT-21](../../open-questions/README.md)) |
| Giao bù mà tồn của SKU tại kho xuất không đủ | Điều phối sản xuất lập Đơn sản xuất bù (§4.13 bước 54a); hàng chưa về kịp lúc đợt sau release thì giao bù đi kèm đợt kế tiếp (nếu còn), như dòng trên |
| Shipment giao bù giao thất bại, hoặc lại giao thiếu | Như shipment thường: ca giao thất bại (§4.15) hoặc thẻ "Giao thiếu N thùng" mới (§4.16) |
| Quản lý kho sửa kết quả giao khi thẻ "Giao thiếu N thùng" chưa thực hiện | Số thùng thiếu đổi → thẻ cũ `Superseded`, thẻ mới (hạn vẫn tính từ ngày giao); hết thiếu → `Expired` (§5.8) |
| Đơn / ca đã xử lý theo luật cũ trước 10/12/2026 (tất toán `LOST` / `DAMAGED`, treo `DELIVERY_FAILED`, đơn `Returned` / đã hoàn tiền theo luật 2026-11-19) | Giữ nguyên — không mở lại ca, không tính lại tiền |
| Tài xế ghi sai kết quả giao (ví dụ ghi giao thành công nhưng khách chưa nhận) | Quản lý kho sửa kết quả giao, bắt buộc lý do và file (BR-27); đơn `Delivered` quay về `Shipped` khi có shipment bị sửa thành chưa giao đủ |
| Tài xế không dùng được app (mất sóng, hỏng máy) | ⚠️ Quản lý kho nhập thay kết quả từ biên bản giấy / ảnh tài xế gửi, ghi rõ "nhập thay" ([open-questions GT-16](../../open-questions/README.md)); thiếu mốc hành trình thì trang đơn chỉ hiện mã chuyến, biển số, tên tài xế |
| Đơn đi nhiều xe (giao một phần, hoặc một đợt chia nhiều xe) | Trang đơn hiện riêng từng chuyến: mã chuyến, biển số, tên tài xế, mốc hành trình; kết quả giao ghi theo từng shipment |
| Short pick → chỉ giao được một phần | Theo [07](../../warehouse/07-picking/README.md); không phân bổ lại được thì khách chọn hướng trên thẻ "Đơn thiếu N thùng" (§4.14); nếu phần còn lại không giao nữa → **đóng phần còn lại** (§4.8) |
| Khách gửi yêu cầu huỷ rồi đơn kịp được bàn giao xe đầu tiên chở hàng của đơn | Yêu cầu tự `Expired`; sau khi nhận hàng, khách chỉ khiếu nại được lỗi trong phạm vi (§4.10, BR-45) — không trả vì đổi ý. Đơn chỉ `Packed` (chưa bàn giao) thì vẫn huỷ được |
| Giao `Delivered` nhưng khách khiếu nại không nhận | CSKH xác minh theo biên bản giao nhận (POD) và với tài xế; Quản lý kho sửa kết quả giao nếu sai (BR-27); không đi hồ sơ khiếu nại — hồ sơ chỉ cho lỗi bên trong thùng đã nhận (BR-45) |
| Thùng khiếu nại gửi về không đúng / không nguyên vẹn *(✅ 10/12/2026 — KN-8)* | Phiếu Hàng hoàn chỉ nhận thùng trong hồ sơ ([03](../../warehouse/03-receipt/README.md) BR-14); thùng nhận vào `QUARANTINE`, Quản lý kho ghi kết quả kiểm từng thùng; Sale chỉ giải quyết thùng được xác nhận lỗi trong phạm vi, phần còn lại từ chối kèm lý do (BR-47) |
| Trùng đơn | Huỷ một đơn với lý do `DUPLICATE_ORDER` + hoàn tiền nếu đã thu |
| Nghi gian lận sau khi đã ship | Không thu hồi giữa đường; đánh dấu rủi ro; phối hợp [Payment](../15-payment/README.md) & Quản lý kho |
| Đơn đã giao nhưng khách chưa trả đợt `AFTER_DELIVERY` | Đơn `Delivered`, chưa tự hoàn tất; theo dõi công nợ ([15](../15-payment/README.md)); quá hạn → đơn mới có đợt trả sau bị treo tín dụng khi ký |
| Khách bấm chọn hướng trên thẻ "Đơn thiếu N thùng" rồi đổi ý | Chưa thực hiện: khách nhắn Sale, Sale gửi thẻ mới cho cùng đợt, thẻ cũ `Superseded` (§4.14 bước 60). Đã thực hiện: theo thao tác đã chạy (đơn đã đóng phần còn lại thì không mở lại). Khách muốn huỷ đơn → gửi yêu cầu huỷ theo §4.8 *(✅ 2026-11-29)* |
| Trong lúc thẻ thiếu thùng còn mở, Quản lý kho phân bổ lại được (tìm thấy thùng, hàng trả / hàng sản xuất nhập về kho xuất) | Đơn tự gỡ treo `INVENTORY`; thẻ → `Expired`, khách thấy "Không cần chọn nữa — đơn đã đủ hàng" (§4.14 bước 60) |
| Đơn bị huỷ (yêu cầu huỷ được duyệt) hoặc treo được gỡ bằng tay trong lúc thẻ còn mở | Thẻ → `Expired`; lựa chọn (nếu có) giữ lại trong lịch sử |
| Sau khi gửi thẻ, thiếu thêm thùng của cùng đợt | Sale gửi thẻ mới với số thùng thiếu mới (thẻ cũ `Superseded`); khách chọn lại |
| Thiếu phát hiện ở trạm kiểm thùng khi đơn đã có thùng dán nhãn | Ba hướng như thường *(✅ Chốt lại 2026-11-29: thẻ không còn hướng huỷ đơn ở mọi trường hợp; đơn có thùng dán nhãn nhưng chưa bàn giao vẫn huỷ được theo BR-12, mốc cập nhật 02/12/2026 tối)* |
| Đơn đã được cho phép giao một phần từ trước | Hướng **giao một phần rồi đóng phần còn lại** vẫn hiện; khi thực hiện không phải bật lại |
| Đơn nhiều đợt, khách chọn **giao một phần rồi đóng phần còn lại** | Đóng phần còn lại đóng **mọi đợt chưa giao** (§4.8 bước 33, §5.5); thẻ ghi rõ trước khi khách chọn. Khách chỉ muốn bỏ số thùng thiếu của đợt này → hướng **giảm số thùng** (D45) |
| Khách nhắn "chờ sản xuất" bằng chữ, không bấm thẻ | Sale nhắc khách bấm trên thẻ; Sale không chọn thay ([16](../16-sales-chat/README.md) BR-15). Cần xử lý ngay thì Sale làm không qua thẻ, ghi căn cứ vào ghi chú (§4.14 bước 59) |
| Khách nhận thẻ thiếu thùng nhưng muốn huỷ đơn *(✅ 2026-11-29)* | Thẻ không có hướng huỷ. Khách gửi **yêu cầu huỷ** (trên cổng hoặc qua chat), Sale duyệt theo §4.8 — có phí thì chọn **bên chịu phí** (D50); đơn huỷ thì thẻ → `Expired` (§4.14 bước 60) |
| Khách không trả lời thẻ | Thẻ không tự hết hạn; Sale nhắc trong chat; quá cửa sổ giao thì `DELIVERY_LATE`; Sale có thể xử lý không qua thẻ kèm ghi chú, thẻ → `Expired` (§4.14 bước 59 — D47) |
| Khách chọn **chờ sản xuất**, ngày giao dự kiến trên thẻ sau cửa sổ giao | Sale thực hiện và xác nhận dời cửa sổ giao tới ngày đó, `SELLER_DELAY`, bằng chứng = thẻ (§4.14 bước 58, BR-28 — D48). Sau đó Đơn sản xuất báo ngày muộn hơn → dời tiếp cần bằng chứng như BR-28 |
| Khách thiếu thùng muốn **huỷ đơn** khi đã có Đơn sản xuất `In Production`, lỗi thiếu do bên bán | *(✅ Chốt lại 2026-11-29: không còn chọn trên thẻ — khách gửi yêu cầu huỷ, Sale duyệt theo §4.8)* Sale nhập phí và chọn **bên chịu phí**: Công ty → khách được hoàn như không phí, phí ghi là chi phí công ty cho Kế toán (§4.8 bước 30 — D46, D50) |
| Khách chọn **giảm số thùng** mà đã trả trước nhiều hơn số còn phải thu | Phần vượt thành số tiền phải hoàn ([15](../15-payment/README.md) §4.6 bước 19) — D45 |
| Sale thực hiện nhưng thao tác bị từ chối (đơn vừa đổi trạng thái) | Không đổi gì; thẻ giữ `Answered`, Sale thấy lý do và xử lý lại |
| *(✅ 10/12/2026 — §4.10, KN-1 … KN-20)* Khiếu nại trên đơn còn **đợt sau chưa giao** | Hồ sơ gắn shipment đã giao; đơn và các đợt sau chạy bình thường (đơn không đổi trạng thái). In bù đi **kèm đợt sau** chưa release; bớt trừ khỏi phần đã giao (BR-47) |
| Khách gửi hồ sơ **sau thời hạn khiếu nại** của shipment | Hệ thống chặn, cả khách lẫn Sale gửi thay; Sale giải thích theo điều khoản khiếu nại của hợp đồng ([14](../14-cart-and-order/README.md) BR-51; BR-45) |
| Hồ sơ gửi **đúng ngày hết hạn**, cùng đêm đơn tới mốc tự hoàn tất | ⚠️ Hồ sơ gửi trước mốc hết hạn được nhận; đơn chưa tự hoàn tất, chờ hồ sơ đóng (BR-19, BR-20 — [open-questions KN-20](../../open-questions/README.md)) |
| Khách muốn khiếu nại đơn đã `Completed` / `Closed` | Không mở được hồ sơ mới (BR-19) |
| Khách **rút** hồ sơ | Được khi hồ sơ ở `Submitted` / `Info Requested` / `Proposed` / `Awaiting Return` → `Withdrawn`, không giải quyết gì; kho đã nhận hàng (`Received`) thì không rút (§5.9) |
| Khách **không đồng ý** đề xuất | Hồ sơ về `Submitted`; Sale đề xuất lại, cần thì hỏi Quản lý kinh doanh bằng câu hỏi nội bộ ([16](../16-sales-chat/README.md)) (§4.10 bước 40) |
| Khách gửi về **ít thùng hơn** hồ sơ, hoặc không gửi | ⚠️ Chỉ giải quyết các thùng đã về và được Quản lý kho xác nhận lỗi; chưa gửi gì thì hồ sơ ở `Awaiting Return`, không hạn, Sale nhắc khách ([open-questions KN-15](../../open-questions/README.md)) |
| Quản lý kho **không thấy lỗi** ở một số / mọi thùng gửi về | Thùng đó gỡ cách ly — tồn SKU riêng của chính khách tại kho xuất; Sale từ chối phần đó kèm lý do; hồ sơ `Resolved` (kể cả khi mọi thùng bị từ chối); ⚠️ khách chịu chi phí gửi các thùng đó ([open-questions KN-14](../../open-questions/README.md)) |
| Khiếu nại thùng của **shipment giao bù / giao lại** | ⚠️ Như mọi shipment — thời hạn tính từ ngày giao của chính shipment đó ([open-questions KN-19](../../open-questions/README.md)) |
| Khiếu nại thùng **ngoài phạm vi** — thùng không thuộc shipment, chưa nhận, bị từ chối / thiếu lúc giao | Không chọn / quét được vào hồ sơ (BR-44, BR-46); thùng bị từ chối / thiếu đã ghi trên biên bản đi thẻ "Giao thiếu N thùng" (§4.16) hoặc ca giao thất bại (§4.15) |
| Lỗi **ngoài phạm vi** — đổi ý, nội dung giống bản đã duyệt, hư / thiếu bên ngoài không bảo lưu, bảo quản / sử dụng sai | Sale từ chối kèm lý do (BR-45; ⚠️ KN-13) |
| **Sale gửi thay** khách (khách báo qua điện thoại / chat) | Được; hồ sơ ghi "làm hộ"; vẫn đủ chứng cứ (BR-46) và trong thời hạn; khách vẫn tự bấm Đồng ý / Không đồng ý đề xuất trên thẻ (BR-44, BR-47) |
| Thùng thiếu vài cái, hoặc khách đã dùng một phần thùng | Vẫn tính **nguyên thùng**: thu hồi cả phần còn lại của thùng, in bù / bớt cả thùng (BR-47 — KN-9) |
| In bù mà tồn của SKU tại kho xuất không đủ | Điều phối sản xuất lập Đơn sản xuất bù tham chiếu hồ sơ (§4.13 bước 54b); hàng về thì giao kèm đợt sau hoặc shipment giao bù riêng |
| Lỗi có thể nằm ở thùng khác cùng lô mà khách chưa khiếu nại | Không truy xuất / khoá lô từ khiếu nại; chỉ xử lý thùng trong hồ sơ (BR-47 — KN-10) |
| Đơn có nhiều hồ sơ khiếu nại cùng lúc | Xử lý song song, độc lập; đơn chưa tự hoàn tất tới khi mọi hồ sơ đóng (BR-44) |

---

## 7. Liên kết với các module khác

| Module | Quan hệ |
|--------|---------|
| [14 · Quote, Order & Contract](../14-cart-and-order/README.md) | Nguồn đơn và hợp đồng; đơn `Confirmed` khi hợp đồng ký và đủ đợt `ON_SIGNING`; dòng phí khuôn / bản in và **số lần in mẫu miễn phí** của hợp đồng dùng cho duyệt mẫu in; **lịch giao** (đợt giao, cửa sổ giao) điều khiển giữ hàng, Đơn sản xuất (ngày cần hàng = ngày bắt đầu cửa sổ giao) và xuất kho theo đợt; dời cửa sổ giao không đổi bản hợp đồng đã ký; *(✅ 10/12/2026)* **điều khoản giao thất bại** (14 BR-37) là căn cứ phí giao thất bại và hạn khách trả lời; **điều khoản giao nhận** (14 BR-50) ghi tiêu chí từ chối thùng, **ngưỡng thiếu nhỏ**, hạn chọn hướng và mặc định bớt, hạn trả lời giao thất bại, hai hướng giữ hàng chờ khách / chấm dứt (§4.15, §4.16); điều khoản huỷ là căn cứ phí huỷ khi chấm dứt; **phụ lục đổi địa chỉ giao** (14 BR-35) dùng cho giao lại tới địa chỉ mới; *(✅ 10/12/2026 — KN-3)* **điều khoản khiếu nại** (14 BR-51): thời hạn khiếu nại (một mức, mặc định 7 ngày từ ngày giao của lần giao), phạm vi / loại trừ, chứng cứ ảnh / video, giải quyết theo thùng, nghĩa vụ gửi trả thùng lỗi về kho xuất, hai hướng in bù / bớt (§4.10, BR-20, BR-45 … BR-47) |
| [15 · Payment](../15-payment/README.md) | Trạng thái các đợt; đợt `BEFORE_DELIVERY` chặn bàn giao (theo đợt giao gắn kèm, nếu có); đợt `AFTER_DELIVERY` gắn đợt giao đến hạn khi đợt đó giao xong; duyệt tín dụng; treo vì thanh toán; tiền hoàn và phí huỷ; *(✅ 10/12/2026)* khoản **phí giao thất bại** đến hạn khi Sale ghi quyết định (15 BR-35); đợt `AFTER_DELIVERY` khi **giao có ngoại lệ** tách theo giá trị — giao bù / bớt — và khi **giữ hàng chờ khách** đến hạn từ ngày quyết định (15 BR-34); tiền khi Sale **chấm dứt** ca (§4.6 bước 19a); đợt chưa trả trong lúc ca chờ vẫn vào dư nợ (§4.15, §4.16); *(✅ 10/12/2026)* khiếu nại **bớt** → hoàn tiền hoặc trừ đơn sau, chi tiết ở đợt 4 (⚠️ KN-17); `Refunded` / `Partially Refunded` tạm giữ (⚠️ KN-18) (§4.10) |
| [20 · Inventory Control](../../warehouse/20-inventory-control/README.md) | Kiểm tồn & giữ hàng tại kho xuất theo số thùng (chọn đủ N thùng, FIFO) khi `Confirmed`; phân bổ thùng (LPN) khi release; nhả giữ khi huỷ; khu `QUARANTINE`, gỡ cách ly / ghi giảm có duyệt; ghi giảm `DAMAGED` thùng của Đơn sản xuất → **Đơn sản xuất bù** (§4.13); *(✅ 10/12/2026 — GT-8)* hàng giao thất bại / thùng bị từ chối xe chở về vào `QUARANTINE`, ghi giảm thùng hư tham chiếu sự cố vận chuyển; thùng gỡ cách ly giữ cho ca giao thất bại đang mở; *(✅ 10/12/2026 — KN-8, KN-10)* thùng khiếu nại khách gửi về vào `QUARANTINE`, Quản lý kho kiểm từng thùng — lỗi thật ghi giảm có duyệt (§4.3, lý do `DAMAGED` / lỗi sản xuất) tham chiếu **hồ sơ khiếu nại**, không thấy lỗi thì gỡ cách ly; không truy xuất / khoá lô từ khiếu nại |
| [03 · Receipt](../../warehouse/03-receipt/README.md) | Nhập kho thành phẩm theo Đơn sản xuất tại kho nhận (LPN; thùng lệch số chuẩn không nhận); **phiếu nhập Hàng hoàn** cho **thùng khiếu nại** khách tự gửi về (tham chiếu **hồ sơ khiếu nại / mã RMA**, chỉ nhận thùng trong hồ sơ — 03 BR-14, *✅ 10/12/2026, KN-8*) và hàng xe chở về sau giao thất bại / thùng bị từ chối, vào `QUARANTINE` — hàng giao thất bại: chỉ nhập hàng, không động tiền, shipment → `Returned` (§4.15, *✅ 10/12/2026*) |
| [05 · Putaway](../../warehouse/05-putaway/README.md) | Thùng nhập theo Đơn sản xuất được giữ cho đơn liên quan khi cất xong; hàng hoàn gỡ cách ly cất về bin (hàng giao thất bại: giữ cho ca — giao lại hoặc giữ hàng chờ khách — trong lúc ca còn mở, §4.15, *✅ 10/12/2026*) |
| [06 · Warehouse Map & Slotting](../../warehouse/06-warehouse-map-slotting/README.md) | **Bảng sức chứa kho** (còn trống dự kiến — gồm phần sắp về của Đơn sản xuất) dùng khi chọn kho xuất / lập Đơn sản xuất (với Sale chỉ còn cảnh báo trong hộp chọn kho — *✅ 2026-11-29*); khu `STAGING`, `DISPATCH`, `QUARANTINE`, `OVERFLOW` |
| [01 · Product Creation](../../warehouse/01-product-creation/README.md) | Quy cách thùng (số cái / thùng, thể tích thùng) để lập dòng Đơn sản xuất và tính thể tích |
| [12 · Design Management](../12-product-design/README.md) | Design snapshot và **file mô tả thiết kế** (chốt khi bản thiết kế được duyệt) đính kèm Đơn sản xuất; khách tự tạo bản sửa khi cần sửa thiết kế (kể cả lúc duyệt mẫu) → bản sửa được duyệt sinh SKU mới |
| [13 · Catalog](../13-catalog/README.md) | Trang **"Mẫu in chờ duyệt"** trong mẫu thiết kế của tôi — các vòng mẫu của khách, vòng chờ trả lời xếp trước, nhóm theo SKU — để khách Duyệt / Yêu cầu in lại **từng SKU** (*✅ 2026-12-03*); đơn cũ để khách mở chat "đặt lại" (trang đơn và theo dõi giao hàng của khách thuộc module này — §5.2) |
| [07 Picking](../../warehouse/07-picking/README.md) / [08 Kiểm thùng & Dán nhãn giao hàng](../../warehouse/08-packing/README.md) / [09 Giao hàng (Shipping)](../../warehouse/09-shipping/README.md) | Quản lý kho release lệnh xuất nguyên thùng **theo đợt giao** (về khu chờ xuất hoặc khu xuất hàng); 09 không dùng ngày bắt đầu cửa sổ giao làm điều kiện bàn giao; đẩy cập nhật fulfillment về; `Packed` (đã kiểm đủ thùng & dán nhãn) **không** khoá huỷ / địa chỉ giao — mốc là xe đầu tiên chở hàng của đơn bàn giao (BR-12); thiếu thùng không phân bổ lại được (07 §4.4 bước 11, 08 §4.2 bước 4) → thẻ "Đơn thiếu N thùng" (§4.14), hướng chờ sản xuất huỷ dòng lấy hàng thiếu và cho phân bổ bổ sung vào cùng task khi hàng về; mọi đơn giao nguyên chuyến bằng **xe và tài xế của công ty**; *(✅ 10/12/2026)* 09 cung cấp **mã chuyến, biển số, tên tài xế** (09 BR-24, BR-48, BR-49), bàn giao chỉ khi đã phân xe và tài xế (09 BR-23), **mốc hành trình** tài xế bấm (09 BR-51), **kết quả giao từng thùng** tài xế ghi trên app — Quản lý kho sửa / nhập thay (09 BR-50), **lịch hẹn nhận hàng** cho mọi lần giao và giao lại (09 BR-43), **giao có ngoại lệ** (09 BR-46) theo **tiêu chí từ chối thùng** (09 BR-52), **sự cố vận chuyển** (09 BR-53), **giao lại tại chỗ / chở về** (09 BR-54), chuyến `Completed` khi về kho (09 BR-55); shipment giao lại và **shipment giao bù** đi lại release → lấy hàng → kiểm thùng → xếp xe (§4.15, §4.16); Quản lý kho của kho xuất **ước tính tải** cho đơn / đợt giao ở 09 §4.0, hết hiệu lực khi đổi kho xuất (BR-35, *✅ 2026-11-29*) |
| [16 · Sales Chat](../16-sales-chat/README.md) | Kênh tiếp nhận yêu cầu huỷ và hồ sơ khiếu nại (lối từ hội thoại về đơn), báo trễ và thoả thuận **dời cửa sổ giao** (tin nhắn khách đồng ý dùng làm bằng chứng); **thẻ hành động duyệt mẫu in** (hệ thống tự đăng, nhóm theo SKU, khách trả lời từng SKU — *✅ 2026-12-03*); **thẻ "Đơn thiếu N thùng"** — khách chọn hướng xử lý thiếu thùng, lựa chọn là bằng chứng (§4.14); *(✅ 2026-12-03)* thẻ **yêu cầu huỷ đơn**, ~~**yêu cầu trả hàng**~~ *(thay 10/12/2026 bằng thẻ "Khiếu nại")*, **giao không thành công** (*10/12/2026:* cập nhật theo ca giao thất bại mới — §4.15) và ⚠️ **tiến độ in** — chỉ đọc, hệ thống cập nhật tại chỗ ([16](../16-sales-chat/README.md) §4.5, §4.6 bước 15); *(✅ 10/12/2026)* **thẻ "Giao thiếu N thùng"** — khách chọn giao bù / bớt, Sale Thực hiện (§4.16, §5.8); *(✅ 10/12/2026 — KN-7)* **thẻ "Khiếu nại"** (16 BR-25) — cập nhật theo vòng đời hồ sơ (§5.9), khách bấm **Đồng ý / Không đồng ý** đề xuất của Sale; Sale hỏi Quản lý kinh doanh bằng câu hỏi nội bộ khi cần (§4.10) |
| [18 · Customer Information](../18-customer-information/README.md) | Lịch sử đơn gắn hồ sơ khách; **Sale phụ trách khách** nhận thông báo của đơn và được báo khi người khác làm hộ việc vận hành (BR-32) |
| [21 · E-invoice](../21-e-invoice/README.md) | Hoá đơn theo từng lần giao thành công hiển thị trên trang đơn của khách (§5.2); *(✅ 10/12/2026 — KN-7)* khiếu nại **bớt** thùng đã có hoá đơn → nháp **hoá đơn điều chỉnh giảm** do bên bán lập (NĐ 254/2026 + TT 91/2026); **in bù** không đổi hoá đơn — hàng thay thế miễn phí (⚠️ KN-17, [open-questions G13](../../open-questions/README.md)) (§4.10); *(✅ 10/12/2026)* hoá đơn theo **số thùng khách nhận** (21 BR-01), nên **bớt** thùng thiếu không cần hoá đơn điều chỉnh (§4.16); phí giao thất bại tạm theo 21 BR-16 — dòng phí trên hoá đơn của shipment giao lại, không có thì hoá đơn hàng kế tiếp, rồi hoá đơn phần phí còn lại, đúng một lần (⚠️ GT-17, chốt ở đợt 4) (§4.15) |
| [00 · System Overview](../../00-system-overview/README.md) | Order Management điều hành luồng Fulfillment; vai trò Sale, Điều phối sản xuất, Sales Manager, Quản lý kho; thông báo hồ sơ khiếu nại mới cho Sale phụ trách khách và Quản lý kinh doanh (§4.10 — *✅ 10/12/2026*) |
