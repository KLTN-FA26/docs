# 15 — Thanh toán theo hợp đồng & Công nợ (Contract Payment & Receivables)

> Đã chốt 2026-10-06: hệ thống **chỉ bán sỉ (B2B)**. Khách thanh toán bằng **chuyển khoản**. Không có cổng thanh toán online (thẻ / ví điện tử), không có COD, và không có trạng thái "thanh toán thất bại" (chuyển khoản không có lỗi để báo về). *(✅ Cập nhật 2026-11-15)* Thẻ thông tin chuyển khoản có **mã VietQR** để khách **chuyển khoản**: quét bằng ứng dụng ngân hàng thì tài khoản nhận, số tiền và nội dung được điền sẵn (§4.2 bước 5). VietQR chỉ là mã QR của một lệnh chuyển khoản thường, **không phải cổng thanh toán**: tiền chỉ được ghi nhận bằng phiếu thu, theo giao dịch có thật trên tài khoản ngân hàng (BR-02).
>
> ✅ Đã chốt 2026-11-26 (kế hoạch tín dụng, phần C): hệ thống **đọc giao dịch tiền vào của tài khoản ngân hàng qua SePay**, cùng nguồn mà phần mềm kế toán đã đọc, nên Kế toán không phải nhập lại từng khoản. Giao dịch có nội dung khớp **đúng một đợt** và không vượt số còn phải thu thì hệ thống **tự lập phiếu thu**; giao dịch khác vào **hàng chờ của Kế toán** (§4.2 bước 6, BR-02).
>
> Đã chốt 2026-11-04: khách thanh toán theo **lịch thanh toán của Hợp đồng mua bán** ([14](../14-cart-and-order/README.md)) — mỗi hợp đồng gồm một hoặc nhiều **đợt thanh toán (Payment Installment)**. Tiền khách trả được ghi nhận **theo đợt thanh toán**, không còn điều khoản thanh toán chọn theo đơn.
>
> Đã chốt 2026-11-05: **phí khuôn / bản in** (cho mẫu mới — lần sản xuất đầu của SKU riêng) là **một dòng phí trên báo giá và hợp đồng** ([14](../14-cart-and-order/README.md)); nằm trong tổng giá trị hợp đồng nên **thu theo các đợt thanh toán như hàng hoá**, không có khoản thu riêng. Treo / gỡ treo đơn do **Nhân viên Sale** làm ([17](../17-order-management/README.md)); treo do tín dụng vẫn do Kế toán duyệt.
>
> ✅ Đã chốt 2026-11-05 (phí vận chuyển & thuế): **phí vận chuyển** cũng là **một dòng phí của hợp đồng** ~~do Sale nhập~~ ([14](../14-cart-and-order/README.md) BR-20 — *chốt lại 2026-12-01:* số tiền là dòng phí vận chuyển của báo giá, tổng phụ phí theo thùng; cách chia vào các đợt không đổi) và thu theo các đợt như hàng hoá. Hợp đồng ghi **thuế VAT từng dòng** và **tổng có thuế** ([14](../14-cart-and-order/README.md) BR-21); **các đợt thanh toán chia trên tổng có thuế**. *(Cập nhật 2026-11-06)* **Hoá đơn điện tử (VAT e-invoice)** do hệ thống phát hành qua **API của nhà cung cấp hoá đơn điện tử** ở module [21](../21-e-invoice/README.md), **theo từng lần giao thành công**, không theo đợt thanh toán; hoá đơn không ảnh hưởng các đợt và công nợ ở đây (BR-18, BR-19).
>
> ✅ Đã chốt 2026-11-06 (rút gọn phạm vi): module chỉ giữ phần **điều khiển đơn và kho** — lịch đợt & trạng thái đợt, công nợ & hạn mức, các cổng chặn. Thay **sổ tiền vào + phân bổ + tiền dư + đảo phân bổ** bằng **phiếu thu theo đợt** (huỷ phiếu thu khi ghi sai); thay **vòng đời lệnh hoàn tiền** bằng **số tiền phải hoàn** do hệ thống tính và **ghi nhận đã hoàn** do Kế toán nhập. Sổ sách tiền đầy đủ (kể cả khoản chưa xác định được đợt, tiền thừa) thuộc phần mềm kế toán ngoài hệ thống ([open-questions A5, D15, D36](../../open-questions/README.md)).
>
> ✅ Đã chốt 2026-12-05 (anh Tú — duyệt màn tài chính): hệ thống có **Sổ dòng tiền** của tài khoản nhận (§4.11, BR-27): lưu **mọi giao dịch SePay báo về, cả tiền vào lẫn tiền ra**, Kế toán nhập **số dư đầu ngày** theo sao kê, sổ tính số dư đầu / cuối kỳ, số dư chạy, trạng thái khớp từng giao dịch, các phép đối chiếu và xuất Excel. Thay phần "sổ sách tiền đầy đủ thuộc phần mềm kế toán" của quyết định 2026-11-06 **cho sổ ngân hàng của tài khoản nhận**; hạch toán kế toán (sổ cái, khoản chưa xác định được đợt, tiền thừa — BR-06) và đối chiếu công nợ theo kỳ vẫn ở phần mềm kế toán; báo cáo công nợ vẫn chỉ tính tại hôm nay (BR-20).
>
> ✅ Đã chốt 2026-11-28 (Sale phụ trách khách): mọi thông báo của module này dành cho "Sale" — đợt vừa quá hạn, đơn treo / gỡ treo vì thanh toán, kết quả duyệt đơn treo tín dụng, khách gửi đề nghị cấp hạn mức — đi tới **Sale phụ trách khách** theo quy tắc chung (người phụ trách → người thay → Sales Manager, nhãn "cần phân công"), **không còn báo cho mọi Sale** hay cho "người gửi hợp đồng" ([18](../18-customer-information/README.md) BR-20, [00 §6](../../00-system-overview/README.md)). Việc của Kế toán và logic tiền **không đổi**. Treo / gỡ treo đơn vẫn mở cho mọi Sale; người khác người phụ trách làm thì ghi "làm hộ" và báo người phụ trách ([17](../17-order-management/README.md) BR-32). Gửi / rút lại hợp đồng chờ duyệt công nợ theo luật chế độ chặt của [14](../14-cart-and-order/README.md) BR-25 (BR-22).
>
> ✅ Đã chốt 2026-11-29 (vai trò & ba cách xem đợt giao – đợt thanh toán):
> - **Lịch thanh toán mặc định** của khách: **Sale đặt**, **Kế toán duyệt** khi lịch có đợt trả sau giao, Kế toán tự sửa thì coi như đã duyệt, **Sales Manager chỉ xem** (BR-12; [18](../18-customer-information/README.md) BR-27).
> - **Đề nghị cấp hạn mức**: Nhân viên Sale lập thay khách / ghi ý kiến, Kế toán quyết; **Sales Manager không lập, không ghi ý kiến** (BR-21).
> - **Cùng dữ liệu, ba cách xem** đợt thanh toán gắn đợt giao (§4.8, BR-23): **khách** thấy trạng thái từng đợt giao kèm các đợt thanh toán gắn đợt đó; **Sale** thấy đợt thanh toán nào đang **chặn bàn giao** của một đợt giao; **Kế toán** thấy đợt giao gắn kèm **đã giao (ngày nào) hay chưa** và lọc được **"đã giao, chưa thu"**.
> - **Phụ phí vận chuyển khi đổi địa chỉ sau khi ký** là **khoản thu riêng**, không sửa hợp đồng đã ký, không chia lại các đợt (§4.9, BR-24; [17](../17-order-management/README.md) §4.7 bước 25a). *(Chốt lại 2026-11-29)* Phụ phí **chịu thuế GTGT và xuất hoá đơn như dòng phí vận chuyển** của đơn, không như phí huỷ.
>
> ✅ Chốt lại 2026-12-01 (chủ dự án — hàng hoàn không do lỗi bên vận chuyển, [open-questions D58](../../open-questions/README.md)) — thay, **cho mọi hàng hoàn không do lỗi bên vận chuyển** (mọi lý do trừ `LOST`, `DAMAGED` — kể cả `OTHER` và không có lý do), các quyết định 2026-11-23 "kho xác nhận phiếu nhập hàng hoàn là tất toán chuyến đó (giảm đợt, hoàn tiền trừ phí khuôn, không phí huỷ)" và "không thu phí chuyến hỏng":
> - phiếu nhập hàng hoàn **không động tới tiền**; trong lúc ca giao thất bại chờ Sale, các đợt chưa trả **vẫn là nợ** và tính vào **dư nợ** (BR-10);
> - Sale quyết **giao lại riêng** hoặc **giao kèm đợt sau** → hợp đồng và các đợt **giữ nguyên**; Sale **bắt buộc nhập phí giao lại** (chưa thuế, 0 được); ~~hệ thống gợi ý số~~ *(bỏ — Quyết định 02/12/2026)*; phí > 0 (chỉ khi lỗi của khách và hợp đồng có điều khoản giao thất bại) là **khoản phí giao lại** có thuế GTGT, **theo nguyên nhân Sale ghi trên ca** (đến hạn khi chuyến `Delivered`; ~~chuyến hoàn về lần nữa thì theo ca mới~~ — *lỗi thời 10/12/2026: đến hạn khi Sale ghi quyết định; giao lại thất bại lần nữa quay lại chính ca đó, phí mới là khoản phí mới — GT-5, GT-30, §4.10 bước 30*), **bị bỏ** khi bên vận chuyển làm thất lạc / hư hỏng, đơn đã chấm dứt, nguyên nhân không phải của khách, hoặc lần giao bị sửa thành thất bại không do khách (chưa trả thì huỷ, đã trả Kế toán hoàn tay), tính vào dư nợ khi đã đến hạn (§4.10, BR-25) — *chốt lại 2026-12-01 theo backend, thay "mở khi chuyến chở hàng hoàn bàn giao"*;
> - Sale quyết **chấm dứt** (từ lúc bên vận chuyển báo hoàn hàng; căn cứ thoả thuận hoặc thông báo) → đóng toàn bộ phần chưa giao, **phí huỷ** theo điều khoản huỷ (0 được) trừ vào tiền đã trả, thừa hoàn, thiếu thành khoản phí huỷ; không thu thêm phí chuyến hỏng (§4.6 bước 19a, BR-26).
>
> ~~Lỗi do bên vận chuyển (`LOST`, `DAMAGED`) giữ luật cũ;~~ *(lỗi thời 10/12/2026 — GT-2, xem mốc ngay dưới)* đơn đã tất toán theo luật cũ giữ nguyên; ~~đơn có yêu cầu trả hàng còn mở vẫn tất toán hàng hoàn khi kho nhận hàng (ngoại lệ — [17](../17-order-management/README.md) §4.15 bước 67)~~ *(lỗi thời 10/12/2026 — KN-1: không còn yêu cầu trả hàng làm đổi trạng thái đơn; tiền của khiếu nại theo §4.5 — *✅ 10/12/2026: TT-2 … TT-4, mốc đợt 4 dưới*)*. *Trạng thái triển khai: backend đã làm (PR #540, #541 của repo backend, đã merge vào develop ngày 01/12/2026).*
>
> ✅ **Đã chốt 10/12/2026 (chủ dự án — đội xe riêng & giao thất bại, đợt 1b và 2 làm lại giao / giao lại / trả hàng; [open-questions §M](../../open-questions/README.md) XR-0 … XR-6, GT-1 … GT-14)** — thay phần tương ứng của mốc 2026-12-01 ở trên:
> - Hàng giao bằng **xe và tài xế của công ty**; ngày giao thành công do **tài xế ghi trên app** ([09](../../warehouse/09-shipping/README.md) BR-50 — XR-0, XR-3). Không còn "lỗi do bên vận chuyển": mất / hư trên đường là **thiếu do bên bán**; **bỏ tất toán ngay** (giảm đợt, hoàn tiền khi kho nhận hàng hoàn) — thùng thiếu đi theo **giao bù / bớt** (GT-2).
> - Đợt `AFTER_DELIVERY` gắn đợt giao khi shipment **`Delivered with Exceptions`**: **tách theo giá trị** — phần thùng đã nhận đến hạn theo ngày giao, phần còn lại đến hạn khi **shipment giao bù `Delivered`**; khách chọn **bớt** thì phần còn lại giảm tương ứng (GT-13, BR-34 — thay giả định GN-8). Tiền khách đã trả trước cho phần bớt: ~~⚠️ GT-21~~ *✅ 10/12/2026 — TT-1, TT-2 (mốc đợt 4 dưới)*.
> - Ca giao thất bại **không treo đơn** (bỏ treo `DELIVERY_FAILED` — GT-9). Lỗi do khách: **phí giao thất bại / giao lại** do Sale nhập, **đến hạn khi Sale ghi quyết định** (GT-5, BR-35); hoá đơn của khoản phí ~~⚠️ GT-17~~ *✅ 10/12/2026 — TT-5*. **Giữ hàng chờ khách nhận** làm đợt `AFTER_DELIVERY` gắn đợt giao đến hạn từ ngày quyết định (GT-6, BR-34; tiền thu trước là tiền ứng trước, hoá đơn khi giao lại `Delivered` — *TT-6*).
> - Chấm dứt sau giao thất bại giữ cách tính tiền của §4.6 bước 19a; căn cứ thông báo chỉ khi đã quá **N ngày kể từ ngày giao thất bại** (GT-4).
>
> ✅ **Đã chốt 10/12/2026 (chủ dự án — khiếu nại sau nhận & trả hàng, đợt 3 làm lại giao / giao lại / trả hàng; [open-questions §N](../../open-questions/README.md) KN-1 … KN-11):** "yêu cầu trả hàng" được thay bằng **hồ sơ khiếu nại** ([17](../17-order-management/README.md) §4.10, §5.9, BR-44 … BR-47); **bỏ trạng thái đơn `Return Requested`** — đơn không đổi trạng thái khi có khiếu nại (KN-1). Khiếu nại được giải quyết bằng **in bù / giao bù** (hàng thay thế miễn phí, không đổi tiền) hoặc **bớt** (KN-7). ~~Tiền của bớt, chi phí khách gửi trả thùng lỗi và trạng thái đơn `Refunded` / `Partially Refunded` chốt ở đợt 4 (⚠️ KN-14, KN-17, KN-18)~~ — *✅ đã chốt 10/12/2026 ở mốc đợt 4 ngay dưới (TT-1 … TT-4, TT-7, TT-8)*.
>
> ✅ **Đã chốt 10/12/2026 (chủ dự án — tiền & hoá đơn, đợt 4 làm lại giao / giao lại / trả hàng; [open-questions §O](../../open-questions/README.md) TT-1 … TT-10):** thay các giả định GT-17, GT-21, KN-14, KN-17, KN-18 (và GN-9) ở các mốc trên:
> - **Khoản trừ của khách (Customer credit)** — TT-1: khi phát sinh **số tiền phải trả khách** (bớt khi khách đã trả tiền phần đó, chấm dứt ca giao thất bại, huỷ đơn / đóng phần còn lại có tiền thừa…), **khách chọn** **hoàn** (Kế toán chuyển khoản ngoài hệ thống rồi ghi nhận đã hoàn, như hiện có) **hoặc giữ làm khoản trừ**. Kế toán dùng khoản trừ bằng **phiếu thu loại "đối trừ"** cho một đợt của **đơn khác của cùng khách**; khách đổi ý thì phần còn lại chuyển thành **phải hoàn** (§4.2 bước 6c, §4.5, §5.6, BR-36). ✅ Chốt 11/12/2026 TT-11, TT-12, TT-15, TT-16.
> - **Bớt làm giảm phải thu, không cần phụ lục** — TT-2: hệ thống ghi **"giảm do bớt"** trên hợp đồng / đơn; giảm **đợt chưa thu gắn đợt giao có thùng bị bớt** (đợt con "phần còn lại") trước, rồi các đợt chưa thu **từ cuối lên**; đợt đã thu không đổi; còn dư → số tiền phải trả khách (§4.6 bước 19b, 19c, BR-37).
> - **Tách đợt khi giao có ngoại lệ** — TT-10: đợt `AFTER_DELIVERY` gắn đợt giao tách thành **đợt gốc** (phần thùng nhận, đến hạn theo ngày giao) và **đợt con "phần còn lại"** (chưa có hạn — đến hạn khi shipment giao bù `Delivered`, giảm / huỷ khi bớt) (§4.1 bước 2a, BR-38). Sửa tay **tăng** số thùng nhận sau khi đã có hoá đơn — TT-9 (§4.6 bước 19d).
> - **Hoá đơn của khiếu nại** — TT-3, TT-4: bớt thùng đã có hoá đơn → **hoá đơn điều chỉnh giảm** do bên bán lập; in bù → điều chỉnh giảm + **hoá đơn mới** cho shipment giao bù, **tiền đối trừ = 0** (không sinh số phải trả khách, không sinh khoản phải thu) ([21](../21-e-invoice/README.md) BR-18). Phiếu thu đối trừ không đổi hoá đơn.
> - **Phí giao thất bại / giao lại là phí dịch vụ có thuế GTGT** — TT-5 (giữ cơ chế: Sale nhập số chưa thuế, khoản thu riêng, một dòng phí đúng một lần trên hoá đơn — [21](../21-e-invoice/README.md) BR-16); gọi là **"phí giao lại"** / "phí giao thất bại". Phí huỷ không đổi (§4.10, BR-35). **Giao lại thất bại lần nữa** quay lại **chính ca đó** (GT-30), phí mới (nếu có) là khoản phí mới.
> - **Giữ hàng chờ khách nhận** — TT-6: đợt đến hạn, thu bằng phiếu thu như thường; **chưa lập hoá đơn** tới khi shipment giao lại `Delivered`; tiền thu trước là **tiền ứng trước** (BR-34).
> - **Cước khách gửi trả thùng khiếu nại** — TT-7: "người nhận trả cước", kho trả **ngoài hệ thống**, bên bán chịu, không thu lại; không có dòng tiền nào với khách trong module này (§4.5).
> - **Bỏ trạng thái đơn `Refunded` / `Partially Refunded`** — TT-8: trạng thái đơn chỉ nói về hàng; **thông tin hoàn** (phải hoàn, đã hoàn, đã chuyển thành khoản trừ, còn phải hoàn) ở phần thanh toán của đơn (§5.2, BR-39). ✅ Chốt 11/12/2026 TT-14.

> ✅ Cập nhật 2026-12-05 (nhắc thanh toán & chứng từ kế toán — [open-questions D147, D148](../../open-questions/README.md)):
> - Hệ thống **nhắc khách trả từng đợt** (3 ngày trước hạn, đúng ngày, trễ 1 ngày, trễ 7 ngày), báo khách khi hàng đã kiểm thùng mà đợt `BEFORE_DELIVERY` còn nợ, báo Kế toán khi một giao dịch vào hàng chờ; khách thấy **tiến độ trả** và **tiền đang chờ đối chiếu** (§4.12, BR-28). Chỉ là thông báo: không đổi tiền, đơn hay bàn giao. *Trạng thái triển khai: backend PR #640, đã merge vào develop.*
> - **Khoản phí** (phí huỷ, phụ phí vận chuyển, phí giao lại) có **3 ngày để trả**: hạn trả = ngày mở + 3, thay "đến hạn ngay" (BR-29; quyết định của chủ dự án, cùng PR #640).
> - **Giao dịch ngân hàng làm chứng từ**: Kế toán thấy giao dịch tiền vào đã khớp với khách, đợt, hợp đồng, đơn, phiếu thu; lọc theo ngày, tổng của bộ lọc; khách xem chuyển khoản của mình đã thành phiếu thu (§4.13, BR-30). Báo cáo công nợ thêm **Tổng nợ**, **hạn mức đã dùng** và **quá hạn xét tín dụng** (§4.7, BR-31).
> - **Cho phép giao trước khi trả** một đợt giao: Sale ghi, bắt buộc lý do; chỉ mở chặn bàn giao của đợt đó, tiền vẫn là nợ (§4.14, BR-32, D147).
> - **Phương án A** (D148): màn tài chính duy nhất là **Tổng quan tài chính** và các màn đi kèm; không làm trang chủ dòng tiền, sổ phiếu thu, sổ chi tiết công nợ theo khách, báo cáo tuổi nợ riêng. Tổng quan thêm **Dự kiến 30 ngày**, **Cần đòi**, **DSO**; Quản lý kinh doanh xem được (§4.15, BR-33).
>
> *Trạng thái triển khai: ba mục sau cùng — backend PR #646, chưa merge (2026-12-05).*

## 1. Mục đích (Purpose)

Ghi nhận **tiền khách chuyển khoản theo từng đợt thanh toán của hợp đồng** bằng **phiếu thu (Payment Receipt)**, sau khi Kế toán đối chiếu sao kê. Ngoài ra module:

- theo dõi **trạng thái từng đợt** (chưa đến hạn, đến hạn, trả một phần, đã trả, đã huỷ) và **cờ quá hạn**;
- theo dõi **công nợ phải thu** — các đợt trả sau giao (`AFTER_DELIVERY`) có kỳ hạn và khoản phí huỷ — cùng **hạn mức công nợ** của khách để cảnh báo / treo đơn;
- xử lý các luồng ngược: **huỷ phiếu thu** khi ghi sai; tính **số tiền phải hoàn** (số tiền phải trả khách) và ghi nhận **đã hoàn**; *(✅ 10/12/2026 — TT-1)* giữ **khoản trừ của khách** khi khách chọn và dùng nó bằng **phiếu thu đối trừ** cho đơn khác của cùng khách;
- *(✅ 2026-12-01; cập nhật 10/12/2026)* mở **khoản phí giao thất bại / giao lại** khi Sale ghi quyết định giao lại cho ca giao thất bại lỗi do khách, **tách đợt `AFTER_DELIVERY`** khi giao có ngoại lệ thành đợt gốc và **đợt con "phần còn lại"** (TT-10) và giảm phải thu khi **bớt** (TT-2), cho đợt đến hạn khi Sale **giữ hàng chờ khách nhận**, và tất toán khi Sale **chấm dứt** ca giao thất bại (§4.1 bước 2a, §4.6 bước 19a … 19d, §4.10, BR-34, BR-35, BR-37, BR-38);
- *(✅ 10/12/2026 — KN-7; tiền chốt ở đợt 4 — TT-2, TT-4)* giảm phải thu khi **hồ sơ khiếu nại `Resolved` với hướng bớt** ([17](../17-order-management/README.md) BR-47), phần dư thành số tiền phải trả khách (hoàn hoặc khoản trừ); hướng **in bù** không đổi tiền.

Payment quyết định các mốc tiền của đơn:

- Đợt `ON_SIGNING` thu đủ → đơn `Pending Payment` tự chuyển `Confirmed` ([14](../14-cart-and-order/README.md)).
- Đợt `BEFORE_DELIVERY` chưa thu đủ → **chặn bàn giao vận chuyển** ([09](../../warehouse/09-shipping/README.md)).
- Đơn hoàn tất và mọi đợt thu đủ → hợp đồng `Completed`.

---

## 2. Actor liên quan

| Actor | Vai trò |
|-------|---------|
| **Khách hàng sỉ** | Chuyển khoản theo **thông tin chuyển khoản của từng đợt** trên cổng hoặc thẻ trong chat (tài khoản nhận, số tiền còn phải trả, nội dung = mã hợp đồng + mã đợt). Xem các đợt, công nợ của mình và vị thế tín dụng. Gửi **đề nghị cấp hạn mức** từ cổng, kèm giấy tờ; rút đề nghị của mình khi chưa được quyết (§4.3 bước 11a) *(✅ Đã chốt 2026-11-26)*. Xem **trạng thái từng đợt giao** kèm các đợt thanh toán gắn đợt đó (§4.8, *✅ 2026-11-29*). *(✅ 2026-12-05)* Nhận **nhắc thanh toán** trong ứng dụng và qua email; thấy tiến độ trả, tiền đang chờ đối chiếu (§4.12) và **chuyển khoản của mình** đã thành phiếu thu (§4.13). *(✅ 10/12/2026 — TT-1, TT-8)* Khi có số tiền phải trả khách, **chọn hoàn hay giữ làm khoản trừ** (trên thẻ giao thiếu / khiếu nại hoặc báo Sale — ✅ TT-11), đổi ý chuyển khoản trừ thành hoàn; xem **thông tin hoàn** của đơn (§5.2) và **khoản trừ còn lại** của mình. |
| **Kế toán (Accountant)** | Đối chiếu sao kê, xem / xuất **Sổ dòng tiền** và nhập **số dư đầu ngày** (§4.11, *✅ 2026-12-05*), **lập phiếu thu** cho các đợt / khoản phí huỷ; xử lý **hàng chờ giao dịch ngân hàng**: gán giao dịch vào đợt (lập phiếu thu từ giao dịch) hoặc bỏ qua có lý do (§4.2 bước 6); **huỷ phiếu thu** ghi sai; chuyển khoản hoàn (ngoài hệ thống) rồi **ghi nhận đã hoàn**. *(✅ 10/12/2026 — TT-1)* Lập / huỷ **phiếu thu đối trừ** dùng khoản trừ của khách cho đợt của đơn khác cùng khách (§4.2 bước 6c). **Duyệt / từ chối hợp đồng chờ duyệt công nợ trước khi gửi** và **đơn treo vì tín dụng** (§4.3). Duyệt hạn mức và kỳ hạn công nợ của khách ([18](../18-customer-information/README.md)); **duyệt / từ chối đề nghị cấp hạn mức** — là người duy nhất quyết (§4.3 bước 11a, BR-21). Xem và **xuất Excel** **báo cáo công nợ theo khách & tuổi nợ**; lọc danh sách phiếu thu theo ngày nhận, xem tổng và **xuất Excel** để nhập phần mềm kế toán (§4.7). *(✅ 2026-11-29)* **Duyệt lịch thanh toán mặc định** có đợt trả sau giao; tự sửa lịch thì coi như đã duyệt (BR-12). Trên danh sách đợt, thấy đợt giao gắn kèm **đã giao ngày nào / chưa giao** và lọc **"đã giao, chưa thu"** (§4.8). *(✅ 2026-12-05)* Được báo khi một giao dịch vào hàng chờ (§4.12); xem giao dịch ngân hàng làm **chứng từ** — khách, đợt, hợp đồng, đơn, phiếu thu đã khớp; lọc theo ngày, tổng của bộ lọc (§4.13); xem lịch sử **cho phép giao trước khi trả** (§4.14); xem **Tổng quan tài chính** (§4.15). |
| **Nhân viên Sale (Sales Staff)** | Gửi thông tin chuyển khoản theo đợt và **nhắc công nợ** cho khách qua [chat](../16-sales-chat/README.md). Xem công nợ của khách, **báo cáo công nợ theo khách & tuổi nợ** (§4.7) và tình trạng các đợt của đơn. Treo tay đơn khi khách quá hạn; gỡ treo đơn lý do thanh toán khi tiền đã đủ trở lại ([17](../17-order-management/README.md)). **Ghi ý kiến** cho đề nghị cấp hạn mức khách gửi, hoặc **tạo đề nghị thay khách** kèm ý kiến; rút đề nghị mình đã tạo (§4.3 bước 11a). *(✅ 2026-11-29)* **Đặt lịch thanh toán mặc định** của khách ([18](../18-customer-information/README.md) §4.1 bước 5a). Trên tab giao hàng của đơn, thấy đợt thanh toán nào đang **chặn bàn giao** của từng đợt giao (§4.8). Thông báo của module tới **Sale phụ trách khách** theo quy tắc chung (BR-22) *(✅ 2026-11-28)*. *(✅ 2026-12-05)* Nhận nhắc **trễ 1 ngày / trễ 7 ngày** của khách mình (§4.12); ghi / rút **cho phép giao trước khi trả** cho một đợt giao, bắt buộc lý do (§4.14, BR-32). *(✅ 10/12/2026)* Nhập **phí giao thất bại / giao lại** khi ghi quyết định giao lại cho ca giao thất bại lỗi do khách ([17](../17-order-management/README.md) BR-43; §4.10, BR-35). *(✅ 10/12/2026 — TT-1, ✅ TT-11)* **Ghi lựa chọn hoàn / khoản trừ** của khách trên đơn, và ghi khi khách đổi ý chuyển khoản trừ thành hoàn (§4.5 bước 15a, 16a). |
| **Quản lý kinh doanh (Sales Manager)** | Xem và **xuất Excel** **báo cáo công nợ theo khách & tuổi nợ** (§4.7). *(✅ 2026-11-29)* **Xem** lịch thanh toán mặc định, đợt thanh toán, đề nghị cấp hạn mức, hoàn tiền, *(10/12/2026)* khoản trừ của khách — chỉ đọc; **không lập, không ghi ý kiến** đề nghị cấp hạn mức, không sửa lịch mặc định (BR-12, BR-21). *(✅ 2026-12-05)* Xem **Tổng quan tài chính** (§4.15, chỉ đọc). |
| **Hệ thống** | Sinh đợt khi hợp đồng `Signed`; nhận giao dịch tiền vào từ SePay và **tự lập phiếu thu** khi nội dung khớp đúng một đợt (§4.2 bước 6); mỗi đêm hỏi lại SePay các giao dịch bị lỡ; chuyển đợt sang `Due` theo mốc; tính lại trạng thái đợt khi lập / huỷ phiếu thu; **tính quá hạn khi đọc** (không còn trạng thái `Overdue`, không có job đêm đặt trạng thái); **quét mỗi đêm** báo Sale đợt vừa quá hạn; tự xác nhận đơn khi đủ đợt `ON_SIGNING`; chặn bàn giao khi đợt `BEFORE_DELIVERY` chưa đủ; tính **số tiền phải hoàn**; hoàn tất hợp đồng; đưa **số liệu lịch sử trả** của khách cho Kế toán xét đề nghị cấp hạn mức (chỉ gợi ý, không tự quyết). *(✅ 2026-12-05)* **Mỗi sáng 07:00** chọn và gửi các nhắc thanh toán đến lượt (§4.12). *(✅ 10/12/2026)* Tách đợt `AFTER_DELIVERY` gắn đợt giao khi giao có ngoại lệ thành đợt gốc và đợt con "phần còn lại" (BR-38), ghi **"giảm do bớt"** và giảm các đợt chưa thu theo thứ tự của BR-37, cho đợt đến hạn khi giữ hàng chờ khách (BR-34); mở khoản phí giao thất bại khi Sale ghi quyết định (BR-35); tạo **khoản trừ** khi khách chọn, tính số đã dùng / còn lại, khôi phục khi huỷ phiếu đối trừ (BR-36); tính **thông tin hoàn** của đơn (BR-39). |

---

## 3. Input / Output

### Input

| Trường | Mô tả | Bắt buộc |
|--------|-------|----------|
| **Phiếu thu** | *(✅ 10/12/2026 — TT-1)* **Loại**: chuyển khoản (thường) hoặc **đối trừ** (§4.2 bước 6c — thay mã tham chiếu sao kê bằng **khoản trừ** được dùng, một dòng cho một đợt của đơn khác cùng khách). Khách, **mã tham chiếu sao kê** (≤ 100 ký tự), ngày nhận (không ở tương lai), ghi chú; **các dòng**: đợt thanh toán hoặc khoản phí huỷ (hoặc khoản phụ phí vận chuyển — BR-24, *✅ 2026-11-29*) của **cùng khách**, mỗi dòng một số tiền > 0 (VND). Tổng phiếu = tổng các dòng | Có |
| **Lịch thanh toán của hợp đồng** | Các đợt (số tiền, mốc `ON_SIGNING` / `BEFORE_DELIVERY` / `AFTER_DELIVERY`, N ngày) — nhận từ [14](../14-cart-and-order/README.md) khi hợp đồng `Signed`. Số tiền các đợt chia từ **tổng giá trị hợp đồng (tổng có thuế)** = dòng hàng + dòng phí khuôn / bản in + dòng phí vận chuyển (nếu có) + tiền thuế VAT các dòng ([14](../14-cart-and-order/README.md) BR-09) | Có |
| Hạn mức & kỳ hạn công nợ của khách | Hạn mức (≥ 0), kỳ hạn mặc định (0–365 ngày) — [18](../18-customer-information/README.md) | Có |
| Sự kiện đơn hàng | Đơn sẵn sàng xuất, ngày giao thành công (*✅ 10/12/2026 — XR-3:* tài xế ghi trên app, Quản lý kho sửa khi sai — [09](../../warehouse/09-shipping/README.md) BR-50; trước đó Quản lý kho ghi — Quyết định 02/12/2026), huỷ đơn, đóng phần còn lại, *(✅ 10/12/2026 — thay "trả hàng được duyệt hoàn tiền")* hồ sơ khiếu nại `Resolved` với hướng bớt hoặc in bù (17 BR-47; *✅ TT-2, TT-4*) ([17](../17-order-management/README.md), [09](../../warehouse/09-shipping/README.md)); *(✅ 2026-12-01; cập nhật 10/12/2026)* quyết định của Sale cho ca giao thất bại — **nhóm lỗi**, **phí giao thất bại / giao lại** (chưa thuế) khi giao lại, ngày quyết định **giữ hàng chờ khách nhận**, **phí huỷ** kèm bên chịu phí khi chấm dứt ([17](../17-order-management/README.md) BR-43); *(✅ 10/12/2026)* kết quả thẻ **"Giao thiếu N thùng"** — giao bù hay bớt, số thùng bớt, shipment giao bù `Delivered` ([17](../17-order-management/README.md) BR-41); *(✅ 10/12/2026 — TT-9)* sửa tay làm **tăng** số thùng nhận, **huỷ bớt** | Có |
| Yêu cầu huỷ phiếu thu | Phiếu thu cần huỷ + lý do (≤ 500); có treo đơn hay không | Khi huỷ |
| **Ghi nhận đã hoàn** | Đơn, số tiền đã hoàn (≤ số còn phải hoàn), ngày chuyển, mã tham chiếu sao kê (chiều chi), ghi chú | Khi hoàn |
| **Lựa chọn hoàn / khoản trừ** *(✅ 10/12/2026 — TT-1)* | Đơn, phần số tiền phải trả khách còn phải hoàn, lựa chọn **hoàn** hoặc **giữ làm khoản trừ**; khách chọn trên thẻ hoặc báo Sale, Sale ghi trên đơn — chưa chọn thì **hoàn** (✅ TT-11) | Khi có số tiền phải trả khách |
| **Chuyển khoản trừ thành phải hoàn** *(✅ 10/12/2026 — TT-1)* | Khoản trừ `Open`, ghi chú; toàn bộ phần còn lại chuyển thành còn phải hoàn của đơn nguồn | Khi khách đổi ý |
| **Đề nghị cấp hạn mức** *(✅ Đã chốt 2026-11-26)* | Hạn mức xin (> 0), kỳ hạn xin (0–365 ngày), lý do; giấy tờ đính kèm (giấy đăng ký kinh doanh, báo cáo tài chính — PDF, Word, Excel, ảnh; tối đa 10 tệp, mỗi tệp ≤ 25 MB); **ý kiến Sale** (bắt buộc trước khi Kế toán xét) và hạn mức Sale gợi ý (không bắt buộc); quyết định của Kế toán: hạn mức và kỳ hạn duyệt, hoặc lý do từ chối | Khách / Sale; Kế toán quyết |
| **Cho phép giao trước khi trả** *(✅ 2026-12-05)* | Đơn, đợt giao của lịch giao, **lý do** (1–500 ký tự); hoặc yêu cầu rút | Sale, khi cần (§4.14) |

### Output

| Kết quả | Dùng bởi |
|---------|----------|
| **Phiếu thu** (`Recorded` / `Voided`; loại chuyển khoản hoặc **đối trừ** — *10/12/2026*) và lịch sử huỷ (người, thời điểm, lý do) | Kế toán, đối soát |
| **Trạng thái các đợt thanh toán** (§5.1) và trạng thái thanh toán của đơn (§5.2) | 14, 17, khách |
| **Thông tin chuyển khoản theo đợt** (tài khoản nhận, số tiền còn phải trả của đợt, nội dung = mã hợp đồng + mã đợt; thẻ trong chat kèm **mã VietQR** để chuyển khoản) | Cổng khách hàng; thẻ trong [16 Sales Chat](../16-sales-chat/README.md) |
| Tín hiệu **đủ đợt `ON_SIGNING`** (xác nhận đơn) và **tình trạng đợt `BEFORE_DELIVERY`** (đủ hay còn thiếu bao nhiêu — để 09 chặn / mở chặn bàn giao) | 14, 17, 09 |
| **Công nợ phải thu** và **vị thế tín dụng** của khách: dư nợ, hạn mức còn lại, quá hạn | Kế toán, Sale, 14 (gửi / ký hợp đồng), khách |
| **Báo cáo công nợ theo khách và tuổi nợ (tính tại hôm nay)** — mỗi khách một dòng: công nợ phải thu chia **trong hạn / quá hạn 1–30 / 31–60 / 61–90 / trên 90 ngày** theo hạn trả, **đợt thanh toán khi ký quá hạn (ngoài công nợ)**, **đã ký chưa đến mốc**, hạn mức và hạn mức còn lại, *(10/12/2026 — ✅ TT-12)* **khoản trừ còn lại**; xuất Excel (§4.7) | Kế toán, Quản lý kinh doanh, Sale |
| **Danh sách phiếu thu** lọc theo ngày nhận, kèm tổng (số phiếu, tổng tiền — chỉ phiếu `Recorded`); **xuất Excel** (phiếu thu và dòng phiếu) để nhập phần mềm kế toán (§4.7) | Kế toán |
| **Sổ dòng tiền** của tài khoản nhận theo kỳ *(✅ 2026-12-05)*: số dư đầu / cuối kỳ, tiền vào / ra, từng giao dịch SePay kèm số dư chạy và trạng thái khớp, các phép đối chiếu; xuất Excel (§4.11) | Kế toán, System Admin |
| **Thông tin hoàn của đơn** *(✅ 10/12/2026 — TT-8)*: **phải hoàn**, **đã hoàn**, **đã chuyển thành khoản trừ**, **còn phải hoàn** (§5.2) — thay việc chuyển đơn sang ~~`Refunded` / `Partially Refunded`~~ | Kế toán, khách (phần thanh toán của đơn); [17](../17-order-management/README.md) (đơn chỉ tự `Completed` / `Closed` khi còn phải hoàn = 0 — 17 BR-20, ✅ TT-14) |
| **Khoản trừ của khách** *(✅ 10/12/2026 — TT-1)*: số tiền, nguồn, ngày tạo, đã dùng, còn lại, trạng thái `Open` / `Used` / `Refunded` (§5.6) và các phiếu đối trừ đã dùng nó | Kế toán, Sale, khách; [18](../18-customer-information/README.md) (hồ sơ khách hiện **khoản trừ còn lại**, chỉ xem) |
| **Đề nghị cấp hạn mức** và kết quả (§5.4); duyệt thì **hạn mức & kỳ hạn của khách** được ghi ngay | Kế toán, Sale, khách; [18](../18-customer-information/README.md) |
| **Số liệu xét đề nghị**: số hợp đồng đã trả đủ, tỷ lệ đợt trả đúng hạn, số ngày trễ trung bình, tiền đã trả 12 tháng gần nhất, dư nợ & quá hạn hiện tại, hạn mức hiện tại, hạn mức gợi ý và các cảnh báo (§4.3 bước 11a) | Kế toán |
| *(✅ 2026-12-05)* **Nhắc thanh toán** (trong ứng dụng, email) và thông báo hàng chờ giao dịch; **tiến độ trả** và **tiền đang chờ đối chiếu** trên cổng (§4.12) | Khách, Sale phụ trách khách, Kế toán |
| *(✅ 2026-12-05)* **Giao dịch ngân hàng làm chứng từ**: liên kết khách / đợt / hợp đồng / đơn / phiếu thu, tổng theo bộ lọc; giao dịch nguồn trên phiếu thu; **chuyển khoản của tôi** cho khách (§4.13) | Kế toán; khách |
| *(✅ 2026-12-05)* **Cho phép giao trước khi trả** của từng đợt giao và lịch sử (người, thời điểm, lý do, người rút) (§4.14) | 09 (mở chặn bàn giao của đợt đó); Sale; Kế toán |
| *(✅ 2026-12-05)* **Tổng quan tài chính**: Còn phải thu, Quá hạn, Đến hạn 7 ngày, **Dự kiến 30 ngày**, **Cần đòi**, **DSO**…, mỗi số mở ra các dòng của nó (§4.15) | Kế toán, System Admin, Quản lý kinh doanh |

---

## 4. Luồng nghiệp vụ từng bước (Step-by-step)

### 4.1. Sinh đợt & đến hạn

1. **Sinh đợt** — khi hợp đồng `Signed` ([14](../14-cart-and-order/README.md)), hệ thống tạo các **đợt thanh toán** theo lịch, tất cả ở `Not Due`. *(✅ Đã chốt 2026-11-28)* Khách ký trước chỉ → `Customer Signed`, **chưa sinh đợt**; chỉ khi công ty ký sau, hoặc Sale ghi nhận file hai bên đã ký, hợp đồng mới `Signed` và xét điều kiện xác nhận đơn.
2. **Đến hạn (`Due`)** theo mốc:

   | Mốc | Chuyển `Due` khi | Hạn trả (để tính quá hạn) |
   |-----|------------------|---------------------------|
   | `ON_SIGNING` | Hợp đồng `Signed` | Ngày ký + N ngày |
   | `BEFORE_DELIVERY` | Đơn `Ready to Fulfill` (hàng đã đủ, chuẩn bị xuất). **Gắn đợt giao *k***: khi đợt *k* "Sẵn sàng" ([17](../17-order-management/README.md) §5.5) | Không có ngày hạn; chặn bàn giao tới khi trả đủ — gắn đợt *k* thì chỉ chặn bàn giao của **đợt k** |
   | `AFTER_DELIVERY` | Đơn giao thành công (`Delivered`) — tài xế ghi trên app ([09](../../warehouse/09-shipping/README.md) BR-50, *✅ 10/12/2026 — XR-3*). **Gắn đợt giao *k***: khi **đợt k** giao thành công hết. *(✅ 10/12/2026 — TT-10)* **Đợt con "phần còn lại"** (bước 2a): khi **shipment giao bù** `Delivered` | Ngày giao thành công (của đơn, hoặc của đợt *k* khi gắn; đợt con: ngày giao bù) + N ngày (mặc định = kỳ hạn công nợ của khách; đợt con dùng cùng N của đợt gốc) |

   > ✅ Đã chốt 2026-11-05: đợt `BEFORE_DELIVERY` đến hạn khi đơn `Ready to Fulfill` và không có ngày quá hạn; với đơn giao nhiều lần, đợt `BEFORE_DELIVERY` **không gắn đợt giao** phải trả đủ trước **lần bàn giao đầu tiên**, đợt `AFTER_DELIVERY` **không gắn đợt giao** tính từ **lần giao cuối cùng** (hoặc ngày đóng phần còn lại). Xem [open-questions D23](../../open-questions/README.md).
   >
   > ✅ Đã chốt 2026-11-07 (lịch giao nhiều đợt): đợt `BEFORE_DELIVERY` / `AFTER_DELIVERY` **gắn được một đợt giao** của lịch giao ([14](../14-cart-and-order/README.md) BR-13, BR-23) — cách thanh toán phổ biến "trả theo giá trị từng đợt nhận hàng"; số tiền gợi ý chia phần còn lại của tổng đơn sau các đợt không gắn theo tỷ lệ giá trị hàng (có thuế) của các đợt giao, nên tổng các đợt không vượt tổng đơn (*✅ Đã chốt 2026-11-25*, [14](../14-cart-and-order/README.md) §4.3 bước 12). Xem [open-questions D37](../../open-questions/README.md).
   >
   > ✅ 2026-12-01, cập nhật 10/12/2026 (ca giao thất bại — [17](../17-order-management/README.md) BR-43): shipment **`Delivery Failed`** không phải lần giao thành công, nên **không** làm đợt `AFTER_DELIVERY` đến hạn và không làm đợt giao "đã giao". Sale quyết giao lại → mốc là lần **shipment giao lại** `Delivered` (*11/12/2026:* bỏ giao lại tại chỗ — chỉ còn shipment giao lại; đợt gắn đợt giao: khi đợt đó giao thành công hết), không phải lúc bàn giao; Sale **giữ hàng chờ khách nhận** → đợt gắn đợt giao đến hạn từ **ngày Sale ghi quyết định** (BR-34) — *(✅ 10/12/2026 — TT-6)* thu bằng phiếu thu như thường, tiền thu là **tiền ứng trước** của đợt, **chưa lập hoá đơn** tới khi shipment giao lại `Delivered`; Sale **chấm dứt** → như đóng phần còn lại (mốc là ngày chấm dứt, cho phần đã giao).

   > ✅ 10/12/2026 ([09](../../warehouse/09-shipping/README.md) BR-46, [17](../17-order-management/README.md) BR-40, BR-41 — GT-13; thay giả định GN-8): shipment **`Delivered with Exceptions`** là lần giao thành công **cho các thùng khách đã nhận**. Đợt `AFTER_DELIVERY` **gắn đợt giao** đó được **tách theo giá trị** (BR-34): phần giá trị thùng đã nhận đến hạn theo **ngày giao** như giao đủ; phần còn lại đến hạn khi **shipment giao bù `Delivered`** — giao bù kèm đợt sau hoặc **giao bù riêng** *(✅ 11/12/2026 — GT-20)*, như nhau; khách chọn **bớt** (hoặc bớt bắt buộc khi thiếu không quá ngưỡng, hoặc quá hạn chọn hướng — [14](../14-cart-and-order/README.md) BR-50) thì phần còn lại **giảm tương ứng** (§4.6 bước 19b). Đợt `AFTER_DELIVERY` **không gắn đợt giao** vẫn tính từ lần giao cuối cùng của đơn — shipment giao bù là một lần giao, thùng bớt coi như đã xử lý. Đợt `BEFORE_DELIVERY` không đổi. ~~Chi tiết tiền (cách tách, làm tròn) chốt ở đợt 4.~~ *(✅ 10/12/2026 — TT-10: cách tách ở bước 2a, BR-38.)*

   2a. **Tách đợt khi giao có ngoại lệ** *(✅ Đã chốt 10/12/2026 — [open-questions §O](../../open-questions/README.md) TT-10; BR-38)* — khi shipment của đợt giao *k* `Delivered with Exceptions`, mỗi đợt `AFTER_DELIVERY` **gắn đợt *k*** tách thành **hai đợt con**:
   - **Đợt gốc** giữ phần = số tiền đợt × (giá trị có thuế của **thùng khách đã nhận** / giá trị có thuế của **mọi thùng thuộc đợt giao *k***), đến hạn theo **ngày giao** (+ N ngày) như giao đủ;
   - **Đợt con "phần còn lại"** = số tiền đợt − phần của đợt gốc; **chưa có hạn** (ở `Not Due`) — đến hạn khi **shipment giao bù `Delivered`** (ngày giao bù + cùng N ngày của đợt gốc); **giảm** hoặc **huỷ** khi bớt (§4.6 bước 19b, BR-37);
   - làm tròn tới đồng, **phần lẻ vào đợt con**; tiền khách **đã trả trước** cho đợt (phiếu thu khi đợt còn `Not Due`) gán vào **đợt gốc trước**, phần vượt đợt gốc mới sang đợt con;
   - đợt con là **đợt bình thường**: nhắc thanh toán, cờ quá hạn, công nợ, dư nợ, hạn mức (BR-10) và các cổng chặn của tiền (cảnh báo / treo tay đơn khi quá hạn — §4.3 bước 11) áp như mọi đợt; thu bằng phiếu thu (kể cả phiếu đối trừ). Tổng hai đợt con luôn bằng số tiền đợt trước khi tách (trừ phần đã giảm do bớt).
   - Sửa tay làm **tăng** số thùng nhận sau đó: đợt con đến hạn ngay theo ngày giao gốc (§4.6 bước 19d, TT-9).

3. Đợt đã được trả trước (`Partially Paid` / `Paid` từ khi còn chưa đến hạn — §4.2 bước 6) **giữ trạng thái** khi tới mốc; đợt `Partially Paid` từ đây có hạn trả để tính quá hạn.
4. **Quá hạn tính khi đọc** — đợt đã tới mốc, đã qua hạn trả mà chưa trả đủ là **quá hạn**: một cờ tính từ ngày hạn trả khi cần đọc, **không phải trạng thái** (đợt trả một phần quá hạn vẫn là `Partially Paid`), không có job đêm nào đặt `Overdue`. **Quét mỗi đêm 00:20** (giờ Việt Nam): mỗi đợt vừa quá hạn được báo trong ứng dụng cho **Sale phụ trách khách** theo quy tắc chung (BR-22; *✅ Chốt lại 2026-11-28 — thay "mọi người có quyền treo tay đơn"*) **đúng một lần** cho mỗi đợt ([§4.3](#43-công-nợ-phải-thu--hạn-mức) bước 11). Danh sách đợt lọc "chỉ đợt quá hạn" theo cờ này.

### 4.2. Ghi nhận tiền về bằng phiếu thu

5. Khách chuyển khoản theo **thông tin chuyển khoản** của đợt — hiển thị trên cổng, và là dữ liệu cho **thẻ "thông tin chuyển khoản theo đợt"** Sale gửi trong [chat](../16-sales-chat/README.md):
   - **tài khoản nhận** của doanh nghiệp (cấu hình sẵn trong hệ thống);
   - **số tiền** còn phải trả của đợt;
   - **nội dung chuyển khoản** = mã hợp đồng + mã đợt;
   - trên thẻ trong chat: **mã VietQR** chứa đủ ba thông tin trên, khách quét bằng ứng dụng ngân hàng để chuyển khoản mà không gõ tay *(✅ Cập nhật 2026-11-15)*.
6. **Lập phiếu thu**, theo một trong hai đường (a, b) cho tiền chuyển khoản; *(✅ 10/12/2026)* ngoài ra Kế toán lập **phiếu thu đối trừ** từ khoản trừ của khách (c). Cả ba cùng ra một phiếu thu và cùng các quy tắc dưới đây, nên đơn, kho và cổng bàn giao không phân biệt phiếu nào do ai lập, hay loại nào.

   **a. Tự động từ ngân hàng (SePay)** *(✅ Đã chốt 2026-11-26)*:
   - SePay đọc tài khoản nhận của doanh nghiệp và gọi webhook của hệ thống cho **mỗi giao dịch** của tài khoản. Tiền vào xử lý như dưới đây; *(✅ Chốt lại 2026-12-05 — thay "tiền ra bỏ qua")* **tiền ra** cũng được lưu, nhưng không vào hàng chờ gán đợt, chỉ để khớp với ghi nhận đã hoàn và lên Sổ dòng tiền (§4.11). Hệ thống kiểm chữ ký (HMAC) hoặc API key của SePay, **lưu giao dịch trước** rồi mới xử lý; một giao dịch chỉ lưu một lần dù SePay gửi lại.
   - Hệ thống đọc **mã hợp đồng + mã đợt** trong nội dung chuyển khoản (đúng nội dung thẻ chuyển khoản điền sẵn; chấp nhận ngân hàng đổi chữ hoa / thường, bỏ hoặc đổi dấu gạch, thêm chữ trước sau).
   - Nội dung chỉ đúng **một đợt** của hợp đồng đã ký, đợt chưa `Paid` / `Cancelled`, đơn chưa huỷ, tiền vào đúng tài khoản nhận và **không vượt số còn phải thu** của đợt → hệ thống **tự lập phiếu thu**: mã tham chiếu sao kê là **mã giao dịch của ngân hàng** (BR-03 nên không ghi trùng), ngày nhận là ngày giao dịch, người lập là **tài khoản hệ thống "Bank feed (SePay)"**.
   - Còn lại thì giao dịch vào **hàng chờ của Kế toán**, kèm lý do: nội dung không có mã đợt, có nhiều đợt, mã không tồn tại, đợt đã trả / đã huỷ hoặc đơn đã huỷ, chuyển thừa so với đợt, vào tài khoản khác, hoặc phiếu thu bị từ chối vì lý do khác.
   - **Mỗi đêm** hệ thống hỏi lại SePay danh sách giao dịch mấy ngày gần nhất để lấy các giao dịch webhook bị lỡ, và xử lý lại giao dịch bị kẹt vì lỗi tạm thời.
   - Trạng thái giao dịch: `Received` (vừa lưu) → `Applied` (đã có phiếu thu) / `Needs Review` (chờ Kế toán) → `Applied` (Kế toán gán) hoặc `Ignored` (Kế toán bỏ qua, có lý do). Phiếu thu lập từ giao dịch bị **huỷ** (§4.4) thì giao dịch quay lại `Needs Review`: tiền vẫn đã về, Kế toán gán lại hoặc bỏ qua.

   **b. Kế toán lập**, từ hàng chờ (chọn khách, các đợt và số tiền của giao dịch; tổng không vượt số tiền giao dịch) hoặc lập tay khi đối chiếu sao kê:
   - chọn khách, nhập **mã tham chiếu sao kê**, ngày nhận;
   - thêm **một hoặc nhiều dòng**: mỗi dòng là một **đợt** (kể cả đợt **chưa đến hạn** — khách trả sớm) hoặc một **khoản phí huỷ** của khách đó, kèm số tiền;
   - mỗi dòng **không vượt số còn phải thu** của đợt / khoản; không ghi cho đợt `Paid` / `Cancelled`;
   - mã tham chiếu sao kê không trùng với phiếu thu khác còn hiệu lực (BR-03).

   **c. Phiếu thu đối trừ** *(✅ Đã chốt 10/12/2026 — [open-questions §O](../../open-questions/README.md) TT-1; BR-36)* — Kế toán dùng **khoản trừ** của khách (§4.5 bước 16a, §5.6) để trả một đợt:
   - chọn khách, **một khoản trừ `Open`** của khách và **một đợt** chưa `Paid` / `Cancelled` của **đơn khác** của **cùng khách** (cùng mã số thuế — ✅ TT-15), nhập số tiền; ngày nhận = ngày lập;
   - số tiền > 0, **≤ còn lại của khoản trừ** và **≤ còn phải thu của đợt**; **không tự đối trừ**: đợt thuộc đơn nguồn của khoản trừ thì bị từ chối;
   - **không có tiền ngân hàng**: không có mã tham chiếu sao kê (BR-03 không áp), không có giao dịch nguồn, không lập từ hàng chờ giao dịch;
   - kết quả như mọi phiếu thu (bước 7); khoản trừ: **đã dùng** tăng, **còn lại** giảm, còn lại = 0 → `Used`. Hoá đơn **không đổi** ([21](../21-e-invoice/README.md)).

   > ⚠️ Giả định: phiếu thu đối trừ **không vào Sổ dòng tiền**, không khớp giao dịch ngân hàng; có trong **danh sách phiếu thu** với loại "đối trừ" (§4.7 bước 22, §4.11). Xem [open-questions TT-16](../../open-questions/README.md).

   Phiếu thu `Recorded` **không sửa được** (BR-04).

   > ✅ Đã chốt 2026-11-06: khoản tiền **không gắn được với đợt nào** (nội dung chuyển khoản sai, khách chuyển thừa, tiền về sau khi đơn đã huỷ) **không ghi vào hệ thống**: Kế toán chỉ lập phiếu thu cho phần đã xác định được đợt; phần còn lại xử lý ở phần mềm kế toán (hoàn cho khách hoặc trừ vào đơn sau theo thoả thuận). Xem [open-questions D36](../../open-questions/README.md). *(Cập nhật 2026-11-26)* Giao dịch như vậy từ ngân hàng nằm ở hàng chờ: Kế toán gán phần xác định được, hoặc bỏ qua với lý do; phần thừa vẫn xử lý ở phần mềm kế toán. *(10/12/2026 — TT-1)* Tiền thừa chưa ghi vào hệ thống **không** thành khoản trừ: khoản trừ chỉ sinh từ **số tiền phải trả khách** do hệ thống tính (§4.5).
7. **Kết quả** — hệ thống tính lại các đợt có trong phiếu:
   - Đợt trả một phần → `Partially Paid`; trả đủ → `Paid`.
   - Mọi đợt `ON_SIGNING` của hợp đồng `Paid` → đơn `Pending Payment` tự chuyển `Confirmed`. Ngoài ra hệ thống **đối soát mỗi giờ**: đơn `Pending Payment` có hợp đồng `Signed` đã thu đủ mọi đợt `ON_SIGNING` mà chưa được xác nhận (lần chuyển tự động bị lỗi) thì được xác nhận *(✅ Đã chốt 2026-11-25)*.
   - Mọi đợt `BEFORE_DELIVERY` `Paid` → mở chặn bàn giao ([09](../../warehouse/09-shipping/README.md)); đợt gắn đợt giao *k* `Paid` → mở chặn cho **đợt k** (các đợt `BEFORE_DELIVERY` không gắn vẫn phải `Paid` trước lần bàn giao đầu tiên).
   - Đơn đã hoàn tất và mọi đợt `Paid` → hợp đồng `Completed` ([14](../14-cart-and-order/README.md)).

### 4.3. Công nợ phải thu & hạn mức

8. **Công nợ phải thu** của khách gồm các đợt `AFTER_DELIVERY` đã đến hạn chưa trả đủ và các khoản phí huỷ chưa trả. Khách xem trên cổng; Sale nhắc qua chat. *(10/12/2026 — ✅ TT-12)* **Khoản trừ còn lại** của khách **không** tự giảm công nợ, dư nợ hay hạn mức — chỉ giảm khi Kế toán lập phiếu thu đối trừ cho một đợt (§4.2 bước 6c). Kế toán, Quản lý kinh doanh và Sale theo dõi mọi khách trên **báo cáo công nợ theo khách và tuổi nợ** (§4.7).
9. **Kiểm tín dụng** trên phần trả sau giao (BR-10):
   - Khách có đợt / khoản **quá hạn** → `OVERDUE`.
   - Dư nợ + tổng các đợt `AFTER_DELIVERY` của hợp đồng mới > hạn mức → `OVER_LIMIT`.
   - Còn lại → `WITHIN_LIMIT`.

   Kiểm **hai lần**: lúc Sale **gửi hợp đồng** và lúc hợp đồng **`Signed`**. Hợp đồng không có đợt `AFTER_DELIVERY` thì không kiểm.

   *(✅ Đã chốt 2026-11-28)* Hợp đồng có điều khoản khác chuẩn phải **được duyệt điều khoản trước** rồi mới kiểm công nợ; hai lượt duyệt độc lập ([14](../14-cart-and-order/README.md) BR-28).

   **Duyệt công nợ trước khi gửi** *(✅ Đã chốt 2026-11-26, QĐ-B — thay "lúc gửi chỉ cảnh báo")*: lúc Sale bấm **Gửi**, kiểm ra `OVERDUE` / `OVER_LIMIT` thì hợp đồng **không tới khách** mà **chờ Kế toán duyệt** (BR-11):
   - hợp đồng vẫn `Draft` (khách không thấy), không xuất bản PDF; hợp đồng **khoá sửa và khoá gửi**; hệ thống **lưu lại số liệu lúc gửi** — hạn mức, dư nợ, phần trả sau giao của hợp đồng, số tiền đang quá hạn — gắn với **phiên bản hợp đồng** Sale đã gửi, để sau này xem lại vì sao đã duyệt; Kế toán (người giữ quyền duyệt tín dụng) được **báo trong ứng dụng**, và được **nhắc lại** khi hợp đồng chờ quá **24 giờ**;
   - **Kế toán duyệt** (bắt buộc ghi chú) → hệ thống kiểm lại như khi gửi (khách `Active`, cửa sổ giao chưa qua, khách còn hạn mức công nợ được duyệt — BR-12) rồi **gửi khách ngay** → hợp đồng `Sent`, người gửi là Sale đã gửi duyệt; Sale được báo;
   - **Kế toán từ chối** (bắt buộc lý do) → hợp đồng **về nháp cho Sale sửa** (thường là tăng phần thu trước giao, bớt đợt `AFTER_DELIVERY`) rồi gửi lại; **không huỷ đơn, không huỷ hợp đồng**; Sale được báo, lý do xem trên hợp đồng;
   - **Sale rút lại** khi đang chờ → về nháp; **huỷ hợp đồng / huỷ đơn** khi đang chờ → lượt duyệt kết thúc;
   - *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D124](../../open-questions/README.md))* **khách chấp nhận báo giá bổ sung** của đơn khi đang chờ → lượt duyệt **bị rút** (ghi chú "Đơn đổi theo QT-…-BS1"), người duyệt được báo; hợp đồng ở nháp với tổng mới, gửi lại thì kiểm công nợ lại trên tổng mới. Đơn có báo giá bổ sung đang mở thì không gửi duyệt được ([14](../14-cart-and-order/README.md) BR-47);
   - người duyệt / từ chối phải **khác** người gửi duyệt (bốn mắt).

   **Lúc hợp đồng chuyển `Signed`** kiểm lại: không đạt → đơn **`On Hold` lý do tín dụng** (bước 10). Mốc này là khi **công ty đã ký**, không phải lúc khách mới ký → `Customer Signed` *(✅ Đã chốt 2026-11-28)*. Riêng hợp đồng **đã được Kế toán duyệt trước khi gửi**: kiểm lúc ký vẫn không đạt nhưng **không xấu hơn lúc duyệt** — không có khoản quá hạn mới, số quá hạn không tăng, dư nợ + phần trả sau giao không vượt con số đã duyệt — thì **cho qua**, không treo; kết quả kiểm được ghi kèm lượt duyệt trước khi gửi. Xấu hơn thì treo như mọi hợp đồng khác *(✅ Đã chốt 2026-11-26)*.

   Đơn treo vì tín dụng *(✅ Đã chốt 2026-11-25)*: Kế toán (người giữ quyền duyệt đơn treo tín dụng) nhận **thông báo trong ứng dụng** một lần cho mỗi lần treo và thấy ô **"Đơn chờ duyệt tín dụng"** trên dashboard; **khách được báo** trên trang đơn: đơn đang chờ xác nhận công nợ, nếu không được xác nhận thì khoản đã trả được hoàn toàn bộ.
10. **Đơn treo vì tín dụng** — kế toán quyết định:
    - **Duyệt** (bắt buộc ghi chú) → đơn tiếp tục: `Pending Payment` nếu còn đợt `ON_SIGNING` chưa đủ, nếu không thì `Confirmed`.
    - **Từ chối** (bắt buộc ghi chú) → hợp đồng **chấm dứt theo điều kiện tín dụng** in trong hợp đồng (BLDS Điều 120; điều khoản chỉ in khi lịch có đợt `AFTER_DELIVERY` — [14](../14-cart-and-order/README.md) §4.3 bước 13, BR-14), đơn bị huỷ với lý do `CREDIT_REJECTED`; tiền đã thu (nếu có) **hoàn toàn bộ** — thành số tiền phải hoàn (§4.5; *10/12/2026 — TT-1:* khách chọn hoàn hoặc giữ làm khoản trừ). Trong hệ thống hợp đồng **giữ `Signed`** (hợp đồng đã ký không chuyển `Cancelled`) và được **thanh lý** — `Liquidated` — khi tiền của đơn đã xử lý xong ([14](../14-cart-and-order/README.md) §5.2). Đơn treo trước `Confirmed` nên chưa có Đơn sản xuất nào in hàng loạt, không có phí huỷ *(✅ Đã chốt 2026-11-25)*.

    Duyệt hay từ chối thì **Sale phụ trách khách** của đơn (quy tắc chung — BR-22) nhận thông báo ngay (duyệt: thông tin; từ chối: cảnh báo) — [00](../../00-system-overview/README.md) §6.

    Mọi kết quả kiểm và quyết định được ghi lịch sử: `WITHIN_LIMIT` / `OVER_LIMIT` / `OVERDUE` / `APPROVED` / `REJECTED`; kiểm lúc ký được cho qua nhờ lượt duyệt trước khi gửi thì ghi kèm lượt duyệt đó. Mỗi lượt duyệt trước khi gửi cũng được lưu (chờ / duyệt / từ chối / rút lại, số liệu lúc gửi, người và thời điểm quyết, ghi chú).
11. **Khách phát sinh quá hạn sau khi đơn đã xác nhận** — hệ thống cảnh báo **Sale phụ trách khách** (BR-22); Sale có thể treo tay các đơn đang chạy của khách ([17](../17-order-management/README.md) §4.9) — người khác người phụ trách treo thì ghi "làm hộ" và báo người phụ trách ([17](../17-order-management/README.md) BR-32).

    11a. **Đề nghị cấp hạn mức** *(✅ Đã chốt 2026-11-26 — QĐ-A)* — cách khách **xin** hạn mức hoặc **xin nâng** hạn mức (BR-21):
    - **Khách gửi từ cổng**: hạn mức xin, kỳ hạn xin, lý do, kèm giấy tờ (giấy đăng ký kinh doanh, báo cáo tài chính) → `Submitted`. Hệ thống báo trong ứng dụng cho **Sale phụ trách khách** theo quy tắc chung (BR-22; *✅ Chốt lại 2026-11-28 — thay "mọi người có quyền ghi ý kiến"*).
    - **Sale ghi ý kiến** (bắt buộc; được gợi ý một hạn mức) → `Pending Approval`. Hệ thống báo **Kế toán**.
    - Hoặc **Sale tạo đề nghị thay khách**, kèm ý kiến ngay → `Pending Approval`.
    - *(✅ Đã chốt 2026-11-29)* "Sale" ở hai bước trên là **Nhân viên Sale**; **Quản lý kinh doanh không lập, không ghi ý kiến** đề nghị cấp hạn mức — chỉ xem.
    - **Kế toán xét** trên **số liệu lịch sử trả** của khách do hệ thống tính: số hợp đồng đã trả đủ (mọi đợt đã trả, hoặc đã được giảm khi đóng phần còn lại), tỷ lệ đợt trả đúng hạn (đợt có hạn trả, trả đủ bằng phiếu thu có ngày nhận ≤ hạn trả), số ngày trễ trung bình của các đợt trả trễ, tiền đã trả trong 12 tháng gần nhất (theo ngày nhận của phiếu thu còn hiệu lực), dư nợ và quá hạn hiện tại (BR-10), hạn mức hiện tại. Hệ thống **chỉ cảnh báo, không tự quyết**: khách có ít hơn **2** hợp đồng đã trả đủ → "chưa đủ lịch sử"; hạn mức xin vượt **hạn mức gợi ý** (= tiền trả trung bình một tháng của 12 tháng gần nhất × **1** tháng) → "vượt mức gợi ý"; khách đang quá hạn → "đang quá hạn". Hai con số 2 và 1 là cấu hình *(✅ Đã chốt 2026-11-26)*.
    - **Duyệt**: Kế toán nhập hạn mức và kỳ hạn, hạn mức **không cao hơn mức khách xin** (muốn cao hơn thì khách gửi đề nghị mới); hạn mức & kỳ hạn của khách ([18](../18-customer-information/README.md)) được ghi **ngay trong cùng thao tác**, ghi người và thời điểm duyệt như khi sửa tay → `Approved`.
    - **Từ chối**: bắt buộc lý do; hạn mức của khách giữ nguyên → `Rejected`. Khách xem được lý do trên đề nghị.
    - Duyệt hay từ chối thì **khách** và **Sale đã ghi ý kiến** được báo trong ứng dụng.
    - **Người đã gửi** rút được đề nghị khi chưa được quyết → `Withdrawn` (khách rút đề nghị mình gửi từ cổng; Sale rút đề nghị mình tạo).
    - Form **"Sửa hạn mức & kỳ hạn"** ([18](../18-customer-information/README.md) §4.1 bước 5) **vẫn giữ**, để Kế toán tự hạ / nâng hạn mức khi không có đề nghị (ví dụ khách trả chậm).

    > Hướng phát triển (chưa làm, *✅ Đã chốt 2026-11-26*): bắt xem lại hạn mức định kỳ (ví dụ mỗi 12 tháng).

### 4.4. Huỷ phiếu thu

12. Phiếu thu ghi sai (nhầm khách, nhầm đợt, sai số tiền) → kế toán **huỷ phiếu thu**, bắt buộc lý do. Hệ thống:
    - chuyển phiếu sang `Voided`, **giữ nguyên nội dung** và ghi người, thời điểm, lý do (không xoá);
    - **tính lại** trạng thái các đợt trong phiếu (`Paid` → `Partially Paid` / `Due` / `Not Due`; cờ quá hạn tính lại theo hạn trả);
    - mã tham chiếu sao kê của phiếu được dùng lại cho phiếu lập đúng.
13. Không huỷ được khi đơn của đợt trong phiếu đã `Cancelled` / `Completed` / `Closed` / đã ghi nhận hoàn tiền *(10/12/2026 — TT-1: hoặc đã chuyển thành khoản trừ)*. *(✅ 10/12/2026 — KN-1: bỏ điều kiện "đang trả hàng" cùng trạng thái `Return Requested`.)*

    13a. **Huỷ phiếu thu đối trừ** *(✅ 10/12/2026 — TT-1; BR-36)* — như mọi phiếu thu (bước 12–14: bắt buộc lý do, tính lại đợt, có thể phải treo đơn), và **khôi phục khoản trừ**: đã dùng giảm, còn lại tăng đúng số của phiếu; khoản trừ `Used` (hoặc `Refunded` — phần còn lại trước đó đã chuyển thành phải hoàn) quay lại `Open` với số còn lại vừa khôi phục. Không có giao dịch nào quay lại hàng chờ.

14. Huỷ làm một đơn đã `Confirmed` **không còn đủ đợt `ON_SIGNING`** thì:
    - kế toán phải chọn **treo đơn**, nếu không thao tác bị từ chối;
    - đơn → `On Hold` lý do **thanh toán**;
    - Sale chỉ gỡ treo được khi tiền đã đủ lại ([17](../17-order-management/README.md)).

    **Sale phụ trách khách** (quy tắc chung — BR-22) nhận thông báo khi đơn bị treo vì thanh toán, và nhận thêm một thông báo khi các đợt `ON_SIGNING` đã đủ tiền lại; hệ thống **không tự gỡ treo** *(✅ Đã chốt 2026-11-25)*.

    Huỷ làm đợt `BEFORE_DELIVERY` thiếu tiền (khi chưa bàn giao) → bàn giao lại bị chặn tự động.

### 4.5. Hoàn tiền & khoản trừ của khách *(cập nhật 10/12/2026 — [open-questions §O](../../open-questions/README.md) TT-1 … TT-8)*

15. Hệ thống tính **số tiền phải hoàn** của đơn — *(✅ 10/12/2026 — TT-1)* là **số tiền phải trả khách**: khách chọn **hoàn** hoặc **giữ làm khoản trừ** (bước 15a) — khi:
    - **huỷ đơn / đóng phần còn lại**: tiền đã thu vượt phần phải giữ (giá trị hàng đã giao + phí huỷ) — xem [17](../17-order-management/README.md) §4.8 và §4.6 dưới đây;
    - ~~**trả hàng** được duyệt hoàn tiền~~ — *(✅ 10/12/2026 — KN-7; tiền chốt ở đợt 4 — TT-2, TT-3, TT-4, TT-7)* **hồ sơ khiếu nại `Resolved` với hướng bớt** ([17](../17-order-management/README.md) §4.10, BR-47): giá trị (có thuế) của số thùng bớt (đã về kho, Quản lý kho xác nhận lỗi) **giảm phải thu** theo thứ tự của §4.6 bước 19c (BR-37); chỉ **phần còn dư** (các đợt liên quan đã thu) mới thành số tiền phải hoàn. Thùng bớt đã có hoá đơn → bên bán lập **hoá đơn điều chỉnh giảm**, mỗi hồ sơ một nháp ([21](../21-e-invoice/README.md) BR-18, TT-3). Hướng **in bù / giao bù**: điều chỉnh giảm cho thùng lỗi + **hoá đơn mới** cho shipment giao bù, **tiền đối trừ = 0** — **không** sinh số tiền phải hoàn, **không** sinh khoản phải thu hay đợt thu (TT-4). **Cước khách gửi trả** thùng lỗi: khách gửi theo hình thức "người nhận trả cước", kho trả khi nhận, **ngoài hệ thống**, bên bán chịu, **không thu lại** cả khi kho kiểm thấy không lỗi — không có dòng tiền nào với khách trong module này (TT-7; [14](../14-cart-and-order/README.md) BR-51, [16](../16-sales-chat/README.md) BR-25);
    - **từ chối đơn treo tín dụng** mà đã có tiền thu (§4.3);
    - ~~**hàng bên vận chuyển hoàn về do lỗi của bên vận chuyển** (`DAMAGED`): kho xác nhận phiếu nhập hàng hoàn là tất toán chuyến đó~~ — *lỗi thời 10/12/2026 (GT-2):* mất / hư trên đường **không còn tất toán, không hoàn tiền ngay**; thùng thiếu đi theo giao bù / bớt (BR-34); đơn đã tất toán theo luật cũ giữ nguyên;
    - *(✅ 10/12/2026 — TT-2; thay giả định GT-21)* **bớt** sau giao thiếu khi các đợt chưa thu không đủ để giảm hết giá trị phần bớt (khách đã trả tiền phần đó) (§4.6 bước 19b, BR-37);
    - *(✅ 2026-12-01; 10/12/2026 — TT-6)* **chấm dứt ca giao thất bại** (§4.6 bước 19a), kể cả sau khi đã **giữ hàng chờ khách nhận** (tiền ứng trước của đợt đã đến hạn vào tiền đã thu). Phiếu nhập Hàng hoàn của hàng giao thất bại chở về **không** sinh số tiền phải hoàn.

    15a. **Khách chọn hoàn hay giữ làm khoản trừ** *(✅ Đã chốt 10/12/2026 — TT-1; BR-36)* — mỗi lần phát sinh số tiền phải trả khách, khách chọn: **hoàn** (bước 16) hoặc **giữ làm khoản trừ** (bước 16a) để trừ vào đơn sau. Chọn khoản trừ thì phần đó thành **đã chuyển thành khoản trừ** của đơn, không còn phải hoàn (§5.2).

    >  **✅ Đã chốt 11/12/2026:** khách chọn trên thẻ ("Giao thiếu N thùng", khiếu nại — [16](../16-sales-chat/README.md)) hoặc báo Sale; **Sale ghi lựa chọn trên đơn**; chưa chọn thì mặc định **hoàn**. Chỉ phần **còn phải hoàn** (chưa ghi nhận đã hoàn) mới chuyển được thành khoản trừ. Xem [open-questions TT-11](../../open-questions/README.md).

16. Kế toán **chuyển khoản hoàn ngoài hệ thống**, rồi **ghi nhận đã hoàn**: số tiền (≤ số còn phải hoàn), ngày chuyển, mã tham chiếu sao kê. Có thể ghi nhiều lần (hoàn nhiều đợt). Ghi sai → huỷ ghi nhận, bắt buộc lý do. *(✅ 2026-12-05)* Giao dịch tiền ra SePay báo về **tự khớp** với ghi nhận đã hoàn cùng mã tham chiếu và số tiền (§4.11 bước 35).

    16a. **Khoản trừ của khách (Customer credit)** *(✅ Đã chốt 10/12/2026 — TT-1; §5.6, BR-36)* — khách chọn giữ làm khoản trừ thì hệ thống tạo một khoản trừ: **mã**, **khách**, **số tiền**, **nguồn** (đơn / hồ sơ khiếu nại / thẻ giao thiếu / ca giao thất bại / huỷ đơn — luôn có **đơn nguồn**), **ngày tạo**, **số đã dùng**, **số còn lại**, trạng thái `Open`. Kế toán dùng nó bằng **phiếu thu đối trừ** cho một đợt của **đơn khác** của cùng khách (§4.2 bước 6c); huỷ phiếu đối trừ thì khoản trừ được khôi phục (§4.4 bước 13a). Kế toán, Sale và khách xem danh sách khoản trừ của khách (đã dùng cho đợt nào, còn lại bao nhiêu); hồ sơ khách hiện **khoản trừ còn lại** ([18](../18-customer-information/README.md), chỉ xem).

    >  **✅ Đã chốt 11/12/2026:** khoản trừ **không hết hạn**, dùng được cho **mọi đơn** của cùng khách (cùng mã số thuế). Xem [open-questions TT-15](../../open-questions/README.md).

    16b. **Khách đổi ý — chuyển khoản trừ thành hoàn** *(✅ 10/12/2026 — TT-1)*: Sale ghi theo yêu cầu khách (✅ TT-11) → **toàn bộ phần còn lại** của khoản trừ chuyển thành **còn phải hoàn** của đơn nguồn (đã chuyển thành khoản trừ giảm tương ứng); khoản trừ → `Refunded` (phần đã dùng giữ nguyên); Kế toán hoàn và ghi nhận như bước 16.

17. ~~**Đã hoàn đủ** số phải hoàn → đơn chuyển `Refunded` / `Partially Refunded`~~ — *(✅ Đã chốt 10/12/2026 — TT-8; thay giả định KN-18; BR-39)* **bỏ** hai trạng thái đơn `Refunded` / `Partially Refunded` (dữ liệu cũ giữ); trạng thái đơn chỉ nói về hàng. Hoàn tiền là **thông tin hoàn** ở phần thanh toán của đơn (§5.2): phải hoàn, đã hoàn, đã chuyển thành khoản trừ, còn phải hoàn. Đơn `Returned` → `Closed` khi **không còn tiền phải hoàn** ([17](../17-order-management/README.md) BR-20).

    >  **✅ Đã chốt 11/12/2026:** đơn chỉ **tự** `Completed` / `Closed` khi **còn phải hoàn = 0** (mọi số tiền phải trả khách đã hoàn hoặc đã chuyển thành khoản trừ). Xem [open-questions TT-14](../../open-questions/README.md).

    > ✅ Đã chốt 2026-11-06: không còn **lệnh hoàn tiền** có vòng đời `Pending` / `Completed` / `Failed`; hệ thống chỉ tính số phải hoàn, Kế toán ghi nhận đã hoàn. Hoàn không thành công (sai tài khoản…) thì Kế toán chưa ghi nhận cho tới khi hoàn lại được. Xem [open-questions D15](../../open-questions/README.md).

### 4.6. Huỷ đơn, đóng phần còn lại & phí huỷ

18. **Huỷ đơn** ([17](../17-order-management/README.md) §4.8). Tiền khách trả trước khi nhận hàng (kể cả đợt `ON_SIGNING`) là **khoản thanh toán trước**, không phải tiền đặt cọc; điều khoản huỷ in trong hợp đồng: huỷ trước khi đưa vào in hàng loạt thì hoàn toàn bộ, không phí; sau đó chỉ huỷ khi bên bán đồng ý, kèm phí huỷ theo thoả thuận ([14](../14-cart-and-order/README.md) §4.3 bước 13; [17](../17-order-management/README.md) BR-11; *✅ Đã chốt 2026-11-25*):
    - Các đợt chưa `Paid` của đơn → `Cancelled`.
    - Tổng tiền đã thu của các đợt của đơn **trả phí huỷ trước** (nếu có phí).
    - Phần thừa → **số tiền phải hoàn** (§4.5; *10/12/2026 — TT-1:* khách chọn hoàn hoặc giữ làm khoản trừ). Phần phí còn thiếu → **khoản phí huỷ**, ~~đến hạn ngay ngày huỷ~~ đến hạn (`Due`) ngay ngày huỷ, **hạn trả = ngày huỷ + 3 ngày** *(chốt lại 2026-12-05 — quyết định của chủ dự án, backend PR #640; BR-29)*, do khách trả (vòng đời như đợt, bắt đầu từ `Due`; thu bằng phiếu thu).
    - *(✅ 2026-11-28, D46 · D50)* Mọi lần huỷ có phí (và phí đóng phần còn lại — bước 19) có trường **Bên chịu phí** do Sale chọn, bắt buộc, không chọn sẵn ([17](../17-order-management/README.md) §4.8 bước 30, 33). **Bên chịu phí = Công ty**: khách **không** trả phí — tiền đã thu hoàn toàn bộ như huỷ không phí, không có khoản phí huỷ, không vào công nợ phải thu; số phí (kèm lý do, chi tiết) ghi nhận là **chi phí của công ty** để Kế toán xử lý. **Bên chịu phí = Khách**: như trên.

    > ✅ Đã chốt 2026-11-28 (D50): Kế toán xem khoản chi phí công ty chịu ở **phần tiền của đơn** (kết quả huỷ / đóng phần còn lại) với nhãn **"Phí do công ty chịu"** và **lọc được danh sách đơn** theo trường này; chưa có báo cáo / xuất Excel riêng. Xem [open-questions D50](../../open-questions/README.md).
19. **Đóng phần còn lại** của đơn giao một phần: hệ thống **giảm số còn phải thu** của các đợt chưa trả đủ theo giá trị phần bị đóng (= số thùng bị đóng × số cái / thùng × đơn giá / cái — [14](../14-cart-and-order/README.md) BR-08 — cộng tiền thuế VAT tương ứng của dòng; **đợt gắn với đợt giao bị đóng trước**, rồi đợt muộn nhất trước — `AFTER_DELIVERY` trước), để khách không bao giờ trả nhiều hơn giá trị hàng đã nhận cộng phí (nếu có). Đã thu vượt phần phải giữ → số tiền phải hoàn (hoàn hoặc khoản trừ — TT-1). Phí đóng phần còn lại cũng có **Bên chịu phí** như bước 18 (*✅ 2026-11-28, D50*): Công ty chịu → khách không trả phí, số phí ghi là chi phí công ty.

    > ✅ Đã chốt 2026-11-05: **dòng phí khuôn / bản in** không thuộc "phần bị đóng" — đóng phần còn lại chỉ giảm theo giá trị hàng chưa giao, phí khuôn / bản in vẫn phải thu đủ (khuôn / bản in đã làm). Xem [open-questions](../../open-questions/README.md).

    > ⚠️ Giả định: vì các đợt chia trên tổng có thuế ([14](../14-cart-and-order/README.md) BR-21), giá trị phần bị đóng được giảm **cả tiền thuế VAT** của phần hàng đó; **dòng phí vận chuyển** cũng không thuộc "phần bị đóng" (như phí khuôn / bản in). Xem [open-questions D32](../../open-questions/README.md).

    > ✅ Đã chốt 2026-11-28: hướng khách chọn trên **thẻ "Đơn thiếu N thùng"** ([17](../17-order-management/README.md) §4.14) dùng đúng hai quy tắc trên — ~~**huỷ đơn** theo bước 18,~~ **giao một phần rồi đóng phần còn lại** theo bước 19; số tiền trên thẻ tính theo cùng cách. *(✅ Chốt lại 2026-11-29: thẻ không còn hướng huỷ đơn; khách thiếu thùng muốn huỷ thì gửi yêu cầu huỷ, tiền theo bước 18 như mọi lần huỷ — có phí thì có bên chịu phí.)* **Giảm số thùng** (chỉ bỏ số thùng thiếu của đợt đang xuất, không phụ lục) giảm số phải thu như bước 19 cho riêng số thùng bỏ, không phí (*✅ 2026-11-28* — [open-questions D45](../../open-questions/README.md)).

    > ✅ Đã chốt 2026-11-05: giảm số phải thu khi đóng phần còn lại được hệ thống tự điều chỉnh trên các đợt, còn phụ lục / thanh lý hợp đồng tương ứng làm ngoài hệ thống; đợt chưa trả của đơn huỷ chuyển trạng thái `Cancelled` (bổ sung ngoài danh sách trạng thái đợt đã chốt). Xem [open-questions](../../open-questions/README.md).

    19a. **Chấm dứt sau giao thất bại** *(✅ Chốt lại 2026-12-01 — [open-questions D58](../../open-questions/README.md); cập nhật 10/12/2026 — GT-4, GT-6)* — Sale ghi **chấm dứt** cho ca giao thất bại lỗi do khách ([17](../17-order-management/README.md) BR-43) khi khách muốn huỷ hẳn (căn cứ **thoả thuận** — được từ khi ca mở) hoặc sau thông báo chấm dứt khi khách không trả lời (căn cứ **thông báo** — chỉ khi đã quá **N ngày kể từ ngày giao thất bại** — [14](../14-cart-and-order/README.md) BR-37); căn cứ chỉ được ghi lại, không đổi cách tính tiền dưới đây:
    - toàn bộ **phần chưa giao** của đơn bị đóng; số còn phải thu của các đợt chưa trả đủ được **giảm như bước 19** (đợt gắn đợt giao bị đóng trước); đợt đã giao giữ nguyên;
    - **phí huỷ** theo **điều khoản huỷ** in trên hợp đồng ([14](../14-cart-and-order/README.md) §4.3 bước 13 — % số tiền đã nhận hoặc số tiền cụ thể, không vượt giá trị hợp đồng), Sale nhập, **0 được**, kèm **Bên chịu phí** như bước 18;
    - tiền đã thu **trả phí huỷ trước**; phần thừa → **số tiền phải hoàn** (§4.5 — khách chọn hoàn hoặc giữ làm khoản trừ, TT-1); phần phí còn thiếu → **khoản phí huỷ** Kế toán thu (bắt đầu từ `Due`, vào công nợ phải thu);
    - *(✅ 10/12/2026 — TT-6)* ca đã **giữ hàng chờ khách nhận** trước đó: hàng giữ chưa giao nên thuộc phần bị đóng; tiền khách đã trả cho đợt đã đến hạn là **tiền ứng trước** (chưa có hoá đơn) — tính vào tiền đã thu như trên;
    - (các) khoản **phí giao thất bại / giao lại** đã mở trước đó (đến hạn khi Sale ghi quyết định giao lại — BR-35) **giữ nguyên**; không có phí nào khác ngoài phí huỷ;
    - hàng **còn trên xe** (chưa về kho) được đóng cùng; khi về, phiếu nhập Hàng hoàn chỉ nhập hàng — **không** sinh khoản nào nữa; hàng thành tồn tự do của SKU khách ([17](../17-order-management/README.md) BR-43).

    > ⚠️ Còn mở — chờ chủ dự án ([open-questions D58](../../open-questions/README.md) điểm A): khi chấm dứt, **dòng phí vận chuyển** và **phí khuôn / bản in** của hợp đồng có **vẫn phải trả thêm** ngoài phí huỷ không. **Hệ thống tạm làm** *(2026-12-01, theo backend)*, **theo từng ca**: nguyên nhân Sale ghi là **của khách** → **không miễn gì** (phí vận chuyển và phí khuôn / bản in vẫn phải trả); nguyên nhân **khác** → **miễn phần phí vận chuyển của shipment hoàn về** (như Q-19 — phần phí vận chuyển kèm thuế theo tỷ lệ hàng của shipment trên hàng của đơn), phí khuôn / bản in không miễn; ca đang giao lại thì theo nguyên nhân Sale ghi lúc quyết giao lại. *(10/12/2026 — GT-6: chấm dứt chỉ còn khi nhóm lỗi là do khách, nên nhánh "nguyên nhân khác" không còn dùng cho ca mới.)* Đề xuất trước đó: **vẫn phải trả** (như đóng phần còn lại — bước 19, D32 — và khớp điều khoản B2B đã công bố như Atlas Copco Việt Nam mục 11.1 / 12.3, Avery Dennison Việt Nam điều 5); trần 8% (Luật Thương mại Điều 301) chỉ áp nếu khoản thu được gọi là **phạt vi phạm**.

    19b. **Bớt sau giao thiếu** *(✅ Đã chốt 10/12/2026 — [open-questions §M](../../open-questions/README.md) GT-11 … GT-14; [17](../17-order-management/README.md) BR-41)* — khi Sale **Thực hiện** hướng **bớt** trên thẻ "Giao thiếu N thùng" (khách chọn, bắt buộc khi thiếu không quá ngưỡng, hoặc quá hạn chọn hướng — [14](../14-cart-and-order/README.md) BR-50):
    - số thùng của dòng đơn và của đợt giao giảm đúng số thiếu; *(✅ 10/12/2026 — TT-2; BR-37)* **không cần phụ lục** (điều khoản giao nhận đã in — [14](../14-cart-and-order/README.md) BR-50): hệ thống ghi **"giảm do bớt"** trên hợp đồng / đơn — nguồn (thẻ), người thực hiện, số thùng × đơn giá có thuế; PDF hợp đồng **không in lại**;
    - giá trị bớt (có thuế) **giảm phải thu** theo thứ tự: (1) phần chưa thu của đợt gắn đợt giao có thùng bị bớt — với giao có ngoại lệ là chính **đợt con "phần còn lại"** (§4.1 bước 2a); (2) phần chưa thu của các đợt khác **từ đợt cuối lên**. Phần **đã thu** của đợt không đổi; đợt giảm về 0 khi chưa thu gì → `Cancelled`, giảm về đúng số đã thu → `Paid`;
    - còn dư (mọi đợt liên quan đã thu) → **số tiền phải trả khách**: khách chọn hoàn hoặc giữ làm khoản trừ (§4.5 bước 15a, TT-1);
    - **không phí**, không có bên chịu phí — bên bán chịu mọi chi phí của giao thiếu;
    - thùng bớt chưa lên hoá đơn nào nên **không có hoá đơn điều chỉnh** ([21](../21-e-invoice/README.md) BR-01, BR-17).

    > ✅ Đã chốt 10/12/2026 (TT-1, TT-2 — thay giả định GT-21 "giữ làm khoản trừ hoặc hoàn, tạm tính như bước 19"): khách đã trả trước tiền phần bớt (đợt `ON_SIGNING` / `BEFORE_DELIVERY`, hoặc mọi đợt đã thu) thì phần dư sau khi giảm các đợt chưa thu là **số tiền phải trả khách**; **khách chọn** hoàn hoặc giữ làm khoản trừ, trong hệ thống — không còn thoả thuận ngoài hệ thống. Xem [open-questions §O](../../open-questions/README.md).

    19c. **Bớt sau khiếu nại** *(✅ Đã chốt 10/12/2026 — TT-2, TT-3; [17](../17-order-management/README.md) §4.10, BR-47)* — hồ sơ khiếu nại `Resolved` với hướng **bớt**: giá trị (có thuế) của số thùng bớt giảm phải thu đúng như bước 19b — ghi "giảm do bớt" (nguồn = hồ sơ), không phụ lục, đợt chưa thu gắn đợt giao có thùng bị bớt trước rồi từ đợt cuối lên, đợt đã thu không đổi, còn dư → số tiền phải trả khách (hoàn / khoản trừ). Thùng đã có hoá đơn nên có **hoá đơn điều chỉnh giảm** do bên bán lập, mỗi hồ sơ một nháp ([21](../21-e-invoice/README.md) BR-18); hoá đơn không đổi cách giảm tiền ở đây. **Không phí**; cước gửi trả ngoài hệ thống (§4.5, TT-7).

    19d. **Sửa tay làm tăng số thùng nhận** *(✅ Đã chốt 10/12/2026 — TT-9; thay giả định GN-9)* — kết quả giao `Delivered with Exceptions` được sửa thành khách nhận nhiều thùng hơn:
    - nếu phần thiếu **đã bớt**, Sale phải **huỷ bớt** trước — hệ thống hoàn nguyên đúng các phần "giảm do bớt" trên các đợt; shipment giao bù chưa giao thì **huỷ**; sự cố vận chuyển liên quan do Quản lý kho huỷ / sửa;
    - đợt con "phần còn lại" (§4.1 bước 2a) **đến hạn ngay** theo **ngày giao gốc** (+ N ngày); sửa xong mà vẫn còn thùng thiếu thì hai đợt con được tính lại theo bước 2a với số thùng nhận mới;
    - hoá đơn của shipment đã phát hành → nháp **hoá đơn điều chỉnh tăng** cho phần chênh, Kế toán phát hành ([21](../21-e-invoice/README.md) BR-19).

### 4.7. Báo cáo công nợ & danh sách phiếu thu

> ✅ Đã chốt 2026-11-15: có **báo cáo công nợ theo khách và tuổi nợ**, **chỉ tính tại hôm nay**, kèm cột riêng **"Đợt thanh toán khi ký quá hạn (ngoài công nợ)"**; **danh sách phiếu thu** lọc theo ngày nhận, có tổng và **xuất Excel để nhập phần mềm kế toán**. Hệ thống không lập sổ công nợ theo kỳ (đầu kỳ – phát sinh – cuối kỳ): việc đó thuộc phần mềm kế toán (BR-06, BR-20). *(✅ 2026-12-05)* **Sổ dòng tiền** (§4.11) là sổ **ngân hàng** của tài khoản nhận theo kỳ, không phải sổ công nợ.

20. **Báo cáo công nợ theo khách và tuổi nợ** — Kế toán, Quản lý kinh doanh và Sale xem; mỗi khách còn khoản phải trả một dòng: công nợ phải thu, đã ký chưa đến mốc, hoặc đợt `ON_SIGNING` chưa trả — *(✅ 2026-12-05)* kể cả đợt khi ký **chưa quá hạn** (trước đây: chỉ đợt khi ký quá hạn); các cột cũ giữ nguyên nghĩa, khách như vậy có số ở cột **Tổng nợ**:

    | Cột | Cách tính |
    |-----|-----------|
    | **Công nợ phải thu** | Như bước 8: phần chưa thu của các đợt `AFTER_DELIVERY` đã tới mốc và các khoản phí huỷ |
    | **Trong hạn (chưa đến hạn)** · **Quá hạn 1–30** · **31–60** · **61–90** · **trên 90 ngày** | Công nợ phải thu chia theo số ngày từ **hạn trả** tới hôm nay; hạn trả là hôm nay hoặc sau đó → trong hạn |
    | **Tổng quá hạn** | Tổng bốn nhóm quá hạn |
    | **Đợt thanh toán khi ký quá hạn (ngoài công nợ)** | Phần chưa thu của các đợt `ON_SIGNING` đã qua hạn trả. **Không** là công nợ phải thu, không vào nhóm tuổi nợ, không vào dư nợ; hiện riêng vì kiểm tín dụng (bước 9) tính chúng là **quá hạn** — khách chỉ nợ đợt khi ký quá hạn vẫn có dòng |
    | **Đã ký, chưa đến mốc** | Phần chưa thu của các đợt `AFTER_DELIVERY` thuộc hợp đồng `Signed` mà hàng chưa giao (chưa thành công nợ) |
    | **Dư nợ xét hạn mức** | Công nợ phải thu + đã ký chưa đến mốc (= dư nợ ở BR-10) |
    | **Hạn mức**, **kỳ hạn**, **hạn mức còn lại** | Theo [18](../18-customer-information/README.md); hạn mức còn lại = hạn mức − dư nợ, không âm (BR-10); khách chưa được duyệt hạn mức thì để trống |
    | **Hạn trả cũ nhất**, **số khoản** | Của các khoản công nợ phải thu |
    | **Tổng nợ** *(✅ 2026-12-05)* | Công nợ phải thu + phần chưa thu của **mọi** đợt `ON_SIGNING` (kể cả chưa quá hạn). **Không** gồm "đã ký, chưa đến mốc". |
    | **Hạn mức đã dùng** *(✅ 2026-12-05)* | Bằng **số tiền** = dư nợ xét hạn mức, hiện cạnh hạn mức |
    | **Quá hạn xét tín dụng** *(✅ 2026-12-05)* | Tổng quá hạn + đợt khi ký quá hạn, **tính hôm nay** — cùng cách tính "số tiền đang quá hạn" của kiểm tín dụng (bước 9; mọi đợt / khoản đã qua hạn trả, `BEFORE_DELIVERY` không có hạn trả nên không vào) |
    | **Khoản trừ còn lại** *(✅ 10/12/2026 — TT-1)* | Tổng **còn lại** của các khoản trừ `Open` của khách (§5.6). **Không** trừ vào công nợ phải thu, dư nợ, hạn mức còn lại hay tổng nợ — chỉ để Kế toán thấy khách còn khoản trừ có thể đối trừ |

    >  **✅ Đã chốt 11/12/2026:** khoản trừ **không** tự giảm dư nợ / hạn mức; báo cáo công nợ hiện cột "khoản trừ còn lại". Xem [open-questions TT-12](../../open-questions/README.md).

    Lọc theo một khách, hoặc **chỉ khách có quá hạn** (kể cả khách chỉ có đợt khi ký quá hạn). Sắp mặc định **quá hạn nhiều nhất trước**, tính cả đợt khi ký quá hạn; sắp được theo công nợ phải thu, tên khách, hạn trả cũ nhất. Dòng **tổng cộng** cộng mọi khách của bộ lọc. Kế toán và Quản lý kinh doanh **xuất Excel**; mỗi lần xuất ghi nhật ký. *(2026-12-05)* Ba cột mới ở trên hiện trên màn hình và dòng tổng cộng; file Excel giữ các cột cũ. *(10/12/2026)* Cột **khoản trừ còn lại** hiện trên màn hình, dòng tổng cộng và file Excel.

    > ✅ 2026-12-05 — **vì sao số quá hạn trên lượt duyệt công nợ khác báo cáo này**: lượt duyệt trước khi gửi (§4.3 bước 9) hiện **số liệu lưu lúc gửi** (kèm thời điểm gửi), không tính lại khi mở hay khi quyết; báo cáo công nợ luôn tính **hôm nay**. Hai con số chỉ bằng nhau khi so cột "Quá hạn xét tín dụng" của cùng một ngày; chênh lệch (ví dụ 1.009.000 đ đã gặp khi kiểm thử) đến từ thay đổi **giữa lúc gửi và hôm nay** (phiếu thu mới, khoản mới quá hạn…), không phải sai cách tính; các đợt cụ thể tạo nên chênh lệch đó chưa được đối chiếu trên dữ liệu thật. Không có bù trừ hay làm tròn nào giữa hai cách tính.
21. **Chỉ tính tại hôm nay** — module giữ **số còn phải thu của từng đợt**, không giữ sổ tiền theo ngày (quyết định 2026-11-06 ở đầu module), nên báo cáo luôn là số liệu **của hôm nay** (theo lịch ngày Việt Nam): không chọn được "tính tại ngày" trong quá khứ, không có số dư **công nợ** đầu kỳ / cuối kỳ. Đối chiếu công nợ theo kỳ với khách làm ở phần mềm kế toán. (Số dư đầu / cuối kỳ của **tài khoản ngân hàng** có ở Sổ dòng tiền — §4.11.)
22. **Danh sách phiếu thu** — Kế toán lọc theo **ngày nhận** (từ ngày – đến ngày, tính cả hai ngày), khách, trạng thái, mã tham chiếu sao kê, *(✅ 10/12/2026 — TT-1, ⚠️ TT-16)* **loại** (chuyển khoản / **đối trừ**). Hệ thống hiện **tổng của bộ lọc**: số phiếu và tổng tiền, **chỉ tính phiếu `Recorded`** (phiếu `Voided` vẫn có trong danh sách nhưng không cộng); *(10/12/2026)* tổng của phiếu đối trừ hiện riêng — không có tiền về ngân hàng. **Xuất Excel** theo cùng bộ lọc, hai trang: **phiếu thu** (ngày nhận, **loại**, mã sao kê — phiếu đối trừ: mã khoản trừ, khách, số tiền, trạng thái, người ghi, người / thời điểm / lý do huỷ) và **chi tiết dòng** (hợp đồng, đơn, đợt, mốc, số tiền) — để **nhập phần mềm kế toán**; mỗi lần xuất ghi nhật ký.

> ✅ Chủ dự án chốt 2026-12-05 (phương án A — [open-questions D148](../../open-questions/README.md)): **không** làm trang chủ dòng tiền riêng, sổ phiếu thu, sổ chi tiết công nợ theo khách hay báo cáo tuổi nợ riêng (K6, K7); BR-20 giữ nguyên. Số liệu tài chính tổng hợp ở **Tổng quan tài chính** (§4.15).

### 4.8. Đợt thanh toán gắn đợt giao — ba cách xem *(✅ Đã chốt 2026-11-29)*

Cùng một dữ liệu — trạng thái đợt giao do hệ thống tính ([17](../17-order-management/README.md) §5.5) và các đợt thanh toán gắn đợt giao (§4.1 bước 2) — trình bày theo việc của từng người (BR-23):

23. **Khách** (trang đơn trên cổng — [17](../17-order-management/README.md) §5.2): mỗi đợt giao có **nhãn trạng thái** (chờ hàng / sẵn sàng / đang giao / đã giao / đã đóng) và **ngày giao xong**; dưới mỗi đợt giao là các đợt thanh toán gắn với nó — "trả trước khi nhận đợt này: đã trả / chưa trả đủ", "trả sau khi nhận: hạn ngày …"; số tiền từng đợt thanh toán xem như hiện nay ở danh sách đợt. Khách **không** nhận số tiền còn phải thu trước bàn giao tính theo từng đợt giao (con số nội bộ cho nhân viên) và **không** nhận số thùng đang giữ cho đợt. Đợt thanh toán không gắn đợt giao hiện riêng như hiện nay.
24. **Sale** (tab giao hàng của đơn ở back office): mỗi đợt giao có cột **"Thanh toán của đợt"**; đợt `BEFORE_DELIVERY` gắn đợt giao đó (hoặc đợt không gắn, trước lần bàn giao đầu tiên — BR-08) mà chưa thu đủ thì ghi rõ **"đang chặn bàn giao"** và đợt nào, còn thiếu bao nhiêu — để Sale nhắc khách đúng khoản.
25. **Kế toán** (danh sách đợt thanh toán): đợt gắn đợt giao hiện thêm **"Đợt giao N: đã giao ngày … / chưa giao"**; danh sách **lọc được "đã giao, chưa thu"** — đợt gắn đợt giao đã giao xong mà đợt thanh toán chưa `Paid`. Kế toán không phải suy ra từ trạng thái "chưa đến hạn".

### 4.9. Phụ phí vận chuyển khi đổi địa chỉ sau khi ký *(✅ Đã chốt 2026-11-29)*

26. Khi Sale lập **phụ lục đổi địa chỉ giao** có **phụ phí vận chuyển** > 0 ([17](../17-order-management/README.md) §4.7 bước 25a), lúc phụ lục có hiệu lực hệ thống mở **một khoản thu riêng** — khoản phụ phí vận chuyển — cho đơn, gắn phụ lục làm căn cứ. Số tiền của khoản = **phụ phí** Sale nhập (**chưa gồm thuế GTGT**, như dòng phí vận chuyển — [14](../14-cart-and-order/README.md) BR-20, BR-21) **cộng tiền thuế GTGT** của nó: thuế suất của nhóm `STANDARD` có hiệu lực **ngày phụ lục có hiệu lực** (như dòng phí vận chuyển — ⚠️ [open-questions D31](../../open-questions/README.md)), tiền thuế = phụ phí × thuế suất, làm tròn tới đồng. Hợp đồng đã ký **không đổi**: dòng phí vận chuyển và các đợt thanh toán giữ nguyên (BR-18, BR-24). Phụ phí bằng 0 thì không mở khoản nào, không có thuế, không lên hoá đơn. *(✅ 10/12/2026 — GT-7)* Phụ lục đổi địa chỉ lập cho **giao lại tới địa chỉ mới** sau giao thất bại ([14](../14-cart-and-order/README.md) BR-35) mở khoản phụ phí như trên; hoá đơn của phụ phí này như mọi phụ phí vận chuyển ([21](../21-e-invoice/README.md) BR-15) — *✅ 10/12/2026: GT-17 đã giải quyết bằng TT-5, TT-6 (§4.10)*.
27. Khoản phụ phí thu bằng **phiếu thu** như đợt và khoản phí huỷ (§4.2; BR-05).

    *(✅ Đã chốt 2026-11-29)* Khoản phụ phí là **một loại khoản thu riêng mới**. *(✅ Chốt lại 2026-11-29 — thay "thuế và hoá đơn xử lý như khoản phí huỷ")* Phụ phí là **tiền dịch vụ vận chuyển**, không phải tiền bồi thường như phí huỷ, nên **chịu thuế GTGT và được xuất hoá đơn như dòng phí vận chuyển của đơn**: nằm trọn trên **hoá đơn gốc đầu tiên** của đơn, theo thuế suất có hiệu lực ngày lập hoá đơn ([21](../21-e-invoice/README.md) BR-15). Thuế suất ngày lập hoá đơn khác thuế suất ghi trên phụ lục thì hoá đơn gắn cờ cho Kế toán, khoản phụ phí **không tính lại** (như các đợt — D34).

    > ⚠️ Giả định: khoản phụ phí **đến hạn ngay** khi phụ lục có hiệu lực (*chốt lại 2026-12-05, PR #640:* `Due` ngay, **hạn trả = ngày có hiệu lực + 3 ngày** — BR-29), đi cùng vòng đời như **khoản phí huỷ** (bắt đầu từ `Due`, vào công nợ phải thu và dư nợ — BR-10); **không chặn bàn giao**. Xem [open-questions D54](../../open-questions/README.md).
28. **Đơn có phụ phí bị huỷ** (huỷ chỉ làm được trước khi xe đầu tiên chở hàng của đơn bàn giao, nên chưa có chuyến nào tới địa chỉ mới): phụ phí đi theo **dòng phí vận chuyển** của đơn chứ không theo khoản phí huỷ — phần chưa trả → `Cancelled`, không còn phải thu; tiền đã trả cho phụ phí tính vào **tiền đã thu** của đơn, trả phí huỷ trước, phần thừa thành số tiền phải hoàn (§4.6 bước 18, BR-15); không có hoá đơn. **Đóng phần còn lại** không đổi khoản phụ phí: vẫn phải thu đủ, như dòng phí vận chuyển (D32).

    > ⚠️ Giả định: (a) huỷ đơn huỷ phần chưa trả của phụ phí như trên — khác khoản phí huỷ (không bao giờ huỷ); (b) đơn kết thúc **không giao được gì** sau khi hàng đã đi tới địa chỉ mới (mọi chuyến hoàn về) vẫn phải trả phụ phí và phụ phí lên hoá đơn phần phí còn lại của đơn, dù phí vận chuyển của chuyến hoàn về được miễn (quyết định 2026-11-23 — *từ 10/12/2026 không còn miễn theo "lỗi do bên vận chuyển" (GT-2); giao thất bại theo §4.10 và §4.6 bước 19a*). Xem [open-questions D54](../../open-questions/README.md).

### 4.10. Phí giao thất bại / giao lại *(✅ Đã chốt 2026-12-01 — [open-questions D58](../../open-questions/README.md); chốt lại 10/12/2026 — [open-questions §M](../../open-questions/README.md) GT-1, GT-5, GT-30; [§O](../../open-questions/README.md) TT-5, TT-6)*

> ✅ 10/12/2026 (TT-5): **phí giao lại** / phí giao thất bại là **phí dịch vụ** do lỗi bên mua, **chịu thuế GTGT** và có hoá đơn — giữ nguyên cơ chế dưới đây (Sale nhập số chưa thuế, hệ thống cộng thuế, khoản thu riêng, một dòng phí đúng một lần trên hoá đơn). **Phí huỷ** không đổi (không hoá đơn — BR-19).

29. Khi Sale ghi quyết định **giao lại** — giao lại riêng, giao kèm đợt sau, giao lại tới địa chỉ mới — cho ca giao thất bại ([17](../17-order-management/README.md) BR-43), Sale **bắt buộc nhập phí giao thất bại / giao lại** — VND, **chưa gồm thuế GTGT**, ≥ 0, **không quá tổng chi phí phát sinh** do giao thất bại (Sale tự đánh giá; thu thấp hơn được, kể cả 0); không có giá trị mặc định; đính chứng từ (tuỳ chọn). **Hệ thống không gợi ý số** — không tính chi phí chuyến xe (XR-6). Hợp đồng đã ký, dòng phí vận chuyển và các đợt thanh toán **giữ nguyên**.
    - **Phí > 0 chỉ được** khi **nhóm lỗi** Sale ghi trên ca là **do khách** (GT-1) **và** hợp đồng có điều khoản giao thất bại ([14](../14-cart-and-order/README.md) BR-37). Lỗi do bên bán (gồm xe, tài xế của công ty): phí **0**. Hợp đồng ký trước khi có điều khoản: phí phải bằng **0**; muốn thu thì lập phụ lục ký ngoài hệ thống — khoản đó không ghi trong module này.
    - **Thuế GTGT** theo thuế suất nhóm `STANDARD` **ngày quyết định**, cố định trên ca.
    - **Giữ hàng chờ khách nhận**: không nhập phí lúc này (tiền của đợt giao theo BR-34 — *✅ 10/12/2026, TT-6:* đợt đến hạn, thu bằng phiếu thu như thường; tiền thu là **tiền ứng trước**, **chưa lập hoá đơn** tới khi shipment giao lại `Delivered`); khách hẹn lại thì Sale quyết giao lại và nhập phí như trên. **Chấm dứt**: phí huỷ theo §4.6 bước 19a.
30. **Khoản phí giao thất bại** — phí > 0 thì hệ thống mở một **khoản thu riêng** của đơn **ngay khi Sale ghi quyết định** *(✅ 10/12/2026 — GT-5; thay "khi chuyến chở hàng hoàn `Delivered`")*, số tiền = phí **cộng thuế GTGT**; **không chờ** giao lại xong. Kết quả lần giao lại không đổi khoản đã mở. *(✅ Sửa 10/12/2026 — GT-30, [17](../17-order-management/README.md) §4.15; thay "lần giao lại thất bại lần nữa là ca mới")* Lần giao lại thất bại lần nữa **quay lại chính ca đó** (chờ Sale quyết định); Sale ghi **quyết định mới** với nhóm lỗi của lần này; **phí giao lại mới** (nếu có) là **khoản phí mới** của lần quyết định đó — khoản của quyết định trước giữ nguyên (hạn trả lời vẫn tính từ ngày giao thất bại lần đầu — [14](../14-cart-and-order/README.md) BR-37). Vòng đời như khoản phí huỷ (bắt đầu từ `Due`, **hạn trả = ngày quyết định + 3 ngày** — BR-29; vào công nợ phải thu và dư nợ — BR-10); thu bằng **phiếu thu** (BR-05). Phí bằng 0 thì không mở khoản nào. Khoản phí **không chặn bàn giao** (khác đợt `BEFORE_DELIVERY` — BR-08).
31. **Hoá đơn** — *(✅ Đã chốt 10/12/2026 — TT-5; thay giả định GT-17)* giữ quy tắc hiện có ([21](../21-e-invoice/README.md) BR-16): phí là phí dịch vụ có thuế GTGT, một **dòng phí**, **đúng một lần**, trên hoá đơn của **shipment giao lại** khi shipment đó giao thành công; không có thì trên **hoá đơn hàng kế tiếp** của đơn lập sau khi phí đến hạn; không còn lần giao nào thì trên **hoá đơn phần phí còn lại** của đơn. Hoá đơn theo thuế suất ngày lập hoá đơn, lệch thuế suất cố định trên ca thì gắn cờ; khoản thu ở đây **không tính lại** (như D34). Ca có nhiều quyết định giao lại thì mỗi khoản phí là một dòng phí riêng, mỗi dòng đúng một lần. **Giữ hàng chờ khách nhận** không lập hoá đơn lúc quyết định; hoá đơn của phần hàng đó lập khi shipment giao lại `Delivered`, như mọi lần giao (TT-6; [21](../21-e-invoice/README.md) BR-17).

### 4.11. Sổ dòng tiền (sổ ngân hàng của tài khoản nhận) *(✅ Đã chốt 2026-12-05 — anh Tú)*

32. **Nguồn** — sổ đọc **giao dịch ngân hàng SePay báo về** (§4.2 bước 6a), **không** đọc từ phiếu thu: mọi giao dịch **tiền vào và tiền ra** của **tài khoản nhận** của doanh nghiệp (tài khoản cấu hình sẵn — §4.2 bước 5). Không có sổ tiền mặt. Mỗi dòng giữ đủ dữ liệu SePay gửi (ID giao dịch SePay, ngân hàng, mã tham chiếu, nội dung chuyển khoản, thời gian, số tiền, số dư sau giao dịch nếu SePay gửi, bản JSON gốc).
33. **Số dư đầu ngày** — Kế toán nhập **số dư đầu ngày D** theo sao kê (số tiền, ghi chú); nhập lại cho cùng ngày thì thay số cũ (giữ người / thời điểm sửa). **Số dư đầu kỳ** của kỳ [từ ngày, đến ngày] = số dư đầu ngày nhập gần nhất **trước hoặc bằng** ngày đầu kỳ, cộng tiền vào trừ tiền ra từ ngày đó tới đầu kỳ. Chưa có số dư nào trước kỳ → sổ ghi "chưa nhập số dư đầu kỳ", vẫn liệt kê giao dịch nhưng không có số dư chạy.
34. **Sổ của kỳ** — kỳ theo lịch Việt Nam, tối đa 366 ngày: số dư đầu kỳ, **tiền vào**, **tiền ra**, **số dư cuối kỳ** (= đầu kỳ + vào − ra), từng giao dịch kèm **số dư chạy** và **trạng thái khớp**:
    - tiền vào: **đã khớp** (có phiếu thu — tự động hoặc Kế toán gán, §4.2), **chưa khớp** (vừa nhận / chờ Kế toán), **bỏ qua** (Kế toán bỏ qua có lý do);
    - tiền ra: **khớp hoàn tiền** (khớp một ghi nhận đã hoàn — bước 35), **chưa khớp**, **bỏ qua**.
    Phiếu thu bị huỷ không sinh dòng đảo trong sổ: giao dịch chỉ đổi trạng thái khớp (§4.2 bước 6a). *(10/12/2026 — ⚠️ TT-16)* **Phiếu thu đối trừ** (§4.2 bước 6c) không có giao dịch ngân hàng nên **không** lên sổ, không đổi tiền vào hay số dư.
35. **Tự khớp tiền ra với hoàn tiền** — giao dịch tiền ra khớp một **ghi nhận đã hoàn** còn hiệu lực (§4.5 bước 16) khi **mã tham chiếu sao kê** của ghi nhận trùng mã tham chiếu ngân hàng của giao dịch (so như BR-03: bỏ qua hoa / thường và khoảng trắng) **và** cùng số tiền, ghi nhận đó chưa khớp giao dịch khác. Khớp theo cả hai chiều (giao dịch về trước hay ghi nhận lập trước); ghi nhận đã hoàn bị huỷ thì giao dịch về lại "chưa khớp". Tiền ra không khớp hoàn tiền (trả nhà cung cấp, thuê xe, phí ngân hàng…) để "chưa khớp"; Kế toán **bỏ qua có lý do**. Tiền ra **không** vào hàng chờ gán đợt, không vào ô "tiền về chưa gán".
36. **Đối chiếu** — sổ tự kiểm và hiện phép tính: (1) cuối kỳ − đầu kỳ = vào − ra; (2) số dư cuối kỳ = số dư sau giao dịch cuối của kỳ do SePay gửi (khi SePay có gửi); (3) tiền vào = đã khớp + chưa khớp + bỏ qua; (4) **phiếu thu lập tay chưa có chuyển khoản** trong kỳ (danh sách riêng; *10/12/2026:* không gồm phiếu đối trừ). Lệch thì hiện số chênh và các dòng gây lệch.
37. **Xuất Excel** sổ của kỳ (số dư đầu / cuối, từng giao dịch, số dư chạy, trạng thái khớp); mỗi lần xuất ghi nhật ký. Kế toán và System Admin xem, xuất, nhập số dư đầu ngày.

> ✅ Đã chốt 2026-12-05 (anh Tú): cách khớp tiền ra với hoàn tiền (bước 35), cách tính số dư đầu kỳ từ số dư đầu ngày (bước 33), sổ chỉ cho tài khoản nhận cấu hình sẵn và chỉ Kế toán / System Admin dùng — theo đề xuất của nhóm khi triển khai. Xem [open-questions D145](../../open-questions/README.md).

### 4.12. Nhắc thanh toán & thông báo tiền *(✅ 2026-12-05 — backend PR #640)*

Chỉ là thông báo: không đổi trạng thái đợt, cờ quá hạn, đơn hay chặn bàn giao (BR-28).

38. **Có đợt thanh toán mới** — khi một đợt / khoản đến hạn (`Due`) mà còn phải trả, khách nhận thông báo "Có đợt thanh toán mới".
39. **Nhắc theo hạn** — **mỗi sáng 07:00** (giờ Việt Nam) hệ thống xét các đợt / khoản `Due` / `Partially Paid` còn phải trả, theo **ngày mốc nhắc**: hạn trả; đợt `BEFORE_DELIVERY` không có hạn trả thì mốc nhắc = **ngày đến hạn + 3 ngày** (chỉ để nhắc — đợt không vì thế mà có hạn trả hay quá hạn, BR-08).

    | Loại nhắc | Gửi khi | Ghi chú |
    |-----------|---------|---------|
    | **Còn 3 ngày** (`THREE_DAYS_BEFORE`) | Đúng ngày mốc − 3 | **Bỏ** nếu đợt vừa đến hạn **hôm nay** (đã có thông báo bước 38) |
    | **Hôm nay đến hạn** (`ON_DATE`) | Đúng ngày mốc | |
    | **Trễ 1 ngày** (`ONE_DAY_OVERDUE`) | Ngày mốc + 1 … + 3 | Gửi bù nếu sáng hôm trước không chạy |
    | **Trễ 7 ngày** (`SEVEN_DAYS_OVERDUE`) | Ngày mốc + 7 … + 9 | Gửi bù như trên |

    Mỗi loại nhắc gửi **một lần** cho mỗi đợt và ngày mốc. Khách nhận trong ứng dụng và **email** (kèm số còn phải trả và đường dẫn trang thanh toán có mã QR). Nhắc **trễ 1 ngày / trễ 7 ngày** cũng tới **Sale phụ trách khách** (BR-22); nhắc trễ 1 ngày dùng chung với cảnh báo đợt vừa quá hạn (§4.1 bước 4) nên Sale không nhận hai lần.
40. **Đơn treo vì tín dụng** — khách **không** nhận thông báo đợt mới hay nhắc nào; Sale vẫn nhận nhắc trễ 1 / 7 ngày. Kế toán **duyệt** đơn thì các đợt đã đến hạn còn nợ được báo khách lúc đó (bước 38).
41. **Hàng đã kiểm thùng mà chưa trả** — khi kiểm thùng xong một shipment mà đợt `BEFORE_DELIVERY` chưa thu đủ ([08](../../warehouse/08-packing/README.md); Quản lý kho và Sale đã được báo như trước), **khách** cũng nhận "Hàng đã sẵn sàng, thanh toán để giao" cho **từng** đợt `BEFORE_DELIVERY` còn nợ: shipment của đợt giao *k* → các đợt gắn đợt *k* và các đợt không gắn đợt giao; shipment **không theo đợt giao** → **chỉ** các đợt không gắn đợt giao. Một lần cho mỗi shipment và đợt. Không chặn kiểm thùng. Đợt giao Sale đã **cho phép giao trước khi trả** (§4.14) thì lời nhắc ghi rằng hàng **được giao trước khi thanh toán** và khoản tiền **vẫn còn phải trả**.
42. **Hàng chờ giao dịch** — mỗi lần một giao dịch ngân hàng vào hàng chờ (§4.2 bước 6, kể cả khi quay lại vì phiếu thu bị huỷ), những người xử lý được hàng chờ (Kế toán) nhận một thông báo trong ứng dụng.
43. **Khách theo dõi tiền** trên cổng:
    - danh sách đơn và hợp đồng hiện **đã trả x / y đợt** (không tính đợt `Cancelled`, có tính khoản phí) và **đợt kế tiếp**: hạn trả và số còn phải trả của đợt **đã đến hạn** còn nợ có hạn trả sớm nhất (đợt không có hạn trả xếp sau);
    - mỗi đợt hiện **tiền đang chờ đối chiếu**: tổng các giao dịch ở hàng chờ mà hệ thống nhận ra **đúng đợt đó** — **chưa phải phiếu thu**, không giảm số còn phải trả.

### 4.13. Giao dịch ngân hàng làm chứng từ *(✅ 2026-12-05 — K2, K10; backend PR #646)*

44. **Kế toán** xem mỗi giao dịch SePay (§4.2 bước 6a) với: mã giao dịch SePay, mã tham chiếu ngân hàng, tài khoản, thời điểm; giao dịch **tiền vào** đã thành phiếu thu thì thêm **khách, đợt (số, tên), hợp đồng, đơn, số phiếu thu** (= mã tham chiếu sao kê của phiếu — không có dãy số phiếu riêng). Một giao dịch gán cho nhiều đợt thì liệt kê từng đợt. Khi giao dịch được ghi thành phiếu thu (tự động hay Kế toán gán), hệ thống ghi **khách và đợt thật sự đã khớp** lên giao dịch (thay gợi ý lúc nhận). Giao dịch **tiền ra** (§4.11) không bao giờ có phiếu thu, đợt hay khách ở đây.
    - Lọc theo trạng thái, **chiều tiền** (mặc định **tiền vào**; tiền ra hoặc cả hai khi chọn), **ngày** (từ – đến, ngày Việt Nam, tính cả hai ngày), số tiền; hiện **tổng của bộ lọc**: số giao dịch, tổng tiền — tổng tiền vào không cộng tiền ra.
    - Chi tiết một giao dịch có ngân hàng và **dữ liệu gốc** SePay gửi (§4.11 bước 32).
45. **Phiếu thu** lập từ ngân hàng hiện **giao dịch nguồn**: mã SePay, mã tham chiếu ngân hàng, ngân hàng, thời điểm; phiếu lập tay không có. Phiếu bị **huỷ** (§4.4) thì giao dịch quay về hàng chờ (§4.2 bước 6a) và phiếu không còn hiện giao dịch nguồn; tìm lại giao dịch theo **mã tham chiếu sao kê** của phiếu (= mã giao dịch của ngân hàng — BR-03).
46. **Khách — "Chuyển khoản của tôi"**: khách xem các chuyển khoản **đã thành phiếu thu `Recorded` của mình**, mới nhất trước, lọc theo đơn / đợt: ngày giờ, số tiền, nội dung chuyển khoản, mã tham chiếu ngân hàng, đợt, hợp đồng, đơn, số phiếu thu; trạng thái luôn là **Đã ghi nhận**. Khách **không** thấy giao dịch còn ở hàng chờ (số tiền đó chỉ hiện ở **tiền đang chờ đối chiếu** của đợt — bước 43), giao dịch bị bỏ qua, giao dịch có phiếu thu đã huỷ, tiền ra, lý do / ghi chú của Kế toán, dữ liệu gốc. Khách luôn là khách của tài khoản đăng nhập.

### 4.14. Cho phép giao trước khi trả *(✅ Chủ dự án chốt 2026-12-05 — [open-questions D147](../../open-questions/README.md); backend PR #646)*

47. **Sale** (quyền sửa hợp đồng bán — người đổi cửa sổ đợt giao) ghi **cho phép giao trước khi trả** cho **một đợt giao** của lịch giao, **bắt buộc lý do** (1–500 ký tự). Chỉ ghi được khi:
    - đợt giao **còn nợ trước bàn giao**, và **toàn bộ** số đó là các đợt `BEFORE_DELIVERY` **gắn chính đợt giao này** — còn đợt `ON_SIGNING` chưa trả, hoặc đợt `BEFORE_DELIVERY` **không gắn đợt giao** chưa trả, thì không cho phép được (những khoản đó vẫn chặn);
    - đợt giao chưa giao xong, chưa bị đóng, và chưa có lần cho phép còn hiệu lực (**mỗi đợt giao một lần**);
    - đơn chưa kết thúc (`Delivered`, `Returned`, `Completed`, `Cancelled`, `Closed`; dữ liệu cũ: `Refunded`, `Partially Refunded`) *(✅ 10/12/2026 — KN-1: bỏ `Return Requested`; TT-8: bỏ `Refunded` / `Partially Refunded`)*.

    Không đạt thì từ chối (xung đột). Tab giao hàng của Sale cho biết đợt giao nào **cho phép được** (§4.8).
48. **Hiệu lực**: các đợt `BEFORE_DELIVERY` gắn đợt giao đó **thôi chặn** bàn giao chuyến chở đợt giao đó ([09](../../warehouse/09-shipping/README.md) BR-04; ngoại lệ của BR-08); tab giao hàng và danh sách đợt vẫn hiện số còn nợ, kèm dấu **đã cho phép giao trước khi trả**. Bàn giao **không theo đợt giao** (cả đơn) không dùng lần cho phép. Phiếu thu đợt `ON_SIGNING` bị huỷ sau khi cho phép thì đợt giao **lại bị chặn** vì tiền khi ký; lần cho phép vẫn còn hiệu lực nhưng không đủ để bàn giao.
    **Chỉ vậy thôi**: các đợt vẫn chưa trả, vẫn được nhắc (§4.12), vẫn tính quá hạn, công nợ, dư nợ, kiểm tín dụng; hợp đồng `Completed` / đóng đơn vẫn chờ thu đủ; tất toán khi huỷ / đóng phần còn lại / khiếu nại bớt tính trên tiền thật; hoá đơn không đổi. Không thay xác nhận đơn: tiền `ON_SIGNING` vẫn phải đủ thì đơn mới `Confirmed` (BR-07); đơn treo vẫn phải được gỡ treo. Đợt giao khác vẫn chặn như cũ.
49. **Rút lại**: Sale rút được khi đợt giao **chưa bàn giao chuyến nào**; rút thì chặn bàn giao trở lại. Ghi và rút đều khoá đơn trước, như bàn giao, nên không chen nhau. Lịch sử giữ cả lần đã rút: đơn, đợt giao (số, cửa sổ giao), lý do, người ghi, thời điểm, người rút, thời điểm rút; nhân viên xem được đợt thanh toán xem theo đơn hoặc toàn bộ, mới nhất trước. Ghi và rút đều vào nhật ký.

### 4.15. Tổng quan tài chính *(✅ Chủ dự án chốt 2026-12-05 — phương án A, [open-questions D148](../../open-questions/README.md); backend PR #646)*

50. **Một bộ màn tài chính** — các màn tài chính của Kế toán (Việc của bạn, **Tổng quan tài chính**, Công nợ một khách, Thanh toán theo hợp đồng) là **màn tài chính duy nhất**. Không có trang chủ dòng tiền riêng, không có sổ phiếu thu, sổ chi tiết công nợ theo khách hay báo cáo tuổi nợ riêng: những việc đó đã có ở báo cáo công nợ (§4.7 bước 20), danh sách phiếu thu (bước 22), Sổ dòng tiền (§4.11) và màn công nợ một khách. Kế toán, System Admin và *(2026-12-05)* **Quản lý kinh doanh** xem tổng quan (chỉ đọc); Sổ dòng tiền vẫn chỉ của Kế toán và System Admin.
51. **Tổng quan của một kỳ** (ngày Việt Nam, tối đa 366 ngày). Mỗi số có **một cách tính**, bấm vào thì ra đúng các dòng tạo nên số đó. Số tiền thu, hoá đơn, chi phí xe tính **trong kỳ**; số còn nợ luôn tính **hôm nay** (bước 21):
    - **Còn phải thu** — mọi đợt và khoản phí còn nợ, mọi mốc;
    - **Quá hạn** — còn nợ và đã qua hạn trả, kể cả đợt khi ký; **tổng quá hạn** và **các nhóm tuổi nợ** của công nợ phải thu, như §4.7;
    - **Đến hạn 7 ngày** — hạn trả từ hôm nay tới hôm nay + 7, cộng các đợt `BEFORE_DELIVERY` đã tới mốc còn nợ (không có hạn trả, đang chặn bàn giao);
    - tiền về chưa gán (giao dịch tiền vào ở hàng chờ), tiền đã thu trong kỳ theo ngày (phiếu `Recorded`; ⚠️ *10/12/2026 — [open-questions TT-17](../../open-questions/README.md)*: **không tính phiếu thu đối trừ** — không có tiền về, BR-36), hoá đơn điện tử, chi phí xe.
52. **Thêm 2026-12-05** (không đổi số nào ở bước 51):
    - **Dự kiến 30 ngày** — cách tính của "Đến hạn 7 ngày" với 30 ngày: hạn trả từ hôm nay tới hôm nay + 30, cộng các đợt `BEFORE_DELIVERY` đã tới mốc còn nợ;
    - **Cần đòi** — "x đến hạn (y quá hạn)": các dòng **quá hạn hoặc đến hạn 7 ngày**, mỗi dòng tính một lần; x là số dòng đó, y là số dòng quá hạn (mọi dòng quá hạn đều nằm trong x);
    - **DSO** (số ngày thu tiền bình quân) = **Còn phải thu** × số ngày của kỳ ÷ **phát sinh phải thu trong kỳ** (các đợt và khoản phí **tạo trong kỳ** — đợt tạo khi hợp đồng ký, khoản phí khi mở — tính đủ số tiền, dù sau đó đã trả, giảm hay huỷ), một chữ số thập phân. **Không có** khi kỳ không kết thúc hôm nay (Còn phải thu là số của hôm nay, không có số dư công nợ ngày cũ — BR-20) hoặc trong kỳ không phát sinh gì.

---

## 5. Trạng thái / Vòng đời (Lifecycle)

### 5.1. Đợt thanh toán (Payment Installment)

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Not Due` | Đã sinh khi hợp đồng `Signed`, chưa tới mốc | → `Due`, → `Partially Paid` / `Paid` (khách trả sớm), → `Cancelled` | Hệ thống |
| `Due` | Đã tới mốc, chờ khách trả (với `AFTER_DELIVERY`: là công nợ phải thu có kỳ hạn) | → `Partially Paid`, → `Paid`, → `Cancelled` | Hệ thống (phiếu thu) |
| `Partially Paid` | Đã trả một phần | → `Paid`, → `Cancelled` | Hệ thống |
| `Paid` | Đã trả đủ | *(cuối)* — huỷ phiếu thu thì tính lại trạng thái | Hệ thống |
| `Cancelled` *(✅ đã chốt 2026-11-05)* | Đơn bị huỷ; đợt không còn phải thu (tiền đã thu xử lý theo §4.6). *(✅ 10/12/2026 — TT-2, TT-10)* Hoặc **bớt** giảm đợt chưa thu gì về 0 (thường là đợt con "phần còn lại") | *(cuối)* | Hệ thống (khi huỷ đơn; khi bớt) |

> **Quá hạn** là **cờ** đi kèm đợt `Due` / `Partially Paid` đã qua hạn trả mà chưa trả đủ — tính khi đọc, không phải trạng thái, không có chuyển tiếp riêng (§4.1 bước 4). *(✅ Cập nhật 2026-11-14 — đồng bộ code backend, WF-05)*

```mermaid
stateDiagram-v2
    state "Not Due" as NotDue
    state "Partially Paid" as PartiallyPaid
    [*] --> NotDue: Hợp đồng Signed
    NotDue --> Due: Tới mốc (ký / sẵn sàng xuất / giao xong)
    NotDue --> PartiallyPaid: Phiếu thu trả sớm một phần
    NotDue --> Paid: Phiếu thu trả sớm đủ
    Due --> PartiallyPaid: Phiếu thu một phần
    Due --> Paid: Phiếu thu đủ
    PartiallyPaid --> Paid
    NotDue --> Cancelled: Huỷ đơn / bớt giảm về 0
    Due --> Cancelled: Huỷ đơn / bớt giảm về 0
    PartiallyPaid --> Cancelled: Huỷ đơn
    Paid --> [*]
    Cancelled --> [*]
```

> **Khoản phí huỷ** dùng cùng vòng đời, bắt đầu từ `Due` (đến hạn ngay ngày huỷ / ngày đóng phần còn lại). *(Chốt lại 2026-12-05 — quyết định của chủ dự án, backend PR #640; BR-29)* Mọi **khoản phí** — phí huỷ, phụ phí vận chuyển, phí giao lại — mở từ ngày đó có **hạn trả = ngày mở + 3 ngày** (ngày theo giờ Việt Nam), nên chỉ quá hạn từ ngày thứ 4 còn nợ; khoản đã mở trước thay đổi này giữ hạn trả = ngày mở. *(✅ 2026-11-29)* **Khoản phụ phí vận chuyển** của phụ lục đổi địa chỉ (BR-24) cũng vậy, bắt đầu từ `Due` khi phụ lục có hiệu lực (⚠️ giả định — §4.9 bước 27), số tiền gồm cả thuế GTGT của phụ phí; khác khoản phí huỷ ở một điểm: **huỷ đơn** thì phần chưa trả của nó → `Cancelled` như các đợt (⚠️ giả định — §4.9 bước 28). *(✅ 2026-12-01; chốt lại 10/12/2026 — GT-5)* **Khoản phí giao thất bại / giao lại** (§4.10) cũng dùng vòng đời này, bắt đầu từ `Due` **khi Sale ghi quyết định giao lại** cho ca giao thất bại lỗi do khách (§4.10 bước 30), số tiền gồm cả thuế GTGT (thuế suất ngày quyết định, cố định trên ca). Huỷ phiếu thu làm đợt quay lại trạng thái tương ứng với số tiền còn lại (không vẽ trong sơ đồ).

> ✅ 10/12/2026 ([open-questions §O](../../open-questions/README.md) TT-2, TT-10): **đợt con "phần còn lại"** (§4.1 bước 2a) dùng cùng vòng đời, sinh ở `Not Due` (chưa có hạn) khi đợt `AFTER_DELIVERY` gắn đợt giao được tách, → `Due` khi shipment giao bù `Delivered` (hoặc ngay theo ngày giao gốc khi sửa tay tăng số thùng nhận — TT-9). **Bớt** giảm phần chưa thu của đợt (BR-37): đợt chưa thu gì giảm về 0 → `Cancelled`; đợt `Partially Paid` giảm về đúng số đã thu → `Paid` (không vẽ trong sơ đồ). **Phiếu thu đối trừ** (§4.2 bước 6c) làm đợt chuyển trạng thái như mọi phiếu thu.

### 5.2. Trạng thái thanh toán của đơn

Trạng thái thanh toán **tính ra từ các đợt** (bỏ qua đợt `Cancelled`), không lưu riêng.

| Trạng thái | Ý nghĩa |
|------------|---------|
| `Unpaid` | Chưa thu gì |
| `Partially Paid` | Đã thu một phần tổng các đợt |
| `Paid` | Mọi đợt đã `Paid` |

> ~~Hoàn tiền là **trạng thái của đơn** (`Refunded` / `Partially Refunded` — [17](../17-order-management/README.md)), không phải trạng thái thanh toán.~~ *(Lỗi thời 10/12/2026 — TT-8: bỏ hai trạng thái đơn này, dữ liệu cũ giữ; trạng thái đơn chỉ nói về hàng.)*

**Thông tin hoàn của đơn** *(✅ Đã chốt 10/12/2026 — [open-questions §O](../../open-questions/README.md) TT-1, TT-8; BR-39)* — tính ra, hiện ở phần thanh toán của đơn cho Kế toán, Sale và khách:

| Số liệu | Cách tính |
|---------|-----------|
| **Phải hoàn** | Tổng các **số tiền phải trả khách** đã phát sinh của đơn (huỷ đơn / đóng phần còn lại có tiền thừa, bớt khi đợt đã thu, chấm dứt ca giao thất bại, từ chối đơn treo tín dụng… — §4.5 bước 15) |
| **Đã hoàn** | Tổng các ghi nhận đã hoàn còn hiệu lực (§4.5 bước 16) |
| **Đã chuyển thành khoản trừ** | Phần khách chọn giữ làm khoản trừ (§4.5 bước 15a), trừ phần khoản trừ đã chuyển lại thành hoàn khi khách đổi ý (bước 16b) |
| **Còn phải hoàn** | Phải hoàn − đã hoàn − đã chuyển thành khoản trừ; ≥ 0 |

Đơn `Returned` → `Closed` khi **còn phải hoàn = 0** ([17](../17-order-management/README.md) BR-20). Phiếu thu đối trừ **của đơn khác** dùng khoản trừ không đổi các số liệu này của đơn nguồn (khoản trừ đã ra khỏi đơn nguồn khi tạo).

>  **✅ Đã chốt 11/12/2026:** đơn chỉ **tự** `Completed` / `Closed` khi **còn phải hoàn = 0**. Xem [open-questions TT-14](../../open-questions/README.md).

### 5.3. Phiếu thu (Payment Receipt) & hoàn tiền

**Phiếu thu:**

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Recorded` | Đã ghi nhận theo sao kê (phiếu đối trừ: theo khoản trừ); các đợt trong phiếu đã được tính | → `Voided` | Kế toán (hoặc hệ thống — tự lập từ ngân hàng) |
| `Voided` | Đã huỷ vì ghi sai, có lý do; giữ nguyên nội dung để tra cứu; không còn tính vào đợt; phiếu đối trừ bị huỷ thì **khoản trừ được khôi phục** (§4.4 bước 13a) | *(cuối)* | Kế toán |

*(✅ 10/12/2026 — TT-1)* Phiếu thu có **loại**: **chuyển khoản** (theo giao dịch ngân hàng — §4.2 bước 6a, 6b) hoặc **đối trừ** (dùng khoản trừ của khách — §4.2 bước 6c; không có mã tham chiếu sao kê, không có giao dịch nguồn, không lên Sổ dòng tiền — ⚠️ TT-16). Hai loại cùng vòng đời.

```mermaid
stateDiagram-v2
    [*] --> Recorded: Lập phiếu thu (theo sao kê, hoặc đối trừ từ khoản trừ)
    Recorded --> Voided: Huỷ phiếu thu (lý do), đối trừ thì khôi phục khoản trừ
    Recorded --> [*]
    Voided --> [*]
```

**Hoàn tiền của đơn** — tính ra từ thông tin hoàn (§5.2), không lưu trạng thái riêng, **không đổi trạng thái đơn** *(✅ 10/12/2026 — TT-8)*:

| Tình trạng | Ý nghĩa |
|------------|---------|
| Chờ hoàn | Có số tiền phải hoàn, chưa ghi nhận đã hoàn, chưa chuyển khoản trừ |
| Hoàn một phần | Còn phải hoàn > 0 sau khi đã hoàn / chuyển khoản trừ một phần |
| Đã hoàn | Còn phải hoàn = 0 (đã hoàn và / hoặc đã chuyển thành khoản trừ) — ~~đơn `Refunded` / `Partially Refunded`~~ *(bỏ 10/12/2026 — TT-8)* |

### 5.4. Đề nghị cấp hạn mức (Credit request) *(✅ Đã chốt 2026-11-26)*

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Submitted` | Khách gửi từ cổng, chờ Sale ghi ý kiến | → `Pending Approval`, → `Withdrawn` | Sale (ghi ý kiến); khách (rút) |
| `Pending Approval` | Đã có ý kiến Sale (hoặc Sale tạo thay khách), chờ Kế toán quyết | → `Approved`, → `Rejected`, → `Withdrawn` | Kế toán (quyết); người đã gửi (rút) |
| `Approved` | Kế toán duyệt hạn mức (≤ mức xin) và kỳ hạn; hạn mức của khách đã được ghi | *(cuối)* | — |
| `Rejected` | Kế toán từ chối, có lý do; hạn mức của khách giữ nguyên | *(cuối)* | — |
| `Withdrawn` | Người đã gửi rút đề nghị trước khi được quyết | *(cuối)* | — |

```mermaid
stateDiagram-v2
    state "Pending Approval" as PendingApproval
    [*] --> Submitted: Khách gửi từ cổng
    [*] --> PendingApproval: Sale tạo thay khách (kèm ý kiến)
    Submitted --> PendingApproval: Sale ghi ý kiến
    PendingApproval --> Approved: Kế toán duyệt (ghi hạn mức của khách)
    PendingApproval --> Rejected: Kế toán từ chối (lý do)
    Submitted --> Withdrawn: Người gửi rút
    PendingApproval --> Withdrawn: Người gửi rút
    Approved --> [*]
    Rejected --> [*]
    Withdrawn --> [*]
```

### 5.5. Cho phép giao trước khi trả (Handover grant) *(✅ 2026-12-05)*

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Live` (còn hiệu lực) | Đợt giao được bàn giao dù các đợt `BEFORE_DELIVERY` gắn đợt giao đó chưa thu đủ (§4.14) | → `Revoked` khi đợt giao chưa bàn giao | Sale |
| `Revoked` (đã rút) | Chặn bàn giao trở lại; giữ lịch sử | *(cuối)* — muốn cho lại thì ghi lần mới | — |

Đợt giao đã bàn giao thì lần cho phép còn hiệu lực **không rút được nữa** (giữ làm lịch sử). Mỗi đợt giao tối đa một lần `Live`.

```mermaid
stateDiagram-v2
    [*] --> Live: Sale ghi (bắt buộc lý do)
    Live --> Revoked: Sale rút (đợt giao chưa bàn giao)
    Live --> [*]: Đợt giao đã bàn giao
    Revoked --> [*]
```

### 5.6. Khoản trừ của khách (Customer credit) *(✅ Đã chốt 10/12/2026 — [open-questions §O](../../open-questions/README.md) TT-1)*

Khoản trừ sinh khi khách chọn giữ **số tiền phải trả khách** làm khoản trừ (§4.5 bước 15a, 16a); dữ liệu: mã, khách, số tiền, nguồn (đơn / hồ sơ khiếu nại / thẻ giao thiếu / ca giao thất bại / huỷ đơn), ngày tạo, **đã dùng**, **còn lại** (= số tiền − đã dùng − phần đã chuyển thành phải hoàn). Không hết hạn (✅ TT-15); không tự giảm dư nợ / hạn mức (✅ TT-12).

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Open` | Còn lại > 0; dùng được bằng phiếu thu đối trừ cho đợt của đơn khác cùng khách | → `Open` (đối trừ một phần), → `Used` (đối trừ hết phần còn lại), → `Refunded` (khách đổi ý) | Kế toán (phiếu đối trừ); Sale (ghi khách đổi ý — ✅ TT-11); hệ thống tính |
| `Used` | Đã dùng hết bằng phiếu thu đối trừ; còn lại = 0 | → `Open` khi huỷ một phiếu đối trừ đã dùng nó | Kế toán (huỷ phiếu đối trừ) |
| `Refunded` | Phần còn lại đã chuyển thành **còn phải hoàn** của đơn nguồn (phần đã dùng giữ nguyên); Kế toán hoàn như §4.5 bước 16 | → `Open` khi huỷ một phiếu đối trừ đã dùng nó (chỉ số của phiếu đó được khôi phục) | Kế toán (huỷ phiếu đối trừ) |

```mermaid
stateDiagram-v2
    [*] --> Open: Khách chọn giữ làm khoản trừ (Sale ghi)
    Open --> Open: Phiếu thu đối trừ dùng một phần
    Open --> Used: Phiếu thu đối trừ dùng hết phần còn lại
    Open --> Refunded: Khách đổi ý — phần còn lại thành phải hoàn
    Used --> Open: Huỷ phiếu thu đối trừ (khôi phục)
    Refunded --> Open: Huỷ phiếu thu đối trừ (khôi phục số của phiếu)
    Used --> [*]
    Refunded --> [*]
```

---

## 6. Ràng buộc nghiệp vụ (Business Rules) & Edge case

### Business rules

- **BR-01:** Khách chỉ thanh toán **theo lịch thanh toán của hợp đồng `Signed`**, bằng chuyển khoản. Không có điều khoản thanh toán theo đơn ngoài hợp đồng.
- **BR-02:** Tiền chỉ được ghi nhận bằng **phiếu thu**, theo một **giao dịch có thật trên tài khoản ngân hàng**: hệ thống tự lập khi giao dịch SePay gửi về khớp đúng một đợt và không vượt số còn phải thu; còn lại Kế toán gán từ hàng chờ hoặc lập khi đối chiếu sao kê (§4.2 bước 6). **Không ghi nhận theo lời khách báo** *(✅ Cập nhật 2026-11-26, kế hoạch tín dụng phần C)*.
- **BR-03:** Một **mã tham chiếu sao kê** chỉ dùng cho **một phiếu thu còn hiệu lực** (`Recorded`).
- **BR-04:** Phiếu thu **không sửa**: ghi sai thì **huỷ phiếu thu** (bắt buộc lý do, giữ lịch sử, không xoá) rồi lập phiếu mới *(✅ Đã chốt 2026-11-06)*.
- **BR-05:** Phiếu thu chỉ ghi cho **đợt chưa `Paid` / `Cancelled`** (kể cả đợt `Not Due` — khách trả sớm) hoặc **khoản phí huỷ** (*✅ 2026-11-29:* hoặc **khoản phụ phí vận chuyển** — BR-24; *✅ 2026-12-01:* hoặc **khoản phí giao lại** — BR-25) của **cùng một khách**; mỗi dòng không vượt số còn phải thu. Một phiếu thu được có nhiều dòng (khách chuyển một lần trả nhiều đợt). Không có **tiền dư** trong hệ thống *(✅ Đã chốt 2026-11-06)*. *(✅ 10/12/2026 — TT-1)* **Phiếu thu đối trừ** chỉ một dòng, cho một **đợt** của đơn khác với đơn nguồn của khoản trừ (BR-36).
- **BR-06:** Khoản tiền **không gắn được với đợt** (nội dung chuyển khoản sai, chuyển thừa, tiền về sau khi huỷ đơn) không ghi vào hệ thống; xử lý ở phần mềm kế toán *(✅ Đã chốt 2026-11-06 — [open-questions D36](../../open-questions/README.md))*.
- **BR-07:** Đơn chỉ `Confirmed` khi **mọi đợt `ON_SIGNING`** đã `Paid` (cùng các điều kiện ở [14](../14-cart-and-order/README.md) BR-15).
- **BR-08:** Còn đợt `BEFORE_DELIVERY` chưa `Paid` → **chặn bàn giao** cho tài xế của công ty (*✅ 10/12/2026 — XR-0*; xác nhận bàn giao chuyến xe — mọi đơn giao nguyên chuyến, [09](../../warehouse/09-shipping/README.md)). Đợt **gắn đợt giao *k*** chỉ chặn bàn giao của đợt *k*; đợt **không gắn** chặn từ lần bàn giao đầu tiên *(✅ Đã chốt 2026-11-07)*.
- **BR-09:** Đợt `AFTER_DELIVERY` là **công nợ phải thu**: hạn trả = ngày giao thành công (của đơn — lần giao cuối; hoặc của **đợt giao gắn kèm** — lần giao cuối của đợt đó) + N ngày (ngày giao thành công do tài xế ghi trên app — [09](../../warehouse/09-shipping/README.md) BR-50, *✅ 10/12/2026*; giao có ngoại lệ: BR-34); đã qua hạn trả mà chưa trả đủ thì đợt được gắn **cờ quá hạn** (tính khi đọc, không phải trạng thái — §4.1 bước 4) tới khi trả đủ *(✅ Cập nhật 2026-11-14 — đồng bộ code backend, WF-05)*.
- **BR-10:** **Dư nợ (exposure)** = phần chưa thu của mọi đợt `AFTER_DELIVERY` thuộc các hợp đồng `Signed` (kể cả `Not Due`) + khoản phí huỷ chưa trả (*⚠️ giả định 2026-11-29:* cả khoản phụ phí vận chuyển của phụ lục đổi địa chỉ chưa trả — §4.9) + *(✅ 2026-12-01)* khoản **phí giao thất bại / giao lại** chưa trả (§4.10). **Hạn mức còn lại** = hạn mức − dư nợ, không âm. *(✅ 2026-12-01; cập nhật 10/12/2026 — GT-9)* Ca giao thất bại chờ Sale quyết định (đơn **không bị treo**): các đợt chưa trả **vẫn tính** như trên — phiếu nhập Hàng hoàn không giảm đợt nào ([17](../17-order-management/README.md) BR-43).
- **BR-11:** Kiểm tín dụng lúc **gửi hợp đồng**: `OVERDUE` / `OVER_LIMIT` → hợp đồng **không gửi**, chờ **Kế toán duyệt** (duyệt có ghi chú → gửi ngay; từ chối có lý do → về nháp cho Sale sửa; bốn mắt) *(✅ Đã chốt 2026-11-26 — thay "lúc gửi chỉ cảnh báo")*. Lúc **ký** kiểm lại: `OVERDUE` / `OVER_LIMIT` → đơn `On Hold` lý do tín dụng, trừ hợp đồng đã duyệt trước khi gửi mà không xấu hơn lúc duyệt (§4.3 bước 9). Chỉ **kế toán** duyệt / từ chối, bắt buộc ghi chú, ghi lịch sử.
- **BR-12:** Hạn mức và kỳ hạn công nợ do **kế toán duyệt** (ghi người và thời điểm — [18](../18-customer-information/README.md)). Hợp đồng đã ký giữ lịch thanh toán của nó dù hạn mức / kỳ hạn của khách đổi sau đó. *(✅ Đã chốt 2026-11-29)* **Lịch thanh toán mặc định** của khách: **Sale đặt**; lịch có đợt `AFTER_DELIVERY` chờ **Kế toán duyệt**; Kế toán **tự sửa** thì coi như **đã duyệt**, không thêm người duyệt thứ hai; **Sales Manager chỉ xem** ([18](../18-customer-information/README.md) BR-27).
- **BR-13:** Huỷ phiếu thu làm đơn đã xác nhận thiếu đợt `ON_SIGNING` → bắt buộc **treo đơn** (lý do thanh toán); không âm thầm đưa đơn về chưa thanh toán.
- **BR-14:** **Hoàn tiền:** số tiền phải hoàn do hệ thống tính, không vượt tổng đã thu của đơn; tổng **ghi nhận đã hoàn** không vượt số phải hoàn. Chuyển khoản hoàn làm **ngoài hệ thống** *(✅ Đã chốt 2026-11-06)*. *(✅ 10/12/2026 — TT-1)* Số tiền phải hoàn là **số tiền phải trả khách**: khách chọn hoàn hoặc giữ làm khoản trừ; đã hoàn + đã chuyển thành khoản trừ không vượt số phải hoàn (BR-36, BR-39).
- **BR-15:** Huỷ đơn: tiền đã thu **trả phí huỷ trước**, phần thừa thành số tiền phải hoàn, phần thiếu thành khoản phí huỷ; đợt chưa trả đủ → `Cancelled`. *(⚠️ giả định 2026-11-29)* Khoản phụ phí vận chuyển của phụ lục đổi địa chỉ (BR-24) tính như một đợt ở đây: phần chưa trả → `Cancelled`, tiền đã trả vào tiền đã thu (§4.9 bước 28).
- **BR-16:** Đóng phần còn lại **không bao giờ khiến khách trả nhiều hơn** giá trị hàng đã nhận (có thuế) cộng phí (phí huỷ, phí khuôn / bản in, phí vận chuyển — nếu có; *2026-11-29:* cả phụ phí vận chuyển của phụ lục đổi địa chỉ kèm thuế — BR-24).
- **BR-17:** **Phí khuôn / bản in** là một dòng phí của hợp đồng ([14](../14-cart-and-order/README.md)), tính vào tổng giá trị hợp đồng và **thu theo các đợt** như hàng hoá; không sinh đợt hay khoản thu riêng. Phí phát sinh khi số vòng in mẫu vượt số lần miễn phí ([17](../17-order-management/README.md)) **không** được ghi nhận trong module này (xử lý bằng phụ lục ngoài hệ thống — phạm vi sau).
- **BR-18:** **Phí vận chuyển và thuế nằm trong tổng hợp đồng.** Dòng phí vận chuyển ([14](../14-cart-and-order/README.md) BR-20) và tiền thuế VAT của mọi dòng ([14](../14-cart-and-order/README.md) BR-21) được tính vào **tổng có thuế** của hợp đồng; các đợt thanh toán (số tiền hoặc %) **chia trên tổng có thuế**, tổng các đợt = tổng có thuế. Phí vận chuyển **thu theo các đợt** như hàng hoá; không sinh đợt hay khoản thu riêng *(✅ Đã chốt 2026-11-05)*. Ngoại lệ *(✅ 2026-11-29)*: **phụ phí vận chuyển** của phụ lục đổi địa chỉ sau khi ký là **khoản thu riêng** (BR-24) — dòng phí vận chuyển của hợp đồng không đổi; khoản này cũng gồm thuế GTGT tính như dòng phí vận chuyển (*✅ chốt lại 2026-11-29*).
- **BR-19:** **Hoá đơn điện tử (VAT e-invoice) phát hành ở module [21](../21-e-invoice/README.md)** qua API của nhà cung cấp hoá đơn điện tử, **mỗi lần giao thành công một hoá đơn** — không theo đợt thanh toán. Phát hành, điều chỉnh, thay thế hoá đơn **không đổi** các đợt thanh toán, công nợ hay trạng thái đơn ở module này; **phí huỷ không xuất hoá đơn GTGT** (⚠️ giả định — [21](../21-e-invoice/README.md) BR-12) *(✅ Đã chốt 2026-11-06, thay quyết định 2026-11-05 "hoá đơn xuất ở phần mềm ngoài, hệ thống chỉ cung cấp số liệu")*; **phụ phí vận chuyển** của phụ lục đổi địa chỉ thì có hoá đơn, như dòng phí vận chuyển (BR-24; [21](../21-e-invoice/README.md) BR-15 — *✅ chốt lại 2026-11-29*); *(✅ 2026-12-01; chốt 10/12/2026 — TT-5)* **phí giao thất bại / giao lại** là phí dịch vụ có thuế GTGT, có hoá đơn — một dòng phí đúng một lần theo [21](../21-e-invoice/README.md) BR-16 (BR-35). *(✅ 10/12/2026 — TT-3, TT-4, TT-9)* Hoá đơn **điều chỉnh giảm** khi khiếu nại bớt / in bù, **hoá đơn mới** của shipment giao bù và **điều chỉnh tăng** khi sửa tay tăng số thùng nhận ([21](../21-e-invoice/README.md) BR-18, BR-19) **không** tự sinh số tiền phải trả khách hay khoản phải thu: tiền đi theo BR-37, BR-38; in bù có **tiền đối trừ = 0**. Phiếu thu đối trừ không đổi hoá đơn.
- **BR-20:** **Báo cáo công nợ tính tại hôm nay** *(✅ Đã chốt 2026-11-15)*: số liệu và tuổi nợ luôn của hôm nay; không xem lùi ngày, không có số dư **công nợ** đầu kỳ / cuối kỳ (BR-06, §4.7); số dư tài khoản ngân hàng theo kỳ ở Sổ dòng tiền (BR-27). Đợt `ON_SIGNING` quá hạn **không** là công nợ phải thu, không vào dư nợ (BR-09, BR-10), nhưng hiện ở **cột riêng** của báo cáo và được tính khi lọc / sắp theo quá hạn, vì kiểm tín dụng coi khách đó là quá hạn (§4.3 bước 9).
- **BR-21:** **Đề nghị cấp hạn mức** *(✅ Đã chốt 2026-11-26)*: khách (từ cổng) hoặc Sale (thay khách) tạo; **Sale ghi ý kiến** trước khi Kế toán xét; **chỉ Kế toán quyết**. "Sale" là Nhân viên Sale: **Quản lý kinh doanh không tạo, không ghi ý kiến** *(✅ Đã chốt 2026-11-29)*. Mỗi khách **một đề nghị đang mở** (`Submitted` / `Pending Approval`). Người quyết **khác** người gửi và người ghi ý kiến. Hạn mức duyệt **không cao hơn** hạn mức xin; duyệt thì hạn mức & kỳ hạn của khách được ghi ngay (BR-12); từ chối **bắt buộc lý do**. Số liệu lịch sử trả và các cảnh báo (§4.3 bước 11a) **chỉ để tham khảo**, không chặn quyết định.
- **BR-22:** **Người nhận thông báo và việc làm hộ** *(✅ Đã chốt 2026-11-28)*. Thông báo của module này dành cho Sale (đợt vừa quá hạn, khách quá hạn, đơn treo / đủ tiền lại vì thanh toán, kết quả duyệt đơn treo tín dụng, đề nghị cấp hạn mức chờ ý kiến) đi tới **Sale phụ trách khách** theo quy tắc chung của [18](../18-customer-information/README.md) BR-20: người phụ trách → người thay → các Sales Manager kèm nhãn "cần phân công"; **không báo cho mọi Sale**. Thông báo cho Kế toán, cho khách và cho "Sale đã ghi ý kiến" giữ như cũ. Treo tay / gỡ treo đơn **không bị chặn** theo người phụ trách; người khác làm thì ghi "làm hộ" và báo người phụ trách ([17](../17-order-management/README.md) BR-32). Gửi hợp đồng và rút lại hợp đồng chờ duyệt công nợ theo [14](../14-cart-and-order/README.md) BR-25. Logic tiền (phiếu thu, công nợ, hạn mức, hoàn tiền) **không đổi**.
- **BR-23:** **Ba cách xem đợt thanh toán gắn đợt giao** *(✅ Đã chốt 2026-11-29)*: cùng dữ liệu, không thêm trạng thái mới (§4.8). Khách thấy trạng thái và ngày giao xong của từng đợt giao kèm các đợt thanh toán gắn đợt đó (không có số tiền còn phải thu trước bàn giao theo đợt, không có số thùng đang giữ — chỉ nhân viên); Sale thấy đợt `BEFORE_DELIVERY` nào **đang chặn bàn giao** của đợt giao (BR-08); Kế toán thấy đợt giao gắn kèm **đã giao ngày nào / chưa giao** và lọc **"đã giao, chưa thu"**. Số liệu lọc và đếm tính trên toàn bộ danh sách, không theo trang đang xem.
- **BR-24:** **Phụ phí vận chuyển khi đổi địa chỉ sau khi ký** *(✅ Đã chốt 2026-11-29)*: số tiền do Sale nhập trên **phụ lục đổi địa chỉ** theo thoả thuận (có thể bằng 0 — [17](../17-order-management/README.md) BR-34); khi phụ lục có hiệu lực, phụ phí > 0 thành **một khoản thu riêng** của đơn, thu bằng phiếu thu (BR-05). **Không sửa hợp đồng đã ký**, không chia lại các đợt, không đổi dòng phí vận chuyển (BR-18). *(✅ Chốt lại 2026-11-29 — thay "thuế và hoá đơn như khoản phí huỷ")* Số Sale nhập là phụ phí **chưa gồm thuế GTGT**; phụ phí **chịu thuế GTGT và được xuất hoá đơn như dòng phí vận chuyển** của đơn — nhóm thuế `STANDARD`, khoản thu = phụ phí + thuế theo thuế suất ngày phụ lục có hiệu lực, hoá đơn theo thuế suất ngày lập hoá đơn, nằm trên hoá đơn gốc đầu tiên của đơn (§4.9 bước 26–27; [21](../21-e-invoice/README.md) BR-15). Hạn trả và công nợ: ⚠️ giả định ở §4.9 bước 27; huỷ đơn / đóng phần còn lại: §4.9 bước 28 (⚠️).
- **BR-25:** **Phí giao thất bại / giao lại** *(✅ Đã chốt 2026-12-01 — [open-questions D58](../../open-questions/README.md); thời điểm đến hạn, điều kiện thu và hoá đơn **chốt lại bởi BR-35** từ 10/12/2026)*: Sale quyết **giao lại** cho ca giao thất bại thì **bắt buộc nhập** phí theo điều khoản giao thất bại của hợp đồng ([14](../14-cart-and-order/README.md) BR-37) — **chưa gồm thuế GTGT**, ≥ 0, **0** khi không thu thêm, **không mặc định** cho quyết định nào; hệ thống không gợi ý số (Quyết định 02/12/2026; XR-6). Phí > 0 thành **khoản phí** có thuế GTGT, thu bằng phiếu thu (BR-05), tính vào **dư nợ** (BR-10), lên hoá đơn **đúng một lần** (BR-19). Hợp đồng ký trước khi có điều khoản: phí bằng 0.
- **BR-26:** **Phiếu nhập Hàng hoàn không động tới tiền; chấm dứt có phí huỷ** *(✅ Chốt lại 2026-12-01 — thay quyết định 2026-11-23 "phiếu nhập hàng hoàn tất toán chuyến, không phí huỷ"; cập nhật 10/12/2026 — GT-2, GT-4, GT-6, GT-9)*. Hàng giao thất bại xe chở về kho: phiếu nhập Hàng hoàn **không** giảm đợt, **không** sinh số tiền phải hoàn; các đợt chưa trả vẫn là nợ trong lúc ca chờ Sale (đơn không bị treo). *(10/12/2026 — GT-2)* Không còn ngoại lệ `LOST` / `DAMAGED` "tất toán ngay": thùng mất / hư trên đường đi theo giao bù / bớt (BR-34, §4.6 bước 19b); đơn đã tất toán theo luật cũ giữ nguyên. Sale **chấm dứt** (chỉ khi lỗi do khách; căn cứ thoả thuận — được từ khi ca mở — hoặc thông báo — khi đã quá N ngày kể từ ngày giao thất bại) → đóng toàn bộ phần chưa giao, kể cả hàng còn trên xe chưa về kho, giảm số phải thu như đóng phần còn lại, **phí huỷ** theo điều khoản huỷ (0 được, có bên chịu phí) trừ vào tiền đã thu, thừa → số tiền phải hoàn, thiếu → khoản phí huỷ; khoản phí giao thất bại đã mở giữ nguyên; ⚠️ phí vận chuyển và phí khuôn / bản in khi chấm dứt: chờ chủ dự án — hệ thống tạm, theo từng ca: lỗi của khách không miễn gì (§4.6 bước 19a). ~~Đơn có yêu cầu trả hàng còn mở thì hàng hoàn vẫn tất toán khi nhận hàng (ngoại lệ).~~ *(lỗi thời 10/12/2026 — KN-1: bỏ `Return Requested`; phiếu nhập Hàng hoàn của **hồ sơ khiếu nại** cũng không động tới tiền — tiền của khiếu nại bớt theo §4.5, §4.6 bước 19c — ✅ TT-2.)* *Trạng thái triển khai luật 2026-12-01: backend PR #540, #541 (đã merge vào develop ngày 01/12/2026).*
- **BR-27:** **Sổ dòng tiền** *(✅ Đã chốt 2026-12-05 — anh Tú)*: sổ ngân hàng của **tài khoản nhận** đọc từ giao dịch SePay (vào và ra), **không** từ phiếu thu; số dư đầu kỳ từ **số dư đầu ngày Kế toán nhập** theo sao kê; tiền ra tự khớp ghi nhận đã hoàn cùng mã tham chiếu và số tiền, không khớp thì Kế toán bỏ qua có lý do; tiền ra không vào hàng chờ gán đợt (§4.11). Không thay phần mềm kế toán: không hạch toán, không sổ cái (BR-06).
- **BR-28:** **Nhắc thanh toán chỉ là thông báo** *(✅ 2026-12-05)*: thông báo đợt mới, nhắc 3 ngày trước / đúng ngày / trễ 1 ngày / trễ 7 ngày (mỗi loại một lần cho mỗi đợt và ngày mốc), nhắc khi hàng đã kiểm thùng, thông báo hàng chờ giao dịch (§4.12) **không** đổi trạng thái đợt, cờ quá hạn, đơn hay chặn bàn giao. Mốc nhắc của đợt `BEFORE_DELIVERY` (ngày đến hạn + 3) **không phải hạn trả**. Đơn treo vì tín dụng: khách không nhận nhắc cho tới khi Kế toán duyệt. **Tiền đang chờ đối chiếu** không phải phiếu thu (BR-02).
- **BR-29:** **Hạn trả của khoản phí** *(✅ Chốt lại 2026-12-05 — quyết định của chủ dự án, backend PR #640; thay "đến hạn ngay")*: khoản phí huỷ (huỷ đơn, đóng phần còn lại, chấm dứt), khoản phụ phí vận chuyển và khoản phí giao lại vẫn **`Due` ngay khi mở**, nhưng **hạn trả = ngày mở + 3 ngày** (ngày theo giờ Việt Nam), nên **quá hạn từ ngày thứ 4** còn nợ. Khoản đã mở trước thay đổi này giữ hạn trả cũ (= ngày mở).
- **BR-30:** **Giao dịch ngân hàng là chứng từ của phiếu thu** *(✅ 2026-12-05)*: giao dịch tiền vào đã ghi thành phiếu thu giữ **khách và đợt đã khớp**; phiếu thu lập từ ngân hàng hiện giao dịch nguồn (mã SePay, mã tham chiếu) khi còn hiệu lực — bị huỷ thì giao dịch về hàng chờ, phiếu không còn giao dịch nguồn, tìm lại theo mã tham chiếu sao kê (BR-03). Tiền ra không bao giờ là chứng từ của phiếu thu. Tổng của bộ lọc mặc định chỉ cộng **tiền vào**. Khách chỉ thấy chuyển khoản **đã thành phiếu thu `Recorded` của mình**; không thấy giao dịch ở hàng chờ, bị bỏ qua, tiền ra, ghi chú nội bộ hay dữ liệu gốc (§4.13).
- **BR-31:** **Số liệu công nợ: tính hôm nay và ảnh chụp lúc gửi** *(✅ 2026-12-05)*: báo cáo công nợ hiện thêm **Tổng nợ** (công nợ phải thu + mọi đợt `ON_SIGNING` chưa trả), **hạn mức đã dùng** (= dư nợ, số tiền) và **quá hạn xét tín dụng** (quá hạn + đợt khi ký quá hạn), tính hôm nay. Lượt duyệt công nợ trước khi gửi giữ **số liệu lúc gửi**; hai bên khác nhau khi đã qua ngày là đúng (§4.7). Các con số cũ (dư nợ, hạn mức còn lại, nhóm tuổi nợ, đợt khi ký quá hạn — BR-10, BR-20) **không đổi** cách tính.
- **BR-32:** **Cho phép giao trước khi trả** *(✅ Chủ dự án chốt 2026-12-05 — [open-questions D147](../../open-questions/README.md))*: Sale có quyền sửa hợp đồng bán cho **một đợt giao** được bàn giao trước khi các đợt `BEFORE_DELIVERY` **gắn đợt giao đó** thu đủ, **bắt buộc lý do**; chỉ khi toàn bộ số còn chặn là của các đợt đó (tiền `ON_SIGNING` và đợt `BEFORE_DELIVERY` không gắn đợt giao vẫn chặn); mỗi đợt giao một lần còn hiệu lực; không cho khi đơn đã kết thúc hay đợt giao đã giao xong / đã đóng; rút được tới khi đợt giao bàn giao; lịch sử và nhật ký giữ lại. Nó **chỉ** mở chặn bàn giao của đợt giao đó (ngoại lệ của BR-08). Các đợt **vẫn chưa trả**: nhắc, quá hạn, công nợ, dư nợ, kiểm tín dụng, hợp đồng `Completed`, đóng đơn, tất toán và hoá đơn **không đổi**; tiền `ON_SIGNING` vẫn phải đủ trước khi đơn `Confirmed` (BR-07), đơn treo vẫn phải gỡ treo (§4.14).
- **BR-33:** **Tổng quan tài chính là màn tài chính duy nhất** *(✅ Chủ dự án chốt 2026-12-05 — phương án A, [open-questions D148](../../open-questions/README.md))*: không có trang chủ dòng tiền, sổ phiếu thu, sổ chi tiết công nợ theo khách hay báo cáo tuổi nợ riêng; mỗi số của tổng quan có một cách tính và mở ra đúng các dòng của nó; số còn nợ tính hôm nay (BR-20). **Dự kiến 30 ngày**, **Cần đòi** và **DSO** thêm vào, không đổi số cũ; DSO chỉ có cho kỳ kết thúc hôm nay. Quản lý kinh doanh xem được (chỉ đọc) (§4.15).
- **BR-34:** **Đợt `AFTER_DELIVERY` khi giao có ngoại lệ và khi giữ hàng chờ khách** *(✅ Đã chốt 10/12/2026 — [open-questions §M](../../open-questions/README.md) GT-6, GT-13; thay giả định GN-8; chi tiết tiền [§O](../../open-questions/README.md) TT-2, TT-6, TT-10)*.
  - **Giao có ngoại lệ**: shipment của đợt giao *k* `Delivered with Exceptions` ([09](../../warehouse/09-shipping/README.md) BR-46) → đợt `AFTER_DELIVERY` **gắn đợt *k*** được **tách theo giá trị** thành **đợt gốc** và **đợt con "phần còn lại"** (BR-38): đợt gốc — phần giá trị (có thuế) của thùng khách đã nhận — **đến hạn theo ngày giao** (ngày giao + N ngày, như giao đủ); đợt con đến hạn khi **shipment giao bù `Delivered`** (ngày giao bù + N ngày) — shipment giao bù kèm đợt sau hay **giao bù riêng** đều vậy *(✅ 11/12/2026 — GT-20)*; khách chọn **bớt** — hoặc bớt bắt buộc khi thiếu không quá ngưỡng, hoặc quá hạn chọn hướng ([14](../14-cart-and-order/README.md) BR-50, [17](../17-order-management/README.md) BR-41) — thì đợt con **giảm tương ứng** số thùng bớt — giảm hết thì `Cancelled` (§4.6 bước 19b, BR-37). Đợt `BEFORE_DELIVERY` không đổi. Đợt `AFTER_DELIVERY` không gắn đợt giao vẫn tính từ lần giao cuối cùng của đơn (D23) — shipment giao bù là một lần giao, thùng bớt coi như đã xử lý. ~~Chi tiết tiền chốt ở đợt 4; tiền trả trước cho phần bớt ⚠️ GT-21~~ — *✅ 10/12/2026:* cách tách và làm tròn theo BR-38 (TT-10); thứ tự giảm khi bớt theo BR-37 (TT-2); tiền đã trả vượt phần phải giữ thành số tiền phải trả khách, khách chọn hoàn hoặc khoản trừ (BR-36, TT-1).
  - **Giữ hàng chờ khách nhận**: Sale quyết hướng này cho ca giao thất bại lỗi do khách ([17](../17-order-management/README.md) BR-43; LTM 2005 Điều 50, 56, 61, 297) → phần hàng được giữ coi như **đã sẵn sàng giao**; đợt `AFTER_DELIVERY` gắn đợt giao đó **đến hạn từ ngày Sale ghi quyết định** (+ N ngày) cho phần giá trị của số thùng được giữ (tách như trên khi đợt còn thùng khác), không chờ khách nhận hàng. Khách nhận hàng sau đó không đổi hạn đã có. *(✅ 10/12/2026 — TT-6; thay giả định GT-17)* Đợt thu bằng phiếu thu như thường; tiền thu là **tiền ứng trước** của đợt; **chưa lập hoá đơn** tới khi shipment giao lại `Delivered` (như mọi lần giao — [21](../21-e-invoice/README.md) BR-17). Chấm dứt sau đó: tiền đã thu trả phí huỷ trước, thừa → số tiền phải trả khách (hoàn / khoản trừ — §4.6 bước 19a).
- **BR-35:** **Phí giao thất bại / giao lại là phí dịch vụ có thuế GTGT, đến hạn khi Sale quyết** *(✅ Đã chốt 10/12/2026 — [open-questions §M](../../open-questions/README.md) GT-1, GT-5; thay thời điểm đến hạn "khi chuyến chở hàng hoàn `Delivered`" của BR-25; [§O](../../open-questions/README.md) TT-5)*. Gọi là **"phí giao lại"** / "phí giao thất bại" — **phí dịch vụ** do lỗi bên mua, chịu thuế GTGT `STANDARD`, có hoá đơn; phí huỷ không đổi (BR-19). Chỉ thu khi **nhóm lỗi** Sale ghi trên ca là **do khách** và hợp đồng có điều khoản giao thất bại ([14](../14-cart-and-order/README.md) BR-37); lỗi do bên bán: 0. Sale nhập số khi quyết giao lại (VND chưa thuế, ≥ 0, không quá tổng chi phí phát sinh, thu thấp hơn được; chứng từ tuỳ chọn); hệ thống **không gợi ý** (XR-6). Phí > 0 mở **khoản phí** có thuế GTGT (thuế suất ngày quyết định) **ngay khi Sale ghi quyết định**: `Due` ngay, hạn trả + 3 ngày (BR-29), vào dư nợ (BR-10), thu bằng phiếu thu (BR-05), không chặn bàn giao; kết quả lần giao lại không đổi khoản đã mở (§4.10). Giao lại thất bại lần nữa **quay lại chính ca đó** (GT-30, [17](../17-order-management/README.md) §4.15): Sale ghi quyết định mới, phí giao lại mới (nếu có) là **khoản phí mới** của lần quyết định đó. Hoá đơn *(✅ 10/12/2026 — TT-5; thay giả định GT-17)*: một dòng phí **đúng một lần** cho mỗi khoản phí, theo [21](../21-e-invoice/README.md) BR-16.
- **BR-36:** **Khoản trừ của khách & phiếu thu đối trừ** *(✅ Đã chốt 10/12/2026 — [open-questions §O](../../open-questions/README.md) TT-1; thay giả định GT-21 và phần tiền của KN-17)*. Khi phát sinh **số tiền phải trả khách** (bớt khi khách đã trả tiền phần đó, chấm dứt ca giao thất bại, huỷ đơn / đóng phần còn lại có tiền thừa, từ chối đơn treo tín dụng có tiền thu…), **khách chọn** **hoàn** (Kế toán chuyển khoản ngoài hệ thống, ghi nhận đã hoàn — BR-14) hoặc **giữ làm khoản trừ** (✅ TT-11: khách chọn trên thẻ hoặc báo Sale, Sale ghi trên đơn; chưa chọn thì hoàn). Khoản trừ giữ mã, khách, số tiền, nguồn, ngày tạo, đã dùng, còn lại, trạng thái `Open` / `Used` / `Refunded` (§5.6). Kế toán dùng bằng **phiếu thu loại "đối trừ"** cho **một đợt của đơn khác của cùng khách**: số tiền ≤ còn lại của khoản trừ và ≤ còn phải thu của đợt; không có tiền ngân hàng, không mã tham chiếu sao kê; **không tự đối trừ** (đợt thuộc đơn nguồn bị từ chối) (§4.2 bước 6c). Huỷ phiếu đối trừ → khoản trừ được khôi phục (§4.4 bước 13a). Khách đổi ý → **phần còn lại** chuyển thành **phải hoàn** của đơn nguồn, khoản trừ `Refunded` (§4.5 bước 16b). Khoản trừ chỉ sinh từ số tiền phải trả khách do hệ thống tính — tiền thừa chưa ghi vẫn theo BR-06. ⚠️ Giả định: khoản trừ không tự giảm dư nợ / hạn mức, báo cáo công nợ có cột "khoản trừ còn lại" (TT-12); không hết hạn, dùng cho mọi đơn của cùng khách — cùng mã số thuế (TT-15); phiếu đối trừ không vào Sổ dòng tiền, không khớp giao dịch ngân hàng, có trong danh sách phiếu thu với loại "đối trừ" (TT-16).
- **BR-37:** **Bớt làm giảm phải thu, không cần phụ lục** *(✅ Đã chốt 10/12/2026 — [open-questions §O](../../open-questions/README.md) TT-2; [14](../14-cart-and-order/README.md) BR-50, BR-51)*. Bớt — trên thẻ "Giao thiếu N thùng" ([17](../17-order-management/README.md) BR-41) hoặc hồ sơ khiếu nại `Resolved` với hướng bớt ([17](../17-order-management/README.md) BR-47) — **giảm phải thu** theo giá trị có thuế của số thùng bớt; hệ thống ghi **"giảm do bớt"** trên hợp đồng / đơn: nguồn (thẻ / hồ sơ), người thực hiện, số thùng × đơn giá có thuế; PDF hợp đồng không in lại. **Thứ tự giảm**: phần chưa thu của đợt **gắn đợt giao có thùng bị bớt** (giao có ngoại lệ: chính **đợt con "phần còn lại"** — BR-38) → phần chưa thu của các đợt khác **từ đợt cuối lên**. Phần đã thu của đợt **không đổi**; đợt chưa thu gì giảm về 0 → `Cancelled`. Còn dư (mọi đợt liên quan đã thu) → **số tiền phải trả khách** (BR-36). Bớt **không phí**. Huỷ bớt (TT-9) hoàn nguyên đúng các phần đã giảm (§4.6 bước 19b, 19c, 19d).
- **BR-38:** **Tách đợt `AFTER_DELIVERY` thành hai đợt con khi giao có ngoại lệ** *(✅ Đã chốt 10/12/2026 — [open-questions §O](../../open-questions/README.md) TT-10, TT-9; GT-13)*. Shipment của đợt giao *k* `Delivered with Exceptions` → mỗi đợt `AFTER_DELIVERY` gắn đợt *k* tách thành **đợt gốc** = số tiền đợt × (giá trị có thuế của thùng nhận / giá trị có thuế của thùng thuộc đợt giao *k*), đến hạn theo ngày giao (+ N ngày); và **đợt con "phần còn lại"** = phần còn lại, **chưa có hạn** — đến hạn khi shipment giao bù `Delivered` (kèm đợt sau hoặc giao bù riêng — *✅ 11/12/2026, GT-20*; cùng N ngày của đợt gốc), giảm / huỷ khi bớt (BR-37). Làm tròn tới đồng, **phần lẻ vào đợt con**. Tiền khách đã trả trước cho đợt gán vào **đợt gốc trước**. Đợt con là **đợt bình thường**: nhắc nợ, quá hạn, công nợ, dư nợ, hạn mức, treo khi quá hạn áp như mọi đợt (§4.1 bước 2a). Sửa tay **tăng** số thùng nhận sau khi hoá đơn đã phát hành (TT-9): phần thiếu đã bớt thì Sale **huỷ bớt** trước; shipment giao bù chưa giao thì huỷ; đợt con **đến hạn ngay** theo ngày giao gốc; nháp **hoá đơn điều chỉnh tăng** cho phần chênh ([21](../21-e-invoice/README.md) BR-19) (§4.6 bước 19d).
- **BR-39:** **Thông tin hoàn của đơn; bỏ trạng thái đơn `Refunded` / `Partially Refunded`** *(✅ Đã chốt 10/12/2026 — [open-questions §O](../../open-questions/README.md) TT-8; thay giả định KN-18)*. Hoàn tiền **không** đổi trạng thái đơn (dữ liệu cũ ở `Refunded` / `Partially Refunded` giữ nguyên); trạng thái đơn chỉ nói về hàng. Phần thanh toán của đơn hiện **phải hoàn**, **đã hoàn**, **đã chuyển thành khoản trừ**, **còn phải hoàn** (§5.2) cho Kế toán, Sale và khách. Đơn `Returned` (GT-34) → `Closed` khi không còn tiền phải hoàn ([17](../17-order-management/README.md) BR-20).  **✅ Đã chốt 11/12/2026:** đơn chỉ tự `Completed` / `Closed` khi **còn phải hoàn = 0** (TT-14).

### Edge case

| Tình huống | Hướng xử lý |
|------------|-------------|
| Khách chuyển thiếu so với đợt | Lập phiếu thu đúng số đã nhận (giao dịch từ ngân hàng đúng nội dung thì hệ thống tự lập); đợt `Partially Paid`; Sale nhắc khách chuyển nốt qua chat |
| Khách chuyển một lần để trả nhiều đợt | Một phiếu thu nhiều dòng, mỗi đợt một số tiền (BR-05) |
| Khách chuyển thừa | Giao dịch từ ngân hàng không tự ghi, vào hàng chờ (lý do chuyển thừa). Kế toán chỉ gán đúng số còn phải thu của các đợt; phần thừa hoàn hoặc trừ đơn sau theo thoả thuận, **ngoài hệ thống** (BR-06) |
| Khách trả sớm đợt chưa đến hạn | Lập phiếu thu cho đợt `Not Due` → `Partially Paid` / `Paid`; tới mốc đợt giữ trạng thái đó |
| Nội dung chuyển khoản sai / thiếu mã hợp đồng | Giao dịch vào hàng chờ. Kế toán xác nhận với khách trước, rồi gán giao dịch cho đúng đợt; trong lúc chưa xác định, khoản tiền chưa ghi vào hệ thống (BR-06) |
| Ghi trùng một dòng sao kê | Từ chối (BR-03) |
| Ghi nhầm khách / đợt / số tiền | Huỷ phiếu thu (§4.4), rồi lập phiếu đúng |
| Tiền về sau khi đơn đã huỷ | Giao dịch vào hàng chờ; không ghi được cho đợt `Cancelled`. Kế toán bỏ qua có lý do, xử lý ngoài hệ thống (hoàn hoặc dùng cho đơn sau — BR-06) |
| Một lần chuyển cho nhiều đợt | Giao dịch vào hàng chờ; Kế toán gán một phiếu thu nhiều dòng (BR-05) |
| SePay gửi một giao dịch nhiều lần, hoặc webhook bị lỡ | Mỗi giao dịch chỉ lưu một lần (theo mã của SePay và mã giao dịch ngân hàng); giao dịch bị lỡ được lấy lại khi hệ thống hỏi SePay mỗi đêm |
| Kế toán đã lập tay phiếu thu trước khi giao dịch về | Giao dịch không tự ghi được (trùng mã tham chiếu, BR-03), vào hàng chờ; Kế toán bỏ qua với lý do "đã lập phiếu" |
| Hoàn tiền cho khách bị lỗi (sai tài khoản) | Chưa ghi nhận đã hoàn; Kế toán hoàn lại rồi mới ghi nhận (§4.5) |
| Khách đang quá hạn, Sale gửi hợp đồng mới có đợt trả sau | Hợp đồng không gửi, chờ Kế toán duyệt (§4.3 bước 9, BR-11) |
| Kế toán từ chối hợp đồng chờ duyệt trước khi gửi | Hợp đồng về nháp, **không huỷ**; Sale sửa lịch thanh toán (thu trước nhiều hơn, bớt đợt `AFTER_DELIVERY`) rồi gửi lại — đạt thì gửi khách, không đạt thì chờ duyệt lần nữa |
| Sale cần sửa hợp đồng đang chờ duyệt | Không sửa được; Sale **rút lại** rồi sửa và gửi lại |
| Hợp đồng chờ duyệt quá 24 giờ | Kế toán được nhắc lại trong ứng dụng (mỗi lượt một lần) |
| Đã duyệt trước khi gửi, tới lúc ký khách quá hạn thêm hoặc nợ thêm hợp đồng khác | Xấu hơn lúc duyệt → đơn `On Hold` lý do tín dụng khi ký; kế toán duyệt hoặc từ chối (§4.3 bước 10) |
| Đã duyệt trước khi gửi, tới lúc ký tình hình như cũ hoặc tốt hơn | Không treo; kết quả kiểm ghi kèm lượt duyệt trước khi gửi |
| Đơn treo tín dụng lúc ký bị kế toán từ chối | Hợp đồng chấm dứt theo điều kiện tín dụng (giữ `Signed`, thanh lý `Liquidated` khi tiền đã xử lý xong), huỷ đơn `CREDIT_REJECTED`, hoàn toàn bộ tiền đã thu (§4.3 bước 10) |
| Đơn đã `Packed` (đã kiểm đủ thùng & dán nhãn giao hàng) nhưng đợt `BEFORE_DELIVERY` chưa trả | Chặn bàn giao; hàng chờ tại kho (khu xuất hàng `DISPATCH`); Sale nhắc khách |
| Khách huỷ đơn trước khi gửi Đơn sản xuất | Hoàn toàn bộ tiền đã thu, không phí ([17](../17-order-management/README.md) BR-11) |
| Khách huỷ đơn khi đơn vị sản xuất đã làm hàng theo mẫu (Đơn sản xuất đã `In Production`) | Nhân viên huỷ có phí: tiền đã thu trả phí trước, phần thừa thành số tiền phải hoàn, phần thiếu thành khoản phí huỷ |
| Hợp đồng có dòng phí khuôn / bản in | Dòng phí nằm trong tổng giá trị hợp đồng; các đợt chia theo % tổng đó, thu như hàng hoá (BR-17) |
| Hợp đồng có dòng phí vận chuyển | Dòng phí (kèm thuế) nằm trong tổng có thuế; các đợt chia theo % tổng đó, thu như hàng hoá (BR-18) |
| Khách hỏi hoá đơn VAT của khoản vừa chuyển | Hoá đơn lập theo **lần giao thành công**, không theo đợt tiền ([21](../21-e-invoice/README.md)); đợt `ON_SIGNING` thu trước khi giao chưa có hoá đơn. Khách xem / tải hoá đơn đã phát hành trên trang đơn (BR-19) |
| Số vòng in mẫu vượt số lần miễn phí | Sale nhận cảnh báo ở [17](../17-order-management/README.md); không sinh khoản thu trong 15; phí phát sinh làm phụ lục ngoài hệ thống (BR-17) |
| Hàng lỗi sản xuất phát hiện sau giao *(✅ 10/12/2026 — KN-1, KN-7)* | Trong thời hạn khiếu nại, khách mở **hồ sơ khiếu nại** ([17](../17-order-management/README.md) §4.10, BR-44 … BR-47); đơn không đổi trạng thái, đợt thanh toán không đổi trong lúc xử lý. **In bù / giao bù**: không đổi tiền — hoá đơn điều chỉnh giảm + hoá đơn mới cho shipment giao bù, tiền đối trừ = 0 (TT-4). **Bớt** *(✅ 10/12/2026 — TT-2, TT-3)*: giảm phải thu theo BR-37 (§4.6 bước 19c), hoá đơn điều chỉnh giảm mỗi hồ sơ một nháp ([21](../21-e-invoice/README.md) BR-18); phần dư thành số tiền phải trả khách — khách chọn hoàn hoặc khoản trừ (BR-36) |
| Khách chỉ còn nợ đợt `ON_SIGNING` đã quá hạn | Không là công nợ phải thu, nhưng có dòng trên báo cáo công nợ ở cột **đợt thanh toán khi ký quá hạn** và nằm trong bộ lọc "chỉ khách có quá hạn" (BR-20) |
| Khách gửi đề nghị cấp hạn mức khi đang có một đề nghị chưa quyết | Từ chối: mỗi khách chỉ một đề nghị đang mở; rút đề nghị cũ hoặc chờ quyết (BR-21) |
| Kế toán muốn duyệt hạn mức cao hơn mức khách xin | Không được: chỉ bằng hoặc thấp hơn; khách gửi đề nghị mới với mức cao hơn (BR-21) |
| Hai Kế toán cùng duyệt một đề nghị, hoặc hạn mức của khách vừa được sửa tay sau khi Kế toán mở đề nghị | Thao tác sau bị từ chối vì dữ liệu đã đổi; Kế toán mở lại đề nghị, xem số liệu mới rồi quyết |
| Khách được chuyển cho Sale khác khi có đợt sắp quá hạn, đơn đang treo vì thanh toán, hoặc đề nghị cấp hạn mức chờ ý kiến | Thông báo từ đó tới người phụ trách mới (BR-22) *(✅ 2026-11-28)* |
| Người phụ trách đã nghỉ, chưa ai được giao, đợt của khách quá hạn | Thông báo tới các Sales Manager kèm nhãn "cần phân công" (BR-22) |
| Đợt trả sau gắn đợt giao 2: đợt giao 2 đã giao xong nhưng khách chưa trả *(✅ 2026-11-29)* | Kế toán thấy "Đợt giao 2: đã giao ngày …" trên đợt thanh toán và tìm được nó bằng bộ lọc "đã giao, chưa thu" (§4.8) |
| Đợt giao 2 sẵn hàng nhưng đợt `BEFORE_DELIVERY` gắn đợt đó chưa thu | Tab giao hàng của Sale ghi "đang chặn bàn giao" kèm đợt thanh toán và số còn thiếu; khách thấy "trả trước khi nhận đợt này: chưa trả đủ" (§4.8, BR-08) |
| Khách đổi địa chỉ sau khi ký, phụ lục có phụ phí vận chuyển | Khoản phụ phí (phụ phí + thuế GTGT) thu riêng bằng phiếu thu; hợp đồng và các đợt giữ nguyên; phụ phí lên hoá đơn gốc đầu tiên của đơn như dòng phí vận chuyển (§4.9, BR-24) |
| Đơn có khoản phụ phí vận chuyển chưa trả bị huỷ *(⚠️ 2026-11-29)* | Phần chưa trả của khoản phụ phí → `Cancelled`, không còn phải thu; phần đã trả vào tiền đã thu, trả phí huỷ trước, thừa thì hoàn; không có hoá đơn (§4.9 bước 28) |
| Tài xế ghi giao thất bại, ca giao thất bại chờ Sale *(✅ 2026-12-01; cập nhật 10/12/2026 — GT-9)* | Không đổi gì về tiền: đơn không bị treo, đợt chưa trả vẫn là nợ và vào dư nợ; phiếu nhập Hàng hoàn (nếu xe chở về) không sinh số tiền phải hoàn (BR-26) |
| Khách vắng, Sale ghi lỗi do khách, quyết giao lại riêng với phí 3.000.000 đ *(cập nhật 10/12/2026 — GT-5, TT-5)* | Ngay khi Sale ghi quyết định: mở khoản phí giao lại = 3.000.000 đ + thuế GTGT (thuế suất ngày quyết định), `Due`, hạn trả + 3 ngày, vào dư nợ; không chờ giao lại; hợp đồng và các đợt giữ nguyên; phí dịch vụ — một dòng phí đúng một lần trên hoá đơn theo [21](../21-e-invoice/README.md) BR-16 (§4.10, BR-35) |
| Giao thất bại do xe hỏng hoặc tài xế tới trễ giờ đã hẹn với khách — hẹn ngoài hệ thống (lỗi do bên bán) *(✅ 10/12/2026 — GT-1; lời văn 11/12/2026)* | Phí phải bằng 0; không mở khoản nào (BR-35) |
| Chuyến giao lại thất bại lần nữa *(✅ 10/12/2026 — GT-4, GT-5; sửa theo GT-30)* | Khoản phí của quyết định trước giữ nguyên; **quay lại chính ca đó** ([17](../17-order-management/README.md) §4.15) — Sale ghi quyết định mới với nhóm lỗi của lần này, phí giao lại mới (nếu có) là **khoản phí mới**, thêm một dòng phí trên hoá đơn; hạn trả lời vẫn tính từ ngày giao thất bại lần đầu (§4.10 bước 30) |
| Hàng giao lại đi kèm chuyến của đợt sau, không tốn thêm *(✅ 2026-12-01)* | Sale vẫn phải nhập phí — nhập 0; không mở khoản nào, không có dòng phí trên hoá đơn (BR-25) |
| Hợp đồng ký trước điều khoản giao thất bại *(✅ 2026-12-01)* | Phí phải bằng 0; muốn thu thì lập phụ lục ký ngoài hệ thống, không ghi trong module này (§4.10 bước 29) |
| Khách huỷ ngay khi giao thất bại, hàng còn trên xe *(✅ 2026-12-01; cập nhật 10/12/2026)* | Sale chấm dứt (căn cứ thoả thuận), tiền theo §4.6 bước 19a; khi hàng về, phiếu nhập Hàng hoàn không sinh khoản nào |
| Khách muốn huỷ sau giao thất bại *(✅ 2026-12-01)* | Sale chấm dứt: phần chưa giao đóng, phí huỷ theo điều khoản huỷ trừ vào tiền đã thu, thừa hoàn, thiếu thành khoản phí huỷ; đợt đã giao giữ nguyên (§4.6 bước 19a) |
| Khách im lặng sau giao thất bại *(✅ 2026-12-01; cập nhật 10/12/2026 — GT-4, GT-6, GT-9)* | Đơn không bị treo; đợt chưa trả và phí giao thất bại (nếu có) vẫn trong dư nợ; Sale được nhắc khi quá N ngày kể từ ngày giao thất bại; Sale chọn giữ hàng chờ khách nhận (đợt `AFTER_DELIVERY` gắn đợt giao đến hạn từ ngày quyết định — BR-34) hoặc chấm dứt; hệ thống không tự chấm dứt ([17](../17-order-management/README.md) BR-43) |
| Đợt giao 1 có 100 thùng cùng giá, giá trị có thuế 100.000.000 đ; khách nhận 90, 10 thùng bị từ chối vì ướt; đợt `AFTER_DELIVERY` gắn đợt giao 1 là 33.333.333 đ *(✅ 10/12/2026 — GT-13, TT-10)* | Tách hai đợt con: **đợt gốc** = 33.333.333 × 90 / 100 = 29.999.999,7 → **29.999.999 đ**, đến hạn theo ngày giao; **đợt con "phần còn lại"** = **3.333.334 đ** (phần lẻ vào đợt con), chưa có hạn — đến hạn khi shipment giao bù `Delivered`. Khách chọn bớt (hoặc quá hạn chọn): giá trị bớt 10.000.000 đ giảm đợt con về 0 → `Cancelled`, 6.666.666 đ còn lại giảm phần chưa thu của các đợt khác từ đợt cuối lên; hết đợt chưa thu thì thành số tiền phải trả khách (BR-34, BR-37, BR-38, §4.6 bước 19b) |
| Khách đã trả trước 31.000.000 đ cho đợt `AFTER_DELIVERY` ở ví dụ trên, rồi giao có ngoại lệ *(✅ 10/12/2026 — TT-10)* | Tiền gán vào **đợt gốc trước**: đợt gốc `Paid` (29.999.999 đ), đợt con `Partially Paid` (1.000.001 đ). Bớt 10 thùng (10.000.000 đ): đợt con giảm phần chưa thu 2.333.333 đ, về đúng số đã thu → `Paid`; 7.666.667 đ còn lại giảm phần chưa thu của các đợt khác từ đợt cuối lên, hết đợt chưa thu thì thành số tiền phải trả khách (BR-37, BR-38) |
| Khách đã trả đợt `BEFORE_DELIVERY` của đợt giao rồi chọn bớt *(✅ 10/12/2026 — TT-1, TT-2; thay giả định GT-21)* | Hệ thống ghi "giảm do bớt", giảm phần chưa thu: đợt gắn đợt giao có thùng bị bớt trước, rồi từ đợt cuối lên; không phí. Còn dư (các đợt đã thu) → số tiền phải trả khách: khách chọn hoàn hoặc giữ làm khoản trừ (§4.6 bước 19b, BR-36, BR-37) |
| Bớt khi **mọi đợt của đơn đã thu** *(✅ 10/12/2026 — TT-2)* | Không đợt nào đổi; toàn bộ giá trị bớt (có thuế) thành số tiền phải trả khách; khách chọn hoàn hoặc khoản trừ (chưa chọn → hoàn, ✅ TT-11) (BR-37) |
| Khách chưa trả lời chọn hoàn hay khoản trừ *(✅ 11/12/2026 — TT-11)* | Mặc định **hoàn**: phần đó là còn phải hoàn; khách báo Sale chọn khoản trừ sau thì Sale ghi cho phần còn phải hoàn chưa hoàn (§4.5 bước 15a) |
| Khoản trừ 10.000.000 đ, đợt của đơn khác còn phải thu 4.000.000 đ *(✅ 10/12/2026 — TT-1)* | Kế toán lập phiếu đối trừ 4.000.000 đ: đợt `Paid`; khoản trừ đã dùng 4.000.000 đ, còn lại 6.000.000 đ, vẫn `Open`; dùng tiếp cho đợt khác sau. Không có dòng nào trên Sổ dòng tiền (⚠️ TT-16) (§4.2 bước 6c) |
| Phiếu đối trừ vượt số còn lại của khoản trừ hoặc số còn phải thu của đợt; hoặc cho đợt của chính đơn nguồn *(✅ 10/12/2026 — TT-1)* | Từ chối (BR-36) |
| Khách đổi ý, muốn nhận tiền thay vì giữ khoản trừ còn 6.000.000 đ *(✅ 10/12/2026 — TT-1)* | Sale ghi (✅ TT-11): 6.000.000 đ thành còn phải hoàn của đơn nguồn, khoản trừ `Refunded` (4.000.000 đ đã dùng giữ nguyên); Kế toán chuyển khoản rồi ghi nhận đã hoàn (§4.5 bước 16b) |
| Huỷ phiếu thu đối trừ 4.000.000 đ (ghi nhầm đợt) *(✅ 10/12/2026 — TT-1)* | Phiếu `Voided`, đợt tính lại; khoản trừ được khôi phục 4.000.000 đ — `Used` / `Refunded` quay lại `Open` với số còn lại khôi phục; Kế toán lập phiếu đối trừ đúng (§4.4 bước 13a) |
| Khách có khoản trừ còn lại nhưng đang quá hạn / sát hạn mức *(✅ 11/12/2026 — TT-12)* | Khoản trừ **không** tự giảm dư nợ, quá hạn hay hạn mức; báo cáo công nợ hiện cột "khoản trừ còn lại"; Kế toán lập phiếu đối trừ cho đợt thì dư nợ mới giảm (§4.7) |
| Đợt con "phần còn lại" đã tách, rồi Quản lý kho sửa tay tăng số thùng nhận sau khi hoá đơn đã phát hành *(✅ 10/12/2026 — TT-9)* | Đã bớt thì Sale huỷ bớt trước (hoàn nguyên "giảm do bớt"); shipment giao bù chưa giao thì huỷ; đợt con đến hạn ngay theo ngày giao gốc; nháp hoá đơn điều chỉnh tăng cho phần chênh, Kế toán phát hành ([21](../21-e-invoice/README.md) BR-19) (§4.6 bước 19d) |
| Khiếu nại bớt 5 thùng đã có hoá đơn, đợt liên quan còn chưa thu *(✅ 10/12/2026 — TT-2, TT-3)* | Giảm phần chưa thu của đợt gắn đợt giao có thùng bị bớt (rồi từ đợt cuối lên); một nháp hoá đơn điều chỉnh giảm cho hồ sơ (số lượng âm = 5 × số cái / thùng, đơn giá và thuế suất của hoá đơn gốc); không sinh số tiền phải trả khách nếu đợt chưa thu đủ để giảm (§4.6 bước 19c) |
| Khiếu nại giải quyết bằng in bù *(✅ 10/12/2026 — TT-4; thay giả định KN-17 "in bù không đổi hoá đơn")* | Không đổi tiền: điều chỉnh giảm cho thùng lỗi khi hồ sơ `Resolved` + hoá đơn mới cho shipment giao bù khi `Delivered` (thuế suất ngày lập lệch thuế suất gốc thì gắn cờ — ⚠️ TT-13); tiền đối trừ = 0 — không số tiền phải trả khách, không khoản phải thu hay đợt thu ([21](../21-e-invoice/README.md) BR-18) |
| Khách gửi trả thùng khiếu nại, kho kiểm thấy không lỗi *(✅ 10/12/2026 — TT-7; thay giả định KN-14)* | Cước đã trả theo hình thức "người nhận trả cước" — kho trả khi nhận, ngoài hệ thống, bên bán chịu, **không thu lại**; không có khoản thu nào với khách trong module này ([14](../14-cart-and-order/README.md) BR-51, [16](../16-sales-chat/README.md) BR-25) |
| Thùng mất hoặc hư trên đường (`MISSING`, thùng bị từ chối vì ướt / rách / biến dạng) *(✅ 10/12/2026 — GT-2)* | Không tất toán ngay, không hoàn tiền ngay: thùng thiếu đi theo giao bù / bớt (BR-34); đơn đã tất toán theo luật cũ giữ nguyên |
| Sale giữ hàng chờ khách nhận cho đợt giao 2 *(✅ 10/12/2026 — GT-6, TT-6)* | Đợt `AFTER_DELIVERY` gắn đợt giao 2 đến hạn từ ngày Sale ghi quyết định (+ N ngày), không chờ khách nhận; thu bằng phiếu thu như thường — tiền là **tiền ứng trước**, chưa có hoá đơn tới khi shipment giao lại `Delivered`; không mở khoản phí giao thất bại lúc này (BR-34) |
| Đã giữ hàng chờ khách và khách đã trả đợt, rồi Sale chấm dứt *(✅ 10/12/2026 — TT-6)* | Hàng giữ thuộc phần bị đóng; tiền ứng trước vào tiền đã thu, trả phí huỷ trước, thừa → số tiền phải trả khách (hoàn / khoản trừ); không có hoá đơn cho hàng không giao (§4.6 bước 19a) |
| Đơn đã giao xong, mọi đợt `Paid`, còn phải hoàn 2.000.000 đ *(✅ 11/12/2026 — TT-14)* | Đơn không đổi trạng thái vì hoàn tiền (không còn `Refunded` / `Partially Refunded` — TT-8); đơn **chưa tự** `Completed` cho tới khi còn phải hoàn = 0 (đã hoàn hoặc khách chọn khoản trừ) (§5.2, BR-39) |
| Sales Manager muốn tạo đề nghị cấp hạn mức thay khách | Không được (BR-21); nhờ Sale phụ trách khách |
| Khách chuyển khoản, giao dịch vào hàng chờ vì chuyển thừa *(✅ 2026-12-05)* | Kế toán được báo; hệ thống nhận ra đợt thì khách thấy số tiền ở **tiền đang chờ đối chiếu** của đợt, số còn phải trả chưa giảm; giao dịch chỉ vào "Chuyển khoản của tôi" khi đã thành phiếu thu (§4.12, §4.13) |
| Đợt `BEFORE_DELIVERY` đến hạn sáng nay *(✅ 2026-12-05)* | Khách nhận "Có đợt thanh toán mới", không nhận "còn 3 ngày"; nhắc "hôm nay đến hạn" vào ngày đến hạn + 3; các nhắc trễ không làm đợt quá hạn (BR-28) |
| Máy chủ khởi động lại đúng sáng đợt trễ 1 ngày *(✅ 2026-12-05)* | Sáng hôm sau (tới ngày trễ thứ 3) nhắc được gửi bù, vẫn một lần (§4.12 bước 39) |
| Khách quen cần lấy hàng đợt 2 trước khi chuyển tiền đợt 2 *(✅ 2026-12-05)* | Sale ghi cho phép giao trước khi trả cho đợt giao 2 kèm lý do; bàn giao đợt 2 không bị chặn vì các đợt gắn đợt giao 2; đợt thanh toán vẫn chưa trả, vẫn được nhắc, vẫn tính công nợ và quá hạn (§4.14, BR-32) |
| Sale muốn cho cả đơn còn chờ tiền `ON_SIGNING` đi giao *(✅ 2026-12-05)* | Không được: cho phép giao trước khi trả không xác nhận đơn; đơn chỉ `Confirmed` khi đủ `ON_SIGNING` (BR-07, BR-32) |
| Sale ghi cho phép giao trước khi trả lần hai cho cùng đợt giao, hoặc rút sau khi đợt đã bàn giao *(✅ 2026-12-05)* | Từ chối (xung đột) (§4.14) |
| Sale ghi cho phép giao trước khi trả mà đơn còn đợt `BEFORE_DELIVERY` **không gắn đợt giao** chưa trả *(✅ 2026-12-05)* | Từ chối (xung đột): khoản đó chặn mọi shipment của đơn, lần cho phép chỉ mở các đợt gắn đợt giao (§4.14 bước 47) |
| Đã cho phép giao trước khi trả, rồi phiếu thu đợt `ON_SIGNING` bị huỷ *(✅ 2026-12-05)* | Đợt giao lại bị chặn vì tiền khi ký; lần cho phép vẫn còn hiệu lực nhưng không đủ để bàn giao (§4.14 bước 48) |
| Phiếu thu lập từ ngân hàng bị huỷ, giao dịch được gán sang đợt khác *(✅ 2026-12-05)* | Giao dịch về hàng chờ rồi nối với phiếu mới; phiếu cũ (`Voided`) không còn hiện giao dịch nguồn, tìm lại theo mã tham chiếu sao kê của phiếu; khách không còn thấy chuyển khoản đó cho tới khi có phiếu mới (BR-30) |
| Số quá hạn trên lượt duyệt công nợ khác báo cáo công nợ *(✅ 2026-12-05)* | Lượt duyệt là số liệu lúc gửi; so với cột "Quá hạn xét tín dụng" thì phải cùng ngày (§4.7, BR-31) |
| Kế toán cần công nợ đầu kỳ / cuối kỳ của tháng trước, hoặc biên bản đối chiếu công nợ | Không có trong hệ thống: báo cáo công nợ chỉ tính tại hôm nay (BR-20); đối chiếu theo kỳ làm ở phần mềm kế toán, từ dữ liệu phiếu thu đã xuất Excel (§4.7) |
| Giao dịch tiền ra không phải hoàn tiền (trả nhà cung cấp, thuê xe, phí ngân hàng) *(✅ 2026-12-05)* | Lưu vào Sổ dòng tiền ở trạng thái "chưa khớp"; Kế toán bỏ qua có lý do. Không vào hàng chờ gán đợt (§4.11 bước 35) |
| Chưa nhập số dư đầu ngày nào trước kỳ đang xem *(✅ 2026-12-05)* | Sổ ghi "chưa nhập số dư đầu kỳ", vẫn liệt kê giao dịch, không có số dư chạy; Kế toán nhập số dư đầu ngày theo sao kê (§4.11 bước 33) |

---

## 7. Liên kết với các module khác

| Module | Quan hệ |
|--------|---------|
| [14 · Quote, Order & Contract](../14-cart-and-order/README.md) | Hợp đồng `Signed` sinh các đợt (chia từ tổng có thuế, gồm cả dòng phí khuôn / bản in và phí vận chuyển; đợt có thể **gắn đợt giao** của lịch giao); đủ đợt `ON_SIGNING` → đơn `Confirmed`; mọi đợt `Paid` → hợp đồng `Completed`; kiểm tín dụng lúc gửi / ký; *(✅ 10/12/2026)* điều khoản giao thất bại — "phí giao lại" là phí dịch vụ có thuế GTGT (14 BR-37, TT-5); bớt giảm phải thu không cần phụ lục, ghi "giảm do bớt" trên hợp đồng / đơn, PDF không in lại (14 BR-50, BR-51; BR-37 — TT-2); khiếu nại: gửi trả "người nhận trả cước" (14 BR-51, TT-7) |
| [17 · Order Management](../17-order-management/README.md) | Treo / duyệt đơn tín dụng; Sale treo / gỡ treo lý do thanh toán (kể cả sau khi huỷ phiếu thu); mốc `Ready to Fulfill` / `Delivered` làm đợt đến hạn; phí huỷ và số tiền phải hoàn khi huỷ / đóng phần còn lại; *(✅ 10/12/2026 — TT-2 … TT-4, TT-7)* **hồ sơ khiếu nại** (17 §4.10, BR-47): bớt giảm phải thu theo BR-37, dư thì số tiền phải trả khách; in bù không đổi tiền; cước gửi trả ngoài hệ thống; *(✅ 10/12/2026 — TT-8)* ~~ghi nhận đã hoàn → đơn `Refunded` / `Partially Refunded`~~ — bỏ hai trạng thái này; thông tin hoàn ở §5.2 (BR-39); đơn chỉ tự `Completed` / `Closed` khi còn phải hoàn = 0 (17 BR-20, ✅ TT-14); *(✅ 2026-12-01; cập nhật 10/12/2026)* ca giao thất bại (17 §4.15, BR-42, BR-43): phí giao lại là phí dịch vụ có thuế đến hạn khi Sale quyết (§4.10, BR-35 — TT-5), giao lại thất bại lần nữa quay lại chính ca (GT-30), giữ hàng chờ khách làm đợt gắn đợt giao đến hạn, tiền ứng trước (BR-34 — TT-6), tất toán khi chấm dứt (§4.6 bước 19a); thẻ "Giao thiếu N thùng" (17 §4.16, BR-41): giao bù / bớt tách đợt `AFTER_DELIVERY` thành đợt gốc và đợt con (BR-38), bớt giảm theo BR-37, khách chọn hoàn / khoản trừ khi có tiền thừa (BR-36) |
| [09 · Shipping](../../warehouse/09-shipping/README.md) | Chặn bàn giao khi đợt `BEFORE_DELIVERY` chưa thu đủ (theo đợt giao gắn kèm, nếu có) — trừ đợt giao Sale **cho phép giao trước khi trả** (BR-32, *✅ 2026-12-05*); ngày giao thành công (của đơn hoặc của đợt giao gắn kèm; *✅ 10/12/2026:* tài xế ghi trên app — 09 BR-50) làm đợt `AFTER_DELIVERY` đến hạn; shipment `Delivered with Exceptions` tách đợt gắn đợt giao (BR-34) |
| [16 · Sales Chat](../16-sales-chat/README.md) | Sale gửi thông tin chuyển khoản theo đợt, nhắc công nợ; *(✅ 10/12/2026)* trên thẻ giao thiếu / khiếu nại khách chọn hoàn hay giữ khoản trừ khi có tiền thừa (BR-36, ✅ TT-11); thẻ khiếu nại ghi hình thức gửi trả "người nhận trả cước" (16 BR-25, TT-7) |
| [18 · Customer Information](../18-customer-information/README.md) | Hạn mức, kỳ hạn công nợ, lịch thanh toán mặc định (Sale đặt, Kế toán duyệt phần trả sau — 18 BR-27); vị thế tín dụng hiển thị cho khách; **đề nghị cấp hạn mức** được duyệt thì ghi hạn mức & kỳ hạn của khách (BR-21); **Sale phụ trách khách** — người nhận thông báo của module (BR-22); *(✅ 10/12/2026 — TT-1)* hồ sơ khách hiện **khoản trừ còn lại** (chỉ xem — §5.6, BR-36) |
| Kế toán / Ngân hàng (ngoài hệ thống) | **SePay** đọc tài khoản ngân hàng và gửi giao dịch tiền vào và *(✅ 2026-12-05)* tiền ra (webhook, mỗi đêm hỏi lại) — lên Sổ dòng tiền (§4.11); đối soát sao kê; hạch toán kế toán (kể cả khoản chưa xác định được đợt, tiền thừa) và đối chiếu công nợ theo kỳ; nhập phiếu thu từ file Excel xuất ở §4.7 (*10/12/2026:* có cột loại — phiếu đối trừ không có tiền ngân hàng, không lên Sổ dòng tiền, ⚠️ TT-16); chuyển khoản hoàn; *(10/12/2026 — TT-7)* cước khách gửi trả thùng khiếu nại (kho trả khi nhận) |
| [21 · E-invoice](../21-e-invoice/README.md) | Hoá đơn VAT điện tử phát hành theo lần giao qua nhà cung cấp hoá đơn điện tử; không ảnh hưởng đợt thanh toán, công nợ; phí huỷ không xuất hoá đơn GTGT (BR-19); phí giao thất bại / giao lại là phí dịch vụ có thuế, một dòng phí đúng một lần (21 BR-16; BR-35 — *✅ 10/12/2026, TT-5*); thùng bớt sau giao thiếu không cần hoá đơn điều chỉnh, "giữ hàng chờ khách" chưa lập hoá đơn tới khi giao lại `Delivered` (21 BR-17 — TT-6); *(✅ 10/12/2026 — TT-3, TT-4)* khiếu nại: bớt → hoá đơn điều chỉnh giảm do bên bán lập, mỗi hồ sơ một nháp; in bù → điều chỉnh giảm + hoá đơn mới cho shipment giao bù, tiền đối trừ = 0 (21 BR-18); *(TT-9)* sửa tay tăng số thùng nhận → hoá đơn điều chỉnh tăng (21 BR-19); phiếu thu đối trừ không đổi hoá đơn; 15 xem danh sách hoá đơn của đơn để tham chiếu |
