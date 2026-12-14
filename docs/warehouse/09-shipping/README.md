# 09 — Giao hàng (Shipping)

> ✅ **Đã chốt 10/12/2026 (chủ dự án — đội xe riêng & giao thất bại, đợt 1b và 2 làm lại giao / giao lại / trả hàng; [open-questions §M](../../open-questions/README.md) XR-0 … XR-6, GT-1 … GT-14):**
> 1. **Chỉ xe và tài xế của công ty** (XR-0, XR-1): không thuê ngoài, không còn khái niệm bên vận chuyển, đặt xe, giá đặt xe, đối soát cước. Thêm **danh mục xe** (`Vehicle`) và **hồ sơ tài xế** (role `DRIVER`, dùng app di động) theo kho (BR-48); danh mục loại xe bỏ giá thuê và số chiếc sẵn có.
> 2. **Phân xe & tài xế thay đặt xe** (XR-2): chuyến `Planned` → **`Assigned`** (Đã phân xe) → `Dispatched` → **`Completed`** (Đã về kho); chặn trùng xe / tài xế (BR-49); bỏ mã vận đơn — chỉ còn **một mã chuyến** sinh khi chốt kế hoạch (BR-24); bàn giao chỉ khi chuyến đã phân xe và tài xế (BR-23).
> 3. **Tài xế ghi trên app** (XR-3, XR-4): mốc hành trình rời kho / tới nơi / về kho (BR-51), kết quả giao từng shipment và từng thùng kèm POD, ảnh (BR-50); Quản lý kho xem lại, sửa, nhập thay (⚠️ GT-16). Thay GN-7.
> 4. **Tiêu chí từ chối thùng** (GT-10, BR-52) và **sự cố vận chuyển** (XR-5, BR-53); lý do giao thất bại bỏ `LOST`, `DAMAGED`; bỏ luật "tất toán ngay" (GT-2).
> 5. **Giao thất bại** (GT-3; *✅ 11/12/2026 — bỏ giao lại tại chỗ*): ~~xe chờ giao lại 1–2 ngày hoặc chở về kho xuất — Quản lý kho quyết với tài xế ngoài app; giao lại tại chỗ là lần giao mới trên cùng shipment khi chuyến chưa `Completed`~~ — mỗi shipment chỉ ghi kết quả **một lần** trên chuyến; khách chưa nhận được thì tài xế **tự xử lý ngoài app** (gọi khách, tự chờ) rồi mới ghi kết quả (BR-54); ghi `Delivery Failed` thì hàng theo xe về kho xuất, nhập phiếu Hàng hoàn → shipment `Returned`; giao lại chỉ bằng **shipment mới** qua ca giao thất bại. Ca giao thất bại, cờ "Giao thất bại — chờ xử lý" (không treo đơn) và thẻ "Giao thiếu N thùng" thuộc [17](../../ecommerce/17-order-management/README.md) (BR-43, BR-42, BR-41).
> 6. **Không tính chi phí chuyến xe** (XR-6); bỏ phí vận chuyển và gợi ý giá ở báo giá làm ở đợt riêng (⚠️ GT-23).

## 1. Mục đích (Purpose)

Giao các **shipment** đã [kiểm thùng & dán nhãn giao hàng](../08-packing/README.md) tới khách bằng **xe và tài xế của công ty** *(✅ 10/12/2026 — XR-0)*, theo hình thức **giao nguyên chuyến (Full Truckload – FTL)**: mỗi xe là một chuyến. Mọi đơn đều đi qua **kế hoạch xếp hàng 3D (Load Planning)** để biết cần loại xe nào, bao nhiêu chiếc, mỗi kiện đặt ở đâu; mỗi xe là một **chuyến bàn giao (Load)** có **mã chuyến** do hệ thống sinh khi chốt kế hoạch. Dispatch Staff / Quản lý kho **phân xe & tài xế** cho chuyến, bàn giao bằng **in bộ chứng từ** rồi **xác nhận bàn giao** (không quét — *✅ 04/12/2026*). Trên đường và tại điểm giao, **tài xế** bấm **mốc hành trình** và ghi **kết quả giao** trên **app di động**; **Quản lý kho** xem lại, sửa khi sai *(✅ 10/12/2026 — XR-3, XR-4)*.

**Kiện (package)** trong module này là **thùng thành phẩm LPN** do đơn vị sản xuất đóng sẵn ([08](../08-packing/README.md) BR-02): mỗi thùng có **mã nhãn vận chuyển** riêng (`<mã đơn>-C<n>-V<v>`, [08](../08-packing/README.md) BR-13) *(✅ Đã chốt 02/12/2026 — LC-MA)*; mã LPN chỉ in chữ nhỏ trên nhãn; từ 04/12/2026 xếp xe và bàn giao **không quét**, chỉ có **Thử quét** (không ghi gì); kích thước, khối lượng, cờ cho phép xoay lấy từ **quy cách thùng** của SKU ([01](../01-product-creation/README.md)). Kho không đóng lại hàng.

**Xe và tài xế thuộc công ty, khai báo theo kho** *(✅ 10/12/2026 — XR-1)*: Quản lý kho khai báo **xe** (biển số, loại xe, trạng thái) và **hồ sơ tài xế** của kho mình (BR-48). Hệ thống **không tích hợp bên ngoài**: không gọi API, không nhận webhook, không theo dõi GPS; mốc hành trình và kết quả giao do tài xế ghi trên app (Quản lý kho nhập thay khi tài xế không dùng được app — ⚠️ GT-16). Từ lúc bàn giao tới lúc khách ký biên bản giao nhận, hàng do tài xế của công ty giữ và rủi ro thuộc bên bán (BR-44).

**Lịch sử quyết định (tóm tắt)** — chi tiết trong lịch sử git và [open-questions](../../open-questions/README.md):

- *2026-11-05, 2026-11-06* — chỉ còn **giao nguyên chuyến** (bỏ gửi kiện qua hãng) ([open-questions](../../open-questions/README.md) E1, E4, E24–E26). Cấu hình kết nối hãng, webhook, đặt xe qua API: *bỏ 02/12/2026*.
- *✅ Chốt lại 2026-11-29* — **ước tính tải theo đơn** do **Quản lý kho của kho xuất** làm, cho **cả đơn** hoặc **từng đợt giao**; Sale **không** ước tính, ước tính thử hay xem ước tính — Sale vẫn **chọn kho xuất** ở [17](../../ecommerce/17-order-management/README.md). Sale đổi kho xuất thì ước tính hiện hành **hết hiệu lực** (§4.0, BR-30). Báo giá có ô ước tính vận chuyển nội bộ dùng chung **lõi xếp xe** của module này, không tạo ước tính tải hay kế hoạch xe ([14](../../ecommerce/14-cart-and-order/README.md) BR-34).
- *✅ 2026-12-01 (D58)* — ca giao thất bại, treo đơn `DELIVERY_FAILED`, phân biệt "lỗi do hãng": *thay bởi GT-1, GT-2, GT-3, GT-9 (10/12/2026)* — xem §4.3 và [17](../../ecommerce/17-order-management/README.md) BR-42, BR-43.
- *✅ 2026-12-01 (D59–D63)* — **công tắc ghép đơn trên xe** (giữ — BR-34); ngân sách chuyến, duyệt vượt ngân sách, báo cáo lãi lỗ vận chuyển: *bỏ 02/12/2026*; giá theo chuyến: *bỏ 10/12/2026 — XR-6*.
- *Quyết định 02/12/2026* — không tích hợp bên ngoài (giữ); kết quả giao và mốc hành trình do Quản lý kho ghi tay: *thay bởi XR-3, XR-4 (10/12/2026) — tài xế ghi trên app*.
- *✅ 04/12/2026 ([open-questions §J](../../open-questions/README.md))* — **in thay quét** (giữ): **Thử quét** không ghi gì; bỏ "Bắt đầu xếp xe"; **bộ chứng từ bàn giao** (02-VT từng đơn, biên bản bàn giao, biên bản giao nhận từng shipment, sơ đồ xếp — BR-37, BR-38), biên bản bàn giao có Excel (BR-39); bỏ huỷ có kiểm soát, quét dỡ, "chờ dỡ", thay bằng **"Gỡ lô khỏi xe"** (BR-40); kế hoạch khoá từ khi xe đầu tiên bàn giao ([08](../08-packing/README.md) BR-04).
- *✅ 11/12/2026 ([open-questions §M](../../open-questions/README.md) GT-3)* — **bỏ giao lại tại chỗ khỏi app**: mỗi shipment ghi kết quả một lần trên chuyến (`Delivered` / `Delivered with Exceptions` / `Delivery Failed`); khách chưa nhận được thì tài xế tự xử lý ngoài app (gọi khách, tự chờ) rồi mới ghi; `Delivery Failed` → hàng theo xe về kho, giao lại chỉ bằng shipment mới qua ca giao thất bại ([17](../../ecommerce/17-order-management/README.md) BR-43). `DeliveryAttempt` → `DeliveryRecord` (một dòng mỗi shipment); bỏ `attempt_no` (BR-54).
- *✅ 11/12/2026 ([open-questions §L](../../open-questions/README.md) GN-5, [§M](../../open-questions/README.md) GT-1)* — **bỏ lịch hẹn nhận hàng khỏi hệ thống** (lịch hẹn do người làm ngoài hệ thống; BR-43 bỏ, phân xe không còn điều kiện lịch hẹn) và **bỏ lý do giao thất bại `LATE`** (tới trễ mà khách không nhận → `OTHER` kèm ghi chú; Sale ghi nhóm lỗi).
- *✅ 11/12/2026 ([open-questions §M](../../open-questions/README.md) GT-15, GT-18 … GT-20, GT-27, GT-28)* — **bỏ từ chối thùng ngoài tiêu chí** (`CUSTOMER_OTHER`): tài xế chỉ ghi thùng bị từ chối theo tiêu chí (lỗi do bên bán); khách muốn trả thùng ngoài tiêu chí thì nhận rồi khiếu nại, hoặc không nhận cả shipment (`Delivery Failed`, lý do `REFUSED`); không còn ca giao thất bại cho một phần shipment (§4.3 bước 2, 4; BR-52). Ngưỡng thiếu nhỏ của thẻ "Giao thiếu N thùng" là ô **"Dung sai số lượng (%)"** của hợp đồng (BR-47); thẻ luôn có hướng **giao bù riêng** ([17](../../ecommerce/17-order-management/README.md) BR-41).
- *✅ 11/12/2026 ([open-questions §M](../../open-questions/README.md) XR-7)* — **mỗi xe một shipment**: khi **chốt kế hoạch xếp xe**, shipment có thùng xếp trên nhiều xe được **tách** — phần thùng trên mỗi xe khác thành shipment mới (cùng đơn, cùng đợt giao, cùng kho, `Ready to Dispatch`, mã mới; không in lại nhãn) (§4.2 bước 5, BR-56). Bỏ mô hình "một shipment trên nhiều xe, `Handed Over` ở xe cuối cùng chở nó" cho kế hoạch chốt từ ngày áp dụng; chuyến cũ đã đi theo mô hình đó giữ nguyên, chỉ đọc. Hệ quả: nhiều mã shipment hơn, mỗi lần xe giao một hoá đơn nháp ([21](../../ecommerce/21-e-invoice/README.md) BR-01), khách ký một biên bản giao nhận cho mỗi shipment trên mỗi xe.
- *✅ 04/12/2026 ([open-questions §K](../../open-questions/README.md), NC-1 … NC-13)* — bỏ danh mục hãng (giữ); form ghi nhận đặt xe, mã vận đơn hệ thống sinh: *thay bởi XR-2 (10/12/2026)* — định dạng mã vận đơn nay dùng cho **mã chuyến** (§4.4); biên bản bàn giao tên **"BIÊN BẢN BÀN GIAO VẬN CHUYỂN"**, ô ký **Kho** và **Tài xế** (giữ); 02-VT bộ phận = "Xe <biển số>" (giữ).

> ✅ **Đã chốt 10/12/2026 (chủ dự án — giao nhận tại điểm giao, đợt 1 làm lại giao / giao lại / trả hàng theo nghiệp vụ B2B thực tế; [open-questions §L](../../open-questions/README.md), GN-1 … GN-7; lời văn cập nhật theo XR-0 cùng ngày):**
> 1. **Chuyển rủi ro tại địa chỉ giao** (GN-1): công ty giao bằng xe của mình tới địa chỉ giao (Luật Thương mại 2005 Điều 57), nên rủi ro mất mát, hư hỏng của hàng **chuyển sang khách khi người nhận của khách ký biên bản giao nhận tại địa chỉ giao**. Hàng mất / hư trên đường là rủi ro của bên bán: bên bán vẫn nợ khách phần hàng đó (BR-44), trả bằng **giao bù hoặc bớt** qua thẻ "Giao thiếu N thùng" ([17](../../ecommerce/17-order-management/README.md) BR-41 — GN-8 → ✅ GT-11 … GT-14).
> 2. **Kiểm hàng khi nhận** (GN-2): người nhận **đếm số thùng theo biên bản và xem ngoại quan** (móp, ướt, rách, băng niêm phong), không mở thùng; thấy bất thường thì **ghi bảo lưu** lên biên bản giao nhận, có chữ ký tài xế. Không ghi gì thì coi là **đã nhận đủ số thùng, nguyên vẹn bên ngoài**. Lỗi bên trong thùng (in sai, lỗi sản xuất, thiếu cái) khiếu nại bằng hồ sơ khiếu nại trong thời hạn khiếu nại ([17](../../ecommerce/17-order-management/README.md) §4.10, BR-44 … BR-47 — *✅ 10/12/2026, đợt 3*) (BR-45). Tiêu chí từ chối thùng: BR-52 (GT-10).
> 3. **Đã giao, có ngoại lệ** (GN-3): kết quả giao thứ ba của shipment, bên cạnh `Delivered` và `Delivery Failed` — khách nhận phần lớn nhưng **từ chối** một số thùng (kèm lý do) hoặc **thiếu** thùng so với biên bản. Ghi **theo từng thùng**: nhận / từ chối / thiếu. Shipment tính **đã giao theo số thùng thực nhận**; thùng bị từ chối theo xe về kho xuất; hoá đơn theo số thực nhận. Khách từ chối **mọi** thùng thì vẫn là `Delivery Failed` (§4.3, BR-46).
> 4. ~~**Không dung sai số lượng với khách**~~ **Giao đúng số thùng** (GN-4): giao **đúng số thùng** của đợt giao trên hợp đồng; ~~hợp đồng không còn ô dung sai số lượng~~ *(✅ 11/12/2026 — thay phần "bỏ ô dung sai" của GN-4)*: hợp đồng **có ô "Dung sai số lượng (%)"** do Sale nhập, chỉ dùng làm **ngưỡng thiếu nhỏ** khi giao — thiếu do bên bán trong dung sai thì bớt; không phải được phép giao thiếu tuỳ ý. Lệch số lượng chỉ xử lý ở khâu đơn vị sản xuất giao vào kho ([03](../03-receipt/README.md) BR-02 — không nhận vượt); thiếu đi luồng "Đơn thiếu N thùng" ([17](../../ecommerce/17-order-management/README.md) §4.14) (BR-47).
> 5. ~~**Lịch hẹn nhận hàng bắt buộc trước khi phân xe** (GN-5; *10/12/2026 — XR-2: thay "trước khi đặt xe"*): **Quản lý kinh doanh** ghi lịch hẹn đã xác nhận với khách (ngày, khung giờ, người nhận xác nhận, kênh xác nhận); chuyến chỉ được phân xe & tài xế khi mọi shipment trên xe đã có lịch hẹn.~~ *(bỏ 11/12/2026 — lịch hẹn làm ngoài hệ thống)*: người của công ty và của khách hẹn ngày giờ nhận hàng **ngoài hệ thống** (gọi điện, Zalo…); hệ thống không ghi lịch hẹn, không chặn phân xe, không in lịch hẹn trên biên bản giao nhận, khách không xác nhận trên cổng (BR-43 bỏ). Đã hẹn mà khách vắng / từ chối thì vẫn là lỗi do khách — Sale ghi căn cứ trong ghi chú của ca giao thất bại (BR-31, [17](../../ecommerce/17-order-management/README.md) BR-43).
> 6. **Thời gian chờ, dỡ hàng tại nơi giao** (GN-6): **ngoài phạm vi** — hệ thống không quy định thời gian xe chờ dỡ hàng, không tính phí chờ.
> 7. ~~**Ghi nhận kết quả** (GN-7): Quản lý kho ghi tay kèm POD bắt buộc.~~ *(lỗi thời 10/12/2026 — XR-3)*: **tài xế ghi trên app tại chỗ** kèm POD, kết quả **từng thùng** và **nội dung bảo lưu**; Quản lý kho xem lại, sửa (BR-50). Khách không xác nhận nhận hàng trên cổng.

Đây là **bước cuối của luồng Fulfillment trong phạm vi kho**. Sau khi giao thành công, [Order Management](../../ecommerce/17-order-management/README.md) tự hoàn tất đơn.

**Ai giao, giao thế nào** *(Đã chốt 2026-11-04; cập nhật 10/12/2026 — XR-0 … XR-5, GT-3; 11/12/2026 — bỏ bước hẹn lịch nhận hàng, GN-5; bỏ giao lại tại chỗ)*:

| Bước | Ai làm | Làm thế nào |
|------|--------|-------------|
| Lập kế hoạch xếp xe | **Dispatch Staff** / Quản lý kho | Lập kế hoạch xếp hàng 3D từ các shipment ở khu xuất hàng, chốt kế hoạch; mỗi xe sinh một chuyến bàn giao có **mã chuyến** (§4.2, §4.4); *(✅ 11/12/2026 — XR-7)* **mỗi xe một shipment**: shipment xếp trên nhiều xe được tách khi chốt (BR-56); *(✅ 2026-12-01)* công tắc ghép đơn tắt thì một kế hoạch chỉ gồm hàng của một khách tới một địa chỉ (BR-34) |
| Phân xe & tài xế *(✅ 10/12/2026 — XR-2)* | **Dispatch Staff** / Quản lý kho | Chọn **xe** của kho (đúng loại của kế hoạch, `AVAILABLE`) và **tài xế** của kho (đang làm) cho chuyến `Planned` → chuyến `Assigned`; hệ thống chặn xe / tài xế đang ở chuyến khác chưa xong (BR-49) |
| Bàn giao tại kho | **Dispatch Staff** ↔ **tài xế** | **In bộ chứng từ bàn giao** (biên bản bàn giao in **mã vạch mã chuyến** — §4.2 bước 8), tick đủ chứng từ, **xác nhận bàn giao**; Kho và tài xế ký trên giấy, tài xế ký nhận hàng. **Bị chặn nếu chuyến chưa phân xe và tài xế** (BR-23) hoặc **đợt thanh toán `BEFORE_DELIVERY` của hợp đồng chưa thu** (BR-04) |
| Vận chuyển & giao cho khách | **Tài xế** (của công ty) | Chở tới địa chỉ giao trên đơn, giao cho người nhận của khách; không thu tiền của khách. Bấm **mốc hành trình** trên app: rời kho, tới nơi giao, về kho (§4.5, BR-51) |
| Nhận hàng *(✅ 10/12/2026 — GN-2, GT-10)* | **Người nhận của khách** ↔ tài xế | Đếm số thùng theo biên bản giao nhận, xem ngoại quan; từ chối thùng **theo tiêu chí** (BR-52); ghi **bảo lưu** (thùng thiếu, thùng móp vỏ, thùng từ chối kèm lý do) lên biên bản; ký biên bản — **rủi ro chuyển sang khách từ lúc ký** (BR-44, BR-45) |
| Ghi nhận kết quả *(✅ 10/12/2026 — XR-3, XR-5)* | **Tài xế** trên app; **Quản lý kho** (của kho xuất) xem lại | Tài xế ghi tại chỗ từng shipment: giao thành công / **đã giao, có ngoại lệ** (từng thùng) / giao thất bại (lý do, ảnh), kèm **POD** và nội dung bảo lưu (§4.3, BR-50); ghi **sự cố vận chuyển** khi mất / hư (BR-53). Quản lý kho sửa khi sai, **nhập thay** khi tài xế không dùng được app (⚠️ GT-16) |
| Sau giao thất bại *(✅ 10/12/2026 — GT-3; 11/12/2026 — bỏ giao lại tại chỗ)* | **Tài xế**; **Sale** | Ghi `Delivery Failed` là kết quả cuối của shipment trên chuyến: hàng **theo xe về kho xuất** (BR-54); không giao lại tại chỗ trên app. Sale xử lý **ca giao thất bại** và thẻ **"Giao thiếu N thùng"** ở [17](../../ecommerce/17-order-management/README.md) (BR-43, BR-41) |
| Về kho *(✅ 10/12/2026 — BR-55)* | **Tài xế**; **Quản lý kho** | Tài xế bấm **"Về kho"** khi mọi shipment trên chuyến đã có kết quả → chuyến `Completed`. Hàng mang về (thùng bị từ chối, shipment giao thất bại) nhập lại kho qua [03](../03-receipt/README.md) (phiếu loại **Hàng hoàn**) vào khu `QUARANTINE` |

Doanh nghiệp **chỉ dùng xe và tài xế của công ty**, không thuê ngoài *(✅ 10/12/2026 — XR-0)*. Khách thanh toán theo các **đợt của hợp đồng mua bán** bằng chuyển khoản ([15](../../ecommerce/15-payment/README.md)); không có thu hộ khi giao.

> ✅ Đã chốt 2026-11-05: **Module 09 không tính phí vận chuyển thu của khách**: phí này là **dòng phí vận chuyển** trên báo giá / đơn / hợp đồng mua bán (*chốt lại 2026-12-01:* tổng phụ phí theo thùng Sale đặt — [14](../../ecommerce/14-cart-and-order/README.md) BR-20), cộng vào tổng tiền và thu theo các đợt thanh toán ([14](../../ecommerce/14-cart-and-order/README.md) BR-20, [15](../../ecommerce/15-payment/README.md)). Ước tính tải và kế hoạch xếp xe ở đây không sinh ra phí cho khách. *(✅ 10/12/2026 — XR-6)* Module 09 cũng **không tính chi phí chuyến xe** (không giá thuê, không chi phí chuyến nội bộ).
>
> ⚠️ Giả định: chủ dự án đã chốt hướng **bỏ toàn bộ phí vận chuyển và gợi ý giá ở báo giá** (Sale tự nhập tổng tiền), nhưng làm ở **đợt riêng sau**; lượt này giữ nguyên hệ thống phí vận chuyển của [14](../../ecommerce/14-cart-and-order/README.md). Xem [open-questions GT-23](../../open-questions/README.md).

---

## 2. Actor liên quan

