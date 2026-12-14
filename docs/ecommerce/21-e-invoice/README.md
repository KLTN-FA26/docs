# 21 — Hoá đơn điện tử (E-invoice)

> ✅ Đã chốt 2026-11-06: hệ thống **tự phát hành hoá đơn VAT điện tử** cho khách bằng cách **tích hợp API của nhà cung cấp hoá đơn điện tử** — thay quyết định ngày 2026-11-05 "hoá đơn điện tử xuất ở phần mềm hoá đơn ngoài hệ thống, hệ thống chỉ cung cấp số liệu" ([open-questions G6](../../open-questions/README.md)). Hoá đơn gom **theo lần giao thành công** (mỗi shipment `Delivered` một hoá đơn), không theo đợt thanh toán. **Kế toán bấm phát hành**; hệ thống không tự phát hành khi giao xong.
>
> **Nhà cung cấp dịch vụ hoá đơn điện tử** nằm **ngoài hệ thống**: ký số hoá đơn, nộp cơ quan thuế, cấp số hoá đơn. Hệ thống gọi API của nhà cung cấp và lưu kết quả.
>
> ✅ Chốt lại 2026-11-29 (thay ghi chú "backend chưa cấp quyền `einvoices` cho Sales Staff — hiện chỉ Sales Manager xem được" của 2026-11-14): **Nhân viên Sale xem hoá đơn của khách mình phụ trách, đang lo thay, hoặc khách chưa có người phụ trách** — danh sách, chi tiết, tải XML / PDF, gửi thẻ hoá đơn; không xem nhật ký gọi nhà cung cấp, không phát hành / điều chỉnh / thay thế (BR-13). **Kế toán chỉ đọc thông tin pháp lý** của khách: thiếu hay sai thì nhờ Sale bổ sung trên hồ sơ, rồi làm mới thông tin bên mua trên nháp ([18](../18-customer-information/README.md) BR-28). **Gửi lại email hoá đơn** có quyền riêng, Kế toán vẫn giữ (BR-14).
>
> ✅ Đã chốt 2026-12-01 (hàng hoàn không do lỗi bên vận chuyển — [open-questions D58](../../open-questions/README.md)): hàng hoàn không do lỗi bên vận chuyển được **giao lại trên chính đơn** bằng **shipment mới** (giao lại riêng, hoặc đi kèm chuyến của đợt sau); shipment hoàn về **không có hoá đơn** như cũ; shipment chở hàng hoàn `Delivered` thì có hoá đơn gốc riêng, mang thêm dòng **phí giao lại** (nếu > 0, có thuế GTGT) — BR-16. *(✅ 2026-12-01 theo backend)* Phí giao lại bị bỏ (chuyến thất lạc, hư hỏng, đơn đã chấm dứt, nguyên nhân không phải của khách, hoặc lần giao bị sửa thành thất bại không do khách) thì không lên hoá đơn; chuyến chở hàng hoàn lại hoàn về thì phí lên **hoá đơn hàng kế tiếp** của đơn, không còn lần giao nào thì **hoá đơn phần phí còn lại** — đúng một lần, thuế suất ngày lập hoá đơn. Chấm dứt thì phần chưa giao không có hoá đơn, phí huỷ không xuất hoá đơn (BR-12). *Trạng thái triển khai: backend đã làm (PR #540, #541 của repo backend, đã merge vào develop ngày 01/12/2026).* *(Cập nhật 10/12/2026 — xem mốc ngay dưới.)*
>
> ✅ **Đã chốt 10/12/2026 (chủ dự án — đội xe riêng & giao thất bại, đợt 1b và 2 làm lại giao / giao lại / trả hàng; [open-questions §M](../../open-questions/README.md) XR-0 … XR-6, GT-1 … GT-14):**
> - **Ngày lập hoá đơn** = ngày giao **tài xế của công ty ghi trên app** tại điểm giao ([09](../../warehouse/09-shipping/README.md) BR-50 — XR-3), thay "Quản lý kho ghi theo bên vận chuyển báo lại".
> - ~~**Giao lại tại chỗ** (xe chờ, giao lại trên cùng shipment — GT-3): hoá đơn tạo khi lần giao đó thành công, ngày lập = ngày tài xế ghi cho lần giao đó (BR-17).~~ *(bỏ 11/12/2026 — không còn giao lại tại chỗ: mỗi shipment ghi kết quả một lần trên chuyến; hàng giao thất bại giao lại bằng shipment mới, có hoá đơn gốc riêng — BR-01)*
> - Hoá đơn của lần giao có ngoại lệ chỉ gồm thùng khách đã nhận (BR-01); **bớt** không cần hoá đơn điều chỉnh vì thùng bị từ chối / thiếu chưa từng lên hoá đơn; **giao bù** có hoá đơn của shipment giao bù (BR-17).
> - **Phí giao thất bại / giao lại** đến hạn khi Sale ghi quyết định ([15](../15-payment/README.md) BR-35); *(✅ đợt 4 — TT-5, TT-6, xem mốc cuối)* khoản phí là **phí dịch vụ có thuế GTGT**, một dòng phí đúng một lần (BR-16); hàng **giữ chờ khách nhận** chỉ có hoá đơn khi shipment giao lại `Delivered` (BR-17).
> - Căn cứ pháp lý về hoá đơn: **NĐ 254/2026/NĐ-CP, TT 91/2026/TT-BTC** (hiệu lực 01/7/2026), thay NĐ 123/2020/NĐ-CP và NĐ 70/2025/NĐ-CP.
>
> ✅ **Đã chốt 10/12/2026 (chủ dự án — khiếu nại sau nhận & trả hàng, đợt 3 làm lại giao / giao lại / trả hàng; [open-questions §N](../../open-questions/README.md) KN-1 … KN-11):** "trả hàng được duyệt hoàn tiền" được thay bằng **hồ sơ khiếu nại** ([17](../17-order-management/README.md) §4.10, BR-47). Hồ sơ `Resolved` với hướng **bớt** trên thùng **đã có hoá đơn** → hệ thống tạo sẵn **nháp hoá đơn điều chỉnh giảm** do **bên bán lập** (NĐ 254/2026/NĐ-CP, TT 91/2026/TT-BTC) trên hoá đơn của shipment chứa các thùng đó, theo **nguyên thùng** (§4.4, BR-17). ~~Hướng **in bù / giao bù** là **hàng thay thế miễn phí**: không đổi hoá đơn gốc, thùng giao bù không lên hoá đơn mới.~~ *(Thay ở đợt 4 — TT-3, TT-4, xem mốc ngay dưới.)*
>
> ✅ **Đã chốt 10/12/2026 (chủ dự án — tiền & hoá đơn, đợt 4 làm lại giao / giao lại / trả hàng; [open-questions §O](../../open-questions/README.md) TT-1 … TT-10):**
> - **Khiếu nại — bớt** (TT-3): hồ sơ `Resolved` với hướng bớt → **mỗi hồ sơ một nháp hoá đơn điều chỉnh giảm** do bên bán lập trên hoá đơn của shipment chứa các thùng; số lượng âm = số thùng × số cái / thùng; đơn giá và thuế suất của hoá đơn gốc; Kế toán phát hành (BR-18). Không dùng hoá đơn trả hàng của người mua. Tiền: bớt làm giảm phải thu, còn dư thì khách chọn **hoàn** hoặc **khoản trừ** ([15](../15-payment/README.md) BR-36, BR-37).
> - **Khiếu nại — in bù / giao bù** (TT-4, thay giả định KN-17 "in bù không đổi hoá đơn"): **điều chỉnh giảm** cho thùng lỗi khi hồ sơ `Resolved` (như bớt) **+ hoá đơn gốc mới** cho shipment giao bù khi `Delivered` — cùng đơn giá, thuế suất ngày lập, lệch thuế suất gốc thì gắn cờ như D34 (⚠️ TT-13). **Tiền đối trừ = 0**: điều chỉnh giảm này không sinh số phải trả khách, hoá đơn giao bù không sinh khoản phải thu / đợt thu (BR-18).
> - **Phí giao thất bại / giao lại** (TT-5): **phí dịch vụ** do lỗi bên mua, có thuế GTGT, **một dòng phí đúng một lần** trên hoá đơn — giữ BR-16. Phí huỷ không đổi (BR-12).
> - **Giữ hàng chờ khách nhận** (TT-6): đợt thanh toán đến hạn và thu như thường (tiền ứng trước của đợt); **chưa lập hoá đơn** tới khi shipment giao lại `Delivered` (BR-17).
> - **Sửa tay tăng số thùng nhận** sau khi hoá đơn đã phát hành (TT-9, giải quyết GN-9) → nháp **hoá đơn điều chỉnh tăng** cho phần chênh, Kế toán phát hành (BR-19). *(14/12/2026 — GT-43: chỉ khi sửa trước khi Sale ghi hướng của thẻ "Giao thiếu N thùng"; thùng đã bớt / đã giao bù không trả lại được — không còn huỷ bớt.)*
> - **Phiếu thu loại "đối trừ"** dùng khoản trừ của khách (TT-1) **không đổi hoá đơn** nào (BR-11).

## 1. Mục đích (Purpose)

Phát hành **hoá đơn giá trị gia tăng điện tử (VAT e-invoice)** cho khách sỉ khi hàng đã giao, qua API của nhà cung cấp hoá đơn điện tử, và giao hoá đơn cho khách. Cụ thể:

- **tạo hoá đơn nháp** cho mỗi lần giao thành công (shipment `Delivered`, hoặc *(✅ 10/12/2026)* `Delivered with Exceptions` cho các thùng khách đã nhận — [09](../../warehouse/09-shipping/README.md)), gồm các thùng của lần giao đó theo dòng đơn, kèm thuế suất và tiền thuế;
- để **Kế toán** kiểm tra và **phát hành** qua nhà cung cấp hoá đơn điện tử; theo dõi kết quả phát hành (nhà cung cấp xử lý bất đồng bộ);
- lập **hoá đơn điều chỉnh** hoặc **hoá đơn thay thế** khi **khiếu nại được giải quyết bằng bớt** trên thùng đã có hoá đơn (*✅ 10/12/2026 — thay "trả hàng"*) *(✅ 10/12/2026 — TT-4)* khi khiếu nại được giải quyết bằng in bù (điều chỉnh giảm cho thùng lỗi, hoá đơn mới cho shipment giao bù), khi kết quả giao bị sửa tay tăng số thùng nhận (*TT-9* — điều chỉnh tăng), hoặc có sai sót — hoá đơn đã phát hành **không sửa, không xoá**;
- lưu **file XML** (bản có giá trị pháp lý) và **file PDF** (bản để xem, in), cho khách xem / tải trên cổng.

Hoá đơn **không quyết định thanh toán**: các đợt thanh toán, công nợ và các cổng chặn theo tiền vẫn ở [15](../15-payment/README.md). Thời điểm lập hoá đơn bán hàng hoá là lúc chuyển giao hàng, không phụ thuộc đã thu tiền hay chưa — nên số và ngày hoá đơn không trùng với các đợt tiền.

---

## 2. Actor liên quan

| Actor | Vai trò |
|-------|---------|
| **Kế toán (Accountant)** | Xem hoá đơn nháp, **phát hành** (hoặc phát hành lại khi lỗi), **tra lại** kết quả khi nhà cung cấp chưa xác nhận được; lập **hoá đơn điều chỉnh / thay thế**; xem lịch sử gửi email của nhà cung cấp và lượt phát hành còn lại |
| **Quản trị hệ thống (System Admin)** | Cấu hình **kết nối nhà cung cấp hoá đơn điện tử**: môi trường (thử nghiệm / production), thông tin xác thực (client id, client secret — không hiển thị lại sau khi lưu), tài khoản nhà cung cấp, **mẫu số** và **ký hiệu hoá đơn**, ngưỡng cảnh báo lượt phát hành |
| **Nhân viên Sale (Sales Staff)** | Xem hoá đơn của **khách mình phụ trách, đang lo thay, hoặc khách chưa có người phụ trách** — danh sách, chi tiết, file XML / PDF (BR-13) *(✅ Chốt lại 2026-11-29 — thay ghi chú "backend chưa cấp quyền `einvoices` cho Sales Staff — hiện chỉ **Sales Manager** xem được" của 2026-11-14)*; không xem nhật ký gọi nhà cung cấp; gửi **thẻ hoá đơn** cho khách qua [chat](../16-sales-chat/README.md); bổ sung mã số thuế / email nhận hoá đơn của khách khi hoá đơn bị chặn vì thiếu ([18](../18-customer-information/README.md)) |
| **Khách hàng sỉ** | Xem và tải **XML / PDF** các hoá đơn đã phát hành trên trang đơn ở cổng ([17](../17-order-management/README.md) §5.2); nhận thông báo hoá đơn đã phát hành; nhận thẻ hoá đơn trong chat |
| **Hệ thống** | Tạo hoá đơn nháp khi shipment `Delivered`; huỷ nháp khi kết quả giao bị sửa trước khi phát hành; gọi nhà cung cấp khi Kế toán phát hành; **hỏi lại kết quả** theo mã theo dõi; lưu số hoá đơn, ký hiệu, file XML / PDF; kiểm lượt phát hành còn lại; nhắc Kế toán nháp tồn đọng |
| **Nhà cung cấp hoá đơn điện tử (ngoài hệ thống)** | Nhận dữ liệu hoá đơn, **ký số**, nộp cơ quan thuế, cấp số hoá đơn, trả kết quả và file; tự thử lại khi lỗi hạ tầng. Không gửi kết quả về qua webhook — hệ thống phải tự hỏi lại |

---

## 3. Input / Output

### Input

| Trường | Mô tả | Bắt buộc |
|--------|-------|----------|
| **Shipment `Delivered`** | Từ [09](../../warehouse/09-shipping/README.md): mã shipment (thuộc đúng một đơn — [08](../../warehouse/08-packing/README.md) BR-03), các thùng LPN đã giao theo dòng đơn, **ngày giao thành công** (*✅ 10/12/2026 — XR-3:* ngày giao **tài xế ghi trên app** tại điểm giao, Quản lý kho sửa khi sai — [09](../../warehouse/09-shipping/README.md) BR-50; trước đó Quản lý kho ghi — Quyết định 02/12/2026) | Có |
| **Dòng đơn & dòng phí** | Từ [14](../14-cart-and-order/README.md): SKU, tên hàng, số cái / thùng, **đơn giá / cái**, **thuế suất VAT** đã chốt của dòng (thuế suất của hợp đồng — dùng để đối chiếu); dòng phí khuôn / bản in, dòng phí vận chuyển (nếu có) kèm thuế suất; *(✅ 2026-11-29)* **phụ phí vận chuyển** của các phụ lục đổi địa chỉ giao ([17](../17-order-management/README.md) BR-34): số tiền chưa thuế và thuế suất ghi trên phụ lục; *(✅ 2026-12-01; cập nhật 10/12/2026)* **phí giao thất bại / giao lại** của ca giao thất bại ([17](../17-order-management/README.md) BR-43): số tiền chưa thuế Sale nhập, đến hạn khi Sale ghi quyết định ([15](../15-payment/README.md) BR-35); *(✅ 10/12/2026 — TT-5)* là phí dịch vụ có thuế GTGT, một dòng phí đúng một lần (BR-16) | Có |
| **Thông tin bên mua** | Từ hồ sơ khách ([18](../18-customer-information/README.md)), chụp lại lúc tạo nháp: tên công ty, **mã số thuế**, địa chỉ trên hoá đơn, **email nhận hoá đơn** | Có (mã số thuế, email: bắt buộc trước khi phát hành — BR-06) |
| **Cấu hình kết nối nhà cung cấp hoá đơn điện tử** | Môi trường, thông tin xác thực, tài khoản nhà cung cấp, mẫu số, ký hiệu hoá đơn | Có (cấu hình) |
| Yêu cầu điều chỉnh / thay thế | Hoá đơn gốc, loại (điều chỉnh tăng / giảm / thông tin, thay thế), các dòng và số tiền chênh lệch (điều chỉnh) hoặc toàn bộ nội dung mới (thay thế), lý do. *(✅ 10/12/2026)* Hệ thống tự tạo nháp khi: hồ sơ khiếu nại `Resolved` — bớt hoặc in bù ([17](../17-order-management/README.md) BR-47; BR-18); kết quả giao bị sửa tay tăng số thùng nhận (BR-19) | Khi điều chỉnh / thay thế |
| **Kết quả từ nhà cung cấp** | **Mã theo dõi**; kết quả đang xử lý / thành công / thất bại kèm thông điệp; khi thành công: số hoá đơn, ký hiệu, ngày lập, file XML / PDF | Có (khi phát hành) |

### Output

| Kết quả | Dùng bởi |
|---------|----------|
| **Hoá đơn** (mã hoá đơn nội bộ, loại, trạng thái, shipment & đơn tham chiếu, bên mua, các dòng, thuế suất, tiền thuế, tổng chưa thuế, tổng tiền thuế, tổng có thuế, ngày lập; khi đã phát hành: số hoá đơn, ký hiệu, mẫu số, file XML / PDF) | Kế toán, Quản lý kinh doanh (mọi khách); Sale (khách mình phụ trách / đang lo thay / chưa có người phụ trách — BR-13); khách |
| **Danh sách hoá đơn của đơn** (gốc, điều chỉnh, thay thế) | Trang đơn ở cổng khách ([17](../17-order-management/README.md)), [15](../15-payment/README.md) (tham chiếu khi xem công nợ) |
| **Thẻ hoá đơn** (số, ký hiệu, ngày, tổng có thuế, link tải XML / PDF) | [16 Sales Chat](../16-sales-chat/README.md) |
| **Thông báo**: hoá đơn nháp chờ phát hành, phát hành lỗi / chưa xác nhận, sắp hết lượt (cho Kế toán); hoá đơn đã phát hành (cho khách) | Hộp thông báo ([00 §6](../../00-system-overview/README.md)) |
| **Nhật ký gọi nhà cung cấp** (yêu cầu, mã theo dõi, kết quả, thời điểm) và **lịch sử gửi email** do nhà cung cấp trả về | Kế toán |

### Dữ liệu tối thiểu cần lưu

| Thực thể | Trường chính |
|----------|--------------|
| `EInvoice` | `id`, `code` (mã hoá đơn nội bộ — gửi nhà cung cấp làm mã tham chiếu), `type` (`ORIGINAL` / `ADJUSTMENT` / `REPLACEMENT`), `correction_basis?` (`ERROR` sai sót / `RETURN` trả hàng — từ 10/12/2026 là bớt sau khiếu nại / `TRADE_DISCOUNT` chiết khấu — tăng / giảm theo dấu số lượng), `adjusted` (cờ đã có điều chỉnh), `original_invoice_id?`, `order_id`, `shipment_id?`, `status`, `buyer_snapshot`, `issue_date`, `subtotal`, `tax_total`, `grand_total`, `reason?`, `tracking_code?`, `invoice_series?`, `template_code?`, `invoice_number?`, `xml_file?`, `pdf_file?`, `issued_by?`, `issued_at?` |
| `EInvoiceLine` | `einvoice_id`, `line_no`, `order_line_id?` / `fee_type?`, `item_name`, `unit`, `quantity` (số cái), `cartons?` (số thùng — ghi chú), `unit_price`, `amount`, `tax_rate`, `tax_amount` |
| `EInvoiceProviderCall` (nhật ký) | `einvoice_id`, `action` (`CREATE` / `CHECK` / `ADJUST` / `REPLACE` / `GET`), `requested_at`, `tracking_code?`, `result` (`PENDING` / `SUCCESS` / `FAILED` / `UNKNOWN`), `message?` |
| `EInvoiceConfig` | `environment`, `client_id`, `client_secret` (mã hoá), `provider_account_id`, `template_code`, `invoice_series`, `quota_warning_threshold` |

---

## 4. Luồng nghiệp vụ từng bước (Step-by-step)

### 4.1. Tạo hoá đơn nháp khi giao thành công

1. Shipment chuyển `Delivered` hoặc *(✅ 10/12/2026 — GN-3)* `Delivered with Exceptions` (tài xế ghi trên app — [09](../../warehouse/09-shipping/README.md) BR-50, *✅ 10/12/2026*) → hệ thống tạo **một hoá đơn gốc `Draft`** cho shipment đó, nếu shipment chưa có hoá đơn gốc còn hiệu lực (BR-01). Shipment `Delivery Failed` không có hoá đơn; hàng đó giao lại bằng **shipment mới**, có hoá đơn gốc riêng khi `Delivered` *(✅ 11/12/2026 — bỏ giao lại tại chỗ; thay "giao lại tại chỗ trên cùng shipment thì hoá đơn tạo khi lần giao đó thành công")*.
2. Hệ thống điền sẵn:
   - **bên mua**: chụp từ hồ sơ khách ([18](../18-customer-information/README.md)) — tên công ty, mã số thuế, địa chỉ trên hoá đơn, email nhận hoá đơn;
   - **dòng hàng**: gom các thùng của shipment theo dòng đơn — *(✅ 10/12/2026)* với `Delivered with Exceptions` **chỉ các thùng khách đã nhận** (`RECEIVED`), thùng bị từ chối / thiếu không lên hoá đơn ([09](../../warehouse/09-shipping/README.md) BR-46) — tên hàng (tên SKU), đơn vị tính **cái**, số lượng = số thùng × số cái / thùng, đơn giá / cái của dòng đơn và **thuế suất có hiệu lực tại ngày lập hoá đơn**; thuế suất này khác thuế suất đã chốt của dòng đơn ([14](../14-cart-and-order/README.md) BR-21) thì hoá đơn nháp gắn cờ `TAX_RATE_DIFFERS_FROM_CONTRACT` để Kế toán xem; tiền thuế = thành tiền dòng × thuế suất, làm tròn tới đồng; ghi chú số thùng;
   - **dòng phí** khuôn / bản in và phí vận chuyển của đơn (nếu có): đưa vào **hoá đơn gốc đầu tiên** của đơn;
   - *(✅ 2026-11-29)* **phụ phí vận chuyển** của phụ lục đổi địa chỉ giao (nếu có): một **dòng phí** "Phụ phí vận chuyển do đổi địa điểm giao hàng", thuế như dòng phí vận chuyển, cũng trên **hoá đơn gốc đầu tiên** của đơn (BR-15);
   - *(✅ 2026-12-01; ✅ 10/12/2026 — TT-5, thay "tạm giữ — GT-17")* **phí giao thất bại / giao lại** — **phí dịch vụ** do lỗi bên mua (nếu > 0, đã đến hạn — từ khi Sale ghi quyết định, [15](../15-payment/README.md) BR-35 —, chưa lên hoá đơn nào): khi shipment là **shipment giao lại** của một ca giao thất bại, thêm một **dòng phí** "Phí giao thất bại / giao lại" trên **chính hoá đơn của shipment đó**, có thuế GTGT; không thì lên hoá đơn của shipment giao thành công **kế tiếp** của đơn — mỗi khoản phí **đúng một lần** (BR-16);
   - *(✅ 10/12/2026 — TT-6)* hàng **giữ chờ khách nhận** chưa có hoá đơn: tiền khách trả cho đợt gắn đợt giao đó là tiền ứng trước; hoá đơn lập khi **shipment giao lại** `Delivered`, như mọi lần giao (BR-17);
   - *(✅ 10/12/2026 — TT-4)* **shipment giao bù của hồ sơ khiếu nại** (in bù / giao bù — riêng, hoặc đi kèm đợt sau) `Delivered` → hoá đơn gốc như mọi shipment, các thùng giao bù theo **đơn giá của dòng đơn**, thuế suất ngày lập; thuế suất này khác thuế suất trên hoá đơn gốc chứa thùng lỗi thì gắn cờ cho Kế toán như D34 (⚠️ Giả định TT-13 — Kế toán xử lý phần chênh ngoài luồng). Hoá đơn này **không sinh khoản phải thu / đợt thu** (BR-18);
   - *(✅ Chủ dự án chốt 2026-12-03 — [open-questions D129](../../open-questions/README.md))* **phụ phí theo thùng** của đơn (nếu có): mỗi dòng một **dòng phí** "Phụ phí · SKU · lý do", **thuế suất của dòng hàng** nó gắn vào ([14](../14-cart-and-order/README.md) BR-48). ⚠️ Đề xuất chờ chốt ([open-questions D136](../../open-questions/README.md)): mỗi hoá đơn giao hàng mang phụ phí của **đúng số thùng giao lần đó**; thùng không còn giao (đóng phần còn lại, hoàn rồi đóng, thất lạc) thì phụ phí của chúng ra khỏi giá trị đơn, không hoá đơn nào mang; hàng khách trả lại giữ phụ phí (hoá đơn điều chỉnh chỉ giảm hàng);
   - **ngày lập** = ngày giao thành công ghi trên kết quả giao — **tài xế ghi trên app** tại điểm giao (*✅ 10/12/2026 — XR-3*); Quản lý kho sửa hoặc nhập thay (⚠️ [open-questions GT-16](../../open-questions/README.md)) thì theo ngày giao đã ghi, không theo ngày bấm.

   > ✅ Đã chốt 2026-11-06, cập nhật 10/12/2026 (XR-3): thời điểm chuyển giao hàng — và là **ngày lập hoá đơn** (thời điểm lập hoá đơn bán hàng hoá theo NĐ 254/2026/NĐ-CP, TT 91/2026/TT-BTC) — là khi khách **ký biên bản giao nhận** tại địa chỉ giao ([14](../14-cart-and-order/README.md) BR-50): lấy ngày giao **tài xế ghi trên app** ([09](../../warehouse/09-shipping/README.md) BR-50). *(Trước 10/12/2026: ngày Quản lý kho ghi theo bên vận chuyển báo lại — Quyết định 02/12/2026.)* Xem [open-questions G8](../../open-questions/README.md).

   > ⚠️ Giả định: **dòng phí khuôn / bản in và dòng phí vận chuyển** nằm trên **hoá đơn gốc đầu tiên** của đơn, theo thuế suất có hiệu lực tại ngày lập hoá đơn; tổng các hoá đơn của đơn có thể lệch vài đồng so với tổng hợp đồng do làm tròn tiền thuế từng hoá đơn và không điều chỉnh phần lệch này. Xem [open-questions G9](../../open-questions/README.md).

   > ✅ Đã chốt 2026-11-25: báo giá, đơn, hợp đồng và các đợt thanh toán dùng thuế suất **chốt ngày lập báo giá**; hoá đơn dùng thuế suất **có hiệu lực tại ngày lập hoá đơn** (theo luật). Hai thuế suất khác nhau → hoá đơn nháp gắn cờ `TAX_RATE_DIFFERS_FROM_CONTRACT` cho Kế toán; hệ thống **không tính lại** các đợt thanh toán, Kế toán xử lý phần chênh lệch ngoài hệ thống. PDF hợp đồng ghi phần chênh lệch tiền thuế được thanh toán thêm hoặc hoàn lại theo hoá đơn ([14](../14-cart-and-order/README.md) §4.3 bước 13). Xem [open-questions D34](../../open-questions/README.md).
3. Hệ thống gửi thông báo **"hoá đơn nháp chờ phát hành"** cho Kế toán. Nháp chưa phát hành **sau 1 ngày** kể từ ngày lập → nhắc lại. Hoá đơn phát hành muộn vẫn mang **ngày lập = ngày giao thành công**, nên Kế toán cần phát hành sớm, tốt nhất trong ngày giao.

   > ⚠️ Giả định: mốc nhắc nháp tồn đọng là **1 ngày**; có thể cần nhắc ngay **trong ngày giao** để tránh lập hoá đơn lùi ngày, và cần xác nhận nhà cung cấp chấp nhận ngày lập trước ngày phát hành. Xem [open-questions G8](../../open-questions/README.md).

### 4.2. Phát hành qua nhà cung cấp hoá đơn điện tử

4. Kế toán mở nháp, kiểm tra, bấm **Phát hành**. Hệ thống kiểm trước khi gọi nhà cung cấp:
   - bên mua có **mã số thuế** và **email nhận hoá đơn** (BR-06) — thiếu thì chặn, báo Sale bổ sung ở [18](../18-customer-information/README.md), Kế toán **làm mới thông tin bên mua** trên nháp rồi phát hành — Kế toán chỉ đọc hồ sơ pháp lý, không tự sửa ([18](../18-customer-information/README.md) BR-28, *✅ 2026-11-29*);
   - còn **lượt phát hành** ở nhà cung cấp (BR-09);
   - cấu hình kết nối nhà cung cấp hoá đơn điện tử đầy đủ.
5. Hệ thống gửi hoá đơn sang nhà cung cấp (tạo và phát hành, không qua bước nháp ở nhà cung cấp), dùng **mã hoá đơn nội bộ** làm mã tham chiếu (BR-04) → nhận **mã theo dõi** → hoá đơn `Submitting`.
6. **Hỏi lại kết quả** theo mã theo dõi — dày lúc đầu (vài giây một lần), thưa dần; nhà cung cấp tự thử lại lỗi hạ tầng tối đa khoảng 2 giờ. Kết quả:

   | Nhà cung cấp trả | Hệ thống |
   |-----------|----------|
   | `Pending` | Giữ `Submitting`, hỏi lại tiếp |
   | `Success` | → `Issued`: lưu số hoá đơn, ký hiệu, mẫu số, ngày lập; tải và lưu **XML / PDF** |
   | Từ chối (thông điệp nêu lý do, ví dụ sai thông tin bên mua, sai ký hiệu) | → `Rejected`: báo Kế toán kèm thông điệp |
   | Nhà cung cấp báo **không nhận được giao dịch** và đã quá thời gian lưu mã giao dịch | Giữ `Submitting`, gắn cờ **"nhà cung cấp không biết giao dịch"**: **không tự gửi lại** (BR-05), báo Kế toán liên hệ nhà cung cấp *(✅ Cập nhật 2026-11-14 — đồng bộ code backend, WF-05)* |

7. **`Rejected`** → Kế toán **mở lại thành nháp** (`Draft`), sửa nguyên nhân (thông tin bên mua ở [18](../18-customer-information/README.md) rồi làm mới trên nháp; cấu hình ký hiệu…) → Kế toán **phát hành lại**. Trước khi gửi lại, hệ thống tra nhà cung cấp theo mã hoá đơn nội bộ: chưa có hoá đơn → gửi lại cùng mã; đã có → lấy kết quả đó, không gửi trùng (BR-04).
8. **Cờ "nhà cung cấp không biết giao dịch"** → Kế toán bấm **Tra lại** bất cứ lúc nào (hệ thống hỏi theo mã giao dịch → `Issued` / `Rejected` nếu nhà cung cấp đã có kết quả); chỉ khi nhà cung cấp **xác nhận không giữ hoá đơn** mới bấm **Gửi lại như giao dịch mới** — hệ thống hỏi lại nhà cung cấp trước, còn giữ thì từ chối (BR-04, BR-05).

### 4.3. Giao hoá đơn cho khách

9. Hoá đơn `Issued` → hệ thống:
   - hiển thị trên **trang đơn** ở cổng khách: số, ký hiệu, ngày lập, tổng có thuế, tải **XML** và **PDF** ([17](../17-order-management/README.md) §5.2);
   - gửi **thông báo "hoá đơn đã phát hành"** vào hộp thông báo của tài khoản khách;
   - cho Sale gửi **thẻ hoá đơn** vào hội thoại của đơn ([16](../16-sales-chat/README.md)) — Sale phụ trách / đang lo thay khách, hoặc bất kỳ Sale khi khách chưa có người phụ trách (BR-13, *✅ 2026-11-29*).
10. **Email hoá đơn** cho khách: email nhận hoá đơn được gửi kèm dữ liệu sang nhà cung cấp; Kế toán xem **lịch sử gửi email** (đã gửi / lỗi) do nhà cung cấp trả về.

    > ⚠️ Giả định: **Nhà cung cấp hoá đơn điện tử gửi email hoá đơn** tới email nhận hoá đơn của bên mua sau khi phát hành; hệ thống không tự gửi email. Tài liệu API của nhà cung cấp chưa nói rõ khi nào email được gửi. Xem [open-questions G11](../../open-questions/README.md).

### 4.4. Điều chỉnh & thay thế

11. Hoá đơn `Issued` **không sửa, không xoá** (BR-03). Khi có thay đổi, Kế toán lập chứng từ mới tham chiếu hoá đơn gốc, mỗi chứng từ đi cùng vòng đời §5 (nháp → phát hành → kết quả):

    | Tình huống | Chứng từ |
    |------------|----------|
    | ~~**Trả hàng được duyệt hoàn tiền**~~ → **Hồ sơ khiếu nại `Resolved` với hướng bớt**, thùng bớt đã có hoá đơn ([17](../17-order-management/README.md) §4.10, BR-47) *(✅ 10/12/2026 — KN-7, KN-9; TT-3)* | **Điều chỉnh giảm do bên bán lập** (NĐ 254/2026/NĐ-CP, TT 91/2026/TT-BTC), **mỗi hồ sơ một nháp**, trên hoá đơn của shipment chứa các thùng bớt: dòng hàng, **số lượng âm** = số thùng bớt × số cái / thùng (theo **nguyên thùng**), **đơn giá và thuế suất của hoá đơn gốc**, tiền hàng, tiền thuế giảm; `correction_basis` = `RETURN`. Hệ thống **tạo sẵn nháp** khi hồ sơ `Resolved` và báo Kế toán; Kế toán kiểm rồi phát hành. Chỉ số thùng đã về kho và được Quản lý kho xác nhận lỗi; thùng bị từ chối không điều chỉnh. Không dùng hoá đơn trả hàng của người mua. Tiền đi kèm: giảm phải thu, còn dư thì hoàn / khoản trừ ([15](../15-payment/README.md) BR-36, BR-37) — hoá đơn không quyết định tiền (BR-11, BR-18) |
    | **Hồ sơ khiếu nại `Resolved` với hướng in bù / giao bù** *(✅ 10/12/2026 — KN-7; TT-4, thay "không lập chứng từ" — KN-17)* | **Điều chỉnh giảm** cho các thùng lỗi như dòng trên, tạo khi hồ sơ `Resolved` **+ hoá đơn gốc mới** cho **shipment giao bù** khi `Delivered` (§4.1; cùng đơn giá, thuế suất ngày lập, lệch thì gắn cờ — ⚠️ TT-13). **Tiền đối trừ = 0**: điều chỉnh giảm không sinh số phải trả khách, hoá đơn giao bù không sinh khoản phải thu (BR-18) |
    | Kết quả giao bị **sửa tay `Delivered` → `Delivery Failed`** sau khi hoá đơn đã phát hành (Quản lý kho sửa — [09](../../warehouse/09-shipping/README.md) BR-50) | **Điều chỉnh giảm toàn bộ** hoá đơn của shipment; hệ thống tạo sẵn nháp và báo Kế toán |
    | Kết quả giao bị **sửa tay làm tăng số thùng nhận** (`Delivered with Exceptions`) sau khi hoá đơn đã phát hành *(✅ 10/12/2026 — TT-9, giải quyết GN-9)* | **Điều chỉnh tăng** cho phần chênh (số thùng tăng × số cái / thùng, đơn giá và thuế suất của hoá đơn gốc); hệ thống tạo sẵn nháp và báo Kế toán; việc đi kèm ở BR-19 |
    | Sai **tên / địa chỉ bên mua**, mã số thuế đúng | **Thông báo sai sót** mẫu 04/SS-HDDT gửi cơ quan thuế — **không lập hoá đơn mới**, hoá đơn giữ nguyên (TT 91/2026/TT-BTC Điều 10 khoản 1 điểm a) *(✅ Cập nhật 2026-11-14 — đồng bộ code backend, WF-05)* |
    | Sai **số tiền / thuế suất / số lượng** | **Điều chỉnh tăng / giảm**, hoặc **thay thế** — Kế toán chọn; cần **văn bản thoả thuận** với bên mua (tệp PDF đã ký, số, ngày) trước khi phát hành |
    | Sai nghiêm trọng cần lập lại toàn bộ (ví dụ sai mã số thuế) | **Thay thế** — hoá đơn mới ghi lại toàn bộ nội dung |

    > ✅ 10/12/2026 (KN-7; TT-3, TT-4 — giải quyết G13): **bớt** và **in bù** sau khiếu nại trên thùng đã có hoá đơn đều xử lý bằng **hoá đơn điều chỉnh giảm do bên bán lập**, mỗi hồ sơ một nháp — căn cứ NĐ 254/2026/NĐ-CP, TT 91/2026/TT-BTC (người bán lập hoá đơn điều chỉnh khi người mua trả lại hàng; các bên có thể thoả thuận để người mua lập — hệ thống chỉ hỗ trợ bên bán lập); in bù thêm **hoá đơn mới** cho shipment giao bù (BR-18). Xem [open-questions §O](../../open-questions/README.md).
    >
    > ⚠️ Giả định: kết quả giao sửa từ thành công sang thất bại sau khi đã phát hành xử lý bằng **điều chỉnh giảm toàn bộ**. Cách xử lý theo quy định hiện hành cần Kế toán xác nhận. Xem [open-questions G12](../../open-questions/README.md).
12. **Quy tắc của nhà cung cấp** (BR-08): điều chỉnh làm được **nhiều lần**; thay thế chỉ **một lần** cho mỗi hoá đơn gốc; hoá đơn đã điều chỉnh **không thay thế** được; hoá đơn đã bị thay thế **không điều chỉnh** được.
13. Khi hoá đơn điều chỉnh / thay thế được phát hành: hoá đơn gốc **giữ `Issued` và gắn cờ "có điều chỉnh"** (vẫn hiệu lực, có thể điều chỉnh tiếp) hoặc → `Replaced` (hết hiệu lực, hoá đơn thay thế là hoá đơn hiệu lực của shipment). Khách thấy cả hoá đơn gốc và các hoá đơn điều chỉnh / thay thế trên trang đơn.

### 4.5. Huỷ nháp

14. Hoá đơn **chưa gửi nhà cung cấp** (`Draft`; hoá đơn `Rejected` mở lại thành `Draft`) bị **huỷ** (`Voided Draft`) khi:
    - kết quả giao của shipment bị sửa từ `Delivered` sang `Delivery Failed` ([09](../../warehouse/09-shipping/README.md)) — hệ thống tự huỷ, ghi lý do;
    - Kế toán huỷ nháp lập sai (nháp điều chỉnh / thay thế), bắt buộc lý do.

    Shipment sau đó giao lại thành công (`Delivered`) → hệ thống tạo nháp hoá đơn gốc mới (BR-01).

---

## 5. Trạng thái / Vòng đời (Lifecycle)

### 5.1. Hoá đơn (E-invoice)

Áp dụng cho mọi loại: hoá đơn gốc, hoá đơn điều chỉnh, hoá đơn thay thế. Cờ "có điều chỉnh" và trạng thái `Replaced` chỉ có ở hoá đơn đã `Issued` bị điều chỉnh / thay thế.

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Draft` | Nháp trong hệ thống, chưa gửi nhà cung cấp | → `Submitting`, → `Voided Draft` | Hệ thống tạo; Kế toán phát hành / huỷ |
| `Submitting` | Đã gửi nhà cung cấp, có mã giao dịch; đang chờ kết quả. Có thể kèm **cờ "nhà cung cấp không biết giao dịch"** — không tự gửi lại (BR-05) | → `Issued`, → `Rejected` | Hệ thống (hỏi lại kết quả); Kế toán tra lại / gửi như giao dịch mới |
| `Rejected` | Nhà cung cấp hoặc cơ quan thuế từ chối, kèm lý do; chưa có hoá đơn ở nhà cung cấp | → `Draft` (mở lại để sửa) | Kế toán |
| `Issued` | Đã phát hành: có số hoá đơn, ký hiệu, XML / PDF; **bất biến**. Có thể kèm **cờ "có điều chỉnh"** khi đã có hoá đơn điều chỉnh phát hành (vẫn hiệu lực, điều chỉnh tiếp được) | → `Replaced` | Hệ thống |
| `Replaced` | Đã bị thay thế bởi hoá đơn thay thế đã phát hành; hết hiệu lực | *(cuối)* | Hệ thống |
| `Voided Draft` | Nháp bị huỷ, chưa từng phát hành | *(cuối)* | Hệ thống / Kế toán |

> Tên trạng thái theo code backend (`EInvoiceStatus`): `DRAFT`, `SUBMITTING`, `ISSUED`, `REJECTED`, `VOIDED_DRAFT`, `REPLACED`; "nhà cung cấp không biết giao dịch" và "có điều chỉnh" là **cờ**, không phải trạng thái. *(✅ Cập nhật 2026-11-14 — đồng bộ code backend, WF-05)*

```mermaid
stateDiagram-v2
    state "Voided Draft" as VoidedDraft
    [*] --> Draft: Shipment Delivered / lập điều chỉnh, thay thế
    Draft --> Submitting: Kế toán phát hành
    Draft --> VoidedDraft: Giao bị sửa thành thất bại / huỷ nháp
    Submitting --> Issued: Phát hành thành công
    Submitting --> Rejected: Nhà cung cấp / cơ quan thuế từ chối
    Rejected --> Draft: Mở lại, sửa nguyên nhân
    Issued --> Replaced: Hoá đơn thay thế được phát hành
    Issued --> [*]
    Replaced --> [*]
    VoidedDraft --> [*]
```

### 5.2. Trạng thái hoá đơn khách thấy

| Trạng thái nội bộ | Khách thấy |
|-------------------|-----------|
| `Draft`, `Submitting`, `Rejected`, `Voided Draft` | Không hiển thị |
| `Issued` | "Đã phát hành" — tải XML / PDF |
| `Issued` có cờ điều chỉnh | "Đã phát hành — có điều chỉnh" — kèm các hoá đơn điều chỉnh |
| `Replaced` | "Đã bị thay thế" — kèm hoá đơn thay thế |

---

## 6. Ràng buộc nghiệp vụ (Business Rules) & Edge case

### Business rules

- **BR-01:** **Mỗi shipment `Delivered` (*✅ 10/12/2026:* hoặc `Delivered with Exceptions`, theo số thùng khách nhận) có đúng một hoá đơn gốc còn hiệu lực** (không `Voided Draft`, không `Replaced` mà chưa có hoá đơn thay thế). Hoá đơn gom theo **lần giao**, không theo đợt thanh toán; một đơn giao nhiều lần có nhiều hoá đơn. Shipment chưa từng `Delivered` (thất bại, hoàn hàng) không có hoá đơn. *(✅ 2026-12-01; cập nhật 10/12/2026)* Hàng giao thất bại được giao lại bằng **shipment mới** của cùng đơn (giao lại riêng, kèm đợt sau, tới địa chỉ mới) — shipment đó có hoá đơn gốc riêng khi `Delivered` *(✅ 11/12/2026 — bỏ "hoặc giao lại tại chỗ trên cùng shipment")*. Thùng bị từ chối / thiếu của lần giao `Delivered with Exceptions` **không** lên hoá đơn của lần giao đó: giao bù có hoá đơn của shipment giao bù, bớt không cần hoá đơn điều chỉnh (BR-17).
- **BR-02:** **Kế toán phát hành**; hệ thống chỉ tạo nháp, không tự phát hành *(✅ Đã chốt 2026-11-06)*. Quyền phát hành, tra lại, lập điều chỉnh / thay thế gán mặc định cho Kế toán ([00 §2.3](../../00-system-overview/README.md)).
- **BR-03:** Hoá đơn `Issued` **bất biến** — không sửa, không xoá. Mọi thay đổi bằng **hoá đơn điều chỉnh** hoặc **hoá đơn thay thế** tham chiếu hoá đơn gốc (§4.4).
- **BR-04:** **Chống phát hành trùng:** mỗi hoá đơn có **mã hoá đơn nội bộ** duy nhất, gửi nhà cung cấp làm **mã tham chiếu**; nhà cung cấp từ chối mã đã tồn tại. Trước khi phát hành lại, hệ thống **tra nhà cung cấp theo mã** — đã có hoá đơn thì lấy kết quả, không gửi lại.
- **BR-05:** Hoá đơn gắn cờ **"nhà cung cấp không biết giao dịch"** **không được tự gửi lại**: chỉ gửi như giao dịch mới khi nhà cung cấp xác nhận không giữ hoá đơn, hệ thống hỏi lại trước khi gửi (theo hướng dẫn của nhà cung cấp) *(✅ Cập nhật 2026-11-14 — đồng bộ code backend, WF-05)*.
- **BR-06:** **Thông tin bên mua bắt buộc trước khi phát hành:** tên công ty, **mã số thuế** (10 số, 10-3, hoặc 12 số với hộ kinh doanh — [18](../18-customer-information/README.md) BR-01), địa chỉ trên hoá đơn, **email nhận hoá đơn**. Thiếu thì chặn phát hành. Thông tin bên mua **chụp lại** vào hoá đơn; đổi hồ sơ khách sau đó không đổi hoá đơn đã phát hành.

  > ⚠️ Giả định: mọi khách đều nhận hoá đơn có mã số thuế (khách là doanh nghiệp / hộ kinh doanh có mã số thuế hoặc CCCD 12 số); **địa chỉ trên hoá đơn** lấy **địa chỉ xuất hoá đơn mặc định**, không có thì lấy **địa chỉ đăng ký kinh doanh**. Xem [open-questions G14](../../open-questions/README.md).
- **BR-07:** **Thuế suất** trên hoá đơn gửi nhà cung cấp theo mã của nhà cung cấp cho các mức: 10%, 8%, 5%, 0%, **không chịu thuế (KCT)**, **không kê khai, tính nộp thuế (KKKNT)**; ánh xạ từ thuế suất có hiệu lực tại ngày lập hoá đơn; khác thuế suất đã chốt của dòng ([14](../14-cart-and-order/README.md) BR-21) thì gắn cờ `TAX_RATE_DIFFERS_FROM_CONTRACT` (§4.1). Hoá đơn dùng **mẫu hoá đơn GTGT** và ký hiệu theo cấu hình.

  > ⚠️ Giả định: ánh xạ nhóm thuế của sản phẩm sang mã thuế suất của nhà cung cấp phụ thuộc việc làm rõ `EXEMPT` (KCT hay 0%) và mức 0% cho khách khu chế xuất. Xem [open-questions D35](../../open-questions/README.md).
- **BR-08:** **Điều chỉnh / thay thế theo quy tắc nhà cung cấp:** điều chỉnh được nhiều lần; thay thế một lần cho mỗi hoá đơn gốc; hoá đơn đã điều chỉnh không thay thế được; hoá đơn đã bị thay thế không điều chỉnh được.
- **BR-09:** **Lượt phát hành:** hệ thống kiểm lượt còn lại ở nhà cung cấp trước khi phát hành; dưới ngưỡng cấu hình → cảnh báo Kế toán; hết lượt → chặn phát hành. Nháp chưa gửi nhà cung cấp không tốn lượt.
- **BR-10:** **Bảo mật kết nối:** thông tin xác thực nhà cung cấp chỉ lưu và dùng **phía server**, không hiển thị lại sau khi lưu; mọi lần gọi nhà cung cấp ghi nhật ký (§3 Output). Thử nghiệm dùng **môi trường thử nghiệm (sandbox)** của nhà cung cấp (tách biệt hoàn toàn với production, không nộp cơ quan thuế thật).
- **BR-11:** **Hoá đơn không ảnh hưởng thanh toán:** phát hành, điều chỉnh, thay thế hoá đơn không đổi đợt thanh toán, công nợ hay trạng thái đơn ([15](../15-payment/README.md)) — **trừ một điều kiện**: đơn chỉ tự chuyển `Completed` khi mọi lần giao đã có hoá đơn phát hành ([17](../17-order-management/README.md) §4.6 bước 21) *(✅ Cập nhật 2026-11-14 — đồng bộ code backend, WF-05)* — *(✅ 10/12/2026 — TT-4: bỏ ngoại lệ "shipment giao bù riêng của khiếu nại không có hoá đơn")* kể cả shipment giao bù của khiếu nại (BR-18). *(✅ 10/12/2026 — TT-1, TT-2)* Tiền của bớt (*thay "hoàn tiền khi trả hàng"*) đi theo [15](../15-payment/README.md): bớt làm **giảm phải thu** (15 BR-37), còn dư thì khách chọn **hoàn** hoặc **khoản trừ** (15 BR-36). **Phiếu thu loại "đối trừ"** dùng khoản trừ cho đơn khác của cùng khách **không đổi hoá đơn** nào — không lập, không điều chỉnh hoá đơn của đơn được đối trừ hay của đơn sinh khoản trừ.
- **BR-12:** **Phí huỷ** ([15](../15-payment/README.md) §4.6) **không xuất hoá đơn GTGT** trong module này.

  > ⚠️ Giả định: phí huỷ là tiền bồi thường / phạt vi phạm hợp đồng, thuộc diện **không phải kê khai, tính nộp thuế (KKKNT)**, nên không lập hoá đơn GTGT. Xem [open-questions G10](../../open-questions/README.md).

- **BR-13:** **Ai xem hoá đơn** *(✅ Đã chốt 2026-11-29)*. **Nhân viên Sale** chỉ xem hoá đơn của khách **mình phụ trách**, **đang lo thay** trong lịch người thay ([18](../18-customer-information/README.md) §4.5), hoặc khách **chưa có người phụ trách** (cùng quy tắc với báo giá) — ở mọi lối: danh sách, chi tiết, tải file, thẻ hoá đơn trong chat, bảng kê; không xem **nhật ký gọi nhà cung cấp**, không phát hành, điều chỉnh, thay thế, huỷ nháp. Kế toán và Quản lý kinh doanh xem hoá đơn của mọi khách; nhật ký gọi nhà cung cấp chỉ Kế toán (và System Admin) xem. Khách được chuyển cho Sale khác thì Sale cũ thôi xem hoá đơn của khách đó.
- **BR-14:** **Gửi lại email hoá đơn là quyền riêng** *(✅ Đã chốt 2026-11-29)*. Gửi lại email hoá đơn đã phát hành không đi theo quyền sửa thông tin pháp lý của khách; quyền này cấp cho các vai trò gửi lại được trước khi tách quyền, gồm **Kế toán** — nên thu quyền sửa thông tin pháp lý của Kế toán ([18](../18-customer-information/README.md) BR-28) không làm mất nút gửi lại. Thông báo **"hoá đơn chưa gửi được email"** gửi cho người giữ quyền gửi lại; thông báo **"thiếu thông tin bên mua"** vẫn gửi cho người sửa được thông tin pháp lý (Sale).
- **BR-15:** **Phụ phí vận chuyển khi đổi địa chỉ sau khi ký** ([15](../15-payment/README.md) BR-24, [17](../17-order-management/README.md) BR-34) *(✅ Đã chốt 2026-11-29 — thay "như phí huỷ")*: là tiền **dịch vụ vận chuyển**, không phải tiền bồi thường (khác BR-12), nên **chịu thuế GTGT và được xuất hoá đơn như dòng phí vận chuyển** của đơn:
  - **thuế**: nhóm `STANDARD` như dòng phí vận chuyển (⚠️ [open-questions D31](../../open-questions/README.md)); số Sale nhập là **chưa gồm thuế**; trên hoá đơn dùng thuế suất có hiệu lực **ngày lập hoá đơn**, khác thuế suất ghi trên phụ lục thì gắn cờ `TAX_RATE_DIFFERS_FROM_CONTRACT`, khoản thu ở [15](../15-payment/README.md) không tính lại (như D34);
  - **hoá đơn nào**: phụ phí nằm **trọn** (không chia theo lần giao) trên **hoá đơn gốc đầu tiên** của đơn lập sau khi phụ lục có hiệu lực — phụ lục chỉ lập được trước khi xe đầu tiên chở hàng của đơn bàn giao, nên đó luôn là hoá đơn gốc đầu tiên của đơn, giống dòng phí khuôn / bản in — trừ phụ lục cho giao lại tới địa chỉ mới (giả định dưới). Một đơn có nhiều phụ lục có phụ phí thì một dòng phí mang tổng các phụ phí;
  - hoá đơn đã mang phụ phí bị huỷ nháp hoặc **điều chỉnh giảm toàn bộ** (kết quả giao sửa thành thất bại — §4.4, §4.5) thì **hoá đơn gốc lập sau** của đơn mang lại phụ phí;
  - phụ phí bằng 0 → không có dòng; đơn bị huỷ → không có hoá đơn (phần chưa trả của phụ phí được huỷ — [15](../15-payment/README.md) §4.9 bước 28).

  > ⚠️ Giả định: đơn **đã hết giao** (không còn gì để giao) mà chưa hoá đơn gốc còn hiệu lực nào mang phụ phí — ví dụ mọi chuyến hoàn về — thì phụ phí nằm trên **một hoá đơn gốc riêng không gắn lần giao**, chỉ gồm khoản phí còn lại của đơn, ngày lập và thuế suất là ngày đơn hết giao (cùng cách hệ thống đưa phí khuôn / bản in và phần phí vận chuyển chưa lên hoá đơn nào khi đơn hết giao). Xem [open-questions D54](../../open-questions/README.md).

  > ✅ 10/12/2026 (TT-5 giữ cơ chế của BR-16 — thay giả định "tạm thời …, chốt ở đợt 4 — GT-17"): phụ lục đổi địa chỉ lập cho **giao lại tới địa chỉ mới** sau giao thất bại ([14](../14-cart-and-order/README.md) BR-35 — GT-7) có thể lập khi đơn đã có hoá đơn; phụ phí của nó lên **hoá đơn gốc lập kế tiếp** của đơn, đúng một lần (như phí giao thất bại — BR-16); không còn lần giao nào thì như giả định D54 ở trên. Xem [open-questions §O](../../open-questions/README.md).
- **BR-16:** **Phí giao thất bại / giao lại** ([15](../15-payment/README.md) BR-25, BR-35; [17](../17-order-management/README.md) BR-43) *(✅ Đã chốt 2026-12-01 — [open-questions D58](../../open-questions/README.md); cập nhật 10/12/2026 — GT-5; ✅ 10/12/2026 — TT-5, giữ quy tắc dưới, thay "chốt ở đợt 4 — GT-17")*: là **phí dịch vụ** ("phí giao lại") do lỗi bên mua, Bên B chịu theo điều khoản giao thất bại ([14](../14-cart-and-order/README.md) BR-37) — khác phí huỷ (BR-12) — nên **chịu thuế GTGT và được xuất hoá đơn**:
  - **hoá đơn nào**: một **dòng phí** trên **hoá đơn gốc của shipment giao lại** — shipment mới khi **giao lại riêng** / **tới địa chỉ mới**, hoặc shipment của đợt có hàng giao lại đi **kèm chuyến của đợt sau** (mỗi đợt vẫn hoá đơn riêng, không gộp vào hoá đơn của đợt sau) — lập khi shipment đó `Delivered`. Phí **đến hạn khi Sale ghi quyết định** ([15](../15-payment/README.md) BR-35), không chờ giao lại; shipment giao lại **không tới tay khách** (thất bại lần nữa — *✅ 10/12/2026:* quay lại **chính ca đó**, phí giao lại mới nếu có là **khoản phí mới** của lần quyết định đó — [17](../17-order-management/README.md) BR-43) thì phí lên **hoá đơn gốc kế tiếp** của đơn (hoá đơn hàng lập sau khi phí đến hạn); không còn lần giao nào thì lên **hoá đơn phần phí còn lại** của đơn (hoá đơn gốc riêng không gắn lần giao — như giả định của BR-15). Lỗi do bên bán hoặc phí bằng 0 → không có dòng;
  - số Sale nhập là phí **chưa gồm thuế**; khoản phí tính thuế theo thuế suất nhóm `STANDARD` **ngày Sale quyết định**, cố định trên ca; hoá đơn dùng thuế suất ngày lập hoá đơn (BR-07), khác thì gắn cờ cho Kế toán, khoản phí **không tính lại** (như BR-15, D34); dòng phí lên **đúng một lần, theo từng khoản phí** (mỗi lần Sale quyết định một khoản) — hoá đơn mang phí bị huỷ nháp / điều chỉnh giảm toàn bộ thì hoá đơn gốc lập sau của đơn mang lại phí; *(✅ 14/12/2026 — [open-questions GT-44](../../open-questions/README.md))* Sale **rút quyết định giao lại** trước khi release → khoản phí đó **bị huỷ**, không lên hoá đơn nào nữa ([15](../15-payment/README.md) BR-35). ⚠️ Giả định: dòng phí đó đã nằm trên hoá đơn đã phát hành (hoá đơn hàng kế tiếp của đơn) → hệ thống tạo nháp **hoá đơn điều chỉnh giảm** cho dòng phí, Kế toán phát hành. Xem [open-questions GT-44](../../open-questions/README.md);
  - shipment giao thất bại **không** có hoá đơn (BR-01); hàng **giữ chờ khách nhận** chưa giao nên chưa có hoá đơn tới khi shipment giao lại `Delivered` (✅ TT-6 — BR-17); chấm dứt → phần chưa giao không có hoá đơn, phí huỷ không xuất hoá đơn (BR-12).
- **BR-17:** **Giao bù và bớt** *(✅ Đã chốt 10/12/2026 — [open-questions §M](../../open-questions/README.md) GT-3, GT-11 … GT-14, XR-3; 11/12/2026: bỏ giao lại tại chỗ)*:
  - ~~**Giao lại tại chỗ**~~ *(bỏ 11/12/2026 — không còn giao lại tại chỗ: mỗi shipment ghi kết quả một lần trên chuyến; hàng giao thất bại giao lại bằng shipment mới, có hoá đơn gốc riêng — BR-01).*
  - **Giao bù**: shipment giao bù (đi kèm đợt sau, hoặc **giao bù riêng** — *✅ 11/12/2026, GT-20*) có hoá đơn gốc riêng khi `Delivered` (BR-01), ngày lập = ngày giao bù.
  - **Bớt**: thùng bị từ chối / thiếu chưa từng lên hoá đơn (chỉ thùng `RECEIVED` lên hoá đơn — §4.1) nên **không lập hoá đơn điều chỉnh**; hoá đơn của lần giao giữ nguyên.
  - Quản lý kho sửa kết quả giao tài xế đã ghi ([09](../../warehouse/09-shipping/README.md) BR-50) → hoá đơn xử lý như §4.4, §4.5.
  - *(✅ 10/12/2026 — TT-6, giải quyết GT-17 phần này)* **Giữ hàng chờ khách nhận** ([17](../17-order-management/README.md) BR-43): đợt thanh toán gắn đợt giao **đến hạn và thu bằng phiếu thu như thường** ([15](../15-payment/README.md) BR-34); tiền thu trước là **tiền ứng trước** của đợt; **chưa lập hoá đơn** tới khi shipment giao lại `Delivered` (như mọi lần giao — BR-01). Chấm dứt sau đó: phần chưa giao không có hoá đơn, phí huỷ không xuất hoá đơn (BR-12); tiền đã thu trừ phí huỷ, thừa thì hoàn hoặc khoản trừ ([15](../15-payment/README.md) BR-36).
  - **Khiếu nại sau nhận hàng** ([17](../17-order-management/README.md) BR-47) — khác giao bù / bớt của giao thiếu ở trên vì thùng khiếu nại **đã lên hoá đơn**: xem BR-18.
- **BR-18:** **Hoá đơn của khiếu nại sau nhận hàng** *(✅ Đã chốt 10/12/2026 — [open-questions §O](../../open-questions/README.md) TT-3, TT-4; thay giả định KN-17 "in bù không đổi hoá đơn"; giải quyết G13)*. Áp khi hồ sơ khiếu nại ([17](../17-order-management/README.md) BR-47) `Resolved` cho số thùng **đã về kho và được Quản lý kho xác nhận lỗi**:
  - **Bớt** (TT-3): hệ thống tạo **mỗi hồ sơ một nháp hoá đơn điều chỉnh giảm** do **bên bán lập**, trên hoá đơn (gốc, hoặc thay thế còn hiệu lực) của **shipment chứa các thùng**; mỗi dòng: **số lượng âm** = số thùng × số cái / thùng, **đơn giá và thuế suất của hoá đơn gốc**, tiền hàng và tiền thuế giảm; `correction_basis` = `RETURN`; Kế toán kiểm rồi phát hành (BR-02). Không dùng hoá đơn trả hàng của người mua. Tiền: bớt làm **giảm phải thu** ([15](../15-payment/README.md) BR-37); còn dư → khách chọn **hoàn** hoặc **khoản trừ** ([15](../15-payment/README.md) BR-36) — hoá đơn điều chỉnh không quyết định số tiền (BR-11).
  - **In bù / giao bù** (TT-4): (1) **điều chỉnh giảm** cho các thùng lỗi, tạo khi hồ sơ `Resolved`, như hướng bớt; (2) **hoá đơn gốc mới** cho **shipment giao bù** (riêng, hoặc đi kèm đợt sau) khi `Delivered` — các thùng giao bù theo **cùng đơn giá**, thuế suất **ngày lập hoá đơn**; khác thuế suất của hoá đơn gốc chứa thùng lỗi thì gắn cờ cho Kế toán như D34. **Tiền đối trừ = 0**: điều chỉnh giảm này **không** sinh số phải trả khách; hoá đơn giao bù **không** sinh khoản phải thu / đợt thu. Shipment giao bù có hoá đơn như mọi shipment (BR-01), nên điều kiện tự hoàn tất đơn của BR-11 áp cả cho nó.
  - Bớt của thẻ "Giao thiếu N thùng" **không** thuộc quy tắc này: thùng thiếu chưa từng lên hoá đơn (BR-01, BR-17).

  > ⚠️ Giả định: thuế suất ngày lập hoá đơn giao bù khác thuế suất của hoá đơn gốc chứa thùng lỗi → gắn cờ, Kế toán xử lý phần chênh **ngoài luồng** (như D34); hệ thống không sinh khoản thu / chi cho phần chênh. Xem [open-questions TT-13](../../open-questions/README.md).
- **BR-19:** **Sửa tay làm tăng số thùng nhận sau khi hoá đơn đã phát hành** *(✅ Đã chốt 10/12/2026 — [open-questions §O](../../open-questions/README.md) TT-9; giải quyết GN-9)*. Quản lý kho sửa kết quả giao `Delivered with Exceptions` làm **tăng** số thùng khách đã nhận ([09](../../warehouse/09-shipping/README.md) BR-50) mà hoá đơn của shipment đã `Issued` → hệ thống tạo nháp **hoá đơn điều chỉnh tăng** cho phần chênh (số thùng tăng × số cái / thùng, đơn giá và thuế suất của hoá đơn gốc), báo Kế toán; Kế toán phát hành. Đi kèm, ngoài hoá đơn: ~~phần thiếu **đã bớt** thì Sale phải **huỷ bớt** trước (hoàn nguyên "giảm do bớt" — [15](../15-payment/README.md) BR-37);~~ *(thay 14/12/2026 — [open-questions GT-43](../../open-questions/README.md): không còn huỷ bớt — sửa làm trả lại thùng đã bớt bị từ chối, nên điều chỉnh tăng ở đây chỉ còn khi sửa trước khi Sale ghi hướng của thẻ "Giao thiếu N thùng")* ~~shipment giao bù chưa giao thì huỷ~~ *(thay 12/12/2026 — [open-questions GT-39](../../open-questions/README.md): giao bù đã thực hiện không huỷ được; sửa tay làm trả lại các thùng đó bị từ chối)*; đợt con "phần còn lại" đến hạn ngay theo ngày giao gốc ([15](../15-payment/README.md) BR-38); sự cố vận chuyển liên quan Quản lý kho huỷ / sửa.

### Edge case

| Tình huống | Hướng xử lý |
|------------|-------------|
| Khách thiếu mã số thuế hoặc email nhận hoá đơn khi phát hành | Chặn phát hành (BR-06); Sale bổ sung ở [18](../18-customer-information/README.md); Kế toán làm mới thông tin bên mua trên nháp rồi phát hành (Kế toán không tự sửa hồ sơ pháp lý — [18](../18-customer-information/README.md) BR-28) |
| Sale mở hoá đơn của khách không do mình phụ trách / lo thay, khách đã có người phụ trách *(✅ 2026-11-29)* | Không xem được (BR-13); nhờ người phụ trách hoặc Kế toán |
| Nhà cung cấp từ chối vì sai thông tin bên mua / ký hiệu | `Rejected` kèm thông điệp; mở lại thành nháp, sửa nguồn (hồ sơ khách / cấu hình), làm mới nháp, phát hành lại cùng mã (BR-04) |
| Nhà cung cấp không phản hồi / lỗi mạng khi gửi | Giữ `Draft`; Kế toán phát hành lại — hệ thống tra theo mã trước, không gửi trùng (BR-04) |
| Nhà cung cấp báo không nhận được giao dịch, quá thời gian lưu mã | Giữ `Submitting` kèm cờ, không tự gửi lại (BR-05); Kế toán liên hệ nhà cung cấp, tra lại hoặc gửi như giao dịch mới khi được xác nhận |
| Hết lượt phát hành | Chặn phát hành, báo Kế toán (BR-09); nháp giữ nguyên, phát hành sau khi mua thêm lượt |
| Một xe chở nhiều đơn | Mỗi shipment thuộc một đơn ([08](../../warehouse/08-packing/README.md) BR-03), mỗi shipment `Delivered` một hoá đơn |
| Đơn giao nhiều lần (theo **lịch giao nhiều đợt** — [14](../14-cart-and-order/README.md) BR-23 — hoặc giao một phần) | Mỗi lần giao thành công (mỗi shipment) một hoá đơn; một đợt giao đi nhiều xe thì có nhiều hoá đơn — *(✅ 11/12/2026 — [open-questions XR-7](../../open-questions/README.md))* mỗi xe một shipment ([09](../../warehouse/09-shipping/README.md) BR-56), nên mỗi lần xe giao một hoá đơn nháp; dòng phí nằm ở hoá đơn đầu tiên (⚠️ §4.1) |
| Đóng phần còn lại ([17](../17-order-management/README.md) §4.8) | Phần không giao chưa có hoá đơn, không phải điều chỉnh |
| Đơn có phụ lục đổi địa chỉ kèm phụ phí vận chuyển *(✅ 2026-11-29)* | Phụ phí (chưa thuế) là một dòng phí trên hoá đơn gốc đầu tiên của đơn, thuế suất nhóm `STANDARD` ngày lập hoá đơn như dòng phí vận chuyển (BR-15); không như phí huỷ (BR-12) |
| Hoá đơn gốc đầu tiên mang phụ phí bị điều chỉnh giảm toàn bộ vì kết quả giao sửa thành thất bại | Hoá đơn gốc lập sau của đơn mang lại phụ phí (BR-15) |
| Kết quả giao sửa từ thành công sang thất bại, hoá đơn còn `Draft` | Hệ thống tự huỷ nháp (§4.5) |
| Kết quả giao sửa từ thành công sang thất bại, hoá đơn đã `Issued` | Hệ thống tạo nháp **điều chỉnh giảm toàn bộ**, báo Kế toán (⚠️ §4.4) |
| Shipment giao thất bại rồi giao lại thành công | Hoá đơn tạo khi lần đầu `Delivered`; trước đó không có hoá đơn. *(✅ 11/12/2026 — bỏ giao lại tại chỗ)* Shipment giao thất bại không có hoá đơn; giao lại bằng shipment mới, hoá đơn gốc của shipment đó, ngày lập = ngày tài xế ghi giao thành công (BR-01) |
| Kết quả giao ghi trễ (tài xế mất sóng ghi sau, Quản lý kho sửa hoặc nhập thay — ⚠️ GT-16) *(cập nhật 10/12/2026 — XR-3)* | Ngày lập là **ngày giao ghi trên kết quả giao**, không phải ngày bấm ghi (§4.1) |
| Hàng hoàn về kho (RTO) | Shipment chưa từng `Delivered` thì không có hoá đơn; không phải điều chỉnh |
| Giao thất bại do khách, Sale quyết giao lại riêng có phí *(✅ 2026-12-01; cập nhật 10/12/2026)* | Shipment giao lại `Delivered` → hoá đơn gốc riêng: các dòng hàng của shipment + dòng **phí giao thất bại / giao lại** — phí dịch vụ có thuế GTGT, đúng một lần (BR-16; ✅ TT-5) |
| Hàng giao lại đi kèm chuyến của đợt sau *(✅ 2026-12-01)* | Hai shipment trên cùng chuyến, mỗi shipment một hoá đơn theo đợt của nó; phí giao thất bại (nếu > 0) nằm trên hoá đơn của shipment giao lại, không trên hoá đơn của đợt sau (BR-16) |
| Chuyến giao lại thất bại lần nữa rồi được giao lại *(cập nhật 10/12/2026 — quay lại chính ca đó)* | Phí đã đến hạn từ quyết định trước lên hoá đơn của shipment giao thành công kế tiếp của đơn, cạnh **khoản phí mới** của lần quyết định sau (nếu có) — mỗi khoản một lần; không còn lần giao nào thì lên hoá đơn phần phí còn lại (BR-16) |
| Giao thất bại do bên bán (xe hỏng, tài xế tới trễ giờ đã hẹn với khách — hẹn ngoài hệ thống) *(✅ 10/12/2026 — GT-1; lời văn 11/12/2026)* | Phí bằng 0, không có dòng phí; shipment giao lại có hoá đơn hàng như thường (BR-16) |
| Sale chấm dứt sau giao thất bại *(✅ 2026-12-01)* | Phần chưa giao không có hoá đơn; đợt đã giao giữ hoá đơn; phí huỷ không xuất hoá đơn (BR-12) |
| Shipment `Delivered with Exceptions`, khách chọn bớt (hoặc thiếu không quá ngưỡng, hoặc quá hạn chọn) *(✅ 10/12/2026 — GT-11, GT-14)* | Hoá đơn lần giao chỉ có thùng `RECEIVED`; bớt không cần hoá đơn điều chỉnh (BR-17) |
| ~~Khách chọn~~ Sale ghi *(14/12/2026 — GT-43)* giao bù *(✅ 10/12/2026 — GT-12; ✅ 11/12/2026 — GT-20)* | Shipment giao bù đi kèm đợt sau hoặc giao bù riêng, có hoá đơn gốc riêng khi `Delivered`, ngày lập = ngày giao bù (BR-17) |
| Sale giữ hàng chờ khách nhận *(✅ 10/12/2026 — GT-6, TT-6)* | Hàng chưa giao nên chưa có hoá đơn; đợt thanh toán gắn đợt giao vẫn đến hạn và thu như thường ([15](../15-payment/README.md) BR-34) — tiền ứng trước; hoá đơn lập khi shipment giao lại `Delivered` (BR-17) |
| Giữ hàng chờ khách rồi chấm dứt *(✅ 10/12/2026 — TT-6)* | Phần chưa giao không có hoá đơn, phí huỷ không xuất hoá đơn (BR-12); tiền đã thu trừ phí huỷ, thừa thì hoàn hoặc khoản trừ ([15](../15-payment/README.md) BR-36) — không chứng từ hoá đơn nào (BR-17) |
| Khiếu nại được giải quyết bằng bớt một phần số thùng của một lần giao *(✅ 10/12/2026 — KN-7, KN-9, TT-3)* | Một nháp điều chỉnh giảm cho hồ sơ: đúng số thùng bớt (nguyên thùng, đã về kho và được xác nhận lỗi), số lượng âm, đơn giá và thuế suất của hoá đơn gốc, trên hoá đơn của shipment đó; nháp tạo khi hồ sơ `Resolved` (§4.4, BR-18). Tiền: giảm phải thu, dư thì hoàn / khoản trừ ([15](../15-payment/README.md) BR-36, BR-37) |
| Hai hồ sơ khiếu nại trên cùng một shipment, cùng `Resolved` với hướng bớt *(✅ 10/12/2026 — TT-3)* | Hai nháp điều chỉnh giảm riêng trên cùng hoá đơn gốc — mỗi hồ sơ một nháp; điều chỉnh làm được nhiều lần (BR-08, BR-18) |
| Khiếu nại được giải quyết bằng in bù / giao bù *(✅ 10/12/2026 — KN-7; TT-4, thay "hoá đơn gốc giữ nguyên, thùng giao bù không lên hoá đơn")* | Điều chỉnh giảm cho thùng lỗi khi hồ sơ `Resolved` + hoá đơn gốc mới cho shipment giao bù khi `Delivered` (cùng đơn giá, thuế suất ngày lập, lệch thì gắn cờ — ⚠️ TT-13); tiền đối trừ = 0 — không hoàn, không sinh khoản phải thu (BR-18) |
| Shipment giao bù của khiếu nại chưa giao khi hồ sơ đã `Resolved` *(✅ 10/12/2026 — TT-4)* | Nháp điều chỉnh giảm đã có từ lúc `Resolved`; hoá đơn giao bù chỉ lập khi shipment `Delivered`; trong khoảng giữa, tổng hoá đơn của đơn tạm thấp hơn giá trị hàng — không sinh tiền phải trả khách (BR-18) |
| Kết quả giao sửa tay làm tăng số thùng nhận, hoá đơn đã `Issued` *(✅ 10/12/2026 — TT-9)* | Nháp điều chỉnh tăng cho phần chênh; ~~Sale huỷ bớt (nếu đã bớt), shipment giao bù chưa giao thì huỷ,~~ *(thay 12/12/2026 — GT-39; 14/12/2026 — GT-43: thùng đã bớt / đã giao bù không trả lại được — sửa bị từ chối)* đợt con "phần còn lại" đến hạn ngay (BR-19; [15](../15-payment/README.md) BR-37, BR-38) |
| Kế toán ghi phiếu thu loại "đối trừ" dùng khoản trừ của khách cho đợt của đơn khác *(✅ 10/12/2026 — TT-1)* | Không lập / điều chỉnh hoá đơn nào: hoá đơn theo lần giao, không theo tiền (BR-11; [15](../15-payment/README.md) BR-36) |
| Kho kiểm thấy thùng khiếu nại không lỗi *(✅ 10/12/2026 — KN-8)* | Sale từ chối phần đó; không điều chỉnh hoá đơn cho các thùng này ([17](../17-order-management/README.md) BR-47); cước khách gửi trả không thu lại, không có dòng tiền nào trên hoá đơn (*TT-7*) |
| Khách đổi tên công ty / địa chỉ sau khi hoá đơn đã phát hành | Hoá đơn cũ giữ nguyên (BR-06); hoá đơn sau dùng thông tin mới |
| Thuế suất luật định đổi giữa ngày lập đơn và ngày giao | Hoá đơn dùng thuế suất tại ngày lập hoá đơn, gắn cờ `TAX_RATE_DIFFERS_FROM_CONTRACT`; các đợt thanh toán không tính lại, Kế toán xử lý phần chênh lệch ngoài hệ thống (§4.1; D34 ✅ 2026-11-25) |
| Kế toán muốn gộp nhiều lần giao vào một hoá đơn | Không hỗ trợ: mỗi shipment một hoá đơn (BR-01) |

---

## 7. Liên kết với các module khác

| Module | Quan hệ |
|--------|---------|
| [09 · Shipping](../../warehouse/09-shipping/README.md) | Shipment `Delivered` / `Delivered with Exceptions` (kèm ngày giao thành công **tài xế ghi trên app** — 09 BR-50, *✅ 10/12/2026*) sinh hoá đơn nháp; kết quả giao bị Quản lý kho sửa → huỷ nháp hoặc điều chỉnh giảm; *(✅ 10/12/2026 — TT-9)* sửa tăng số thùng nhận sau khi hoá đơn đã phát hành → điều chỉnh tăng (BR-19) |
| [14 · Quote, Order & Contract](../14-cart-and-order/README.md) | Dòng đơn (SKU, số cái / thùng, đơn giá / cái), dòng phí khuôn / bản in và phí vận chuyển, **thuế suất đã chốt** từng dòng (BR-21) — dùng để đối chiếu với thuế suất tại ngày lập hoá đơn; *(✅ 10/12/2026)* điều khoản khiếu nại sau nhận hàng (14 BR-51) — căn cứ của bớt / in bù |
| [15 · Payment](../15-payment/README.md) | Hoá đơn không ảnh hưởng đợt thanh toán, công nợ (BR-11); phí huỷ không xuất hoá đơn GTGT (BR-12); phụ phí vận chuyển của phụ lục đổi địa chỉ thì có, như dòng phí vận chuyển (BR-15, *✅ 2026-11-29*); phí giao thất bại / giao lại cũng có — phí dịch vụ có thuế (BR-16, *✅ 2026-12-01*; *✅ 10/12/2026 — TT-5*; 15 BR-35); giữ hàng chờ khách: đợt thu như thường, hoá đơn khi giao lại `Delivered` (BR-17 — 15 BR-34); bớt sau giao thiếu không cần hoá đơn điều chỉnh, bớt / in bù sau khiếu nại thì có (BR-17, BR-18, *✅ 10/12/2026*); *(✅ 10/12/2026 — TT-1, TT-2, TT-9, TT-10)* tiền của bớt: giảm phải thu (15 BR-37), khoản trừ & phiếu thu đối trừ — không đổi hoá đơn (15 BR-36), đợt con "phần còn lại" khi sửa tay tăng số thùng nhận (BR-19 — 15 BR-38); 15 xem danh sách hoá đơn của đơn để tham chiếu |
| [17 · Order Management](../17-order-management/README.md) | *(✅ 10/12/2026 — thay "trả hàng được duyệt hoàn tiền")* hồ sơ khiếu nại `Resolved` với hướng **bớt** trên thùng đã có hoá đơn → nháp điều chỉnh giảm do bên bán lập, mỗi hồ sơ một nháp; **in bù / giao bù** → điều chỉnh giảm + hoá đơn mới cho shipment giao bù, tiền đối trừ = 0 (17 §4.10, BR-47; BR-18 — *✅ 10/12/2026, TT-3, TT-4*); điều kiện tự hoàn tất đơn (17 BR-20 — BR-11); trang đơn ở cổng khách hiển thị hoá đơn và cho tải XML / PDF; phụ lục đổi địa chỉ cho phụ phí vận chuyển (số chưa thuế, thuế suất) lên hoá đơn (BR-15); ca giao thất bại cho phí giao thất bại / giao lại — đến hạn khi Sale quyết, giao lại thất bại lần nữa quay lại chính ca, phí mới là khoản mới (BR-16, *cập nhật 10/12/2026*; 17 BR-43); giữ hàng chờ khách — hoá đơn khi giao lại `Delivered` (BR-17, *TT-6*); thẻ "Giao thiếu N thùng" — giao bù / bớt (BR-17; 17 BR-41) |
| [18 · Customer Information](../18-customer-information/README.md) | Thông tin bên mua: tên công ty, mã số thuế, địa chỉ xuất hoá đơn / đăng ký kinh doanh, **email nhận hoá đơn** |
| [16 · Sales Chat](../16-sales-chat/README.md) | Thẻ hoá đơn Sale gửi khách |
| [08 · Kiểm thùng & Dán nhãn](../../warehouse/08-packing/README.md) | Mỗi shipment thuộc đúng một đơn (BR-03) — cơ sở để mỗi shipment một hoá đơn |
| [01 · Product Creation](../../warehouse/01-product-creation/README.md) | Nhóm thuế của sản phẩm — nguồn thuế suất của dòng đơn |
| [00 · System Overview](../../00-system-overview/README.md) | Quyền phát hành hoá đơn (§2.3), nhà cung cấp là đối tác ngoài (§2.4), thông báo trong ứng dụng (§6) |
| Nhà cung cấp hoá đơn điện tử (ngoài hệ thống) | Nhận dữ liệu hoá đơn, ký số, nộp cơ quan thuế, cấp số, trả XML / PDF; gửi email hoá đơn (⚠️ G11) |