| Actor | Vai trò |
|-------|---------|
| **Nhân viên kho / Dispatch Staff** | Lập kế hoạch chuyến xe, xem / chỉnh tay 3D, xác nhận để lại kiện không xếp được, chốt kế hoạch. *(✅ 10/12/2026 — XR-2)* **Phân xe & tài xế** cho chuyến (BR-42, BR-49), **bỏ phân xe** (bắt buộc lý do). **In bộ chứng từ bàn giao**, tick chứng từ và **xác nhận bàn giao**, **Thử quét**, **gỡ lô khỏi xe** đã phân (BR-40). *(cập nhật 04/12/2026)* |
| **Quản lý kho (Warehouse Manager)** — của kho xuất | Tất cả việc của Dispatch Staff. Thêm: khai báo **danh mục loại xe**, *(✅ 10/12/2026 — XR-1)* **danh mục xe** và **hồ sơ tài xế** của kho mình (BR-48); **ước tính tải** cho đơn hoặc từng đợt giao của đơn có kho xuất là kho mình (kể cả ước tính thử từ file Excel — §4.0 bước 6; *✅ Chốt lại 2026-11-29: chỉ Quản lý kho, BR-30*); **bỏ xe khỏi kế hoạch** (quyền riêng, mặc định gán Quản lý kho và System Admin — BR-14); *(✅ 10/12/2026 — XR-3, XR-5, GT-3)* **xem lại và sửa kết quả giao** tài xế ghi (kèm lý do, 1–5 file), **nhập thay** kết quả / mốc khi tài xế không dùng được app (⚠️ GT-16); ghi **sự cố vận chuyển** (BR-53); quyết định hàng hoàn trong khu cách ly: gỡ cách ly hoặc ghi giảm có duyệt ([20](../20-inventory-control/README.md) §4.3, §4.8). |
| **Tài xế (Driver)** — role `DRIVER` *(✅ 10/12/2026 — XR-1, XR-3, XR-4)* | Nhân viên của công ty, thuộc một kho (BR-48); dùng **app di động** và **chỉ thấy chuyến được phân cho mình** — không thấy giá, đơn khác, tồn kho. Nhận hàng tại kho và ký biên bản bàn giao; bấm **mốc hành trình** rời kho / tới nơi giao / về kho (BR-51); tại điểm giao ghi **kết quả từng shipment**: chụp **POD**, ghi **từng thùng** nhận / từ chối (lý do theo tiêu chí + ảnh) / thiếu, nội dung bảo lưu, hoặc **giao thất bại** (lý do + ảnh) (BR-50, BR-52); ghi **sự cố vận chuyển** (BR-53). Khách chưa nhận được thì tự xử lý ngoài app (gọi khách, tự chờ) rồi mới ghi kết quả — mỗi shipment ghi một lần (BR-54, *11/12/2026*). Không thu tiền của khách. |
| **Hệ thống (Load Planner)** | Tính phương án xếp kiện lên xe / container: số xe từng loại, vị trí & hướng đặt từng kiện, % lấp đầy; dựng mô hình 3D. Ước tính tải và đối chiếu kế hoạch với ước tính. |
| **Kế toán (Accountant)** | Ghi nhận tiền khách chuyển khoản vào đợt `BEFORE_DELIVERY` của hợp đồng — điều kiện mở chặn bàn giao ([15](../../ecommerce/15-payment/README.md)) |
| **Quản trị hệ thống (System Admin)** *(✅ 2026-12-01)* | Bật / tắt **công tắc ghép đơn trên xe** (BR-34) |
| **Nhân viên Sale (Sales Staff)** | ~~Xem **ước tính tải** để tham khảo số xe dự kiến~~ *(✅ Chốt lại 2026-11-29: Sale không ước tính, không xem ước tính tải — BR-30; Sale chọn kho xuất ở [17](../../ecommerce/17-order-management/README.md))*; treo / gỡ treo đơn (ví dụ lý do `ADDRESS`); xử lý khiếu nại giao hàng (CSKH); *(✅ 10/12/2026 — GT-1, GT-6, GT-11)* xử lý **ca giao thất bại** — ghi **nhóm lỗi** (Do khách / Do bên bán) và quyết định ([17](../../ecommerce/17-order-management/README.md) BR-43) — và thẻ **"Giao thiếu N thùng"** ([17](../../ecommerce/17-order-management/README.md) BR-41); gửi khách POD khi khách xin qua chat ([16](../../ecommerce/16-sales-chat/README.md)) |
| ~~**Quản lý kinh doanh (Sales Manager)** *(✅ 10/12/2026 — GN-5)*~~ | ~~Ghi / sửa lịch hẹn nhận hàng đã xác nhận với khách cho từng shipment trước khi phân xe (BR-43)~~ *(bỏ 11/12/2026 — lịch hẹn làm ngoài hệ thống; Quản lý kinh doanh không còn việc trong module này)* |
| **Khách hàng** | Nhận hàng (hoặc từ chối nhận cả shipment, hoặc từ chối từng thùng theo tiêu chí — BR-52); khi nhận **đếm thùng, xem ngoại quan, ghi bảo lưu** lên biên bản giao nhận (BR-45). Xem trên trang đơn, theo từng xe, chỉ **mã chuyến, biển số, tên tài xế, mốc hành trình** và kết quả giao ([17](../../ecommerce/17-order-management/README.md) BR-27); không xem POD, ảnh, sự cố vận chuyển |

---

## 3. Input / Output

### Input

| Trường | Mô tả | Bắt buộc |
|--------|-------|----------|
| Shipment `Ready to Dispatch` | Sinh khi hoàn tất kiểm thùng ([08](../08-packing/README.md)); gồm các thùng LPN đã kiểm & dán nhãn giao (mã LPN, **mã nhãn vận chuyển bản mới nhất**, khối lượng, kích thước, cờ xoay theo quy cách thùng) | Có |
| Tình trạng đợt `BEFORE_DELIVERY` | Các đợt thanh toán mốc `BEFORE_DELIVERY` trong hợp đồng mua bán của đơn và trạng thái thu (`Paid` hay chưa) ([15](../../ecommerce/15-payment/README.md)) | Có (khi bàn giao) |
| **Danh mục xe & hồ sơ tài xế** *(✅ 10/12/2026 — XR-1)* | Xe của kho (biển số, loại xe, trạng thái `AVAILABLE` / `MAINTENANCE` / `INACTIVE`); tài xế của kho (role `DRIVER`, hạng bằng lái, điện thoại, Đang làm / Ngưng); Quản lý kho khai báo (BR-48) | Có (cấu hình) |
| **Loại xe của chuyến** *(✅ 04/12/2026)* | **Chỉ xem** trên form phân xe, lấy từ kế hoạch xếp xe của chuyến: **loại xe**, **kích thước thùng xe** (dài × rộng × cao, mm), **tải trọng**. Đổi chỉ bằng **"Đổi loại xe / chế độ"** trong kế hoạch (BR-41) | Có sẵn (không nhập) |
| **Xe & tài xế của chuyến** *(✅ 10/12/2026 — XR-2)* | Dispatch Staff / Quản lý kho chọn trên form phân xe: một **xe** (đúng loại của kế hoạch, `AVAILABLE`, cùng kho xuất) và một **tài xế** (`DRIVER` của kho, đang làm), không trùng chuyến khác chưa xong (BR-49); ghi chú tuỳ chọn. **Bỏ phân xe** bắt buộc lý do | Có (trước khi in bộ chứng từ / xác nhận bàn giao) |
| **Công tắc ghép đơn trên xe** *(✅ 2026-12-01)* | Cấu hình chung, System Admin bật / tắt, **mặc định tắt**; mỗi kế hoạch chụp giá trị lúc lập (BR-34) | Có (cấu hình) |
| Địa chỉ giao & người nhận | Từ đơn hàng | Có |
| Địa chỉ gửi & địa chỉ hoàn hàng | Địa chỉ kho xuất, cũng dùng làm địa chỉ hoàn hàng trên nhãn. ⚠️ Địa chỉ hoàn hàng riêng khai báo ở [06](../06-warehouse-map-slotting/README.md) chưa được dùng | Có |
| Thông tin bàn giao *(cập nhật 04/12/2026; 10/12/2026 — XR-2)* | **Mã chuyến**, xe (biển số) và tài xế đã phân; **bộ chứng từ đã in** và các chứng từ đã **tick** (§4.2 bước 8) | Có (khi bàn giao) |
| **Mốc hành trình** *(✅ 10/12/2026 — XR-4)* | **Tài xế bấm trên app**: rời kho (`DEPARTED`, theo chuyến), tới nơi giao (`ARRIVED`, theo shipment, một lần — *11/12/2026*), về kho (`RETURNED`, theo chuyến); thời điểm là lúc bấm (§4.5) | Không (`RETURNED`: có, để chuyến `Completed`) |
| **Biên bản giao nhận (Proof of Delivery – POD)** | Tài xế **chụp trên app** biên bản giao nhận đã ký (bản hệ thống in cho shipment — §4.2 bước 8). **1–5 file, ảnh hoặc PDF**, lưu cùng kết quả (§4.3 bước 3) *(✅ Chốt lại 2026-12-04 — thay giả định E16 "POD tuỳ chọn"; ✅ 10/12/2026 — XR-3: tài xế chụp)* | **Có** khi có thùng nhận (`Delivered`, `Delivered with Exceptions`, kể cả sửa tay) |
| **Kết quả nhận theo từng thùng & bảo lưu** *(✅ 10/12/2026 — GN-3, XR-3, GT-10)* | Tài xế ghi trên app theo biên bản đã ký: mỗi thùng **nhận / từ chối / thiếu**; thùng từ chối **bắt buộc lý do theo tiêu chí** và ảnh (BR-52); nội dung bảo lưu khách ghi | Có (khi ghi `Delivered with Exceptions`) |
| **Lý do & bằng chứng giao thất bại** *(✅ 10/12/2026 — XR-3)* | Tài xế chọn lý do (§4.3 bước 5), **1–5 ảnh bằng chứng** (bắt buộc), ghi chú (tuỳ chọn; bắt buộc với `OTHER`) | Có (khi ghi `Delivery Failed`) |
| **Sự cố vận chuyển** *(✅ 10/12/2026 — XR-5)* | Tài xế hoặc Quản lý kho ghi: thùng (LPN), loại `LOST` / `DAMAGED` / `OTHER`, nguyên nhân, ảnh (BR-53) | Có khi có thùng thiếu hoặc bị từ chối do hư |
| **File chứng cứ sửa kết quả giao** *(✅ Chốt lại 2026-12-04)* | **1–5 file, PDF hoặc ảnh**, Quản lý kho tải lên khi sửa kết quả giao (§4.3 bước 10), cả khi shipment đã có POD. Sửa thành `Delivered`: lưu làm **POD** của shipment, gắn với lần sửa đó; sửa thành `Delivery Failed`: lưu cùng **bản ghi sửa** | Có (khi sửa tay) |

**Input cho kế hoạch xếp hàng (Load Planning):**

| Trường | Mô tả | Bắt buộc |
|--------|-------|----------|
| **Danh sách kiện cần xếp** | Các shipment `Ready to Dispatch`, **nguyên shipment** (không lấy một phần), cùng một kho. Danh sách kiện trong **file Excel theo mẫu** chỉ dùng để **ước tính thử** ([§4.0](#40-ước-tính-tải-trước-khi-kiểm-thùng), bước 6), **không** dùng để tạo kế hoạch *(Quyết định 02/11/2026, LP2-9)*. | Có |
| **Danh mục loại xe (Vehicle Type)** | Mã, tên, loại (container / xe tải / bán tải), kích thước lòng thùng (mm), phần gia cố góc, kích thước cửa, tải trọng tối đa, trạng thái. Cài sẵn container **20DC, 40DC, 40HC, 45HC**. *(✅ 10/12/2026 — XR-1)* **Bỏ giá thuê và số chiếc sẵn có**: số xe sẵn có của một loại = số **xe** `AVAILABLE` của loại đó tại kho (BR-12). | Có (cấu hình) |
| **Chế độ chọn xe** | Một trong các chế độ ở [§4.2](#42-giao-nguyên-chuyến--lập-kế-hoạch-xếp-hàng-3d-load-planning) | Có (mặc định: *Một loại*) |
| Phân nhóm kiện chính / phụ | Chỉ dùng với chế độ *Ưu tiên + hàng chèn*; đánh dấu hàng chèn **theo từng dòng hàng của đơn** khi tạo kế hoạch (Dispatch Staff hoặc Quản lý kho), mặc định là hàng chính *(✅ Đã chốt 2026-11-19)* | Không |

### Output

| Kết quả | Dùng bởi |
|---------|----------|
| **Chuyến bàn giao (Load)** — một xe của kế hoạch; **mã chuyến**; danh sách shipment; xe (biển số) và tài xế đã phân; trạng thái (§5.2) | Dispatch Staff, Quản lý kho; tài xế (app — chỉ chuyến của mình) |
| **Biên bản bàn giao vận chuyển (Manifest)** *(cập nhật 04/12/2026; 10/12/2026 — XR-2)* — tiêu đề **"BIÊN BẢN BÀN GIAO VẬN CHUYỂN"**; danh sách kiện của chuyến **nhóm theo đơn**; **mã chuyến (in kèm mã vạch)**; biển số, tài xế; ô ký trên giấy **Kho** và **Tài xế**. Xuất **PDF** và **Excel** (BR-39) | Đối chiếu kho ↔ tài xế |
| **Phiếu xuất kho 02-VT** *(✅ 04/12/2026)* — mỗi đơn trên xe một phiếu, mẫu 02-VT theo Thông tư 99/2025/TT-BTC, cùng cách trình bày với phiếu 01-VT đã có của hệ thống (BR-38) | Tài xế (nhận hàng), kho; không hiện ở chứng từ giao hàng của đơn cho Sale |
| **Bộ chứng từ bàn giao** *(✅ 04/12/2026)* — một PDF: 02-VT từng đơn → biên bản bàn giao → biên bản giao nhận từng shipment → sơ đồ xếp; 1 bản mỗi tờ; ghi người in, lúc in (BR-37) | Dispatch Staff (in, tick, xác nhận bàn giao) |
| **Biên bản giao nhận (Delivery note)** *(✅ 2026-11-15)* — in theo **từng shipment** (PDF): mã shipment (kèm mã vạch và QR), mã đơn, số hợp đồng & đợt giao; kho xuất là **bên giao**; khách, địa chỉ giao, người nhận; xe (mã chuyến, biển số, tài xế); từng **SKU kèm tên sản phẩm** với số thùng, số cái, mã LPN; tổng cộng; *(✅ 10/12/2026 — GN-2, GN-3; không in lịch hẹn — 11/12/2026)* cột ghi tay **thực nhận / từ chối / thiếu** theo SKU, ô **bảo lưu** của bên nhận, và câu in sẵn "Không ghi bảo lưu là bên nhận đã nhận đủ số thùng, nguyên vẹn bên ngoài; rủi ro chuyển sang bên nhận từ khi ký"; ô ký **BÊN GIAO (KHO) / TÀI XẾ / BÊN NHẬN** (§4.2 bước 8). Bản đã ký được tài xế chụp làm **POD** | Dispatch Staff, Quản lý kho (in, đi theo hàng); tài xế; khách (bên nhận ký) |
| **Cập nhật trạng thái đơn** *(✅ 10/12/2026 — GT-9)*: `Shipped` → `Delivered`; shipment `Delivered with Exceptions` (đơn tính đã giao theo số thùng thực nhận, phần thiếu do bên bán xử lý qua thẻ "Giao thiếu N thùng" — [17](../../ecommerce/17-order-management/README.md) BR-40, BR-41); `Delivery Failed` (**đơn không treo**, đợt giao mang cờ "Giao thất bại — chờ xử lý" — [17](../../ecommerce/17-order-management/README.md) BR-42); `Returned` (hàng chở về đã nhập phiếu Hàng hoàn) | 17 Order Management, 15 Payment (mốc giao hàng của đợt `AFTER_DELIVERY` — [15](../../ecommerce/15-payment/README.md) BR-34), [21 E-invoice](../../ecommerce/21-e-invoice/README.md) (shipment `Delivered` / `Delivered with Exceptions` sinh hoá đơn nháp theo số thùng nhận; **ngày giao tài xế ghi** là ngày lập hoá đơn) |
| **Thông tin vận chuyển cho khách** *(✅ 10/12/2026 — XR-2, XR-4)* — theo từng xe: **mã chuyến, biển số, tên tài xế**, mốc "xe đã rời kho", "đã tới nơi" kèm thời điểm; kết quả giao của từng shipment ("giao thất bại" theo đợt) | 17 Order Management (trang đơn ở cổng khách), thông báo "đã bàn giao vận chuyển" |
| **Mốc hành trình** — `DEPARTED` / `RETURNED` theo chuyến, `ARRIVED` theo shipment (một lần — *11/12/2026*); thời điểm bấm, người bấm, cờ "nhập thay" (§4.5) | 17 Order Management, Quản lý kho |
| **Bản ghi giao & lịch sử sửa** *(✅ 10/12/2026 — GT-3; 11/12/2026 — thay "lịch sử lần giao")* — bản ghi giao của shipment (tài xế / nhập thay): kết quả, lý do, ảnh, POD, kết quả từng thùng, người ghi, "nhập thay"; kèm lịch sử sửa của Quản lý kho (§4.3 bước 10) | Quản lý kho, Sale (ca giao thất bại), 17 |
| **Giao thất bại & giao thiếu** *(✅ 10/12/2026)* — shipment `Delivery Failed` ~~(và thùng `CUSTOMER_OTHER`)~~ *(bỏ 11/12/2026 — GT-15)* mở **ca giao thất bại** ([17](../../ecommerce/17-order-management/README.md) BR-43); thiếu do bên bán sinh thẻ **"Giao thiếu N thùng"** trong chat ([17](../../ecommerce/17-order-management/README.md) BR-41) | 17 Order Management, [16](../../ecommerce/16-sales-chat/README.md) |
| **Hàng mang về kho** — thùng bị từ chối và shipment giao thất bại chở về, nhập lại qua [03](../03-receipt/README.md) phiếu loại **Hàng hoàn** vào khu `QUARANTINE` ([20](../20-inventory-control/README.md)) | 03 Receipt, 20 Inventory Control |
| **Sự cố vận chuyển (TransportIncident)** *(✅ 10/12/2026 — XR-5)* — hồ sơ mất / hư trên đường theo chuyến, xe, tài xế, thùng | Quản lý kho; căn cứ ghi giảm thùng hư ([20](../20-inventory-control/README.md) §4.3) |
| **Ước tính tải** — của cả đơn hoặc một đợt giao: số thùng, thể tích, khối lượng, số xe dự kiến; dòng thiếu quy cách thùng; người và thời điểm ước tính; cờ **hết hiệu lực** khi kho xuất đã đổi | Quản lý kho của kho xuất (tham khảo trước khi kiểm thùng / release) *(✅ Chốt lại 2026-11-29: bỏ Sale)* |
| **Kế hoạch chuyến xe (Load Plan)** — số xe từng loại; toạ độ (x, y, z) & hướng đặt từng kiện; % lấp đầy thể tích & tải trọng từng xe; kiện không xếp được kèm lý do; *(✅ 11/12/2026 — XR-7)* khi chốt: các **shipment tách** để mỗi xe chở trọn shipment của riêng nó (BR-56) | Dispatch Staff, Quản lý kho |
| **Đối chiếu kế hoạch với ước tính** (số kiện, thể tích, khối lượng, số xe) | Dispatch Staff, Quản lý kho |
| **Mô hình 3D** của từng xe (xem & chỉnh tay được) và **sơ đồ xếp xuất PDF** | Dispatch Staff, tài xế / bốc xếp |

### Dữ liệu tối thiểu cần lưu

| Thực thể | Trường chính |
|----------|--------------|
| `VehicleType` | `id`, `code`, `name`, `kind`, `inner_length`, `inner_width`, `inner_height`, `gusset`, `door_width?`, `door_height?`, `max_payload`, `status` *(✅ 10/12/2026 — XR-1: bỏ `available_count`, `rental_price`; giá trị cũ chỉ đọc)* |
| `Vehicle` *(✅ 10/12/2026 — XR-1)* | `id`, `plate` (biển số, duy nhất), `vehicle_type_id`, `warehouse_id` (kho trực thuộc), `status` (`AVAILABLE` Sẵn sàng / `MAINTENANCE` Bảo dưỡng / `INACTIVE` Ngưng), `note?`; nhật ký sửa (BR-48) |
| `DriverProfile` *(✅ 10/12/2026 — XR-1)* | `user_id` (người dùng role `DRIVER`), `warehouse_id`, `license_class` (hạng bằng lái), `phone`, `status` (Đang làm / Ngưng) (BR-48) |
| `LoadPlan` | `id`, `code`, `warehouse_id`, `selection_mode`, `status`, `confirmed_at?`, `dispatched_at?`, `consolidation_allowed` (chụp công tắc ghép đơn lúc lập — BR-34) |
| `LoadPlanVehicle` | `id`, `load_plan_id`, `vehicle_type_id`, `seq`, `volume_fill_pct`, `weight_fill_pct`, `needs_recalculation` |
| `LoadPlacement` | `load_plan_vehicle_id`, `lpn_id` (kiện = thùng LPN), `x`, `y`, `z`, `orientation` |
| `LoadPlanUnplaced` | `load_plan_id`, `lpn_id`, `reason`, `acknowledged` |
| `Load` | `id`, `code` (**mã chuyến** — sinh khi chốt kế hoạch, duy nhất toàn hệ thống, chỉ đọc — BR-24), `warehouse_id`, `load_plan_vehicle_id`, `status`, *(✅ 10/12/2026 — XR-2)* `vehicle_id?`, `driver_id?`, `assigned_by?`, `assigned_at?`, `assignment_note?`, `dispatched_at?`, `completed_at?`; lịch sử phân / bỏ phân xe (xe, tài xế, người, thời điểm, lý do). **Chuyến cũ** giữ **chỉ đọc**: `waybill_no`, `vehicle_plate`, `driver_name`, `driver_phone`, `booked_price`, `booked_price_at`, `booking_note`, `waybill_files[]` — không ghi mới |
| `LoadDocumentPrint` *(✅ 04/12/2026)* | `id`, `load_id`, `printed_at`, `printed_by`, `load_status`, dấu nội dung (lô, kiện trên xe, địa chỉ giao, xe, tài xế), danh sách chứng từ của lần in (khoá, loại, mã); chỉ ghi thêm (BR-37) |
| `LoadDocumentConfirmation` *(✅ 04/12/2026)* | `print_id`, khoá chứng từ, `confirmed_by`, `confirmed_at`; chỉ ghi thêm — mỗi chứng từ đã tick một dòng (BR-18) |
| `ConsolidationSetting` *(✅ 2026-12-01)* | `consolidation_allowed`, `updated_by`, `updated_at`; nhật ký thay đổi (trước, sau, người, thời điểm, ghi chú) (BR-34) |
| `ShipmentDelivery` | `shipment_id`, `status` (kết quả hiện hành), `updated_by`, `updated_at`, `correction_reason?`; bản ghi sửa (kết quả cũ → mới, người, thời điểm, file chứng cứ) *(11/12/2026 — bỏ `current_attempt_no`)* |
| `DeliveryRecord` *(✅ 10/12/2026 — GT-3, XR-3; 11/12/2026 — thay `DeliveryAttempt`)* — bản ghi giao | `shipment_id` (duy nhất), `load_id`, `arrived_at?`, `result` (`DELIVERED` / `DELIVERED_WITH_EXCEPTIONS` / `FAILED`), `failure_reason?`, `failure_note?`, `evidence_files[]` (ảnh giao thất bại), `pod_files[]`, `receipt_reservation?` (nội dung bảo lưu), `recorded_by`, `recorded_at`, `entered_on_behalf` (Quản lý kho nhập thay — ⚠️ GT-16); chỉ ghi thêm, **một dòng mỗi shipment** |
| `ShipmentCartonOutcome` *(✅ 10/12/2026 — GN-3, GT-10)* | `shipment_id`, `lpn_id`, `outcome` (`RECEIVED` / `REFUSED` / `MISSING`), `refusal_reason?` (`WET` / `TORN` / `CRUSHED` / `WRONG_ITEM` — BR-52; *bỏ `CUSTOMER_OTHER` 11/12/2026, GT-15*; lý do cũ của dữ liệu trước 10/12/2026 giữ chỉ đọc), `photos[]` (bắt buộc với `REFUSED`), `note?`, `recorded_by`, `recorded_at`; mỗi thùng của shipment một dòng (Quản lý kho sửa thì thay bằng bộ mới) *(11/12/2026 — bỏ `attempt_no`)* |
| `TransportIncident` *(✅ 10/12/2026 — XR-5)* | `id`, `load_id`, `vehicle_id`, `driver_id`, `shipment_id?`, danh sách thùng (`lpn_id`), `type` (`LOST` mất / `DAMAGED` hư / `OTHER`), `cause` (nguyên nhân), `photos[]`, `recorded_by`, `recorded_at` (BR-53) |
| `TrackingMilestone` *(✅ 10/12/2026 — XR-4)* | `load_id`, `shipment_id?`, `milestone` (`DEPARTED` / `ARRIVED` / `RETURNED`), `recorded_at` (lúc bấm), `recorded_by`, `entered_on_behalf`; chỉ ghi thêm (BR-51). Mốc cũ `PICKED_UP` / `IN_TRANSIT` giữ chỉ đọc. *(11/12/2026)* `ARRIVED` một lần mỗi shipment; bỏ `attempt_no` |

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
7. **Ước tính ngân sách vận chuyển trên báo giá** *(✅ 2026-11-29; chốt lại 2026-12-01; giữ lại 02/12/2026)* — Sale bấm trên báo giá ([14](../../ecommerce/14-cart-and-order/README.md) BR-34): hệ thống chạy **cùng lõi xếp xe** với số thùng **từng đợt** của báo giá và quy cách thùng của SKU, trước khi có đơn và kho xuất (kho dự kiến xuất của báo giá là điểm đi; *từ 2026-12-06 thành kho xuất khi đơn `Confirmed` — [17](../../ecommerce/17-order-management/README.md) BR-22*). Đây **không phải** ước tính tải: không lưu ở module này, không gắn đơn, không tạo kế hoạch xe, không cần quyền ước tính tải hay danh mục loại xe.

   > ⚠️ Giả định: danh mục loại xe **không còn giá thuê** (XR-1, XR-6), nên phần giá của ước tính này không còn nguồn trong 09; chủ dự án đã chốt hướng bỏ phí vận chuyển và gợi ý giá ở báo giá, làm ở **đợt riêng** — tới lúc đó 09 chỉ cung cấp số xe dự kiến từ lõi xếp xe. Xem [open-questions GT-23](../../open-questions/README.md).

### 4.1. Mã chuyến

*(✅ Đã chốt 10/12/2026 — XR-0, XR-2; thay "Mã chuyến nội bộ" + "mã vận đơn theo chuyến".)*

1. **Không có bên vận chuyển, không tích hợp bên ngoài** — xe và tài xế là của công ty (XR-0); hệ thống không có danh mục hãng (bỏ 04/12/2026), không gọi API, không nhận webhook, không theo dõi GPS.
2. **Một mã chuyến duy nhất** — khi **chốt kế hoạch** (§4.2 bước 5), hệ thống sinh cho mỗi chuyến (mỗi xe) một **mã chuyến** theo định dạng ở §4.4 (ví dụ `SFC-HN-261210-007-4`). Đây là mã duy nhất của chuyến: in **mã vạch** trên biên bản bàn giao vận chuyển, hiện trên app tài xế, trang chuyến, trang đơn, cổng khách và thông báo "đã bàn giao vận chuyển" (BR-24). **Không còn mã vận đơn**.
3. **Bỏ phân xe** giữ nguyên mã chuyến. Chuyến bị huỷ khi mở lại / huỷ kế hoạch giữ mã cũ; chuyến mới sinh ra (chốt lại kế hoạch) có **mã mới**.
4. **Chuyến cũ** (trước 10/12/2026) giữ **mã chuyến nội bộ** và **mã vận đơn** đã có, chỉ đọc.

### 4.2. Giao nguyên chuyến — Lập kế hoạch xếp hàng 3D (Load Planning)

Mục đích: từ danh sách kiện cần giao, hệ thống tính **cần loại xe nào, bao nhiêu chiếc**, và **mỗi kiện đặt ở vị trí nào trong thùng xe**. Kết quả hiển thị 3D để kiểm tra trước khi phân xe. **Mọi shipment đều đi qua kế hoạch xếp xe**; một kế hoạch / một xe chở được **nhiều đơn** của cùng một kho — *(✅ Chốt lại 2026-12-01)* khi **công tắc ghép đơn tắt** (mặc định), các đơn đó phải **cùng khách, cùng địa chỉ giao**; đơn của khách hoặc địa chỉ khác chỉ đi chung xe khi Admin bật công tắc (BR-34).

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
   - *(✅ 11/12/2026 — XR-7)* **tách shipment theo xe — mỗi xe một shipment** (BR-56): shipment có thùng xếp trên **nhiều xe** của kế hoạch giữ phần thùng trên **xe đầu tiên** (theo thứ tự xe của kế hoạch); phần thùng trên **mỗi xe khác** thành **một shipment mới** — cùng đơn, cùng đợt giao, cùng kho, `Ready to Dispatch`, **mã shipment mới**, ghi shipment gốc. Nhãn thùng không ghi mã shipment nên **không in lại nhãn**. Kiện để lại (không thuộc xe nào) ở lại shipment gốc và tách như cũ (bước 7);
   - tạo **một chuyến bàn giao `Planned` cho mỗi xe**, mỗi chuyến một **mã chuyến** (§4.1, §4.4); mỗi chuyến chở **trọn** các shipment của riêng nó;
   - trả các kiện để lại về khu `DISPATCH`.

   Kế hoạch **mở lại / huỷ** sau khi chốt: các shipment đã tách **giữ nguyên**, không gộp lại; chốt lại thì tách tiếp nếu shipment lại nằm trên nhiều xe (BR-56).
6. **Phân xe & tài xế** *(✅ Đã chốt 10/12/2026 — XR-2; thay "Đặt xe" của 02/12 và 04/12/2026)* — Dispatch Staff / Quản lý kho mở form phân xe của chuyến `Planned` (BR-42):
   - Chọn **xe**: đúng **loại xe của kế hoạch**, trạng thái `AVAILABLE`, thuộc **kho xuất** của chuyến. Chọn **tài xế**: người dùng `DRIVER` của kho, hồ sơ **Đang làm** (BR-48). Ghi chú tuỳ chọn. → chuyến **`Assigned`** (Đã phân xe).
   - **Chặn trùng**: một xe / một tài xế không được phân cho chuyến khác khi đang ở một chuyến `Assigned` hoặc `Dispatched` chưa `Completed` (BR-49). ⚠️ Giả định: chặn theo chuyến, không có lịch theo khung giờ. Xem [open-questions GT-22](../../open-questions/README.md).
   - Form **hiện chỉ đọc** loại xe, **kích thước thùng xe** (dài × rộng × cao, mm) và **tải trọng** theo kế hoạch xếp xe của chuyến. Muốn đổi loại xe: dùng **"Đổi loại xe / chế độ"** trong kế hoạch (BR-41), không đổi ngay trên form.
   - **Bỏ phân xe** (bắt buộc lý do) → chuyến về `Planned`, chỉ khi chưa bàn giao; xe và tài xế rảnh lại; lịch sử phân xe giữ. Đổi xe hoặc tài xế = bỏ phân xe rồi phân lại.
   - **Không còn**: đặt xe với bên ngoài, phiếu đặt xe, giá đặt xe (BR-32), mã vận đơn, nhập thông tin xe từ file (BR-25), file vận đơn; *(bỏ 11/12/2026)* điều kiện lịch hẹn nhận hàng trước khi phân xe (BR-43 — lịch hẹn làm ngoài hệ thống). Tài xế thấy chuyến trên app ngay khi được phân.

7. **Bắt đầu xếp xe** — *(Bỏ — Quyết định 04/12/2026, XUAT4-XEP: không còn trạng thái xếp xe; phân xe xong thì in bộ chứng từ và xác nhận bàn giao, bước 8.)* Các việc của bước này chuyển sang **lúc xác nhận bàn giao** (bước 8): kiểm **đơn không cho giao một phần phải có đủ phần còn lại trong kế hoạch** (BR-18), tách kiện bị để lại sang shipment mới (bên dưới). **Cảnh báo đơn còn đợt `BEFORE_DELIVERY` chưa thu** hiện ngay trên chuyến đã phân xe (không chặn; việc chặn nằm ở xác nhận bàn giao — BR-04). Ngày bắt đầu cửa sổ giao của đợt giao không được kiểm.
   - Kiện bị để lại được **tách sang shipment mới** `Ready to Dispatch` để đi chuyến sau, **tại lần xác nhận bàn giao đầu tiên của kế hoạch** (nhãn giao hàng không ghi mã shipment nên không phải in lại). Biên bản giao nhận của shipment chỉ liệt kê các kiện kế hoạch đã xếp lên xe. *(11/12/2026)* Tách kiện để lại giữ như cũ; tách theo xe làm riêng, lúc chốt kế hoạch (bước 5, BR-56).
8. **Bàn giao từng xe — in bộ chứng từ, tick, xác nhận** *(✅ Đã chốt 04/12/2026 — thay "Quét & bàn giao"; không quét)*. Chuyến `Assigned`:
   1. **Đã phân xe và tài xế** (BR-23) — biển số, tên, điện thoại tài xế lấy từ danh mục xe và hồ sơ tài xế, không nhập tay *(✅ 10/12/2026 — XR-2)*.
   2. **"In bộ chứng từ bàn giao"** (BR-37): một PDF theo thứ tự — **Phiếu xuất kho 02-VT** từng đơn trên xe → **biên bản bàn giao** → **biên bản giao nhận** từng shipment → **sơ đồ xếp**; mỗi tờ **một bản**; hệ thống ghi người in, lúc in. Chặn khi còn thùng "Cần in lại nhãn" ([08](../08-packing/README.md) BR-08).
   3. **Tick đủ chứng từ** của lần in đó (mỗi chứng từ một ô: "Phiếu xuất kho …", "Biên bản bàn giao", "Biên bản giao nhận …", "Sơ đồ xếp xe"), có thể ghi chú, rồi bấm **"Xác nhận bàn giao"** → chuyến `Dispatched`. **Ký trên giấy** (**Kho** và **Tài xế** — tài xế ký nhận hàng); hệ thống **không** có ô "đã ký", mã biên bản hay "Người ký là tài xế" (bỏ — 04/12/2026).

   **Thử quét** *(✅ 04/12/2026)*: ở trang chuyến (web, mobile) quét hoặc nhập một mã để biết: nhãn thùng nào, đơn nào, "xe này" hay "kiện xe khác ({mã chuyến})", "nhãn cũ v{x}, mới nhất v{y}", "đây là LPN", "không nhận ra mã". **Không ghi gì**, không là điều kiện của bước nào.

   **Điều kiện xác nhận bàn giao** (BR-18):
   - chuyến **đã phân xe và tài xế** (BR-23);
   - **bộ chứng từ đã in cho đúng nội dung hiện tại** của chuyến và **đã tick đủ chứng từ của lần in đó** (đổi lô / kiện, địa chỉ giao, xe, tài xế sau khi in → phải in lại — BR-37);
   - không còn thùng "Cần in lại nhãn" trên xe;
   - mọi shipment trên xe được phép đi: đơn không đang treo (kể cả treo do huỷ phiếu thu `ON_SIGNING` — [15](../../ecommerce/15-payment/README.md) BR-13), đơn không cho giao một phần thì có đủ phần còn lại trong kế hoạch. **Đợt `BEFORE_DELIVERY` chưa thu** áp cho shipment đó (BR-04) thì không được xác nhận; lý do chặn hiện số tiền đợt còn thiếu kèm liên kết tới màn hình đợt thanh toán của đơn. Ngày bắt đầu cửa sổ giao của đợt giao không phải điều kiện (BR-04).

   Bàn giao là **tất cả hoặc không**: chỉ một shipment không được phép đi thì **cả xe bị từ chối**, kèm danh sách đơn và lý do (đơn đang treo, thiếu kiện). Muốn cho xe đi mà không có shipment đó thì **gỡ lô khỏi xe** (bước 9, BR-40).

   Xác nhận xong → chuyến `Dispatched`.
   - Các shipment trên xe chuyển `Handed Over` khi **xe của nó** được xác nhận bàn giao — mỗi shipment chỉ trên một xe (BR-56, *✅ 11/12/2026 — XR-7; thay "`Handed Over` ở xe cuối cùng chở nó"*; kế hoạch chốt trước ngày áp dụng giữ cách cũ, chỉ đọc). Đơn chuyển `Shipped` (hoặc `Partially Fulfilled` nếu còn phần chưa giao).
   - Gửi khách thông báo **"đã bàn giao vận chuyển"** kèm **mã chuyến, biển số, tên tài xế** ([17](../../ecommerce/17-order-management/README.md) BR-27); đơn đi nhiều xe thì báo theo từng xe.

     > ⚠️ Giả định: thông báo này chỉ gửi vào **hộp thông báo** của khách, **không gửi email** ([00 §6](../../00-system-overview/README.md)). Xem [open-questions E23](../../open-questions/README.md).
   - Tài xế bấm mốc **"Rời kho"** (`DEPARTED`) trên app khi xe ra khỏi kho (§4.5).
   - Mọi xe đã bàn giao → kế hoạch `Dispatched`.
   - Chuyến còn ở `Loading` từ trước ngày triển khai (chỉ còn lại ở lịch sử và các chuyến đang dở lúc triển khai) vẫn in bộ chứng từ rồi xác nhận được như chuyến `Assigned`.

   **Biên bản giao nhận** *(✅ Đã chốt 2026-11-15)* — là một chứng từ **trong bộ chứng từ bàn giao** và cũng in riêng được. Dispatch Staff / Quản lý kho của kho xuất in cho **mỗi shipment** một biên bản giao nhận (PDF), đi theo hàng tới khách:
   - **mã shipment** (in cả mã vạch Code 128 và QR), mã đơn, số hợp đồng và **đợt giao**;
   - **bên giao** là kho xuất (tên, địa chỉ); **bên nhận** là khách (tên công ty theo thông tin pháp lý), địa chỉ giao và người nhận của đơn;
   - **xe** chở shipment (mỗi shipment một xe — BR-56, *11/12/2026*): mã chuyến, biển số, tài xế, điện thoại; thời điểm bàn giao. Vì vậy biên bản giao nhận theo shipment cũng là theo xe: khách ký một biên bản cho mỗi shipment trên mỗi xe;
   - hàng giao theo **từng SKU kèm tên sản phẩm**: số thùng, số cái, danh sách mã LPN; dòng **tổng cộng**; dòng ghi tình trạng hàng khi nhận;
   - ô ký **BÊN GIAO (KHO)**, **TÀI XẾ**, **BÊN NHẬN**.

   In riêng được trước hoặc sau khi phân xe / bàn giao: thông tin chưa có (chưa phân xe, chưa bàn giao) in thành **dòng chấm để ghi tay**. Shipment `Cancelled` không in được.

   **Phiếu xuất kho 02-VT** *(✅ 04/12/2026, BR-38)* — mỗi **đơn** trên xe một phiếu, in trong bộ chứng từ; xem được ở trang chuyến, không hiện ở chứng từ giao hàng của đơn cho Sale; Kế toán chưa có quyền.

   **Biên bản bàn giao vận chuyển (manifest)** *(✅ 04/12/2026, BR-39)* — tiêu đề **"BIÊN BẢN BÀN GIAO VẬN CHUYỂN"**; PDF của chuyến, kiện **nhóm theo đơn** (mỗi đơn: lô giao, người nhận, địa chỉ giao; mỗi kiện: mã nhãn, LPN, SKU, số cái, cân nặng, kích thước), tổng số lô / kiện / cân nặng; **mã chuyến in kèm mã vạch** *(✅ 10/12/2026 — XR-2)*; ô ký **Kho** và **Tài xế**. Màn biên bản có **"Tải PDF"** và **"Xuất Excel"** (xem được cả khi chưa bàn giao, không cần quét đủ). **Chỉ biên bản bàn giao có Excel.** Khi giao, bên nhận ký **biên bản giao nhận** của shipment; tài xế chụp bản đã ký làm **POD** (§4.3 bước 3).
9. **Huỷ đơn, gỡ lô khỏi kế hoạch** — đơn **huỷ được và đổi địa chỉ giao được tới khi xe đầu tiên chở hàng của đơn được bàn giao** ([08](../08-packing/README.md) BR-04, *✅ 04/12/2026 — thay mốc "bắt đầu xếp xe" của LC-HUY-0212*; nhãn không khoá đơn). Kế hoạch **khoá từ khi xe đầu tiên bàn giao** (BR-14).
   - **Huỷ đơn khi hàng đã vào kế hoạch** → shipment `Ready to Dispatch` bị huỷ, thùng `Removed`, nhãn vô hiệu, cất lại và bóc nhãn. **Kế hoạch đã chốt, chưa xe nào bàn giao** → **mở lại cả kế hoạch** về `Planned` và huỷ mọi chuyến (kể cả chuyến đã phân xe, đã in bộ chứng từ) — *giữ như hiện tại*. **Đã có xe bàn giao** → lô **rời kế hoạch và chuyến ngay**, không "chờ dỡ" (nhân viên tự bỏ thùng khỏi xe); các chuyến còn lại phải **in lại bộ chứng từ**; chuyến hết hàng tự huỷ.
   - **Đổi địa chỉ khi đơn đã trên chuyến** → thùng "Cần in lại nhãn" ([08](../08-packing/README.md) BR-04) **và** bộ chứng từ của chuyến phải in lại (BR-37).
   - **Cần bỏ lô khỏi kế hoạch** (thùng hư hỏng, đơn chưa thu đợt `BEFORE_DELIVERY`, đơn đang treo):
     - chưa xe nào bàn giao → mở lại kế hoạch về `Planned` (BR-14), gỡ lô, các xe bị ảnh hưởng **chờ tính lại**;
     - lô đã nằm trên **xe đã phân** → **"Gỡ lô khỏi xe"** (BR-40) *(✅ 04/12/2026, XUAT5-GOLO)*: lô rời xe và kế hoạch (lý do `REMOVED_FROM_VEHICLE`), kiện về khu `DISPATCH` chờ kế hoạch khác; **chỉ xe đó được tính lại sơ đồ** (xuất lại PDF sơ đồ xếp), **giữ phân xe**, bộ chứng từ phải in lại;
     - xe không đi được hẳn → **bỏ phân xe** (chuyến về `Planned`, phân xe khác), hoặc **bỏ xe khỏi kế hoạch** khi mọi xe khác đã rời kho (BR-14).
10. **Theo dõi & kết quả giao** — sau khi xe rời kho, **tài xế** bấm mốc hành trình (§4.5) và ghi kết quả giao từng shipment (§4.3) trên app; xong hết thì bấm **"Về kho"** → chuyến `Completed` (BR-55) *(✅ 10/12/2026 — XR-3, XR-4)*.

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

- **Không tính chi phí chuyến xe** *(✅ 10/12/2026 — XR-6)*: xe được chọn theo số xe và độ lấp đầy; danh mục loại xe không còn giá thuê.
- Chưa tính **phân bố trọng tâm**, **hàng dễ vỡ** hay **giới hạn chồng tầng**.
- Chưa sắp xếp theo **thứ tự điểm giao**: hàng giao trước chưa được đặt ở phía cửa xe.
- Chỉ đặt kiện **vuông góc với các cạnh thùng** (không đặt nghiêng).

### 4.3. Ghi nhận kết quả giao & sau giao

*(✅ Đã chốt 10/12/2026 — XR-3, XR-5, GT-1 … GT-3, GT-8, GT-10; thay "Quản lý kho ghi tay theo bên vận chuyển báo lại" của 02/12/2026 và GN-7.)*

1. **Ai ghi** — **tài xế** của chuyến ghi trên **app di động**, tại điểm giao, **từng shipment**, sau khi bấm "Đã tới nơi" (`ARRIVED` — §4.5). *(✅ 11/12/2026 — bỏ giao lại tại chỗ)* Mỗi shipment ghi kết quả **một lần** trên chuyến — một **bản ghi giao** (kết quả, lý do, ảnh, POD, kết quả từng thùng, người ghi); khách chưa nhận được (vắng, hẹn lát nữa…) thì tài xế tự xử lý ngoài app (gọi khách, tự chờ) rồi mới ghi (BR-54). **Quản lý kho** của kho xuất xem lại và **sửa** khi sai (bước 10). Hệ thống không nhận kết quả từ nguồn ngoài và không nhập từ file. **Ngày giao** là ngày tài xế ghi kết quả — cũng là ngày lập hoá đơn ([21](../../ecommerce/21-e-invoice/README.md) §4.1).

   > ⚠️ Giả định: tài xế không dùng được app (mất sóng, hỏng máy) thì **Quản lý kho nhập thay** từ biên bản giấy / ảnh tài xế gửi — cùng các ô và điều kiện như tài xế ghi; hệ thống ghi rõ **"nhập thay"** và người nhập. Xem [open-questions GT-16](../../open-questions/README.md).

2. **Kiểm hàng & tiêu chí từ chối thùng** *(GN-2, GT-10 — BR-45, BR-52)* — người nhận đếm số thùng theo biên bản và xem ngoại quan, không mở thùng. Đơn vị nhận / từ chối là **nguyên thùng**: ruột hỏng một phần cũng trả **cả thùng**, không tách thùng. Khách chỉ từ chối thùng theo **tiêu chí in trong điều khoản giao nhận** của hợp đồng ([14](../../ecommerce/14-cart-and-order/README.md) BR-50); tài xế **bắt buộc chọn lý do và chụp ảnh** thùng bị từ chối:

   | Lý do từ chối thùng | Ý nghĩa | Nhóm lỗi |
   |------|---------|---------|
   | `WET` | Ướt / ẩm | Do bên bán |
   | `TORN` | Rách, thủng | Do bên bán |
   | `CRUSHED` | Biến dạng làm hỏng ly | Do bên bán |
   | `WRONG_ITEM` | Sai SKU / nhãn | Do bên bán |
   | ~~`CUSTOMER_OTHER`~~ | ~~Khách từ chối **ngoài tiêu chí**~~ *(bỏ 11/12/2026 — GT-15)* | — |

   - Thùng **móp vỏ mà ly còn tốt**: khách **nhận** và ghi **bảo lưu**, khiếu nại sau trong thời hạn khiếu nại của hợp đồng (mặc định 7 ngày từ ngày giao của shipment — *✅ 10/12/2026, KN-3*; [17](../../ecommerce/17-order-management/README.md) BR-45).
   - Thùng nghi ngờ: tài xế và người nhận **mở kiểm chung**, chụp ảnh, rồi ghi theo kết quả.
   - *(✅ 11/12/2026 — GT-15, thay giả định `CUSTOMER_OTHER`)* Khách muốn trả thùng **ngoài tiêu chí**: hoặc **nhận** (ghi bảo lưu nếu muốn) rồi **khiếu nại** sau trong thời hạn khiếu nại bằng hồ sơ khiếu nại ([17](../../ecommerce/17-order-management/README.md) §4.10), hoặc **không nhận cả shipment** → `Delivery Failed` lý do `REFUSED` (bước 5; ca giao thất bại như thường, Sale ghi nhóm lỗi — [17](../../ecommerce/17-order-management/README.md) BR-43). Tài xế không ghi thùng bị từ chối ngoài tiêu chí; **không có ca giao thất bại cho một phần shipment**.

3. **Giao thành công** — mọi thùng được nhận → shipment `Delivered` ("đã giao" là kết quả giao, không phải mốc hành trình). Tài xế **chụp POD** — biên bản giao nhận đã ký (§4.2 bước 8) — **1–5 file, ảnh hoặc PDF, bắt buộc** *(✅ Chốt lại 2026-12-04 — thay giả định E16; [open-questions E16, D139](../../open-questions/README.md))*; kết quả và file **lưu cùng một bước**, không có file thì hệ thống **từ chối** (backend và cơ sở dữ liệu cùng kiểm ở mỗi lần chuyển trạng thái mới). Khách có ghi bảo lưu mà vẫn nhận đủ (ví dụ "2 thùng móp vỏ, đã nhận") thì vẫn là `Delivered`, tài xế **ghi nội dung bảo lưu** — căn cứ khi khách khiếu nại sau ([17](../../ecommerce/17-order-management/README.md) §4.10). Hệ thống tạo **hoá đơn nháp** cho shipment để Kế toán phát hành ([21](../../ecommerce/21-e-invoice/README.md) §4.1). Shipment đã `Delivered` trước 2026-12-04 mà không có POD giữ nguyên.

4. **Đã giao, có ngoại lệ** *(✅ 10/12/2026 — GN-3, GT-10)* — biên bản đã ký có thùng **bị từ chối** hoặc **thiếu** → shipment `Delivered with Exceptions`. Tài xế ghi **trong một bước**, kèm POD bắt buộc như bước 3:
   - **từng thùng**: **nhận** / **từ chối** (lý do ở bước 2 + ảnh) / **thiếu** (có trên biên bản, không có trên xe);
   - **nội dung bảo lưu** khách ghi;
   - phải có **ít nhất một thùng nhận** và **ít nhất một thùng từ chối hoặc thiếu**.

   Hệ quả:
   - **Phần đã giao** = số thùng **nhận**; hoá đơn nháp lập theo số thùng nhận ([21](../../ecommerce/21-e-invoice/README.md) §4.1); rủi ro của thùng nhận chuyển sang khách (BR-44).
   - **Thùng bị từ chối** theo xe về kho xuất, nhập lại qua phiếu Hàng hoàn (bước 8).
   - **Thùng thiếu** hoặc **bị từ chối do hư** (`WET` / `TORN` / `CRUSHED`) → **bắt buộc có sự cố vận chuyển** (bước 9, BR-53).
   - **Thiếu do bên bán** (`WET` / `TORN` / `CRUSHED` / `WRONG_ITEM`, `MISSING`) → hệ thống tạo thẻ **"Giao thiếu N thùng"** trong chat: số thùng thiếu do bên bán của shipment trong **dung sai số lượng** của hợp đồng (ngưỡng thiếu nhỏ — BR-47; *✅ 11/12/2026*) thì bắt buộc bớt, trên dung sai ~~khách chọn~~ *(thay 14/12/2026 — [open-questions GT-43](../../open-questions/README.md): Sale ghi theo thoả thuận với khách, khách chỉ xem thẻ)* **giao bù kèm đợt sau**, **giao bù riêng** (luôn có — *✅ 11/12/2026, GT-20*) hoặc **bớt** ([17](../../ecommerce/17-order-management/README.md) BR-41); đợt thanh toán `AFTER_DELIVERY` tách theo giá trị — đợt gốc và **đợt con "phần còn lại"** *(✅ 10/12/2026 — TT-10)* ([15](../../ecommerce/15-payment/README.md) BR-34, BR-38). Bên bán chịu mọi chi phí. 09 không tự đóng phần nợ, không tự hoàn tiền.
   - ~~**Thùng `CUSTOMER_OTHER`** → ca giao thất bại cho riêng số thùng đó~~ *(bỏ 11/12/2026 — GT-15)*: mọi thùng từ chối / thiếu của `Delivered with Exceptions` là lỗi do bên bán; không có ca giao thất bại cho một phần shipment.

5. **Giao thất bại** — khách không nhận shipment (hoặc từ chối **mọi** thùng) → shipment `Delivery Failed`. Tài xế ghi **lý do** (bắt buộc), **1–5 ảnh bằng chứng** (bắt buộc), **ghi chú** (tuỳ chọn; bắt buộc với `OTHER`):

   | Lý do | Ý nghĩa |
   |-------|---------|
   | `CUSTOMER_ABSENT` | Khách vắng / đóng cửa |
   | `REFUSED` | Khách từ chối nhận cả shipment |
   | `WRONG_ADDRESS` | Sai / không tìm được địa chỉ |
   | `VEHICLE_ISSUE` | Xe hỏng / sự cố, không tới được |
   | `OTHER` | Lý do khác — **bắt buộc ghi chú** |

   - Khách từ chối **mọi** thùng → lý do `REFUSED`; tài xế vẫn ghi lý do từ chối **từng thùng** theo bước 2 (kèm ảnh); thùng hư do vận chuyển thì có sự cố vận chuyển (BR-53).
   - **Bỏ `LOST`, `DAMAGED`** làm lý do thất bại *(✅ 10/12/2026 — GT-1, GT-2)*: mất / hư nay là kết quả từng thùng (`MISSING`, `WET` / `TORN` / `CRUSHED`) cộng sự cố vận chuyển; shipment cũ mang hai lý do này giữ nguyên, chỉ đọc. **Bỏ luật "tất toán ngay"** (đóng số lượng, hoàn tiền, gửi lại bằng đơn mới).
   - **Bỏ `LATE`** *(✅ 11/12/2026 — GT-1)*: lịch hẹn làm ngoài hệ thống; tới trễ giờ đã hẹn mà khách không nhận → ghi `OTHER` kèm ghi chú, Sale ghi nhóm lỗi trên ca. Shipment cũ mang `LATE` giữ nguyên, chỉ đọc.
   - Lý do tài xế ghi chỉ là **thông tin ban đầu**; **nhóm lỗi** với khách (Do khách / Do bên bán) do **Sale ghi** trên ca (GT-1).
   - Hệ quả (chi tiết ở [17](../../ecommerce/17-order-management/README.md)): **ca giao thất bại mở ngay** khi tài xế ghi, không chờ hàng về (17 BR-43 — nhóm lỗi, quyết định của Sale, hạn N ngày, phí); **đơn không treo** — giữ `Shipped` / `Partially Fulfilled`, đợt giao mang cờ **"Giao thất bại — chờ xử lý"** chặn release các đợt sau (17 BR-42); phí giao thất bại / giao lại đến hạn khi Sale ghi quyết định ([15](../../ecommerce/15-payment/README.md) BR-35). Khách thấy "giao thất bại" theo đợt.

6. **Sau giao thất bại: hàng về kho** *(✅ 10/12/2026 — GT-3, BR-54; 11/12/2026 — bỏ giao lại tại chỗ)* — ~~Quản lý kho quyết với tài xế qua điện thoại, ngoài app: xe chờ giao lại trong 1–2 ngày hoặc chở về kho xuất; giao lại tại chỗ là lần giao mới trên cùng shipment.~~ `Delivery Failed` là **kết quả cuối** của shipment trên chuyến; app **không có** giao lại tại chỗ. Không gửi kho tạm, không dỡ hàng ở kho khác.
   - **Chở về**: hàng theo xe về kho xuất; kho nhập **phiếu Hàng hoàn** (bước 8) → xác nhận phiếu thì shipment `Returned`. Giao lại sau đó là việc của ca giao thất bại: **shipment mới** của cùng đơn, cùng đợt, đi lại đủ các bước release → lấy hàng → kiểm thùng → kế hoạch xếp xe → phân xe → bàn giao, chỉ sau khi hàng hoàn đã nhập kho (17 BR-43).

   > ⚠️ Giả định: hướng "dỡ hàng vào kho vùng, xe của kho vùng giao lại" cần chuyển kho — **ngoài phạm vi**. Xem [open-questions GT-24](../../open-questions/README.md).

7. **Về kho** *(✅ 10/12/2026 — BR-55)* — tài xế bấm **"Về kho"** (`RETURNED`) khi xe về tới kho xuất; chỉ được khi **mọi shipment trên chuyến đã có kết quả** (`Delivered` / `Delivered with Exceptions` / `Delivery Failed`). Chuyến → `Completed`; xe và tài xế rảnh lại. Shipment còn `Delivery Failed` chờ nhập phiếu Hàng hoàn.

8. **Hàng mang về kho** *(GT-8)* — thùng bị từ chối và shipment giao thất bại **theo xe về kho xuất**, nhập lại qua [03](../03-receipt/README.md) **phiếu nhập loại Hàng hoàn** tham chiếu shipment:
   - quét LPN từng thùng; chỉ nhận thùng thuộc shipment, đã ghi từ chối hoặc thuộc shipment `Delivery Failed`;
   - mọi thùng nhập **thẳng vào khu `QUARANTINE`** (tồn `Quarantine` — [20](../20-inventory-control/README.md) §4.4, §4.8), không cộng thẳng vào tồn khả dụng;
   - phiếu **chỉ nhập hàng** — không động tới tiền, không đóng số lượng trên đơn;
   - **Quản lý kho** quyết định từng thùng: **gỡ cách ly** đưa lại tồn khả dụng (cất về bin qua [05](../05-putaway/README.md)), hoặc **ghi giảm** bằng điều chỉnh tồn có duyệt ([20](../20-inventory-control/README.md) §4.3) — ghi giảm thùng hư **tham chiếu sự cố vận chuyển** (BR-53).
   - Thùng `MISSING` không có tồn để nhập (đã xuất khi bàn giao) — chỉ ghi sự cố.

   Thùng hoàn về là **SKU riêng của khách**; sau khi gỡ cách ly, thùng dùng được cho đơn sau của chính khách đó; trong lúc ca giao thất bại còn mở, thùng được giữ cho lần giao lại của đơn ([17](../../ecommerce/17-order-management/README.md) BR-43).

9. **Sự cố vận chuyển** *(✅ 10/12/2026 — XR-5, BR-53)* — tài xế hoặc Quản lý kho ghi hồ sơ mất / hư trên đường: chuyến, xe, tài xế, shipment (nếu có), các thùng (LPN), loại `LOST` (mất) / `DAMAGED` (hư) / `OTHER`, nguyên nhân, ảnh. **Bắt buộc** khi có thùng `MISSING` hoặc bị từ chối do hư (`WET` / `TORN` / `CRUSHED`); Quản lý kho phải có sự cố trước khi ghi giảm các thùng đó. Trách nhiệm của tài xế và bảo hiểm xử lý **ngoài hệ thống**; hệ thống chỉ lưu hồ sơ. Với khách, mất / hư trên đường vẫn là **lỗi do bên bán** (GT-1).

10. **Quản lý kho sửa kết quả giao** — khi tài xế ghi sai, **Quản lý kho** sửa kết quả của shipment, **bắt buộc lý do**; ghi người, thời điểm, kết quả cũ → mới. *(✅ Chốt lại 2026-12-04 — [open-questions D139](../../open-questions/README.md))* Mọi lần sửa, **cả hai chiều**, **bắt buộc kèm 1–5 file chứng cứ, PDF hoặc ảnh** — kể cả khi shipment đã có POD; tải lên trước khi xác nhận, kết quả mới và file lưu cùng một bước, không có file thì hệ thống từ chối (backend và cơ sở dữ liệu cùng kiểm). Sửa thành `Delivered`: file lưu làm **POD** của shipment, gắn với lần sửa đó. Sửa thành `Delivery Failed`: file lưu cùng **bản ghi sửa**, nhân viên xem được shipment thì xem được; khách không xem. Sửa `Delivered` → `Delivery Failed`: hoá đơn nháp của shipment bị huỷ; hoá đơn đã phát hành thì hệ thống tạo nháp **điều chỉnh giảm toàn bộ** cho Kế toán ([21](../../ecommerce/21-e-invoice/README.md) §4.4, §4.5). *(✅ 10/12/2026 — GN-3)* `Delivered with Exceptions` sửa được như `Delivered` (cùng điều kiện, kèm 1–5 file): sang `Delivered`, sang `Delivery Failed`, hoặc **sửa kết quả từng thùng**; số thùng nhận giảm thì hoá đơn nháp lập lại theo số mới, hoá đơn đã phát hành thì tạo nháp **điều chỉnh giảm** phần chênh; số thùng nhận tăng thì hoá đơn đã phát hành được bổ sung bằng nháp **hoá đơn điều chỉnh tăng** cho phần chênh, Kế toán phát hành *(✅ 10/12/2026 — [open-questions TT-9](../../open-questions/README.md), thay giả định GN-9; [21](../../ecommerce/21-e-invoice/README.md) BR-19)*; đi kèm: ~~phần thiếu đã **bớt** thì Sale phải **huỷ bớt** trước (hoàn nguyên "giảm do bớt"),~~ *(thay 14/12/2026 — [open-questions GT-43](../../open-questions/README.md): không còn huỷ bớt — sửa làm trả lại thùng đã bớt **bị từ chối**, như thùng đã giao bù)* ~~shipment giao bù chưa giao thì huỷ~~ *(thay 12/12/2026 — [open-questions GT-39](../../open-questions/README.md): giao bù đã thực hiện không huỷ được; sửa tay làm trả lại các thùng đó bị từ chối)*, đợt con "phần còn lại" đến hạn ngay theo ngày giao gốc ([15](../../ecommerce/15-payment/README.md) BR-38), sự cố vận chuyển liên quan Quản lý kho huỷ / sửa. Sửa làm đổi nhóm thiếu / thất bại thì thẻ "Giao thiếu N thùng" và ca giao thất bại cập nhật theo [17](../../ecommerce/17-order-management/README.md).

    > ⚠️ Giả định: sửa tay được `Delivered` → `Delivery Failed` (và ngược lại) khi đơn **chưa hoàn tất**; mốc giao hàng của đợt `AFTER_DELIVERY` ([15](../../ecommerce/15-payment/README.md)) tính lại theo kết quả mới. Xem [open-questions E17](../../open-questions/README.md).
11. **Thanh toán sau giao** ([15 Payment](../../ecommerce/15-payment/README.md)):
    - Hợp đồng có đợt `AFTER_DELIVERY`: ngày giao thành công là mốc tính hạn (+ N ngày) của đợt; đợt đó là **công nợ phải thu** có kỳ hạn của khách.
    - *(✅ 10/12/2026 — GT-13, GT-6)* Giao có ngoại lệ: phần thùng đã nhận đến hạn theo ngày giao, phần còn lại theo giao bù hoặc giảm khi bớt; "giữ hàng chờ khách nhận": đợt vẫn đến hạn ([15](../../ecommerce/15-payment/README.md) BR-34). Phí giao thất bại / giao lại do Sale nhập, đến hạn khi Sale ghi quyết định ([15](../../ecommerce/15-payment/README.md) BR-35). 09 không tính chi phí chuyến xe (XR-6).
12. **Đóng đơn** — [Order Management](../../ecommerce/17-order-management/README.md) tự hoàn tất đơn sau thời hạn đổi / trả khi không còn nợ.

### 4.4. Quy tắc mã chuyến

*(✅ Đã chốt 10/12/2026 — XR-2; thay "Mã vận đơn theo chuyến & nhập thông tin xe từ file" của 04/12/2026 — định dạng giữ, nay là mã chuyến.)*

Mỗi chuyến (một xe) có **một mã chuyến do hệ thống sinh** — mã duy nhất của chuyến (BR-24).

- Hệ thống **sinh khi chốt kế hoạch** (chuyến `Planned` — §4.2 bước 5); không có thao tác "tạo mã" hay "nhập mã" riêng.
- Định dạng `<mã công ty>-<mã kho>-<YYMMDD>-<số thứ tự 3 chữ số>-<chữ số kiểm tra>`, ví dụ `SFC-HN-261210-007-4`:
  - `<mã công ty>` — **mã công ty ngắn, cấu hình được** (mặc định `SFC`);
  - `<mã kho>` — mã của kho xuất của chuyến (ví dụ `HN`);
  - `<YYMMDD>` — ngày sinh mã (hai chữ số năm, tháng, ngày; ví dụ `261210` là 10/12/2026);
  - `<số thứ tự 3 chữ số>` — **số thứ tự trong ngày, đếm riêng cho từng kho** (001, 002, …; ví dụ `007`);
  - `<chữ số kiểm tra>` — **một chữ số kiểm tra Luhn** ở cuối mã.
- **Duy nhất trong toàn hệ thống**; **không nhập tay, không sửa** — kể cả Quản lý kho.
- **Kiểm chữ số kiểm tra:** mã chuyến được **quét hoặc gõ** vào hệ thống (ô tra cứu, **Thử quét** ở §4.2 bước 8, app tài xế) được kiểm chữ số kiểm tra trước; sai chữ số thì mã bị coi là không hợp lệ.
- In trên **biên bản bàn giao vận chuyển** dưới dạng **mã vạch** (§4.2 bước 8, BR-39) và hiện ở trang chuyến, app tài xế, trang đơn, cổng khách, thông báo "đã bàn giao vận chuyển".
- Bỏ phân xe giữ mã; chuyến mới sinh khi chốt lại kế hoạch có mã mới (§4.1 bước 3).
- **Không còn** mã vận đơn, phiếu đặt xe, nhập thông tin xe từ file (BR-25), đính kèm file vận đơn. **Chuyến cũ** giữ mã chuyến nội bộ, mã vận đơn, giá đặt xe, thông tin xe và file vận đơn đã có — **chỉ đọc**.
- Chi tiết định dạng còn mở (cách tính chữ số kiểm tra trên chuỗi có chữ, quá 999 mã trong một ngày của một kho, ai cấu hình mã công ty): ⚠️ [open-questions NC-13](../../open-questions/README.md) — nay áp cho mã chuyến.

### 4.5. Mốc hành trình (tài xế bấm trên app)

*(✅ Đã chốt 10/12/2026 — XR-4; thay "Quản lý kho ghi tay `PICKED_UP` / `IN_TRANSIT`" của 02/12/2026.)* Hệ thống **không nhận trạng thái từ bên ngoài** và **không theo dõi GPS**. Mốc do **tài xế** của chuyến bấm trên app (BR-51):

1. **Các mốc**:

   | Mốc | Theo | Khi nào | Tác động |
   |-----|------|---------|----------|
   | `DEPARTED` — Rời kho | Chuyến | Sau khi xác nhận bàn giao (§4.2 bước 8), khi xe ra khỏi kho | Không đổi trạng thái |
   | `ARRIVED` — Đã tới nơi | Shipment (một lần) | Tới nơi giao, trước khi ghi kết quả (§4.3) | Không đổi trạng thái |
   | `RETURNED` — Về kho | Chuyến | Xe về kho xuất, mọi shipment đã có kết quả | Chuyến → `Completed` (BR-55) |

   "Đã giao" **không phải mốc** — đó là kết quả giao của từng shipment (§4.3).
2. Chỉ ghi cho chuyến đã `Dispatched` và **được phân cho tài xế đó**; theo thứ tự rời kho → tới nơi → về kho. Mỗi mốc **một lần** (`ARRIVED` một lần cho **mỗi shipment** — *11/12/2026: bỏ giao lại tại chỗ*). Thời điểm là lúc bấm, hệ thống ghi; mốc **chỉ ghi thêm**, không sửa, không xoá; lưu người bấm. Quản lý kho **nhập thay** khi tài xế không dùng được app, ghi rõ "nhập thay" (⚠️ [open-questions GT-16](../../open-questions/README.md)).
3. Khách thấy **"xe đã rời kho"**, **"đã tới nơi"** và kết quả giao, cùng **mã chuyến, biển số, tên tài xế** trên trang đơn, theo từng xe ([17](../../ecommerce/17-order-management/README.md) BR-27). Mốc cũ `PICKED_UP` / `IN_TRANSIT` của chuyến trước 10/12/2026 giữ chỉ đọc.

---

## 5. Trạng thái / Vòng đời (Lifecycle)

### 5.1. Shipment

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Ready to Dispatch` | Sinh khi hoàn tất kiểm thùng ([08](../08-packing/README.md)); hoặc khi **tách** từ shipment khác — lúc chốt kế hoạch, phần thùng trên mỗi xe khác (BR-56, *✅ 11/12/2026 — XR-7*), hay kiện để lại (§4.2 bước 7); ở khu xuất hàng `DISPATCH` (có thể đã nằm trong kế hoạch chuyến xe) | → `Handed Over`, → `Cancelled` | Hệ thống / Dispatch Staff |
| `Handed Over` | Đã **xác nhận bàn giao** xe chở shipment (đã in bộ chứng từ, tick đủ; chuyến đã phân xe và tài xế) — mỗi shipment chỉ trên một xe (BR-56); tài xế bấm mốc hành trình (không đổi trạng thái) | → `Delivered`, → `Delivered with Exceptions`, → `Delivery Failed` | Dispatch Staff (vào); tài xế trên app (ra) |
| `Delivered` | Mọi thùng được nhận; tài xế ghi **kèm POD bắt buộc (1–5 file, ảnh hoặc PDF)** và nội dung bảo lưu nếu có *(✅ Chốt lại 2026-12-04; ✅ 10/12/2026 — XR-3)* | *(cuối)*; → `Delivery Failed` hoặc → `Delivered with Exceptions` chỉ khi **Quản lý kho sửa** kèm lý do **và 1–5 file chứng cứ**, đơn chưa hoàn tất (⚠️ §4.3 bước 10) | Tài xế (Quản lý kho nhập thay — ⚠️ GT-16); Quản lý kho (sửa) |
| `Delivered with Exceptions` — Đã giao, có ngoại lệ *(✅ 10/12/2026 — GN-3, GT-10)* | Khách nhận hàng, có thùng **bị từ chối** (lý do theo tiêu chí + ảnh — BR-52) hoặc **thiếu**; tài xế ghi kết quả **từng thùng** kèm POD bắt buộc và nội dung bảo lưu (§4.3 bước 4). Đã giao theo số thùng nhận; thùng bị từ chối theo xe về, nhập lại qua phiếu Hàng hoàn ([03](../03-receipt/README.md)); thiếu do bên bán → thẻ "Giao thiếu N thùng" ([17](../../ecommerce/17-order-management/README.md) BR-41) — mọi thùng từ chối / thiếu đều do bên bán (*11/12/2026 — bỏ `CUSTOMER_OTHER`*) | *(cuối)*; → `Delivered` / → `Delivery Failed` / sửa kết quả từng thùng chỉ khi **Quản lý kho sửa** kèm lý do và 1–5 file chứng cứ, đơn chưa hoàn tất (§4.3 bước 10) | Tài xế; Quản lý kho (sửa) |
| `Delivery Failed` | Khách không nhận shipment (kể cả từ chối **mọi** thùng); tài xế ghi lý do + 1–5 ảnh (§4.3 bước 5). Ca giao thất bại mở ngay, đợt giao mang cờ "Giao thất bại — chờ xử lý", đơn không treo ([17](../../ecommerce/17-order-management/README.md) BR-42, BR-43) | → `Delivered` / → `Delivered with Exceptions` (Quản lý kho sửa); → `Returned` (xác nhận phiếu Hàng hoàn). *(11/12/2026 — bỏ giao lại tại chỗ: tài xế không ghi lại — BR-54)* | Quản lý kho (sửa; xác nhận phiếu Hàng hoàn ở [03](../03-receipt/README.md)) |
| `Returned` | Hàng đã **chở về kho xuất** và nhập qua phiếu Hàng hoàn ([03](../03-receipt/README.md)) vào khu `QUARANTINE`. Sale quyết giao lại thì hàng đi bằng **shipment mới** của cùng đơn, cùng đợt; shipment này giữ `Returned` ([17](../../ecommerce/17-order-management/README.md) BR-43) | *(cuối)* | Hệ thống (khi Quản lý kho xác nhận phiếu Hàng hoàn) |
| `Cancelled` | Huỷ trước khi bàn giao, có lý do (ví dụ mọi thùng của shipment hư hỏng phải loại); thùng vào hàng chờ cất lại ([07](../07-picking/README.md) §4.5); thùng hư hỏng được cất vào khu `QUARANTINE` như ở [08](../08-packing/README.md). **Mọi thùng của shipment bị huỷ đều bị loại khỏi đơn và nhãn vận chuyển của chúng bị vô hiệu** (thùng tốt: lý do huỷ shipment; thùng hỏng: lý do hư hỏng); thùng tốt **không giữ nhãn và không in lại** — nhân viên **bóc nhãn vận chuyển khi cất lại**; thùng thay thế là dòng lấy hàng mới, có mã nhãn mới `C<n+1>`; nhãn cũ vô hiệu (Thử quét báo "Thùng đã loại") *(✅ Đã chốt 02/12/2026 — mục 6)*. Huỷ đơn trước khi xếp xe cũng đi đường này ([08](../08-packing/README.md) BR-04). Quản lý kho huỷ shipment thì đơn đi theo đường **thiếu hàng** *(✅ Đã chốt 2026-11-19)*: (1) đơn → `On Hold`, lý do `INVENTORY` (thiếu hàng); (2) Quản lý kho phân bổ lại thùng khác ([07](../07-picking/README.md) §4.4); (3) task có thêm dòng lấy bổ sung ([07](../07-picking/README.md) §4.3 bước 7); (4) phần kiểm thùng được **mở lại** cho các thùng thay thế của đơn (dù phiên đang `Completed` hay `In Progress` — ngoại lệ của [07](../07-picking/README.md) §4.3 bước 7), thùng mới được kiểm ([08](../08-packing/README.md)); (5) gỡ treo, đơn về `Packed`. Quản lý kho **đánh dấu thùng hư hỏng** → khu `QUARANTINE`, thùng tốt → hàng chờ cất lại | *(cuối)* | Quản lý kho |

```mermaid
stateDiagram-v2
    state "Ready to Dispatch" as ReadyToDispatch
    state "Handed Over" as HandedOver
    state "Delivered with Exceptions" as DeliveredWithExceptions
    state "Delivery Failed" as DeliveryFailed

    [*] --> ReadyToDispatch: Đã kiểm thùng / tách khi chốt kế hoạch (mỗi xe một shipment) hoặc tách kiện để lại
    ReadyToDispatch --> HandedOver: Xe của shipment đã phân xe và tài xế, in bộ chứng từ, xác nhận bàn giao
    ReadyToDispatch --> Cancelled: Huỷ trước bàn giao
    HandedOver --> Delivered: Tài xế ghi giao thành công (POD 1–5 file)
    HandedOver --> DeliveredWithExceptions: Tài xế ghi từng thùng nhận / từ chối / thiếu (POD)
    HandedOver --> DeliveryFailed: Tài xế ghi giao thất bại (lý do, 1–5 ảnh)
    DeliveryFailed --> Delivered: Quản lý kho sửa (lý do, 1–5 file)
    DeliveryFailed --> DeliveredWithExceptions: Quản lý kho sửa (lý do, 1–5 file)
    DeliveryFailed --> Returned: Chở về kho, xác nhận phiếu nhập Hàng hoàn
    Delivered --> DeliveryFailed: Quản lý kho sửa (lý do, 1–5 file)
    Delivered --> DeliveredWithExceptions: Quản lý kho sửa (lý do, 1–5 file)
    DeliveredWithExceptions --> Delivered: Quản lý kho sửa (lý do, 1–5 file)
    DeliveredWithExceptions --> DeliveryFailed: Quản lý kho sửa (lý do, 1–5 file)
    Delivered --> [*]
    DeliveredWithExceptions --> [*]
    Returned --> [*]
    Cancelled --> [*]
    note right of Returned
        Sale quyết giao lại trên ca giao thất bại (17 BR-43)
        thì hàng đi bằng shipment mới của cùng đơn, cùng đợt
    end note
```

### 5.2. Chuyến bàn giao (Load)

*(✅ Đã chốt 10/12/2026 — XR-2; thay `Vehicle Booked` bằng `Assigned`, thêm `Completed`.)*

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Planned` | Một xe của kế hoạch đã chốt; đã có **mã chuyến**; chưa phân xe | → `Assigned` (phân xe & tài xế — BR-49), → `Cancelled` (theo kế hoạch; hoặc **bỏ xe khỏi kế hoạch** khi mọi xe khác đã rời kho — BR-14) | Hệ thống (khi chốt kế hoạch) |
| `Assigned` — Đã phân xe | Đã phân **xe** và **tài xế** của kho; tài xế thấy chuyến trên app. **In bộ chứng từ** và **gỡ lô khỏi xe** (BR-40) làm ở trạng thái này, không đổi trạng thái | → `Dispatched` (in bộ chứng từ + tick đủ + xác nhận bàn giao; tài xế ký nhận), → `Planned` (**bỏ phân xe**, bắt buộc lý do), → `Cancelled` (theo kế hoạch) | Dispatch Staff / Quản lý kho |
| `Loading` | *(✅ 04/12/2026: không còn bước "Bắt đầu xếp xe" nên không chuyến mới nào vào trạng thái này; giữ cho dữ liệu cũ.)* | → `Dispatched` (in bộ chứng từ + tick đủ + xác nhận bàn giao) | Dispatch Staff |
| `Dispatched` | Đã xác nhận bàn giao, xe rời kho; tài xế bấm mốc hành trình và ghi kết quả giao từng shipment (không đổi trạng thái chuyến) | → `Completed` (tài xế bấm "Về kho" khi mọi shipment đã có kết quả — BR-55) | Dispatch Staff (vào); tài xế (ra; Quản lý kho nhập thay — ⚠️ GT-16) |
| `Completed` — Đã về kho *(✅ 10/12/2026)* | Xe đã về kho xuất, mọi shipment trên chuyến đã có kết quả; **xe và tài xế rảnh lại**; hàng mang về nhập phiếu Hàng hoàn ([03](../03-receipt/README.md)) | *(cuối)* | Tài xế |
| `Cancelled` | Huỷ, có lý do; shipment & kiện trở lại khu `DISPATCH`; xe và tài xế (nếu đã phân) rảnh lại. *(04/12/2026: bỏ "khoá tới khi quét dỡ" — không còn huỷ có kiểm soát)* | *(cuối)* | Theo kế hoạch (Dispatch Staff / Quản lý kho); Quản lý kho / System Admin (bỏ xe `Planned` khỏi kế hoạch) |

```mermaid
stateDiagram-v2
    [*] --> Planned: Chốt kế hoạch (mỗi xe một chuyến, sinh mã chuyến)
    Planned --> Assigned: Phân xe và tài xế
    Assigned --> Planned: Bỏ phân xe (có lý do)
    Assigned --> Assigned: Gỡ lô khỏi xe (tính lại sơ đồ xe, in lại bộ chứng từ)
    Assigned --> Dispatched: In bộ chứng từ + tick đủ + Xác nhận bàn giao
    Loading --> Dispatched: In bộ chứng từ + tick đủ + Xác nhận bàn giao
    Dispatched --> Completed: Tài xế bấm Về kho (mọi shipment đã có kết quả)
    Planned --> Cancelled: Theo kế hoạch / bỏ xe khỏi kế hoạch
    Assigned --> Cancelled: Theo kế hoạch
    Completed --> [*]
    Cancelled --> [*]
    note right of Loading
        Chỉ còn ở dữ liệu cũ (trước 04/12/2026)
    end note
```

**Bỏ xe khỏi kế hoạch** áp dụng cho xe còn `Planned` (chưa phân xe) khi mọi xe khác đã rời kho: chuyến `Cancelled`, kế hoạch `Dispatched`, kiện chờ kế hoạch mới (BR-14) *(Quyết định 02/11/2026)*. Xe đã phân không đi được thì **bỏ phân xe** (về `Planned`) hoặc **gỡ lô khỏi xe** (BR-40).

`Planned` → `Assigned` cần xe và tài xế hợp lệ, không trùng (BR-49); không cần lịch hẹn nhận hàng *(bỏ 11/12/2026)*. `Assigned` → `Dispatched` cần **bộ chứng từ đã in cho nội dung hiện tại và tick đủ** (BR-18). `Dispatched` → `Completed` cần mọi shipment trên chuyến đã có kết quả (BR-55).

> ⚠️ Giả định (chuyển đổi dữ liệu khi áp dụng XR-2): chuyến đang `Vehicle Booked` (đặt xe thuê ngoài) lúc áp dụng **về `Planned`**, thông tin đặt xe cũ (mã vận đơn, giá, biển số, tài xế, file vận đơn) giữ chỉ đọc, phải phân xe & tài xế lại; chuyến `Dispatched` trước ngày áp dụng không có tài xế trên app thì Quản lý kho nhập thay kết quả và "Về kho" (GT-16). Xem [open-questions](../../open-questions/README.md) §M.

### 5.3. Kế hoạch chuyến xe (Load Plan)

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Draft` | Đang chọn kiện, loại xe, chế độ chọn xe | → `Planned`, → `Cancelled` | Dispatch Staff |
| `Planned` | Đã có phương án xếp; xem 3D, chỉnh tay & tính lại từng xe; xác nhận để lại kiện không xếp được | → `Planned` (chỉnh tay, lưu bản tính thử — kể cả đổi kiện / loại xe / chế độ), → `Draft` (đổi kiện / loại xe / chế độ khi kế hoạch chưa có xe), → `Confirmed`, → `Cancelled` | Dispatch Staff / Load Planner |
| `Confirmed` | Đã chốt; khoá danh sách kiện & sơ đồ; mỗi xe một chuyến bàn giao; shipment nằm trên nhiều xe đã tách — mỗi xe một shipment (BR-56, *✅ 11/12/2026*); mở lại / huỷ không gộp lại shipment đã tách | → `Dispatched` (mọi xe bàn giao & rời kho, hoặc **bỏ xe** `Planned` còn lại khỏi kế hoạch), → `Planned` (mở lại, có lý do, khi chưa xe nào bàn giao), → `Cancelled` (có lý do, khi chưa xe nào bàn giao) | Dispatch Staff; bỏ xe: Quản lý kho, System Admin |
| `Dispatched` | Mọi xe đã xác nhận bàn giao & rời kho (xe `Planned` không có xe thay thì đã bị bỏ khỏi kế hoạch) | *(cuối)* | Hệ thống |
| `Cancelled` | Huỷ; kiện trở lại khu `DISPATCH` chờ kế hoạch khác | *(cuối)* | Dispatch Staff / Quản lý kho / System Admin |

**Kiện được trả khỏi kế hoạch vì:**

| Lý do | Ý nghĩa |
|-------|---------|
| `INPUTS_CHANGED` | Đổi danh sách kiện / loại xe / chế độ |
| `LEFT_BEHIND` | Kiện không xếp được, đã xác nhận để lại |
| `PLAN_CANCELLED` | Kế hoạch bị huỷ |
| `VEHICLE_DROPPED` | Xe `Planned` bị bỏ khỏi kế hoạch khi các xe khác đã rời kho *(Quyết định 02/11/2026)* |
| `REMOVED_FROM_VEHICLE` | Lô bị gỡ khỏi xe đã phân qua **"Gỡ lô khỏi xe"** (thùng hư hỏng, đơn đang treo, đơn chưa thu đợt…); trả về khu `DISPATCH` chờ kế hoạch khác *(✅ Đã chốt 2026-11-05; từ 04/12/2026 qua "Gỡ lô khỏi xe", BR-40 — không còn qua huỷ có kiểm soát)* |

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

*(Bỏ — Quyết định 02/12/2026: không còn ngân sách chuyến, ngưỡng và yêu cầu duyệt vượt ngân sách; từ 10/12/2026 không còn giá chuyến xe — XR-6, BR-32.)*


---

## 6. Ràng buộc nghiệp vụ (Business Rules) & Edge case

### Business rules

- **BR-01:** Chỉ bàn giao / đưa vào kế hoạch chuyến xe các thùng **đã kiểm & dán nhãn giao hàng** ([08](../08-packing/README.md)) thuộc shipment `Ready to Dispatch`, có khối lượng và kích thước theo quy cách thùng, **mã nhãn vận chuyển bản mới nhất đã in** (không còn quét — *04/12/2026*).
- **BR-02:** **Nguồn kết quả giao** *(cập nhật 02/12/2026 — bỏ webhook, gọi API và nhập file; ✅ 10/12/2026 — XR-3: tài xế ghi trên app)*.
  - `Delivered` / `Delivered with Exceptions` / `Delivery Failed` do **tài xế** của chuyến ghi trên app, tại điểm giao, từng shipment, **một lần** (bản ghi giao — BR-50, BR-54). **Quản lý kho** của kho xuất **sửa** kèm lý do và 1–5 file khi sai, **nhập thay** khi tài xế không dùng được app (⚠️ GT-16). `Returned` do hệ thống ghi khi Quản lý kho xác nhận phiếu Hàng hoàn ([03](../03-receipt/README.md)).
  - Căn cứ ghi là **biên bản giao nhận đã ký** (POD): `Delivered` và `Delivered with Exceptions` ghi **nội dung bảo lưu** của khách (nếu có); `Delivered with Exceptions` ghi thêm kết quả **từng thùng**. Khách không xác nhận nhận hàng trên cổng khách hàng.
  - Mỗi lần ghi lưu người, thời điểm, cờ "nhập thay".
  - Hệ thống **không gọi API** bên ngoài, **không nhận webhook**, không nhập kết quả giao từ file.
- **BR-03:** Đơn chỉ chuyển `Shipped` khi **tất cả kiện** của đơn (mọi đợt giao) đã `Handed Over`. Còn phần chưa giao thì đơn ở `Partially Fulfilled`; điều này xảy ra khi đơn có **lịch giao nhiều đợt** ([14](../../ecommerce/14-cart-and-order/README.md) BR-23), hoặc khi đơn được Sale cho phép giao một phần.
- **BR-04:** **Chặn bàn giao theo hợp đồng.** Shipment của đơn chỉ được bàn giao khi:
  - **đợt thanh toán mốc `BEFORE_DELIVERY`** áp cho shipment đã `Paid` ([15](../../ecommerce/15-payment/README.md)): đợt **không gắn đợt giao** áp cho mọi shipment của đơn; đợt **gắn đợt giao *k*** chỉ áp cho shipment của đợt *k*. Đợt `Partially Paid` vẫn bị chặn. *(✅ 2026-12-05 — [open-questions D147](../../open-questions/README.md))* Ngoại lệ: đợt giao *k* Sale **cho phép giao trước khi trả** (bắt buộc lý do) — các đợt gắn đợt giao *k* không chặn shipment của đợt *k*; đợt không gắn đợt giao vẫn chặn; bàn giao không theo đợt giao không dùng lần cho phép. Các đợt thanh toán vẫn là nợ ([15](../../ecommerce/15-payment/README.md) §4.14, BR-32). Đợt `AFTER_DELIVERY` không chặn bàn giao. Hệ thống **không thu tiền khi giao** (không có thu hộ). *(Đã chốt 2026-11-04.)* *(Quyết định 02/12/2026 (tối): giữ nguyên chặn bàn giao khi đợt trả trước chưa thu — không chuyển thành cảnh báo. Lý do chặn hiện kèm liên kết tới màn hình đợt thanh toán của đơn, hiện cho người có quyền xem đợt thanh toán.)*

  **Ngày bắt đầu cửa sổ giao không phải điều kiện bàn giao** ([17](../../ecommerce/17-order-management/README.md) BR-29) *(Quyết định 02/12/2026 (tối); trước đó từng chặn ở bước xác nhận bàn giao)*: shipment của đợt giao chưa tới cửa sổ giao vẫn bàn giao được, hệ thống **không chặn và không cảnh báo**. Khách đồng ý nhận sớm thì Sale dời cửa sổ giao ([17](../../ecommerce/17-order-management/README.md) BR-28).

  > ✅ Đã chốt 2026-11-05, cập nhật 2026-11-07: với đơn giao nhiều lần, đợt `BEFORE_DELIVERY` **không gắn đợt giao** phải thu trước **lần bàn giao đầu tiên**; từ 2026-11-07 đợt **gắn được với một đợt giao** và chỉ chặn đợt đó (trước đây là phạm vi sau). Xem [open-questions D23, D37](../../open-questions/README.md).
- **BR-05:** Trạng thái đơn phía khách hàng phản ánh trạng thái shipment. Nhiều kiện → hiển thị trạng thái tổng hợp (ví dụ "giao một phần"; giao thất bại hiện theo đợt). Khách xem, theo từng xe, chỉ **mã chuyến, biển số, tên tài xế, mốc hành trình** (tài xế bấm — BR-51) và kết quả giao *(✅ 10/12/2026 — XR-2, XR-4)*; không xem POD, ảnh, sự cố vận chuyển.
- **BR-06:** Hàng mang về kho (thùng bị từ chối, shipment giao thất bại chở về) nhập lại **chỉ qua [03](../03-receipt/README.md) phiếu loại Hàng hoàn** (không cộng thẳng tồn): chỉ nhận thùng thuộc shipment, nhập thẳng vào khu `QUARANTINE`; phiếu **chỉ nhập hàng**, không động tới tiền; Quản lý kho quyết định gỡ cách ly hoặc ghi giảm có duyệt ([20](../20-inventory-control/README.md)) — thùng hư ghi giảm tham chiếu sự cố vận chuyển (BR-53) *(✅ 10/12/2026 — GT-8)*.
- **BR-07:** **09 không tính phí thu của khách và không tính chi phí chuyến xe** *(✅ Đã chốt 2026-11-05; chốt lại 2026-12-01; ✅ 10/12/2026 — XR-6)*. Phí thu khách là **dòng phí vận chuyển** trên báo giá / đơn / hợp đồng ([14](../../ecommerce/14-cart-and-order/README.md) BR-20), thu theo các đợt thanh toán ([15](../../ecommerce/15-payment/README.md)) — bỏ ở đợt riêng (⚠️ [open-questions GT-23](../../open-questions/README.md)). Xe và tài xế là của công ty: không có cước, giá thuê hay chi phí chuyến nội bộ. **Phí giao thất bại / giao lại** do Sale nhập trên ca giao thất bại, hệ thống **không gợi ý số**; là **phí dịch vụ có thuế GTGT** (Sale nhập số chưa thuế), không phải bồi thường *(✅ 10/12/2026 — [open-questions TT-5](../../open-questions/README.md))* ([17](../../ecommerce/17-order-management/README.md) BR-43, [15](../../ecommerce/15-payment/README.md) BR-35). **Không làm** báo cáo lợi nhuận đơn hàng (hệ thống không có giá vốn: đơn giá gia công đã bỏ, tồn kho không định giá) và **không có** bước kiểm giá trước ngày giao.

**Giao nguyên chuyến & Load Planning:**

- **BR-08:** **Mọi đơn giao bằng giao nguyên chuyến** ([17](../../ecommerce/17-order-management/README.md) BR-16); mọi shipment rời kho phải đi qua **kế hoạch chuyến xe** và một chuyến bàn giao sinh từ kế hoạch. Không có hình thức gửi kiện qua hãng *(✅ Đã chốt 2026-11-05)*.
- **BR-09:** Chỉ đưa vào kế hoạch **nguyên shipment** có đủ kích thước & khối lượng. Một kiện chỉ thuộc **tối đa một** kế hoạch chuyến xe chưa `Cancelled`. Một kế hoạch chỉ chứa shipment thuộc một kho; một kế hoạch / một xe chở được nhiều đơn — *(✅ Chốt lại 2026-12-01)* khi **công tắc ghép đơn tắt** (mặc định) thì chỉ nhiều đơn của **cùng một khách tới cùng một địa chỉ giao**; đơn của khách hoặc địa chỉ khác chỉ chung kế hoạch khi công tắc bật (BR-34). *(✅ 11/12/2026 — XR-7)* Shipment đưa vào nguyên, nhưng khi chốt kế hoạch mà thùng của nó nằm trên nhiều xe thì được tách — mỗi xe một shipment (BR-56).
- **BR-10:** Quy tắc xếp bắt buộc (ràng buộc cứng):
  - Kiện phải được đỡ **ít nhất 98% mặt đáy**; không lơ lửng, không chìa ra ngoài lòng thùng.
  - Tổng khối lượng các kiện trên một xe **không vượt tải trọng** của xe.
  - Kiện có cờ cho phép xoay được xoay theo **6 hướng**; kiện không cho phép xoay giữ nguyên hướng đặt.
  - **Chừa các góc gia cố** trên trần thùng.
  - Kiện chỉ đặt **vuông góc với các cạnh thùng**.
- **BR-11:** Chỉnh tay trên mô hình 3D vẫn phải thoả BR-10; vị trí vi phạm bị từ chối. Sau khi chỉnh, hệ thống tính lại xe bị chỉnh.
- **BR-12:** Số xe của một loại trong phương án **không vượt số xe sẵn có** của loại đó — *(✅ 10/12/2026 — XR-1)* số xe `AVAILABLE` của loại đó tại kho của kế hoạch (BR-48). Loại xe `Inactive` không được đề xuất cho kế hoạch mới.
- **BR-13:** Kế hoạch chỉ được `Confirmed` khi:
  - mọi kiện đã có vị trí, hoặc kiện không xếp được đã được xác nhận để lại;
  - không xe nào đang chờ tính lại.

  Không được để lại phần của đơn không cho giao một phần.
- **BR-14:** **Khoá kế hoạch từ khi xe đầu tiên bàn giao** *(✅ 04/12/2026 — thay "khoá từ khi bắt đầu xếp" và toàn bộ huỷ có kiểm soát; quyết định gốc 29/10 và 02/11/2026)*. Sau `Confirmed`, danh sách kiện và sơ đồ xếp bị khoá. **Chưa xe nào bàn giao:** mở lại về `Planned` (kèm lý do) hoặc huỷ kế hoạch; mở lại / huỷ làm huỷ các chuyến của kế hoạch, kể cả chuyến đã phân xe, đã in bộ chứng từ. **Từ khi có một xe đã `Dispatched`** (xe đã rời kho): **không mở lại, không huỷ cả kế hoạch**; xe còn lại không đi được thì **bỏ phân xe** rồi phân xe khác, hoặc **gỡ lô khỏi xe** (BR-40), hoặc **bỏ xe khỏi kế hoạch** (dưới đây).
  - **Bỏ:** huỷ có kiểm soát (cả kế hoạch hay một xe), quét dỡ kiện, "xác nhận không quét", chuyến `Planned` sinh lại từ huỷ có kiểm soát, mã lý do `XE_HONG` / `SAI_XE` / `KIEN_KHONG_VUA` / `KHAC` của huỷ có kiểm soát. Dữ liệu cũ (chuyến đã huỷ có kiểm soát, lý do `REMOVED_FROM_VEHICLE`) giữ trong lịch sử.
  - **"Bỏ xe khỏi kế hoạch"** *(Quyết định 02/11/2026 — giữ)* — dùng khi các xe khác đã rời kho và không có xe thay cho xe này:
    - Quyền riêng (mặc định gán **Quản lý kho** và **System Admin** — [00 §2.3](../../00-system-overview/README.md)); bắt buộc **mã lý do và ghi chú**. *(04/12/2026: quyền này chỉ còn bảo vệ "bỏ xe khỏi kế hoạch".)*
    - Chỉ cho xe `Planned` của kế hoạch `Confirmed`, khi **mọi xe còn lại đã `Dispatched`** (ít nhất một xe). Xe đã phân (`Assigned`) phải **bỏ phân xe trước**.
    - Kết quả: chuyến của xe đó `Cancelled` kèm mã + ghi chú, xe bị gỡ khỏi kế hoạch, kế hoạch chuyển `Dispatched`; kiện của xe đó được trả khỏi kế hoạch với lý do `VEHICLE_DROPPED` và chờ lập kế hoạch mới.
    - Bị từ chối nếu một kiện khác của cùng shipment đã rời kho trên xe đã `Dispatched` *(từ 11/12/2026 chỉ còn gặp ở kế hoạch đã có xe bàn giao trước ngày áp dụng — kế hoạch mới mỗi xe một shipment, BR-56)*; với đơn không cho giao một phần, bị từ chối nếu shipment khác của đơn đó đã rời kho.
- **BR-15:** Mỗi xe của kế hoạch là **một chuyến bàn giao** có biên bản riêng, chở **trọn** các shipment của riêng nó — không shipment nào nằm trên hai xe (BR-56, *✅ 11/12/2026*). Kế hoạch chỉ `Dispatched` khi **mọi xe** đã xác nhận bàn giao & rời kho.

**Chuyến bàn giao:**

- **BR-16:** Một chuyến thuộc **một kho**; xe và tài xế của chuyến thuộc cùng kho (BR-49) *(✅ 10/12/2026 — XR-2; 04/12/2026 — không gắn hãng)*. Kiện của xe / kho khác: **Thử quét** báo "Kiện xe khác ({mã chuyến})" (không ghi gì). Đổi xe hoặc tài xế chỉ bằng **bỏ phân xe** rồi phân lại, khi chuyến chưa bàn giao.
- **BR-17:** **Kiện là thùng LPN; không quét** *(✅ 04/12/2026 — thay LC-XEPXE: xếp xe không còn quét mã nhãn)*. Mỗi thùng có mã nhãn vận chuyển (`<mã đơn>-C<n>-V<v>`); bàn giao **không bắt quét kiện**; **Thử quét** chỉ báo thông tin, không ghi gì. Nhãn cũ vô hiệu ([08](../08-packing/README.md) BR-08). Kích thước, khối lượng và cờ cho phép xoay dùng cho bàn giao và Load Planning lấy từ quy cách thùng của SKU ([01](../01-product-creation/README.md), [08](../08-packing/README.md) BR-07); kho không đo lại.
- **BR-18:** **Xác nhận bàn giao là tất cả hoặc không** *(✅ 04/12/2026 — thay điều kiện quét đủ / đã ký)*:
  - **bộ chứng từ bàn giao đã in cho nội dung hiện tại** của chuyến (BR-37) và **đã tick đủ các chứng từ của lần in đó**;
  - chuyến **đã phân xe và tài xế** (BR-23) *(✅ 10/12/2026 — XR-2)*;
  - **không còn thùng "Cần in lại nhãn"** trên xe ([08](../08-packing/README.md) BR-08);
  - mọi shipment phải được đơn cho phép đi: đợt `BEFORE_DELIVERY` áp cho shipment đã thu (BR-04), không đang treo, không thiếu phần khi đơn không cho giao một phần (đủ phần còn lại trong kế hoạch). Ngày bắt đầu cửa sổ giao không phải điều kiện (BR-04).
  - Không còn: quét đủ kiện, xác nhận đã ký, người đại diện hãng, "Người ký là tài xế", mã biên bản.
- **BR-19:** Chuyến chỉ thay đổi qua kế hoạch (chốt, mở lại, huỷ), **phân xe / bỏ phân xe** (BR-49), **gỡ lô khỏi xe** (BR-40), bỏ xe khỏi kế hoạch (BR-14), xác nhận bàn giao (BR-18) hoặc tài xế bấm "Về kho" (BR-55). Không có huỷ chuyến riêng lẻ ngoài các đường này.
- **BR-20:** Ước tính tải **chỉ để tham khảo**; không chốt kế hoạch, không chặn kiểm thùng. *(✅ 2026-11-29)* Không bước nào của đơn chờ hay kiểm ước tính (BR-30).

**Mã chuyến, phân xe & mốc hành trình** *(✅ Đã chốt 2026-11-05; cập nhật 02/12/2026 — bỏ kết nối hãng và webhook; 04/12/2026 — bỏ danh mục hãng; ✅ 10/12/2026 — XR-2: bỏ đặt xe và mã vận đơn)*:

- **BR-21:** *(Bỏ — Quyết định 02/12/2026: không còn cấu hình kết nối hãng.)*
- **BR-22:** Mỗi chuyến có **một mã chuyến** duy nhất, sinh khi chốt kế hoạch (BR-24). *(Bỏ phần ghép sự kiện webhook theo mã chuyến — 02/12/2026; bỏ phiếu đặt xe — 10/12/2026, XR-2.)*
- **BR-23:** **Bàn giao chỉ khi chuyến đã phân xe và tài xế** *(✅ 10/12/2026 — XR-2; thay "bắt buộc có mã vận đơn trước khi xác nhận bàn giao" của 04/12/2026)*. Chuyến phải ở `Assigned` (xe và tài xế đã phân theo BR-49) thì mới in bộ chứng từ (BR-37) và xác nhận bàn giao (BR-18). Biển số, tên và điện thoại tài xế lấy từ danh mục xe và hồ sơ tài xế (BR-48), không nhập tay.
- **BR-24:** **Quy tắc mã chuyến** *(✅ 10/12/2026 — XR-2; thay "sửa mã vận đơn" — đã bỏ 04/12/2026)*. Mỗi chuyến **một mã chuyến** — mã duy nhất của chuyến, không còn mã vận đơn: dạng `<mã công ty>-<mã kho>-<YYMMDD>-<số thứ tự 3 chữ số>-<chữ số kiểm tra Luhn>`, ví dụ `SFC-HN-261210-007-4` (mã công ty cấu hình được, mặc định `SFC`; số thứ tự đếm theo kho trong ngày); **sinh khi chốt kế hoạch** (chuyến `Planned`); **duy nhất toàn hệ thống**, **không nhập tay, không sửa**; kiểm chữ số kiểm tra khi gõ / quét; in **mã vạch** trên biên bản bàn giao vận chuyển (§4.4). Khách thấy **mã chuyến, biển số, tên tài xế** (BR-05). Chuyến cũ giữ mã chuyến nội bộ, mã vận đơn và giá đã có, **chỉ đọc**.
- **BR-25:** *(Bỏ — 10/12/2026, XR-2: không còn nhập thông tin xe từ file; dữ liệu nhập cũ giữ chỉ đọc. Thay ⚠️ NC-11.)*
- **BR-26:** *(Bỏ — Quyết định 02/12/2026: không còn áp sự kiện webhook; kết quả giao — BR-02.)*
- **BR-27:** *(Bỏ — Quyết định 02/12/2026: không còn sự kiện hãng, nhật ký sự kiện và danh sách lỗi.)*
- **BR-28:** **File bắt buộc khi ghi kết quả** *(✅ Chốt lại 2026-12-04 — thay giả định E16 "POD tuỳ chọn"; ✅ 10/12/2026 — XR-3)*. **POD** (1–5 file, ảnh hoặc PDF) bắt buộc khi ghi `Delivered` hoặc `Delivered with Exceptions`; **1–5 ảnh bằng chứng** bắt buộc khi ghi `Delivery Failed`; **ảnh** bắt buộc cho mỗi thùng bị từ chối (BR-52); mọi lần **Quản lý kho sửa** kết quả (cả hai chiều) kèm 1–5 file chứng cứ, kể cả khi shipment đã có POD (§4.3). Backend từ chối khi thiếu file; cơ sở dữ liệu kiểm ở mỗi lần chuyển trạng thái mới; shipment đã `Delivered` trước 2026-12-04 mà không có POD giữ nguyên. **File vận đơn** bỏ (XR-2) — file cũ giữ chỉ đọc. Khách không xem POD, ảnh, file chứng cứ.
- **BR-29:** *(Bỏ — Quyết định 02/12/2026: không còn đặt xe qua API, kể cả gửi toạ độ.)*
- **BR-35:** *(Bỏ — Quyết định 02/12/2026: không còn giá tham khảo khi đặt xe.)*

**Ước tính tải** *(✅ Đã chốt 2026-11-29)*:

- **BR-30:** **Ai ước tính, ước tính cho gì, hết hiệu lực khi nào.** Ước tính tải theo đơn chỉ do **Quản lý kho của kho xuất** của đơn lập (theo phạm vi kho được gán — [00 §2.5.3](../../00-system-overview/README.md)), cho **cả đơn** hoặc **một đợt giao**; "ước tính thử" từ file Excel cũng chỉ Quản lý kho dùng. Sale không ước tính và không xem ước tính tải (Sale vẫn chọn kho xuất — [17](../../ecommerce/17-order-management/README.md) BR-22). Ước tính gắn với **kho xuất lúc ước tính**: Sale đổi kho xuất thì ước tính đó **hết hiệu lực** và phải ước tính lại ([17](../../ecommerce/17-order-management/README.md) BR-35). Ước tính ngân sách vận chuyển trên báo giá không phải ước tính tải (§4.0 bước 7).

  > Ghi chú tài liệu (2026-12-02): khi đưa `main` vào `develop`, quy tắc giá tham khảo khi đặt xe qua API (PR #72) đổi số thành **BR-35** (nay bỏ); BR-30 giữ nghĩa "ai ước tính tải" ([open-questions E27](../../open-questions/README.md)).

**Giao thất bại — nhóm lỗi** *(✅ Chốt lại 10/12/2026 — GT-1, GT-2, GT-9; thay "Hàng hoàn theo lỗi" của 2026-12-01, [open-questions D58](../../open-questions/README.md))*:

- **BR-31:** **Bỏ nhóm "lỗi do bên vận chuyển" — nhóm lỗi do Sale ghi** *(✅ 10/12/2026 — GT-1, GT-2)*. Với khách chỉ hai **nhóm lỗi**: **Do khách** (vắng / từ chối dù đã hẹn, địa chỉ sai do khách, không có người nhận, không nhận cả shipment vì thùng ngoài tiêu chí — *11/12/2026, GT-15*) và **Do bên bán** (gồm xe và tài xế của công ty: mất, hư trên đường, sai hàng, xe hỏng, tới trễ giờ đã hẹn với khách — hẹn ngoài hệ thống). Lý do tài xế ghi (§4.3 bước 5) chỉ là thông tin ban đầu; **Sale ghi nhóm lỗi** kèm ghi chú căn cứ trên ca giao thất bại ([17](../../ecommerce/17-order-management/README.md) BR-43). Mọi giao thất bại đi **một luồng chung** — ca giao thất bại, cờ "Giao thất bại — chờ xử lý", **không treo đơn** ([17](../../ecommerce/17-order-management/README.md) BR-42) — khác nhau ở ai chịu chi phí. **Bỏ** luật "tất toán ngay" cho mất / hư (đóng số lượng, hoàn tiền, gửi lại bằng đơn mới) và **bỏ** treo `DELIVERY_FAILED`; thiếu do bên bán đi thẻ "Giao thiếu N thùng" ([17](../../ecommerce/17-order-management/README.md) BR-41). Shipment cũ mang lý do `LOST` / `DAMAGED` hoặc đã xử lý theo luật cũ giữ nguyên, chỉ đọc. 09 **không tính** phí giao thất bại / giao lại (BR-07).

**Giá chuyến & ghép đơn** *(✅ Đã chốt 2026-12-01 — [open-questions D61, D62](../../open-questions/README.md); cập nhật 02/12/2026, 10/12/2026)*:

- **BR-32:** *(Bỏ — 10/12/2026, XR-2, XR-6: không còn giá đặt xe, không tính chi phí chuyến xe. Giá đã lưu trên chuyến cũ giữ chỉ đọc.)*
- **BR-33:** *(Bỏ — Quyết định 02/12/2026: không còn duyệt vượt ngân sách chuyến, không còn ngưỡng duyệt.)*
- **BR-34:** **Công tắc "cho ghép đơn trên xe".** Cấu hình chung, **System Admin** bật / tắt (có nhật ký: trước, sau, người, thời điểm, ghi chú), **mặc định tắt**; người lập kế hoạch và Quản lý kinh doanh xem được giá trị. **Tắt**: một kế hoạch chuyến xe chỉ gồm hàng của **một khách tới một địa chỉ giao** — "cùng địa chỉ" là cùng khách, cùng phường / xã, tỉnh / thành và cùng dòng địa chỉ (bỏ qua khác biệt khoảng trắng, chữ hoa / thường; không xét người nhận, điện thoại, toạ độ — ⚠️ [open-questions D71](../../open-questions/README.md)); nhiều đơn của cùng khách tới cùng địa chỉ vẫn đi chung được. **Bật**: chạy như trước (nhiều khách, nhiều điểm giao trên một xe). Mỗi kế hoạch **chụp giá trị công tắc lúc lập** và giữ suốt đời kế hoạch; đổi công tắc chỉ áp cho **kế hoạch lập mới** (kế hoạch có trước khi có công tắc coi như bật). Quy tắc được **chặn ở hệ thống** khi tạo kế hoạch và khi sửa danh sách kiện, không chỉ ở màn hình; danh sách shipment chọn được cho một kế hoạch đã có shipment chỉ còn shipment cùng khách, cùng địa chỉ. Lý do: chủ dự án muốn chạy "một chuyến, một khách, một địa chỉ" nhưng giữ khả năng ghép để đổi nhanh nếu cần.

**Mốc hành trình** *(Quyết định 02/12/2026; ✅ 10/12/2026 — XR-4)*:

- **BR-36:** *(Thay bởi BR-51 — 10/12/2026, XR-4: mốc do tài xế bấm trên app, không còn Quản lý kho ghi `PICKED_UP` / `IN_TRANSIT`; mốc cũ giữ chỉ đọc.)*

**Bộ chứng từ bàn giao, Phiếu xuất kho, biên bản, gỡ lô** *(✅ Đã chốt 04/12/2026 — [open-questions §J](../../open-questions/README.md))*:

- **BR-37:** **Bộ chứng từ bàn giao.** Một PDF theo thứ tự: **Phiếu xuất kho 02-VT** từng đơn trên xe (theo mã đơn) → **biên bản bàn giao** → **biên bản giao nhận** từng shipment trên xe này — mỗi shipment chỉ trên một xe (BR-56, *✅ 11/12/2026*) — (theo mã đơn, mã shipment) → **sơ đồ xếp** của xe; **mỗi tờ một bản**. In khi chuyến `Assigned` (đã phân xe và tài xế — BR-23); sau `Dispatched` vẫn in được **bản sao**; không in khi `Planned` / `Cancelled`. Mỗi lần in ghi người in, lúc in, danh sách chứng từ (chỉ ghi thêm). **In lại bắt buộc** khi **lô / kiện trên xe**, **địa chỉ giao** của một đơn, **xe** hoặc **tài xế** đổi sau lần in (bỏ phân xe rồi phân lại); **in lại nhãn thùng không bắt buộc** in lại bộ. Chưa in, hoặc in cũ → không xác nhận bàn giao được (BR-18); màn hình ghi "Chưa in bộ chứng từ" / "Chuyến đã đổi — in lại". Chỉ làm trên web; mobile chỉ tick và xác nhận khi web đã in.
- **BR-38:** **Phiếu xuất kho 02-VT.** Mẫu 02-VT theo Thông tư 99/2025/TT-BTC, trình bày như phiếu 01-VT đã có của hệ thống. **Số** `<mã chuyến>/<mã đơn>`; **người nhận hàng** = tài xế; **bộ phận** = **"Xe <biển số>"** *(✅ 04/12/2026 — thay "hãng + biển số")*; **lý do xuất kho** "Xuất bán theo đơn hàng …, hợp đồng số …, đợt giao …"; **ngày** = ngày in; mỗi SKU của đơn trên xe một dòng (số thùng, số cái); **đơn giá, thành tiền để trống**. **Kế toán chưa có quyền** xem / in; **không hiện** ở chứng từ giao hàng của đơn cho Sale ([17](../../ecommerce/17-order-management/README.md)). Quyền in / xem theo quyền chuyến bàn giao, không thêm mã quyền mới.
- **BR-39:** **Biên bản bàn giao vận chuyển và Excel** *(✅ 04/12/2026)*. Tiêu đề **"BIÊN BẢN BÀN GIAO VẬN CHUYỂN"**; ô ký chỉ **Kho** và **Tài xế** (không còn ô đại diện hãng); **mã chuyến in kèm mã vạch** *(✅ 10/12/2026 — XR-2, thay mã vận đơn)*. Biên bản bàn giao của chuyến xuất **PDF và Excel** (kiện nhóm theo đơn; một sheet theo đơn, một sheet chi tiết kiện). **Chỉ biên bản bàn giao có Excel** — 02-VT, biên bản giao nhận và sơ đồ xếp chỉ PDF.
- **BR-40:** **Gỡ lô khỏi xe** *(XUAT5-GOLO)*. Chuyến `Assigned` (đã phân xe) của kế hoạch `Confirmed`, **trước khi bàn giao** (kể cả khi xe khác của kế hoạch đã đi): Dispatch Staff / Quản lý kho gỡ một hoặc vài lô khỏi xe, bắt buộc xác nhận, ghi chú tuỳ chọn. Kết quả: lô **rời xe và kế hoạch** (lý do `REMOVED_FROM_VEHICLE`), kiện về khu `DISPATCH` chờ kế hoạch khác; **chỉ xe đó được tính lại sơ đồ**; chuyến **giữ phân xe và trạng thái**; **bộ chứng từ phải in lại** (BR-37). **Từ chối khi:** (a) lô có kiện trên xe khác của kế hoạch (409 `LOAD_REMOVAL_SPLITS_SHIPMENT`) — *từ 11/12/2026 chỉ còn gặp ở kế hoạch chốt trước ngày áp dụng (BR-56)*; (b) đơn **không cho giao một phần** mà phần còn lại của đơn vẫn trong kế hoạch → 409 `ORDER_PARTIAL_SHIPMENT_NOT_ALLOWED` (nêu đơn), nên phải gỡ **mọi lô của đơn đó trong kế hoạch** cùng một lần — nếu một lô của đơn nằm trên xe khác thì bị từ chối, trừ khi Sale cho phép giao một phần (giữ luật của huỷ có kiểm soát cũ); (c) gỡ hết lô của xe — dùng "Bỏ phân xe" (rồi "Bỏ xe khỏi kế hoạch" nếu cần — BR-14, chỉ áp cho xe `Planned`); (d) sơ đồ tính lại không xếp đủ kiện còn lại. Chỉ làm trên web.

- **BR-41:** **Tính thử rồi mới lưu** *(✅ 04/12/2026 — XEP-THU)*. Với kế hoạch đã có xe, tính lại cả kế hoạch, tính lại một xe, đưa kiện từ khay vào xe và đổi lô / loại xe / chế độ chỉ cho **bản thử**; bố cục đang lưu (kể cả chỉnh tay) không đổi cho tới khi bấm "Lưu kết quả này". "Đổi loại xe / chế độ" đổi loại xe và chế độ của **cả kế hoạch** nên là bản thử của cả kế hoạch. Bản thử chỉ lưu được khi kế hoạch **chưa đổi** từ lúc tính thử và còn hạn (**30 phút**); nếu không, hệ thống từ chối và phải tính thử lại. Chỉ người tính thử lưu được bản đó; quyền như tính xếp xe. Lần tính đầu của kế hoạch chưa có xe lưu ngay. Chỉnh tay 3D lưu bằng "Lưu bố cục" (BR-11). Các nút tính giữ tên cũ; "Lưu kết quả này" là nút chính. Hệ thống không chặn các lời gọi lưu trực tiếp cũ.

- **BR-42:** **Form phân xe & tài xế** *(✅ 10/12/2026 — XR-2; thay "form ghi nhận đặt xe không có hãng" của 04/12/2026)*. Chọn **xe** trong danh mục xe của kho (đúng loại xe của kế hoạch, `AVAILABLE`, không ở chuyến khác chưa xong) và **tài xế** (`DRIVER` của kho, đang làm, không ở chuyến khác chưa xong) (BR-48, BR-49); ghi chú tuỳ chọn. Form **hiện chỉ đọc** loại xe, kích thước thùng xe (dài × rộng × cao, mm) và tải trọng; chỉ đổi loại xe bằng "Đổi loại xe / chế độ" trong kế hoạch (BR-41). **Không có** ô giá, ô biển số / tài xế gõ tự do, ô hãng; không sinh mã (mã chuyến đã có từ khi chốt kế hoạch — BR-24). Không có danh mục hãng (bỏ 04/12/2026, NC-3).
- **BR-43:** *(Bỏ — 11/12/2026, GN-5: lịch hẹn nhận hàng do người làm ngoài hệ thống (gọi điện, Zalo…); hệ thống không ghi lịch hẹn, không chặn phân xe, không in trên biên bản giao nhận, khách không xác nhận trên cổng; shipment giao lại không cần lịch hẹn mới. Giả định GN-10 không còn áp dụng. Khách vắng / từ chối dù đã hẹn vẫn là **lỗi do khách** — Sale ghi căn cứ trong ghi chú của ca giao thất bại (BR-31, [17](../../ecommerce/17-order-management/README.md) BR-43).)*
- **BR-44:** **Chuyển rủi ro tại địa chỉ giao** *(✅ 10/12/2026 — GN-1; Luật Thương mại 2005 Điều 57; lời văn cập nhật theo XR-0, GT-2)*. Rủi ro mất mát, hư hỏng của thùng hàng chuyển sang khách **khi người nhận của khách ký biên bản giao nhận tại địa chỉ giao**, cho các thùng ghi **nhận**. Trước thời điểm đó — trong kho, trên xe của công ty, thùng thiếu, thùng bị từ chối vì hư — rủi ro thuộc **bên bán**: bên bán vẫn nợ khách phần hàng đó, trả bằng **giao bù hoặc bớt** ([17](../../ecommerce/17-order-management/README.md) BR-41) hoặc giao lại ([17](../../ecommerce/17-order-management/README.md) BR-43); trách nhiệm của tài xế, bảo hiểm xử lý **ngoài hệ thống**, hệ thống lưu **sự cố vận chuyển** (BR-53). In thành điều khoản trên hợp đồng mẫu ([14](../../ecommerce/14-cart-and-order/README.md) BR-50).
- **BR-45:** **Kiểm hàng khi nhận** *(✅ 10/12/2026 — GN-2; Luật Thương mại 2005 Điều 44)*. Người nhận đếm số thùng theo biên bản giao nhận và xem ngoại quan, không mở thùng; bất thường phải **ghi bảo lưu** lên biên bản, có chữ ký tài xế. Biên bản không ghi bảo lưu = khách đã nhận **đủ số thùng, nguyên vẹn bên ngoài**: khiếu nại sau đó về thiếu thùng hoặc thùng hư bên ngoài không được nhận. Lỗi **bên trong thùng** (in sai, lỗi sản xuất, thiếu cái) khiếu nại bằng **hồ sơ khiếu nại** trong **thời hạn khiếu nại** của hợp đồng ([17](../../ecommerce/17-order-management/README.md) §4.10, BR-44, BR-45 — *✅ 10/12/2026, KN-2, KN-3*). Tiêu chí từ chối thùng tại chỗ: BR-52.
- **BR-46:** **Đã giao, có ngoại lệ** *(✅ 10/12/2026 — GN-3, GT-10, GT-11)*. Shipment `Delivered with Exceptions` khi biên bản đã ký có ít nhất một thùng nhận và ít nhất một thùng từ chối hoặc thiếu; tài xế ghi trong một bước: kết quả từng thùng (`RECEIVED` / `REFUSED` kèm lý do theo tiêu chí và ảnh — BR-52 / `MISSING`), nội dung bảo lưu, POD bắt buộc. Phần đã giao và hoá đơn tính theo số thùng nhận; thùng `REFUSED` nhập lại qua phiếu Hàng hoàn ([03](../03-receipt/README.md)), chỉ nhận đúng các thùng đó; thùng `MISSING` hoặc từ chối do hư bắt buộc có sự cố vận chuyển (BR-53). Thiếu do bên bán (`WET` / `TORN` / `CRUSHED` / `WRONG_ITEM` / `MISSING`) → thẻ "Giao thiếu N thùng" ([17](../../ecommerce/17-order-management/README.md) BR-41); ~~thùng `CUSTOMER_OTHER` → ca giao thất bại ([17](../../ecommerce/17-order-management/README.md) BR-43)~~ *(bỏ 11/12/2026 — GT-15: mọi thùng từ chối / thiếu đều do bên bán)*. Đợt giao chưa **Đã giao** tới khi phần thiếu được xử lý ([17](../../ecommerce/17-order-management/README.md) BR-40).
- **BR-47:** ~~**Không dung sai số lượng với khách**~~ **Giao đúng số thùng; dung sai số lượng chỉ là ngưỡng thiếu nhỏ** *(✅ 10/12/2026 — GN-4; ✅ 11/12/2026 — thay phần "bỏ ô dung sai", GT-18, GT-27)*. Mỗi đợt giao phải giao **đúng số thùng** trên hợp đồng; hệ thống không có tỷ lệ cộng / trừ cho khách và không tính tiền theo số lệch. ~~Hợp đồng không có ô dung sai số lượng.~~ Hợp đồng có ô **"Dung sai số lượng (%)"** (0–10%, Sale nhập — [14](../../ecommerce/14-cart-and-order/README.md) BR-50), chỉ dùng khi giao: số thùng **thiếu do bên bán** của một shipment **≤ dung sai** (tính theo % số thùng của shipment, làm tròn xuống) → bắt buộc **bớt**, không hỏi khách; trên dung sai → ~~khách chọn trên thẻ~~ Sale ghi theo thoả thuận với khách *(14/12/2026 — GT-43)* trên thẻ "Giao thiếu N thùng" ([17](../../ecommerce/17-order-management/README.md) BR-41). Hợp đồng ký trước 10/12/2026 không áp dung sai làm ngưỡng — mọi lần thiếu đều qua thẻ (GT-27). Lệch số lượng chỉ là việc giữa công ty và đơn vị sản xuất khi nhận hàng vào kho: không nhận vượt số thùng của Đơn sản xuất ([03](../03-receipt/README.md) BR-02), thiếu thì đi luồng "Đơn thiếu N thùng" ([17](../../ecommerce/17-order-management/README.md) §4.14).

**Đội xe riêng, kết quả giao trên app, ~~giao lại tại chỗ~~ giao thất bại** *(✅ Đã chốt 10/12/2026 — [open-questions §M](../../open-questions/README.md), XR-1 … XR-5, GT-3, GT-10; 11/12/2026 — bỏ giao lại tại chỗ)*:

- **BR-48:** **Danh mục xe & tài xế** *(XR-1)*.
  - **Xe (`Vehicle`)**: biển số (**duy nhất**), loại xe (danh mục loại xe), **kho trực thuộc**, trạng thái `AVAILABLE` (Sẵn sàng) / `MAINTENANCE` (Bảo dưỡng) / `INACTIVE` (Ngưng), ghi chú. **Quản lý kho của kho đó** khai báo / sửa; lưu nhật ký sửa.
  - **Danh mục loại xe** giữ kích thước thùng, tải trọng; **bỏ giá thuê và số chiếc sẵn có** — số xe sẵn có của một loại = số xe `AVAILABLE` của loại đó tại kho (BR-12).
  - **Tài xế** là người dùng role **`DRIVER` — Tài xế**, tài khoản tạo theo quy trình tạo người dùng chung ([00 §2.5](../../00-system-overview/README.md)); **hồ sơ tài xế** (`DriverProfile`): kho, hạng bằng lái, điện thoại, trạng thái Đang làm / Ngưng — Quản lý kho khai báo cho kho mình.
  - Tài xế dùng **app di động**; **chỉ thấy chuyến được phân cho mình** (mã chuyến, xe, danh sách shipment, địa chỉ giao, người nhận của đơn, số thùng / LPN, chứng từ); **không thấy giá, đơn khác, tồn kho**.
  - ⚠️ Giả định: xe đang ở chuyến `Assigned` / `Dispatched` chưa `Completed` **không đổi được** sang `MAINTENANCE` / `INACTIVE` (tài xế: sang Ngưng) cho tới khi bỏ phân xe hoặc chuyến `Completed`. Xem [open-questions](../../open-questions/README.md) §M.
- **BR-49:** **Phân xe & chặn trùng** *(XR-2)*. Dispatch Staff / Quản lý kho phân cho chuyến `Planned` một **xe** đúng **loại xe của kế hoạch**, `AVAILABLE`, **cùng kho xuất**, và một **tài xế** `DRIVER` của kho, **đang làm** → chuyến `Assigned`. **Chặn trùng**: một xe / một tài xế không được phân cho chuyến khác khi đang ở một chuyến `Assigned` hoặc `Dispatched` chưa `Completed` (⚠️ Giả định: chặn theo chuyến, không có lịch theo khung giờ — [open-questions GT-22](../../open-questions/README.md)). **Bỏ phân xe**: `Assigned` → `Planned`, **bắt buộc lý do**, chỉ trước khi bàn giao. Xe và tài xế rảnh lại khi chuyến `Completed` / `Cancelled` hoặc bỏ phân xe. Mọi lần phân / bỏ phân lưu người, thời điểm, lý do.
- **BR-50:** **Tài xế ghi kết quả trên app; Quản lý kho sửa / nhập thay** *(XR-3; thay GN-7)*. Với từng shipment, tại điểm giao, tài xế ghi: **POD** (biên bản giao nhận đã ký, 1–5 ảnh / PDF, **bắt buộc khi có thùng nhận**); **từng thùng** nhận / từ chối / thiếu; **nội dung bảo lưu**; ảnh thùng bị từ chối (BR-52); giao thất bại thì **lý do** + **1–5 ảnh bằng chứng (bắt buộc)** + ghi chú (tuỳ chọn, bắt buộc với `OTHER`). Mỗi shipment ghi **một lần** — một bản ghi giao *(11/12/2026)*; đã có kết quả thì tài xế không ghi lại (BR-55). **Quản lý kho** của kho xuất xem lại và **sửa** khi sai (lý do + 1–5 file — §4.3 bước 10). ⚠️ Giả định: tài xế không dùng được app (mất sóng, hỏng máy) thì Quản lý kho **nhập thay** từ biên bản giấy / ảnh tài xế gửi, hệ thống ghi rõ "nhập thay" ([open-questions GT-16](../../open-questions/README.md)).
- **BR-51:** **Mốc hành trình do tài xế bấm** *(XR-4; thay BR-36)*. Mốc **`DEPARTED`** (rời kho) theo chuyến, sau xác nhận bàn giao; **`ARRIVED`** (tới nơi giao) theo shipment, **một lần** *(11/12/2026 — bỏ giao lại tại chỗ)*; **`RETURNED`** (về kho) theo chuyến → `Completed` (BR-55). Chỉ tài xế được phân cho chuyến bấm (Quản lý kho nhập thay — ⚠️ GT-16); thời điểm là lúc bấm; chỉ ghi thêm, không sửa / xoá; **không GPS**. `DEPARTED` / `ARRIVED` không đổi trạng thái shipment / đơn. Khách thấy "xe đã rời kho", "đã tới nơi", kết quả (BR-05).
- **BR-52:** **Tiêu chí từ chối thùng** *(GT-10; ghi trong điều khoản giao nhận của hợp đồng — [14](../../ecommerce/14-cart-and-order/README.md) BR-50)*. Đơn vị là **nguyên thùng**: ruột hỏng một phần cũng trả cả thùng, không tách thùng. Lý do từ chối (tài xế **bắt buộc chọn + chụp ảnh**): `WET` (ướt / ẩm), `TORN` (rách, thủng), `CRUSHED` (biến dạng làm hỏng ly), `WRONG_ITEM` (sai SKU / nhãn) — lỗi do bên bán. Thùng **móp vỏ mà ly còn tốt**: khách **nhận** và ghi **bảo lưu**, khiếu nại sau bằng **hồ sơ khiếu nại** trong thời hạn khiếu nại của hợp đồng (mặc định 7 ngày từ ngày giao của shipment — *✅ 10/12/2026, KN-3*; [17](../../ecommerce/17-order-management/README.md) BR-44, BR-45). Thùng nghi ngờ: mở kiểm chung với tài xế, chụp ảnh. *(✅ 11/12/2026 — GT-15, thay giả định `CUSTOMER_OTHER`)* Không có lý do từ chối ngoài tiêu chí: khách muốn trả thùng ngoài tiêu chí thì **nhận** (ghi bảo lưu nếu muốn) rồi khiếu nại trong thời hạn khiếu nại, hoặc **không nhận cả shipment** → `Delivery Failed` lý do `REFUSED`, ca giao thất bại như thường ([17](../../ecommerce/17-order-management/README.md) BR-43; [open-questions GT-15](../../open-questions/README.md)); không có ca giao thất bại cho một phần shipment.
- **BR-53:** **Sự cố vận chuyển** *(XR-5)*. Hồ sơ `TransportIncident`: chuyến, xe, tài xế, shipment (nếu có), danh sách thùng (LPN), loại `LOST` (mất) / `DAMAGED` (hư) / `OTHER`, nguyên nhân, ảnh, người ghi, thời điểm. Tài xế hoặc Quản lý kho ghi; **bắt buộc** khi có thùng `MISSING` hoặc bị từ chối do hư (`WET` / `TORN` / `CRUSHED`) — **Quản lý kho phải có sự cố trước khi ghi giảm** các thùng đó ([20](../20-inventory-control/README.md) §4.3). Trách nhiệm tài xế, bảo hiểm xử lý **ngoài hệ thống**; hệ thống chỉ lưu hồ sơ. Với khách, đây vẫn là **lỗi do bên bán** (BR-31, BR-44).
- **BR-54:** **Không giao lại tại chỗ trên app; tài xế tự xử lý trước khi ghi** *(GT-3; ✅ 11/12/2026 — thay "Giao lại tại chỗ; chờ hay chở về quyết ngoài app")*. Mỗi shipment chỉ ghi kết quả **một lần** trên chuyến: `Delivered` / `Delivered with Exceptions` / `Delivery Failed`. Tới nơi mà khách chưa nhận được (vắng, hẹn lát nữa…) thì **tài xế tự xử lý ngoài app** — gọi khách, tự chờ — **rồi mới ghi kết quả**; app không có bước chờ giao lại, không có quyết định chờ hay chở về. `Delivery Failed` là **kết quả cuối** của shipment trên chuyến: hàng **theo xe về kho xuất**; không gửi kho tạm, không dỡ hàng ở kho khác. Giao lại chỉ bằng **shipment mới** qua ca giao thất bại ([17](../../ecommerce/17-order-management/README.md) BR-43). Hàng về: kho nhập phiếu Hàng hoàn ([03](../03-receipt/README.md)) → shipment `Returned`. ⚠️ Giả định: giao lại từ kho vùng (dỡ hàng vào kho khác) cần chuyển kho — ngoài phạm vi ([open-questions GT-24](../../open-questions/README.md)).
- **BR-55:** **Chuyến về kho — `Completed`** *(XR-2, XR-4)*. Tài xế bấm **"Về kho"** (`RETURNED`) khi xe về kho xuất; hệ thống chỉ nhận khi **mọi shipment trên chuyến đã có kết quả** (`Delivered` / `Delivered with Exceptions` / `Delivery Failed`), không còn shipment `Handed Over`. Chuyến → `Completed`: xe và tài xế rảnh lại (BR-49); shipment đã có kết quả **không ghi lại** — sai thì Quản lý kho sửa (§4.3 bước 10) *(11/12/2026)*; hàng mang về nhập phiếu Hàng hoàn. Tài xế không bấm được thì Quản lý kho nhập thay (⚠️ GT-16).

**Mỗi xe một shipment** *(✅ Đã chốt 11/12/2026 — [open-questions §M](../../open-questions/README.md) XR-7)*:

- **BR-56:** **Mỗi xe một shipment — tách shipment khi chốt kế hoạch** *(thay mô hình "một shipment trên nhiều xe, `Handed Over` ở xe cuối cùng chở nó")*. Khi **chốt kế hoạch** (§4.2 bước 5), shipment có thùng xếp trên **nhiều xe** của kế hoạch được **tách**: shipment gốc giữ phần thùng trên xe đầu tiên (theo thứ tự xe của kế hoạch); phần thùng trên **mỗi xe khác** thành **một shipment mới** — cùng đơn, cùng đợt giao, cùng kho, `Ready to Dispatch`, **mã shipment mới** (`<mã đơn>-S<n>` kế tiếp — [08](../08-packing/README.md)), ghi shipment gốc. Nhãn thùng không ghi mã shipment nên **không in lại nhãn**.
  - Từ đó mỗi xe chở **trọn** các shipment của riêng nó (BR-15): shipment `Handed Over` khi xe của nó được xác nhận bàn giao; tài xế bấm "Đã tới nơi", ghi kết quả, POD, từng thùng cho shipment trên xe mình (BR-50, BR-51); "Về kho" không phụ thuộc xe khác (BR-55).
  - **Hệ quả chấp nhận:** nhiều mã shipment hơn; **mỗi lần xe giao một hoá đơn nháp** ([21](../../ecommerce/21-e-invoice/README.md) BR-01 — hoá đơn lập theo shipment); biên bản giao nhận theo shipment cũng là theo xe — khách ký một biên bản cho mỗi shipment trên mỗi xe (BR-37).
  - Kế hoạch **mở lại / huỷ** sau khi chốt: các shipment đã tách **giữ nguyên**, không gộp lại; chốt lại thì tách tiếp nếu cần. Shipment đã tách vẫn thuộc cùng đơn nên các luật theo đơn giữ nguyên: đơn không cho giao một phần phải có đủ các shipment trong kế hoạch (BR-18), gỡ lô theo đơn (BR-40).
  - Tách **kiện để lại** (không xếp được) giữ như cũ: tại lần xác nhận bàn giao đầu tiên của kế hoạch (§4.2 bước 7).
  - Lúc áp dụng: kế hoạch đã chốt mà **chưa xe nào bàn giao** được tách luôn như trên (chuyến đã in bộ chứng từ phải in lại); kế hoạch **đã có xe bàn giao** giữ cách cũ (shipment trên nhiều xe, `Handed Over` ở xe cuối cùng chở nó), **chỉ đọc**.
  - Lý do: tài xế ghi kết quả, POD, từng thùng theo shipment (XR-3, BR-50); một shipment trên nhiều xe thì xe đi trước không ghi được kết quả tới khi xe cuối rời kho, và một shipment có thể vừa giao, vừa bị từ chối, vừa thất bại.

### Edge case

| Tình huống | Hướng xử lý |
|------------|-------------|
| Địa chỉ giao sai | Phát hiện trước bàn giao: Sale treo đơn lý do `ADDRESS`, liên hệ khách đổi địa chỉ (chỉ tới khi xe đầu tiên chở hàng của đơn bàn giao; nhãn đã in thì in lại và **in lại bộ chứng từ** — [08](../08-packing/README.md) BR-04, BR-37; sau khi bàn giao thì bằng **phụ lục đổi địa chỉ** có bằng chứng khách đồng ý — [17](../../ecommerce/17-order-management/README.md) BR-34, [14](../../ecommerce/14-cart-and-order/README.md) BR-35). Phát hiện tại nơi giao → tài xế ghi `Delivery Failed` lý do `WRONG_ADDRESS` kèm ảnh; Sale ghi nhóm lỗi, giao lại tới địa chỉ mới qua phụ lục ([17](../../ecommerce/17-order-management/README.md) BR-43) |
| *(✅ 10/12/2026)* Thùng mất trên đường | Tài xế ghi thùng **thiếu** (`MISSING`) → `Delivered with Exceptions`; **bắt buộc sự cố vận chuyển** (BR-53); thiếu do bên bán → thẻ "Giao thiếu N thùng" ([17](../../ecommerce/17-order-management/README.md) BR-41). Thùng thiếu không nhập lại kho. Trách nhiệm tài xế / bảo hiểm xử lý ngoài hệ thống |
| *(✅ 10/12/2026)* Thùng hư khi giao (ướt, rách, ly vỡ) | Khách từ chối thùng theo tiêu chí (`WET` / `TORN` / `CRUSHED`, ảnh — BR-52) → `Delivered with Exceptions` (từ chối mọi thùng → `Delivery Failed` lý do `REFUSED`); **bắt buộc sự cố vận chuyển** (BR-53); thùng theo xe về, phiếu Hàng hoàn → `QUARANTINE` → ghi giảm tham chiếu sự cố hoặc gỡ cách ly; thiếu do bên bán → thẻ "Giao thiếu N thùng" ([17](../../ecommerce/17-order-management/README.md) BR-41) |
| *(✅ 10/12/2026)* Thùng móp vỏ, ly bên trong còn tốt | Không thuộc tiêu chí từ chối: khách **nhận** và ghi **bảo lưu**; tài xế ghi nội dung bảo lưu (`Delivered`) — căn cứ nếu sau đó khách khiếu nại trong thời hạn (BR-52) |
| *(✅ 10/12/2026; ✅ 11/12/2026 — GT-15)* Khách từ chối thùng **ngoài tiêu chí** (ví dụ móp vỏ nhẹ mà ly còn tốt) | Tài xế giải thích tiêu chí theo hợp đồng; ~~khách vẫn từ chối → ghi `CUSTOMER_OTHER` kèm ảnh; các thùng đó xử lý như giao thất bại do khách — ca giao thất bại cho riêng số thùng đó~~ *(bỏ 11/12/2026)*: khách **nhận** (ghi bảo lưu nếu muốn) rồi khiếu nại trong thời hạn khiếu nại ([17](../../ecommerce/17-order-management/README.md) §4.10), hoặc **không nhận cả shipment** → `Delivery Failed` lý do `REFUSED`, ca giao thất bại như thường ([17](../../ecommerce/17-order-management/README.md) BR-43); tài xế không ghi thùng bị từ chối ngoài tiêu chí |
| *(✅ 10/12/2026)* Khách đếm thiếu thùng khi nhận | Khách ghi bảo lưu số thùng thiếu lên biên bản → tài xế ghi các thùng không có trên xe là **thiếu** (BR-46) + sự cố vận chuyển (BR-53). Khách **không ghi** bảo lưu mà sau đó báo thiếu thùng → không nhận khiếu nại thiếu thùng (BR-45); thiếu **cái bên trong thùng** thì khiếu nại trong thời hạn ([17](../../ecommerce/17-order-management/README.md) §4.10) |
| *(✅ 10/12/2026)* Xe tới nơi phải chờ lâu, khách chưa dỡ hàng được | **Ngoài phạm vi** (GN-6): hệ thống không quy định thời gian chờ, không tính phí chờ; kết quả cuối cùng vẫn ghi như thường (giao thành công / thất bại) |
| *(✅ 10/12/2026)* Tài xế mất sóng / hỏng máy tại điểm giao | Tài xế gửi ảnh biên bản cho Quản lý kho (ngoài app) hoặc mang biên bản giấy về; Quản lý kho **nhập thay** kết quả và mốc, hệ thống ghi "nhập thay" (BR-50) — ⚠️ GT-16 |
| *(✅ 10/12/2026)* Tài xế ghi sai kết quả (sai thùng, sai lý do) | Quản lý kho sửa kèm lý do và 1–5 file chứng cứ (§4.3 bước 10); thẻ "Giao thiếu N thùng" / ca giao thất bại cập nhật theo kết quả mới ([17](../../ecommerce/17-order-management/README.md)) |
| Tài xế ghi đã giao nhưng khách báo chưa nhận | Giữ đơn ở trạng thái tranh chấp; CSKH xác minh, đối chiếu POD (bắt buộc với shipment `Delivered` từ 2026-12-04; shipment giao trước đó có thể không có POD), bản ghi giao và lịch sử sửa; đơn không tự hoàn tất khi còn **hồ sơ khiếu nại** chưa đóng ([17](../../ecommerce/17-order-management/README.md) BR-44 — *✅ 10/12/2026, KN-1*). Ghi sai → Quản lý kho sửa kết quả kèm lý do **và 1–5 file chứng cứ** (§4.3 bước 10) |
| Khách từ chối nhận / khách vắng, đóng cửa / sai địa chỉ / tới trễ / lý do khác *(✅ Chốt lại 10/12/2026 — GT-1, GT-3, GT-9; 11/12/2026 — bỏ giao lại tại chỗ)* | Tài xế tự xử lý ngoài app (gọi khách, tự chờ) rồi mới ghi; không được thì ghi `Delivery Failed` (lý do + 1–5 ảnh) → **ca giao thất bại mở ngay**, đơn **không treo**, đợt giao mang cờ "Giao thất bại — chờ xử lý" ([17](../../ecommerce/17-order-management/README.md) BR-42, BR-43); hàng theo xe về kho xuất (BR-54); Sale ghi nhóm lỗi và quyết định ([17](../../ecommerce/17-order-management/README.md) BR-43) |
| ~~*(✅ 10/12/2026)* Xe chờ, giao lại tại chỗ thành công~~ | ~~Tài xế ghi lần giao mới trên cùng shipment; ca giao thất bại tự đóng~~ *(bỏ 11/12/2026 — không giao lại tại chỗ trên app, BR-54)* |
| ~~*(✅ 10/12/2026)* Giao lại tại chỗ thất bại lần nữa~~ | ~~Lần giao mới ghi `Delivery Failed`; ca vẫn mở~~ *(bỏ 11/12/2026 — BR-54)* |
| *(✅ 11/12/2026)* Khách hẹn lại sau khi tài xế đã ghi thất bại | Không ghi lại kết quả của shipment (BR-54, BR-55); hàng theo xe về kho, nhập phiếu Hàng hoàn → `Returned`; giao lại bằng shipment mới qua ca giao thất bại theo quyết định của Sale ([17](../../ecommerce/17-order-management/README.md) BR-43) |
| *(✅ 10/12/2026)* Xe chở hàng về kho (giao thất bại, thùng bị từ chối) | Tài xế bấm "Về kho" (BR-55); kho nhập **phiếu Hàng hoàn** ([03](../03-receipt/README.md)) tham chiếu shipment → `QUARANTINE`; shipment giao thất bại → `Returned` khi xác nhận phiếu; Quản lý kho gỡ cách ly hoặc ghi giảm có duyệt (BR-06) |
| *(✅ 10/12/2026)* Tài xế bấm "Về kho" khi còn shipment chưa có kết quả | Hệ thống từ chối, nêu shipment còn `Handed Over` (BR-55); tài xế ghi kết quả (giao thất bại nếu không giao được) rồi bấm lại |
| *(✅ 10/12/2026)* Xe hỏng trên đường, không tới kịp | Tài xế ghi `Delivery Failed` lý do `VEHICLE_ISSUE` (ảnh) cho các shipment chưa giao; lỗi do bên bán (BR-31); hàng theo xe về kho xuất, giao lại bằng shipment mới qua ca giao thất bại (BR-54 — *11/12/2026: bỏ "sửa xe rồi giao tiếp bằng lần giao mới"*) |
| Sale quyết giao lại sau khi hàng đã chở về | **Shipment mới** của cùng đơn, cùng đợt; release, lấy hàng, kiểm thùng, xếp xe, phân xe, bàn giao như thường; chỉ sau khi hàng hoàn đã nhập kho. Giao kèm đợt sau: chỉ cần **cùng kho xuất và cùng địa chỉ giao**, **không bắt đi cùng một xe** với đợt sau ([17](../../ecommerce/17-order-management/README.md) BR-43) |
| Chuyến giao lại đã lấy hàng, chưa bàn giao, ca chấm dứt | Chuyến bị rút, thùng đã lấy cất lại (put-back) như huỷ đơn ([17](../../ecommerce/17-order-management/README.md) BR-43) |
| Chuyến giao lại lại bị mất / hư thùng | Ghi theo thùng + sự cố vận chuyển như mọi chuyến (BR-52, BR-53); thiếu do bên bán → thẻ "Giao thiếu N thùng" ([17](../../ecommerce/17-order-management/README.md) BR-41); với khách là lỗi do bên bán, không thu phí (BR-31) |
| Sale chấm dứt khi một đợt của đơn đã bàn giao / đã giao | Shipment đó giữ nguyên trạng thái; thùng đã rời kho không vào hàng chờ cất lại, không cất lại tồn; chỉ phần còn chờ (shipment ở khu xuất hàng chưa bàn giao, thùng chưa xuất) bị dừng ([17](../../ecommerce/17-order-management/README.md) BR-43) |
| Hàng hoàn về nguyên vẹn | Quản lý kho gỡ cách ly → cất về bin ([05](../05-putaway/README.md)); tồn khả dụng của SKU riêng, dùng được cho đơn sau của chính khách; trong lúc ca giao thất bại còn mở, giữ cho lần giao lại của đơn ([17](../../ecommerce/17-order-management/README.md) BR-43) |
| Hàng hoàn thiếu thùng (thùng ghi giảm) khi Sale quyết giao lại | Không giao lại một phần; chuyến chờ tới khi tồn của SKU tại kho xuất đủ, không thì Sale chọn hướng khác trên ca ([17](../../ecommerce/17-order-management/README.md) BR-43) |
| Hàng hoàn về hư hỏng | Giữ ở `QUARANTINE`; ghi giảm cả thùng bằng điều chỉnh `DAMAGED` có duyệt ([20](../20-inventory-control/README.md) §4.3), **tham chiếu sự cố vận chuyển** (BR-53) |
| *(✅ 10/12/2026)* Thùng hư bị từ chối nhưng chưa có sự cố vận chuyển | Quản lý kho không ghi giảm được tới khi ghi sự cố (BR-53) |
| Xe mang về thùng không thuộc shipment / không được ghi từ chối | Phiếu Hàng hoàn không nhận thùng đó ([03](../03-receipt/README.md)); Quản lý kho kiểm với tài xế, sửa kết quả giao nếu tài xế ghi sai (§4.3 bước 10) |
| Khách mới chuyển một phần đợt `BEFORE_DELIVERY` (`Partially Paid`) hoặc chưa thu đợt đó | Vẫn chặn bàn giao; Sale nhắc khách qua chat ([16](../../ecommerce/16-sales-chat/README.md)); xe chờ Kế toán ghi nhận tiền, hoặc **gỡ lô của đơn đó khỏi xe** (BR-40) |
| Xe đã phân nhưng một đơn trên xe đang treo (ví dụ phiếu thu `ON_SIGNING` bị huỷ) | Xác nhận bàn giao xe đó bị chặn; chờ gỡ treo, hoặc **gỡ lô của đơn đó khỏi xe** (BR-40): lô về khu `DISPATCH` chờ kế hoạch khác, xe tính lại sơ đồ, **in lại bộ chứng từ** |
| Xe đã phân nhưng một đơn trên xe chưa thu đợt `BEFORE_DELIVERY` | Xác nhận bàn giao xe đó bị chặn; chờ Kế toán ghi nhận tiền, hoặc **gỡ lô của đơn đó khỏi xe** (BR-40); lô về khu `DISPATCH`, xe tính lại sơ đồ, in lại bộ chứng từ |
| *(✅ 10/12/2026)* Xe hoặc tài xế đang ở chuyến chưa `Completed` được chọn cho chuyến khác | Hệ thống từ chối, nêu chuyến đang giữ xe / tài xế (BR-49) — ⚠️ GT-22 |
| *(✅ 10/12/2026)* Xe cần bảo dưỡng / hỏng sau khi đã phân, trước bàn giao | Bỏ phân xe (lý do), Quản lý kho chuyển xe sang `MAINTENANCE`, phân xe khác cùng loại, **in lại bộ chứng từ** (BR-37, BR-48) |
| *(✅ 10/12/2026)* Tài xế nghỉ / không đi được sau khi đã phân | Bỏ phân xe (lý do) rồi phân lại với tài xế khác của kho, **in lại bộ chứng từ** (BR-37, BR-49) |
| *(✅ 10/12/2026)* Không đủ xe `AVAILABLE` đúng loại kế hoạch tại kho | Không phân xe được; chờ xe rảnh (chuyến khác `Completed`), hoặc **"Đổi loại xe / chế độ"** (BR-41) / mở lại kế hoạch (khi chưa xe nào bàn giao) để dùng loại xe khác |
| *(⚠️ chuyển đổi dữ liệu)* Chuyến đang `Vehicle Booked` lúc áp dụng XR-2 | Về `Planned`, thông tin đặt xe cũ chỉ đọc; phân xe & tài xế rồi in lại bộ chứng từ (§5.2) |
| Nhãn giao rách / mất | **In lại nhãn** của thùng đó (nút "In lại" ở trạm kiểm thùng [08](../08-packing/README.md) và trên trang chuyến; phiên bản +1, nhãn cũ vô hiệu), dán nhãn mới. Xác nhận bàn giao chờ tới khi nhãn mới đã in; **không** phải in lại cả bộ chứng từ (BR-37) |
| In lại nhãn của kiện **đã trên xe** | In nhãn mới, dán lên thùng; bộ chứng từ **không** bắt in lại, nhưng còn thùng "Cần in lại nhãn" thì xác nhận bàn giao bị chặn ("Còn {k} thùng cần in lại nhãn") |
| Một đơn đi nhiều xe | Mỗi xe một chuyến, một mã chuyến, một tài xế; *(✅ 11/12/2026 — XR-7)* shipment nằm trên nhiều xe được tách khi chốt kế hoạch — **mỗi xe một shipment**, một biên bản giao nhận, kết quả giao riêng, một hoá đơn nháp khi giao (BR-56); đơn `Shipped` khi mọi kiện đã bàn giao. Khách thấy thông tin, mốc hành trình và kết quả giao theo từng xe |
| *(✅ 11/12/2026)* Kế hoạch đã chốt (đã tách shipment theo xe) bị mở lại / huỷ | Các shipment đã tách giữ nguyên, không gộp lại; về khu `DISPATCH` chờ kế hoạch như mọi shipment; chốt lại thì tách tiếp nếu shipment lại nằm trên nhiều xe (BR-56) |
| *(✅ 11/12/2026)* Kế hoạch chốt trước ngày áp dụng XR-7 có shipment trên nhiều xe | Chưa xe nào bàn giao: tách theo xe lúc áp dụng (bộ chứng từ đã in phải in lại). Đã có xe bàn giao: giữ cách cũ — shipment `Handed Over` ở xe cuối cùng chở nó; chuyến đã đi giữ nguyên, chỉ đọc (BR-56) |
| Load Planning: còn kiện không xếp được | Hệ thống trả danh sách kèm lý do; Dispatch Staff thêm xe / đổi loại xe / đổi chế độ rồi tính lại, hoặc xác nhận để lại. Kiện để lại tách thành shipment mới cho chuyến sau tại lần xác nhận bàn giao đầu tiên của kế hoạch (§4.2 bước 7). |
| Load Planning: kiện thiếu kích thước / khối lượng | Chặn tính phương án; Quản lý kho bổ sung quy cách thùng của SKU ở [01](../01-product-creation/README.md) |
| Chế độ *Giữ nguyên dòng*: các kiện của một dòng hàng không vừa một xe | Phần vượt được báo là không xếp được; Dispatch Staff chọn loại xe lớn hơn hoặc đổi chế độ |
| Thử quét kiện của xe / chuyến khác | Báo "Kiện xe khác ({mã chuyến})"; không ghi gì, không chặn gì |
| Thùng thực tế không vừa vị trí trên sơ đồ | Dừng; kiểm quy cách thùng của SKU ([01](../01-product-creation/README.md)), sửa nếu sai. Kế hoạch đã khoá: mở lại kế hoạch (khi chưa xe nào bàn giao) rồi tính lại, hoặc **gỡ lô khỏi xe** (BR-40) để xe tính lại sơ đồ |
| Các xe khác đã rời kho, còn một xe `Planned` không có xe thay | Quản lý kho **bỏ xe khỏi kế hoạch** (mã lý do + ghi chú; xe đã phân thì bỏ phân xe trước); kế hoạch `Dispatched`, kiện trả về với lý do `VEHICLE_DROPPED`, chờ kế hoạch mới (BR-14) |
| **Gỡ lô khỏi xe đã phân** *(✅ 04/12/2026, XUAT5-GOLO)* — một lô không đi được, các lô khác vẫn đi | Dispatch Staff / Quản lý kho gỡ lô (BR-40): kiện về `DISPATCH` chờ kế hoạch khác, xe tính lại sơ đồ, giữ phân xe, in lại bộ chứng từ. Từ chối nếu lô có kiện trên xe khác (chỉ còn ở kế hoạch chốt trước 11/12/2026 — BR-56), hoặc gỡ hết lô của xe (dùng bỏ phân xe / bỏ xe khỏi kế hoạch) |
| Gỡ lô của đơn **không cho giao một phần** khi đơn còn lô khác trong kế hoạch | Bị từ chối 409 `ORDER_PARTIAL_SHIPMENT_NOT_ALLOWED` (nêu đơn): phải gỡ **mọi lô của đơn đó trong kế hoạch** cùng một lần. Lô của đơn nằm trên xe khác thì không gỡ cùng được → bị từ chối, trừ khi Sale cho phép giao một phần. Lô có kiện trên xe khác (kế hoạch chốt trước 11/12/2026 — BR-56): 409 `LOAD_REMOVAL_SPLITS_SHIPMENT` (BR-40, BR-18) |
| **Đổi lô / kiện, địa chỉ giao, xe, tài xế** sau khi đã in bộ chứng từ | Bộ cũ hết hiệu lực: "Chuyến đã đổi — in lại"; in lại và tick lại mới xác nhận bàn giao được (BR-37). In lại nhãn thì không |
| Huỷ đơn khi chuyến đã phân xe, chưa xe nào bàn giao | Cả kế hoạch mở lại, các chuyến (kể cả đã in bộ chứng từ) bị huỷ, xe và tài xế rảnh lại — giữ như cũ (§4.2 bước 9) |
| Huỷ đơn khi đã có xe bàn giao, đơn còn lô trên xe khác | Lô rời kế hoạch và chuyến ngay, không "chờ dỡ"; chuyến còn lại in lại bộ chứng từ; chuyến hết hàng tự huỷ (§4.2 bước 9) |
| Chuyến đang `Loading` từ trước ngày triển khai | In bộ chứng từ rồi xác nhận bàn giao như chuyến `Assigned` |
| Sale đổi kho xuất sau khi Quản lý kho của kho cũ đã ước tính tải *(✅ 2026-11-29)* | Ước tính cũ hết hiệu lực, màn đơn ghi "ước tính cũ theo kho X, cần ước tính lại"; Quản lý kho của kho mới ước tính lại (BR-30) |
| Quản lý kho muốn biết riêng đợt giao 2 cần mấy xe | Ước tính theo đợt giao 2 (§4.0 bước 2) thay vì cả đơn |
| Ước tính tải lệch nhiều so với kế hoạch (vượt > 10%) | Cờ cảnh báo trên đối chiếu; Dispatch Staff kiểm lại quy cách thùng của SKU |
| Có người muốn nhập hoặc sửa tay mã chuyến | Không cho nhập, không cho sửa (BR-24); mã sinh lúc chốt kế hoạch. Mã gõ / quét sai chữ số kiểm tra bị báo không hợp lệ |
| Một xe chở nhiều shipment (công tắc ghép đơn bật, hoặc nhiều đơn của cùng khách) | Tài xế bấm "Đã tới nơi" và ghi kết quả cho **từng shipment** (§4.3, §4.5); shipment chưa giao thì chưa ghi; "Về kho" chỉ khi mọi shipment đã có kết quả (BR-55) |
| Quản lý kho sửa `Delivered` → `Delivery Failed` khi hoá đơn của shipment đã phát hành | Hoá đơn đã phát hành không sửa được; hệ thống tạo nháp điều chỉnh giảm toàn bộ, Kế toán phát hành ([21](../../ecommerce/21-e-invoice/README.md) §4.4 — ⚠️ giả định) |
| Công tắc ghép đơn tắt, Dispatch Staff chọn shipment của hai khách (hoặc hai địa chỉ) cho một kế hoạch | Hệ thống từ chối: "Đang tắt ghép đơn: một kế hoạch chỉ gồm hàng của một khách tới một địa chỉ"; lập kế hoạch riêng cho từng khách / địa chỉ (BR-34) |
| Admin đổi công tắc ghép đơn khi có kế hoạch đang lập dở | Kế hoạch đã lập giữ giá trị đã chụp; chỉ kế hoạch lập mới theo giá trị mới (BR-34) |

---

## 7. Liên kết với các module khác

| Module | Quan hệ |
|--------|---------|
| [08 · Kiểm thùng & Dán nhãn giao hàng](../08-packing/README.md) | Nhận shipment `Ready to Dispatch` (thùng LPN, kích thước, khối lượng, cờ xoay, mã nhãn vận chuyển); nhãn hỏng phải in lại (chỉ in, không quét lại); huỷ đơn / đổi địa chỉ giao được tới khi xe đầu tiên chở hàng của đơn bàn giao, nhãn không khoá; *(✅ 11/12/2026)* shipment nằm trên nhiều xe tách khi chốt kế hoạch — shipment mới cùng đơn, mã `<mã đơn>-S<n>` kế tiếp, không in lại nhãn (BR-56) |
| [07 · Picking](../07-picking/README.md) | Các thùng đã phân bổ dùng cho ước tính tải; shipment huỷ → thùng cất lại |
| [01 · Product Creation](../01-product-creation/README.md) | Quy cách thùng của SKU (số cái chuẩn / thùng, kích thước, khối lượng thùng đầy, cờ cho phép xoay) cho ước tính tải, Load Planning và nhãn |
| [06 · Warehouse Map & Slotting](../06-warehouse-map-slotting/README.md) | Khu xuất hàng (`DISPATCH`) — nơi kiểm thùng & dán nhãn, gom shipment, chờ xe; địa chỉ kho in trên nhãn kiện và biên bản |
| [17 · Order Management](../../ecommerce/17-order-management/README.md) | Mọi đơn giao nguyên chuyến (17 BR-16); *(✅ 11/12/2026)* mỗi xe một shipment — đơn đi nhiều xe có kết quả giao theo từng xe (BR-56); kết quả giao do tài xế ghi và thông tin vận chuyển khách xem — mã chuyến, biển số, tên tài xế, mốc (17 BR-27); kho xuất do Sale chọn ở đơn; giao theo **lịch giao** (đợt giao, cửa sổ giao — ngày bắt đầu không phải điều kiện bàn giao, 17 BR-29) và giao một phần do Sale quyết; trạng thái `Shipped` / `Partially Fulfilled` / `Delivered` / `Delivery Failed` / `Returned`; *(✅ 10/12/2026)* đợt "Đã giao" khi giao có ngoại lệ (17 BR-40), thẻ **"Giao thiếu N thùng"** (17 BR-41), cờ **"Giao thất bại — chờ xử lý"**, không treo đơn (17 BR-42), **ca giao thất bại** — nhóm lỗi, quyết định của Sale, hạn N ngày, phí; giao lại là shipment mới của cùng đơn (17 BR-43); giao bù thiếu tồn → Đơn sản xuất bù (17 §4.13); đơn huỷ / đổi địa chỉ được tới khi xe đầu tiên chở hàng của đơn bàn giao (nhãn không khoá); Phiếu xuất kho 02-VT không hiện ở chứng từ giao hàng của đơn cho Sale (BR-38) |
| [13 · Catalog](../../ecommerce/13-catalog/README.md) | Cổng khách hàng: khách xem thông tin vận chuyển của đơn (mã chuyến, biển số, tên tài xế, mốc hành trình) |
| [15 · Payment](../../ecommerce/15-payment/README.md) | Chặn bàn giao khi đợt `BEFORE_DELIVERY` của hợp đồng chưa thu, trừ đợt giao Sale cho phép giao trước khi trả (15 §4.14, *2026-12-05*); ngày giao thành công (tài xế ghi) là mốc đến hạn của đợt `AFTER_DELIVERY`; *(✅ 10/12/2026)* đợt `AFTER_DELIVERY` khi giao có ngoại lệ (tách đợt con "phần còn lại" — 15 BR-38, TT-10) và khi giữ hàng chờ khách (15 BR-34); phí giao thất bại đến hạn khi Sale quyết, phí dịch vụ có thuế GTGT (15 BR-35, TT-5) |
| [14 · Quote, Order & Contract](../../ecommerce/14-cart-and-order/README.md) | Hợp đồng mua bán của đơn: điều khoản giao hàng, lịch các đợt thanh toán; *(✅ 10/12/2026)* **điều khoản giao nhận** — tiêu chí từ chối thùng, **dung sai số lượng** (ngưỡng thiếu nhỏ — *11/12/2026*), các hạn N ngày (14 BR-50); **phụ lục đổi địa chỉ giao** khi giao lại tới địa chỉ mới (14 BR-35); **dòng phí vận chuyển** thu của khách là tổng phụ phí theo thùng ở 14 (09 không tính phí — 14 BR-20); **ước tính ngân sách vận chuyển** của báo giá dùng lõi xếp xe của 09 (14 BR-34) — bỏ phí vận chuyển và gợi ý giá ở đợt riêng (⚠️ GT-23) |
| [03 · Receipt](../03-receipt/README.md) | Thùng bị từ chối và shipment giao thất bại **chở về** nhập lại kho qua phiếu nhập loại **Hàng hoàn** (quét LPN, chỉ nhận thùng thuộc shipment), vào khu `QUARANTINE`; xác nhận phiếu → shipment `Returned` |
| [20 · Inventory Control](../20-inventory-control/README.md) | Hàng hoàn ở `Quarantine` (20 §4.4, §4.8); Quản lý kho gỡ cách ly hoặc ghi giảm bằng điều chỉnh có duyệt (20 §4.3) — ghi giảm thùng hư tham chiếu **sự cố vận chuyển** (BR-53) |
| [05 · Putaway](../05-putaway/README.md) | Hàng hoàn đã gỡ cách ly được cất lại về bin |
| [16 · Sales Chat](../../ecommerce/16-sales-chat/README.md) | Kênh CSKH xử lý đơn trễ / khiếu nại giao hàng; thẻ **"Giao thiếu N thùng"** hiện trong chat (17 BR-41); khách xin POD qua Sale |
| [21 · E-invoice](../../ecommerce/21-e-invoice/README.md) | Shipment `Delivered` / `Delivered with Exceptions` (ngày giao tài xế ghi) sinh hoá đơn nháp theo số thùng nhận (21 §4.1) — mỗi xe một shipment nên **mỗi lần xe giao một hoá đơn nháp** (BR-56, *✅ 11/12/2026*); sửa kết quả giao → huỷ nháp hoặc điều chỉnh hoá đơn đã phát hành (21 §4.4, §4.5); hoá đơn của phí giao thất bại / giao lại: một dòng phí có thuế GTGT, đúng một lần (21 BR-16 — *✅ 10/12/2026, TT-5, thay ⚠️ GT-17*); giữ hàng chờ khách: chưa lập hoá đơn tới khi shipment giao lại `Delivered` (TT-6); sửa tay tăng số thùng nhận → điều chỉnh tăng (21 BR-19, TT-9) |
| [00 · System Overview §5](../../00-system-overview/README.md) | Bước 3 (cuối) của luồng Fulfillment |
| [00 · System Overview §2](../../00-system-overview/README.md) | *(✅ 10/12/2026)* Role **`DRIVER` — Tài xế** (app di động, chỉ chuyến của mình); quyền công tắc ghép đơn (*✅ 2026-12-01*); quyền phân xe, khai báo xe / hồ sơ tài xế, nhập thay kết quả giao |
