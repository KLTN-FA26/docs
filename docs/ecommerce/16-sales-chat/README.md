# 16 — Nhắn tin trực tiếp với Sale (Sales Chat / Messaging)

> Đã chốt 2026-11-04: Sales Chat **thuộc phạm vi giai đoạn này** (chốt [open-questions F7](../../open-questions/README.md)). Đây là kênh chính để khách liên hệ Sale trên cổng khách hàng, vì **khách không tự đặt hàng** — mọi nhu cầu mua, yêu cầu báo giá, đặt lại đều đi qua Sale.
>
> Đã chốt 2026-11-05: thêm **thẻ hành động duyệt mẫu in** của **Đơn sản xuất (Production Order)** ([17](../17-order-management/README.md)) — khách xem ảnh / video mẫu in thử, bấm **Duyệt** hoặc **Yêu cầu in lại** kèm ghi chú; cùng thao tác với mục mẫu thiết kế của tôi ([13](../13-catalog/README.md)). Sàn không hiển thị giá: khách thấy giá qua **thẻ báo giá** / hợp đồng. Theo dõi Đơn sản xuất và báo tiến độ cho khách là việc của Sale.
>
> ✅ Đã chốt 2026-11-05 (khách tự thiết kế): **khách tự thiết kế và tự gửi duyệt trên app** ([12](../12-product-design/README.md)) — chat **không** còn dùng để khách gửi mẫu cho Sale thiết kế hộ; bỏ việc Sale ghi nhận mẫu và thẻ "yêu cầu xác nhận thiết kế" *(✅ Chốt lại 2026-11-30: bỏ việc Sale thiết kế hộ khách - chỉ khách tự thiết kế (thay phần tương ứng của quyết định 2026-11-29))*. Thêm **thẻ yêu cầu báo giá từ bản thiết kế**: hệ thống sinh khi khách bấm "Yêu cầu báo giá" trên bản đã duyệt, hoặc "Gửi duyệt và yêu cầu báo giá" trên bản nháp ([13](../13-catalog/README.md)); Sale nhận yêu cầu ngay nhưng **chỉ lập báo giá khi bản đã `Approved`** ([14](../14-cart-and-order/README.md)).
>
> ✅ Đã chốt 2026-11-25: **thẻ yêu cầu báo giá cả dự án** chứa được bản đang chờ duyệt, bị trả lại hoặc đã duyệt; **mỗi dòng hiện trạng thái** của bản (kèm lý do trả lại nếu có) và thẻ hiện **"đã duyệt x/y"**. Thẻ sinh cả khi khách **gửi duyệt cả bộ kèm yêu cầu báo giá**. Agent chỉ lập báo giá khi **mọi dòng đã `Approved`**; hệ thống **báo Sale** khi yêu cầu **đủ điều kiện báo giá**. Agent đóng được yêu cầu treo, kèm lý do ([12](../12-product-design/README.md) BR-25).
>
> ✅ Đã chốt 2026-11-28 (Sale phụ trách khách — chế độ chặt; đóng [open-questions F5](../../open-questions/README.md)): hội thoại định tuyến theo **Sale phụ trách khách** lưu trên hồ sơ ([18](../18-customer-information/README.md) §4.5) — người phụ trách, hoặc **người thay** khi người phụ trách nghỉ phép; khách chưa có người phụ trách thì vào **hàng chờ**. **Một khách, một đầu mối**: bỏ bước "Sale phụ trách chứng từ ngữ cảnh" (người gửi báo giá / hợp đồng) và bước "Sale đã chăm sóc khách gần nhất". Sale **nhận** hội thoại của khách chưa có người phụ trách thì thành người phụ trách; hội thoại của khách đã có chủ không nhận được. Chỉ người phụ trách, người thay, Sales Manager được **chủ động mở** hội thoại với khách đã có chủ. Đổi người phụ trách thì hội thoại đang mở đi theo; tài khoản Sale bị khoá thì hội thoại của họ về hàng chờ (§4.1, BR-12 – BR-14).
>
> ✅ Đã chốt 2026-11-28 (thiếu thùng): thêm **thẻ "Đơn thiếu N thùng"** — khi đơn thiếu thùng sau khi release mà kho xuất không phân bổ lại được, Sale gửi thẻ do hệ thống lập từ đơn; **khách bấm chọn một trong ~~bốn~~ ba hướng** (chờ sản xuất phần thiếu, giảm số thùng, giao một phần rồi đóng phần còn lại ~~, huỷ đơn~~ — *✅ Chốt lại 2026-11-29: bỏ hướng huỷ đơn; khách muốn huỷ thì gửi yêu cầu huỷ như thường, [17](../17-order-management/README.md) §4.8*); lựa chọn là **bằng chứng**, Sale bấm **Thực hiện** ([17](../17-order-management/README.md) §4.14; §4.7, BR-15).
>
> ✅ Chốt lại 2026-11-29 (quyền **đọc** hội thoại — thay "Sale khác vẫn **xem** được hội thoại của khách đã có chủ" của 2026-11-28, BR-12): một Nhân viên Sale chỉ **đọc** hội thoại của một khách khi là **người phụ trách** khách, **người đang lo thay** trong lịch người thay hiệu lực, **người đang được giao** hội thoại đó khi hội thoại còn mở, hoặc khi khách **chưa có người phụ trách** (mọi Sale đọc để nhận khách). Người giữ quyền **giám sát chat** (Sales Manager) và **System Admin** đọc mọi hội thoại. Áp cho danh sách, nội dung tin nhắn, tệp đính kèm, tìm kiếm và thông báo tin mới; hội thoại không được đọc hiện như **không tồn tại**. Không nhắc tên (@) được người không có quyền đọc — muốn nhờ đồng nghiệp thì **chuyển hội thoại**. Kế toán, kho, Điều phối sản xuất vẫn **không có quyền chat** như hiện nay. Khách được chuyển sang Sale mới thì **Sale mới đọc được toàn bộ lịch sử**, **Sale cũ mất quyền đọc** (BR-16). Khách, báo giá, đơn **giữ như cũ**: mọi Sale vẫn xem ([18](../18-customer-information/README.md) BR-21). Lý do: hội thoại chứa giá đã trao đổi, file khách gửi và thông tin cá nhân người liên hệ; Sale không lo khách đó không cần đọc.
>
> ✅ Đã chốt 2026-12-03 (làm lại chat — [open-questions D85 – D106](../../open-questions/README.md); các điểm đánh dấu ⚠️ do **trưởng nhóm chốt 2026-12-03 theo yêu cầu chủ dự án, chờ chủ dự án xem lại**): **tên trạng thái** nói rõ đang chờ ai (§5); khách mở được **cuộc trò chuyện chung thứ hai** (⚠️ tối đa 3 cuộc đang mở) và thẻ ưu tiên rơi vào cuộc trò chuyện chung (§4.1); **"Chờ bộ phận khác" là câu hỏi nội bộ gửi đích danh một người** — người đó được báo và trả lời trên trang câu hỏi mà **không đọc hội thoại**; khách nhắn lại thì hội thoại về "Đang trao đổi" (BR-17); **chuyển quản lý** phải chọn một người giám sát, người đó được báo; người giám sát chỉ trả lời khách khi hội thoại chuyển cho mình hoặc chưa có agent, còn lại **Tiếp quản** trước (⚠️ BR-12); **gộp hội thoại** (⚠️ không tách lại — BR-18); **Nhắc tôi sau** (BR-19); ⚠️ **Sale mở lại** hội thoại đã kết thúc (§4.6 bước 18); **chuông cho nhân viên** (BR-20); bốn thẻ mới — **yêu cầu huỷ đơn**, **yêu cầu trả hàng**, **giao không thành công**, ⚠️ **tiến độ in** (§4.5, §4.6); "khách đang chờ trả lời" nghĩa là **chưa được trả lời**, kèm thời gian chờ (BR-21).

## 1. Mục đích (Purpose)

Kênh **hội thoại trực tiếp giữa khách sỉ và Sale phụ trách khách** ([18](../18-customer-information/README.md) §4.5) trên cổng khách hàng, để:

- tư vấn quy cách sản phẩm, hỏi hàng, đặt lại ([13](../13-catalog/README.md));
- nhận **yêu cầu báo giá từ bản thiết kế** khách tự làm trên app (thẻ yêu cầu báo giá) và trả lời câu hỏi về bản thiết kế (cách thiết kế, trạng thái duyệt, lý do bị trả lại) — việc thiết kế, gửi duyệt, duyệt nằm ở [12](../12-product-design/README.md), không làm qua chat;
- gửi **báo giá**, gửi **hợp đồng mua bán** của đơn ([14](../14-cart-and-order/README.md));
- gửi **thông tin chuyển khoản theo đợt thanh toán** của hợp đồng và **nhắc công nợ** ([15](../15-payment/README.md));
- gửi **mẫu in thử** của Đơn sản xuất để khách **duyệt mẫu in**, báo tiến độ sản xuất — kèm **thẻ tiến độ in** tự cập nhật theo các mốc của Đơn sản xuất (⚠️ §4.5) ([17](../17-order-management/README.md));
- gửi **thẻ "Đơn thiếu N thùng"** để khách **chọn hướng xử lý** khi đơn thiếu thùng sau khi release ([17](../17-order-management/README.md) §4.14);
- xử lý phát sinh sau bán: tình trạng giao, đổi / huỷ / trả hàng, khiếu nại giao hàng ([17](../17-order-management/README.md), [09](../../warehouse/09-shipping/README.md)) — yêu cầu huỷ, yêu cầu trả hàng và ca giao không thành công hiện thành **thẻ** trong hội thoại (§4.6, *✅ 2026-12-03*).

Chat **gắn ngữ cảnh (context-aware)**: mỗi hội thoại có thể tham chiếu **quy cách / SKU riêng của khách** *(✅ Chốt lại 2026-12-02: sàn hiển thị theo quy cách — chat mở từ trang quy cách gắn ngữ cảnh **quy cách**; ngữ cảnh sản phẩm chỉ còn ở hội thoại cũ)*, **bản thiết kế** hoặc **dự án thiết kế** của khách, **báo giá**, **đơn hàng**, **hợp đồng**, **Đơn sản xuất** (kèm vòng mẫu in) hoặc **hoá đơn điện tử** cụ thể, để Sale thấy ngay khách đang nói về việc gì. Hội thoại mở ra không gắn chứng từ nào là **cuộc trò chuyện chung** (§4.1).

---

## 2. Actor liên quan

| Actor | Vai trò |
|-------|---------|
| **Khách hàng sỉ (B2B Customer)** | Mở hội thoại trên cổng khách hàng (từ trang sản phẩm, mẫu thiết kế, báo giá, đơn, hợp đồng, hoặc nút "Chat với Sale"); **yêu cầu báo giá từ bản thiết kế** (hệ thống mở hội thoại kèm thẻ yêu cầu báo giá — [13](../13-catalog/README.md)); gửi câu hỏi, ảnh / file; nhận báo giá, hợp đồng, thông tin chuyển khoản, mẫu in thử; thao tác trên các thẻ hành động (chấp nhận báo giá, **duyệt mẫu in**, **chọn hướng xử lý thiếu thùng**). *(✅ 2026-12-03)* Mở **cuộc trò chuyện mới** về một chủ đề chung khác (bắt buộc ghi chủ đề; ⚠️ tối đa 3 cuộc chung đang mở); xem thẻ **yêu cầu huỷ đơn**, **yêu cầu trả hàng**, **giao không thành công**, **tiến độ in** (không có nút); từ hội thoại về một đơn, mở trang đơn để gửi yêu cầu huỷ / trả hàng |
| **Nhân viên Sale (Sales Staff)** | Trả lời, tư vấn (kể cả hướng dẫn khách tự thiết kế); **nhận yêu cầu báo giá từ bản thiết kế** và lập báo giá khi bản đã duyệt (yêu cầu cả dự án: khi mọi dòng đã duyệt; đóng yêu cầu treo kèm lý do); gửi báo giá, hợp đồng, thông tin chuyển khoản theo đợt, nhắc công nợ, **thẻ "Đơn thiếu N thùng"** (nhắc khách chọn, rồi **Thực hiện** hướng khách chọn — §4.7); báo khách tiến độ Đơn sản xuất (Điều phối sản xuất ghi nhận ở 17); tạo yêu cầu đổi / huỷ / trả; *(✅ 2026-12-03)* gửi **câu hỏi nội bộ** cho một người cụ thể (BR-17), **chuyển quản lý** cho một người giám sát được chọn, **gộp** hội thoại trùng việc (BR-18), **hẹn nhắc** (BR-19), ⚠️ **mở lại** hội thoại đã kết thúc trong thời hạn — trong module này gọi tắt là *agent*. Chỉ **chủ động mở** hội thoại với khách mình phụ trách hoặc đang lo thay; **nhận** hội thoại trong hàng chờ của khách chưa có người phụ trách — nhận xong thì thành người phụ trách (BR-12, BR-13) *(✅ 2026-11-28)*. Chỉ **đọc** hội thoại của khách mình phụ trách, đang lo thay, hội thoại mình đang được giao (khi còn mở), hoặc hội thoại của khách chưa có người phụ trách (BR-16) *(✅ Chốt lại 2026-11-29)* |
| **Người giữ quyền giám sát chat (Chat Supervision)** | Phân công hội thoại, giám sát SLA, tham gia khi cần escalate — là quyền gán cho Quản lý kinh doanh hoặc Sales Staff được chỉ định (xem [Role Registry](../../00-system-overview/README.md)); **đọc mọi hội thoại** (BR-16, *✅ 2026-11-29*). *(✅ 2026-12-03)* Nhận hội thoại **chuyển quản lý cho chính mình** (chuông); ⚠️ chỉ **trả lời khách** khi hội thoại đang chuyển cho mình hoặc chưa có agent, còn lại bấm **Tiếp quản** trước (BR-12); vẫn đổi trạng thái, giao / chuyển, gộp, gắn chứng từ, gửi câu hỏi nội bộ, ghi chú trên mọi hội thoại |
| **Quản lý kinh doanh (Sales Manager)** *(✅ 2026-11-28)* | Được báo khi có hội thoại vào hàng chờ của khách chưa có người phụ trách và khi một Sale nhận khách từ hàng chờ; **giao / đổi người phụ trách** khách ([18](../18-customer-information/README.md) §4.5) — hội thoại đang mở đi theo; chủ động mở hội thoại với mọi khách; đọc mọi hội thoại nhờ quyền giám sát chat (BR-16) |
| **Kế toán (Accountant)**, **Quản lý kho (Warehouse Manager)**, **Điều phối sản xuất (Production Coordinator)** | Không chat với khách, **không đọc hội thoại** (trừ khi giữ quyền giám sát chat) — *✅ Đã chốt 2026-11-29, giữ nguyên*. *(✅ Đã chốt 2026-12-03 — thay "agent chuyển câu hỏi bằng kênh nội bộ")* Nhận **câu hỏi nội bộ** agent gửi **đích danh** (đối soát tiền → Kế toán; nhập kho, xuất kho, kết quả giao → Quản lý kho; tiến độ sản xuất, mẫu in, ngày hoàn thành dự kiến, duyệt bản thiết kế của khách → Điều phối sản xuất): được báo trên **chuông**, mở **trang câu hỏi** chỉ hiện câu hỏi, người hỏi, khách (mã, tên) và chứng từ liên quan, **trả lời** ngay trên trang (BR-17). Cần quyền `chat-internal-requests` ([00 §2.3](../../00-system-overview/README.md)). Giá báo cho khách cần ý kiến → hỏi **Quản lý kinh doanh** (giảm quá ngưỡng so với giá tham chiếu thì Quản lý kinh doanh duyệt giá trong luồng báo giá, không qua chat — BR-04; *✅ Chốt lại 2026-11-20: không còn duyệt Đơn sản xuất, duyệt thiết kế chuyển cho Điều phối sản xuất*) |
| **Hệ thống (định tuyến & nhắc SLA)** | Định tuyến hội thoại tới Sale phụ trách khách hoặc người thay, không có thì vào hàng chờ (§4.1); chuyển hội thoại khi đổi người phụ trách, đưa về hàng chờ khi tài khoản Sale bị khoá; sinh **thẻ ngữ cảnh / thẻ hành động** từ chứng từ, gồm **thẻ yêu cầu báo giá** khi khách yêu cầu báo giá và cập nhật trạng thái bản thiết kế trên thẻ (từng dòng với thẻ nhiều dòng); **báo Sale** khi yêu cầu cả dự án đủ điều kiện báo giá; nhắc SLA; lưu lịch sử. *(✅ 2026-12-03)* Gửi **chuông cho nhân viên** (BR-20); **đánh thức** hội thoại hẹn nhắc khi tới giờ (BR-19); đăng và **cập nhật tại chỗ** thẻ yêu cầu huỷ, yêu cầu trả hàng, giao không thành công, tiến độ in |

> ⚠️ Giả định: phạm vi là **chat 1–1 khách sỉ ↔ Sale trong cổng khách hàng**. Tích hợp kênh ngoài (Facebook Messenger, Zalo, email) và chatbot AI là phạm vi sau — xem [open-questions F1, F2](../../open-questions/README.md).

---

## 3. Input / Output

### Input

| Trường | Mô tả | Bắt buộc |
|--------|-------|----------|
| Người khởi tạo | Khách (từ trang sản phẩm, mẫu thiết kế, báo giá, đơn, hợp đồng, nút "Chat với Sale", hoặc **"Yêu cầu báo giá"** trên bản thiết kế / gửi duyệt kèm yêu cầu báo giá trong dự án, **"Yêu cầu báo giá cả dự án"** / **"Gửi duyệt cả bộ"** kèm yêu cầu báo giá trên dự án) hoặc Sale (chủ động). *(✅ 2026-12-03)* Khách mở **cuộc trò chuyện mới** (không gắn chứng từ) phải nhập **chủ đề** 3–120 ký tự | Có |
| Ngữ cảnh đính kèm | Một hoặc nhiều trong 9 loại: sản phẩm / **quy cách** (*✅ Chốt lại 2026-12-02*: khách mở chat từ trang quy cách trên sàn gắn ngữ cảnh quy cách — chỉ quy cách đang trên sàn, nhãn "tên sản phẩm · tên quy cách"; Sale gắn sản phẩm), SKU riêng của khách ([13](../13-catalog/README.md)), bản thiết kế, dự án thiết kế ([12](../12-product-design/README.md)), báo giá, đơn hàng, hợp đồng ([14](../14-cart-and-order/README.md)), Đơn sản xuất kèm vòng mẫu in ([17](../17-order-management/README.md)), hoá đơn điện tử ([21](../21-e-invoice/README.md)) — chỉ chứng từ thuộc đúng khách; chứng từ gắn đầu tiên là chứng từ chính. *(✅ 2026-12-03)* Sale **gắn thêm** được cả 9 loại, tìm theo mã / tên | Không |
| **Câu hỏi nội bộ** *(✅ 2026-12-03)* | Người được hỏi (một người giữ quyền `chat-internal-requests`, không phải chính mình), câu hỏi (≤ 2.000 ký tự), chứng từ liên quan của hội thoại (tuỳ chọn) — BR-17 | Khi chuyển "Chờ bộ phận khác" |
| **Người nhận chuyển quản lý** *(✅ 2026-12-03)* | Một người giữ quyền giám sát chat đang làm, kèm **lý do** (≤ 1.000 ký tự) | Khi chuyển quản lý |
| **Hẹn nhắc** *(✅ 2026-12-03)* | Thời điểm nhắc, từ 5 phút tới 30 ngày sau (BR-19) | Khi hẹn nhắc |
| **Thiếu thùng của đơn** | Của đơn đang treo `INVENTORY` vì thiếu thùng không phân bổ lại được: đợt giao, SKU, số thùng thiếu, các hướng làm được và hệ quả tiền / ngày — dữ liệu cho thẻ "Đơn thiếu N thùng" ([17](../17-order-management/README.md) §4.14) | Khi gửi thẻ thiếu thùng |
| Vòng mẫu in | Của Đơn sản xuất `Sample Pending`: số vòng, **ảnh / video mẫu** Điều phối sản xuất tải lên, ngày gửi mẫu vật (nếu có) — dữ liệu cho thẻ duyệt mẫu in ([17](../17-order-management/README.md)) | Khi hệ thống đăng thẻ duyệt mẫu in |
| **Yêu cầu báo giá** | Khi khách yêu cầu báo giá từ bản thiết kế ([13](../13-catalog/README.md)): bản thiết kế, SKU riêng (nếu đã sinh), **trạng thái bản thiết kế** (`Pending Review` / `Approved` — [12](../12-product-design/README.md)), **số thùng mong muốn** (gợi ý), **ngày giao mong muốn** (nếu có) — dữ liệu cho thẻ yêu cầu báo giá. **Cả dự án**: tên dự án, nhiều dòng (bản thiết kế, SKU riêng nếu đã sinh, **trạng thái từng bản** — `Pending Review` / `Draft` bị trả lại kèm lý do / `Approved`, số thùng mong muốn từng dòng), một ngày giao mong muốn chung | Khi khách yêu cầu báo giá |
| Nội dung tin nhắn | Chữ, ảnh, file (ảnh tham khảo, ảnh sản phẩm lỗi, file hợp đồng đã ký), link | Có |
| Thông tin khách | Hồ sơ từ [18 Customer Information](../18-customer-information/README.md) | Có (khách đã đăng nhập) |

### Output

| Kết quả | Dùng bởi |
|---------|----------|
| **Hội thoại (conversation / thread)** — lịch sử tin nhắn, người tham gia, ngữ cảnh, trạng thái | Sale, khách, người giám sát chat |
| **Thẻ hành động** trong hội thoại: **yêu cầu báo giá** (bản thiết kế, trạng thái, số thùng mong muốn, ngày giao mong muốn; **nhiều dòng** khi yêu cầu cả dự án, mỗi dòng có trạng thái, thẻ hiện "đã duyệt x/y"; Sale **Lập báo giá** khi bản `Approved` — với thẻ nhiều dòng, khi mọi dòng `Approved`), báo giá (khách chấp nhận đúng số thùng Sale đã báo — không sửa số lượng, *✅ chốt lại 2026-12-01*, [14](../14-cart-and-order/README.md) BR-40 — / yêu cầu sửa), hợp đồng gửi khách, thông tin chuyển khoản theo đợt, nhắc công nợ, **duyệt mẫu in** (ảnh / video mẫu; Duyệt / Yêu cầu in lại kèm ghi chú), **"Đơn thiếu N thùng"** (khách chọn một trong ba hướng — *✅ Chốt lại 2026-11-29*, không có huỷ đơn; Sale Thực hiện), **hoá đơn** (chỉ xem / tải hoá đơn đã phát hành); *(✅ 2026-12-03)* **yêu cầu huỷ đơn**, **yêu cầu trả hàng**, **giao không thành công**, ⚠️ **tiến độ in** — chỉ xem, không có nút cho khách (§4.5, §4.6) | Khách, Sale; chứng từ ở 14, 15, 17, 21 |
| **Thông báo "đủ điều kiện báo giá"** — khi bản cuối cùng của yêu cầu báo giá cả dự án được duyệt | Sale |
| **Hành động phát sinh**: báo giá lập từ thẻ yêu cầu báo giá, báo giá, kết quả duyệt mẫu in, **hướng xử lý thiếu thùng khách chọn** và thao tác Sale thực hiện theo đó, yêu cầu đổi / huỷ / trả | 14, 17 |
| **Ghi chú nội bộ (internal note)** — chỉ nhân viên thấy | Sale, người giám sát chat |
| **Câu hỏi nội bộ (internal question)** và câu trả lời — hiện thành ghi chú nội bộ trong hội thoại; **trang câu hỏi** cho người được hỏi *(✅ 2026-12-03)* | Sale, người được hỏi, người giám sát chat |
| **Chuông cho nhân viên** (BR-20) *(✅ 2026-12-03)* | Agent, người giám sát chat, người được hỏi, người được nhắc tên |
| **Hộp thư của Sale**: hội thoại khách đang chờ trả lời, đang chờ ai, chờ bao lâu (BR-21) *(✅ 2026-12-03)* | Sale, người giám sát chat |
| **Chỉ số:** thời gian phản hồi đầu (FRT), thời gian xử lý, mức hài lòng (CSAT) | Người giám sát chat, báo cáo |
| **Lịch sử tương tác** gắn hồ sơ khách và chứng từ ngữ cảnh | [18 Customer Information](../18-customer-information/README.md), 12, 14, 17 |

---

## 4. Luồng nghiệp vụ từng bước (Step-by-step)

### 4.1. Mở hội thoại & định tuyến

1. **Khởi tạo** — khách bấm "Chat với Sale" (hoặc "Yêu cầu báo giá", gửi duyệt kèm yêu cầu báo giá, "Đặt lại") từ một trang; hệ thống tạo hội thoại và đính **ngữ cảnh** của trang đó. Sale cũng có thể chủ động mở hội thoại với khách, gắn ngữ cảnh chứng từ (luôn là hội thoại mới).

   *(✅ Đã chốt 2026-12-03 — [open-questions D87](../../open-questions/README.md))* Một khách có thể có **nhiều hội thoại mở** cùng lúc:

   | Khách bấm | Hệ thống |
   |-----------|----------|
   | "Chat với Sale" trên trang một chứng từ | Dùng lại hội thoại đang mở **về đúng chứng từ đó**; chưa có thì mở mới |
   | "Chat với Sale" không kèm chứng từ (nút nổi) | Dùng lại **cuộc trò chuyện chung** đang mở mới nhất và báo khách "Đang tiếp tục cuộc trò chuyện «chủ đề»", kèm lối **"Bắt đầu cuộc trò chuyện mới"**; chưa có thì mở mới |
   | **"Cuộc trò chuyện mới"** (trên danh sách cuộc trò chuyện) | Luôn mở **cuộc trò chuyện chung mới**, **bắt buộc chủ đề** (3–120 ký tự) |

   **Cuộc trò chuyện chung** là hội thoại **mở ra không gắn chứng từ nào**; tính chất này ghi một lần lúc mở, **không đổi** khi thẻ hay Sale gắn thêm chứng từ sau đó. ⚠️ Mỗi khách **tối đa 3 cuộc trò chuyện chung đang mở** (cấu hình; 0 = không giới hạn); quá giới hạn thì hệ thống từ chối ("Bạn đang có 3 cuộc trò chuyện chưa xong") và liệt kê các cuộc đang mở để khách tiếp tục — trưởng nhóm chốt 2026-12-03 theo yêu cầu chủ dự án, chờ chủ dự án xem lại ([open-questions D87](../../open-questions/README.md)). Hội thoại đã kết thúc không bao giờ được dùng lại cho tin hay thẻ mới.
2. **Định tuyến (routing)** *(✅ Chốt lại 2026-11-28 — thay thứ tự "Sale phụ trách chứng từ ngữ cảnh → Sale đã chăm sóc khách gần nhất → hàng đợi chung")* — hệ thống gán agent theo quy tắc **"ai lo khách này hôm nay"** của hồ sơ khách ([18](../18-customer-information/README.md) §4.5 bước 15):

   | Trường hợp | Giao cho |
   |------------|----------|
   | Khách **có** người phụ trách đang làm | **Người phụ trách**, hoặc **người thay** nếu người phụ trách đang trong lịch nghỉ phép. Kể cả khi khách hỏi về báo giá, hợp đồng, đơn hay Đơn sản xuất do người khác gửi (người thay gửi, hoặc Sale cũ gửi trước khi khách được chuyển): **một khách, một đầu mối**; người gửi vẫn được ghi trên chứng từ |
   | Khách **chưa có** người phụ trách (khách mới Manager chưa giao, hoặc Sale cũ đã nghỉ mà chưa giao lại) | **Hàng chờ** (`Queued`): Sales Manager được báo và phân công, hoặc một Sale bấm **Nhận** — Sale nhận thành người phụ trách của khách (BR-13) |
   | Người phụ trách / người thay / Sales Manager **chủ động mở** hội thoại | Mở được; người phụ trách hoặc người thay mở thì hội thoại giao cho chính họ |
   | Sale **khác** chủ động mở hội thoại với khách **đã có chủ** | **Bị chặn**: "Khách này do [A] phụ trách. Nhờ A hoặc Sales Manager". ~~Sale đó vẫn **xem** được hội thoại của khách~~ — *✅ Chốt lại 2026-11-29:* Sale đó **không đọc** được hội thoại của khách (BR-12, BR-16) |

   Bước "Sale đã chăm sóc khách gần nhất" bỏ đi: người phụ trách đã thay vai trò đó và rõ ràng hơn. Với Đơn sản xuất, hội thoại cũng về người phụ trách khách (Điều phối sản xuất không chat với khách).

   **Thẻ do hệ thống sinh rơi vào hội thoại nào** *(✅ Đã chốt 2026-12-03 — [open-questions D88](../../open-questions/README.md))*: (1) hội thoại đang mở về **đúng chứng từ** của thẻ → (2) hội thoại đang mở về **chứng từ liên quan** (thẻ hợp đồng, chuyển khoản, mẫu in, hoá đơn, sau bán → đơn của nó) → (3) **cuộc trò chuyện chung** đang mở mới nhất của khách → (4) hội thoại đang mở có hoạt động gần nhất, bất kể chủ đề (⚠️ giữ bước này — trưởng nhóm chốt 2026-12-03 theo yêu cầu chủ dự án, chờ chủ dự án xem lại; phương án khác: bỏ bước 4, luôn mở hội thoại mới) → (5) hệ thống **mở hội thoại mới**, định tuyến như trên. Thẻ rơi vào không đổi trạng thái hội thoại; thẻ gắn chứng từ của nó vào hội thoại nhưng cuộc trò chuyện chung **vẫn là chung**. Hội thoại hệ thống mở chỉ để mang thẻ **không chạy đồng hồ SLA** cho tới khi khách hỏi, trừ thẻ yêu cầu báo giá.
3. **Chờ & phản hồi** — ngoài giờ / Sale không trực tuyến: hiển thị thời gian phản hồi dự kiến; tin nhắn được giữ trong hội thoại, khách nhận thông báo khi Sale trả lời. Trong giờ: agent nhận thông báo, mở hội thoại thấy ngữ cảnh + hồ sơ khách + lịch sử. *(✅ 2026-12-03)* Agent nhận **chuông** khi hội thoại được giao cho mình và khi khách nhắn lúc mình không trực tuyến (BR-20). Người phụ trách trả lời trễ SLA (kể cả khi đi vắng mà quên lập người thay) → người giám sát chat **và agent** được cảnh báo, người giám sát chuyển hội thoại; Sales Manager có thể đổi luôn người phụ trách (BR-09).

   **Khi người phụ trách đổi** *(✅ 2026-11-28)* — Sales Manager đổi người phụ trách khách (đổi lẻ, chuyển hàng loạt, duyệt yêu cầu đổi Sale — [18](../18-customer-information/README.md) §4.5, §4.7): mọi hội thoại **đang mở** của khách chuyển sang người mới, kèm **ghi chú nội bộ** "Chuyển từ A sang B: lý do"; khách nhận **một tin hệ thống** "Từ nay anh/chị được [B] hỗ trợ" (Manager tắt được khi đổi nội bộ) (BR-14). *(✅ 2026-11-29)* Từ lúc đổi, **B đọc được toàn bộ lịch sử** hội thoại của khách, kể cả hội thoại đã đóng; **A mất quyền đọc** — trừ khi A vẫn là người đang lo thay của khách hoặc giữ quyền giám sát chat (BR-16); màn chat đang mở của A **ngừng nhận tin của khách đó ngay**.

   **Khi tài khoản Sale bị khoá / vô hiệu hoá** *(✅ 2026-11-28)* — hội thoại đang mở của người đó **về hàng chờ**, đánh dấu **ưu tiên cao**; Sales Manager được báo kèm số hội thoại cần giao; khách của người đó sang "Cần giao người phụ trách" ([18](../18-customer-information/README.md) BR-18). Một Sale nhận hội thoại thì thành người phụ trách của khách (BR-13).

> ⚠️ Giả định: giờ làm việc và mục tiêu FRT do người giám sát chat cấu hình. Xem [open-questions F3](../../open-questions/README.md).

### 4.2. Tư vấn & yêu cầu báo giá từ bản thiết kế

4. Hai bên nhắn tin, gửi ảnh / file. Agent có thể gửi **link quy cách / SKU riêng của khách** ([13](../13-catalog/README.md)) và **gắn chứng từ** của khách vào hội thoại — cả 9 loại ở §3, tìm theo mã / tên (*✅ 2026-12-03*, BR-02).
5. **Yêu cầu báo giá từ bản thiết kế** — khách bấm **"Yêu cầu báo giá"** trên bản `Approved` ([13](../13-catalog/README.md)) → hệ thống mở hội thoại gắn ngữ cảnh bản thiết kế và sinh **thẻ yêu cầu báo giá**: bản thiết kế, SKU riêng (nếu đã sinh), **trạng thái bản thiết kế**, số thùng mong muốn, ngày giao mong muốn.
   - Bản `Approved` → agent bấm **Lập báo giá** trên thẻ: báo giá `Draft` điền sẵn SKU riêng; ngày giao mong muốn → ngày giao khách yêu cầu; số thùng khách nêu chỉ là gợi ý ([14](../14-cart-and-order/README.md) BR-22).
   - Bản còn `Pending Review` → thẻ hiện "chờ duyệt thiết kế", agent **chưa lập báo giá** được; thẻ tự cập nhật khi Điều phối sản xuất duyệt (SKU riêng sinh) hoặc trả lại bản thiết kế ([12](../12-product-design/README.md)).
   - **Yêu cầu báo giá cả dự án** — khách bấm **"Yêu cầu báo giá cả dự án"** trên một dự án thiết kế, hoặc **gửi duyệt theo dự án** kèm yêu cầu báo giá ([13](../13-catalog/README.md) §4.6, [12](../12-product-design/README.md) §4.10–§4.11) → hệ thống mở **một hội thoại** gắn ngữ cảnh dự án và sinh **thẻ yêu cầu báo giá nhiều dòng**: tên dự án; mỗi dòng một bản thiết kế với số thùng mong muốn và **trạng thái hiện tại** — `Pending Review` ("chờ duyệt thiết kế"), `Draft` bị trả lại (kèm lý do) hoặc `Approved` (kèm SKU riêng); một ngày giao mong muốn chung; chỉ báo **"đã duyệt x/y"**.
     - Còn dòng chưa `Approved` → agent **chưa lập báo giá** được, không báo giá một phần; từng dòng tự cập nhật khi Điều phối sản xuất duyệt hoặc trả lại bản đó.
     - Bản cuối cùng được duyệt → hệ thống **báo Sale** yêu cầu đã **đủ điều kiện báo giá**; agent bấm **Lập báo giá** → **một báo giá `Draft`** điền sẵn mọi SKU riêng của thẻ ([14](../14-cart-and-order/README.md) BR-22).
     - Khách bỏ dòng (trước khi có báo giá) → thẻ hiện danh sách mới, Sale được báo; bỏ hết dòng, hoặc khách xoá hết các bản trong thẻ → yêu cầu đóng. Đã có báo giá từ thẻ thì khách không sửa yêu cầu nữa ([12](../12-product-design/README.md) BR-25.4, BR-25.5, BR-25.7).
     - Yêu cầu treo (bản bị trả lại mà khách không sửa tiếp) → agent **đóng yêu cầu kèm lý do** (bắt buộc); khách cũng tự đóng được ([12](../12-product-design/README.md) BR-25.3).

   > ⚠️ Giả định: bản thiết kế bị trả lại sau khi gửi duyệt kèm yêu cầu báo giá thì thẻ yêu cầu báo giá **vẫn mở**, hiện trạng thái `Draft` kèm lý do trả lại; khách sửa và gửi duyệt lại thì thẻ tiếp tục theo bản đó, không cần gửi yêu cầu mới. Khách xoá bản nháp (`Archived`) thì thẻ đóng. Xem [open-questions B40](../../open-questions/README.md).
6. **Thiết kế không làm qua chat** — agent tư vấn cách thiết kế, giải thích lý do bản bị trả lại; khách **tự** sửa, gửi duyệt, tạo bản sửa trên app ([12](../12-product-design/README.md)). Agent không nhận file mẫu để thiết kế hộ, không tạo bản thiết kế hay bản sửa thay khách (BR-05).

### 4.3. Báo giá, đơn & hợp đồng

7. Agent lập **báo giá** ([14](../14-cart-and-order/README.md)) và gửi **thẻ báo giá** vào hội thoại. Khách bấm **Chấp nhận** hoặc **Yêu cầu sửa** ngay trên thẻ — cùng thao tác như trên trang báo giá ở cổng.
8. Từ báo giá đã chấp nhận, agent tạo **đơn hàng** và **hợp đồng mua bán** ([14](../14-cart-and-order/README.md)), gửi **thẻ hợp đồng** (file hợp đồng, lịch các đợt thanh toán) cho khách. *(✅ Đã chốt 2026-11-28)* Thẻ phản ánh trạng thái hợp đồng, gồm **`Customer Signed` — Khách đã ký, chờ công ty ký**, và dẫn tới hợp đồng trên cổng: khách **Yêu cầu chỉnh sửa** kèm lý do khi `Sent`, hoặc ký bằng OTP email / tải PDF đã ký lên; công ty ký sau ở trang quản trị mới → `Signed`. Khách vẫn có thể gửi file **hai bên đã ký** (bản scan hoặc PDF có chữ ký số) qua chat; agent ghi nhận file đó lên hợp đồng, hệ thống kiểm tra và lưu kết quả. Chat không thay bước xác minh OTP hay quyền ký phía công ty ([14](../14-cart-and-order/README.md) BR-27 – BR-32).

> ✅ Đã chốt 2026-11-05: "khách chấp nhận báo giá qua chat" nghĩa là khách bấm **Chấp nhận** trên thẻ báo giá trong hội thoại. Agent **không** tự đánh dấu chấp nhận thay khách dựa trên tin nhắn chữ. Xem [open-questions](../../open-questions/README.md).

### 4.4. Thanh toán theo đợt & công nợ

9. Khi một **đợt thanh toán** của hợp đồng đến hạn (`Due`), agent gửi **thẻ thông tin chuyển khoản** cho đợt đó: tài khoản nhận của doanh nghiệp, số tiền đợt, nội dung chuyển khoản (mã hợp đồng + mã đợt), hạn thanh toán, kèm **mã VietQR** chứa sẵn các thông tin đó để khách quét bằng ứng dụng ngân hàng và chuyển khoản — không phải cổng thanh toán ([15](../15-payment/README.md)) *(✅ Cập nhật 2026-11-15)*.
10. Đợt quá hạn hoặc công nợ phải thu sắp / đã quá hạn: agent gửi **nhắc công nợ** kèm thẻ thông tin chuyển khoản. Việc ghi nhận tiền về (phiếu thu theo đợt) do Kế toán làm ở [15](../15-payment/README.md); chat không ghi nhận thanh toán.

### 4.5. Duyệt mẫu in & tiến độ sản xuất

11. Khi Đơn sản xuất của đơn khách ở `Sample Pending` ([17](../17-order-management/README.md)), Điều phối sản xuất tải **ảnh / video mẫu in thử** lên vòng mẫu ở 17 *(cập nhật 2026-11-07)*; vòng mẫu chờ khách thì **hệ thống tự đăng thẻ duyệt mẫu in** vào hội thoại gắn ngữ cảnh Đơn sản xuất *(sửa 2026-12-03 cho khớp code: Sale không bấm gửi)*. Thẻ hiện: SKU riêng, số vòng, ảnh / video mẫu, ngày gửi mẫu vật (nếu đã gửi mẫu vật cho khách), kết quả các vòng trước.
12. Khách bấm ngay trên thẻ — cùng thao tác như ở mục mẫu thiết kế của tôi ([13](../13-catalog/README.md)):
    - **Duyệt** → Đơn sản xuất sang `In Production`;
    - **Yêu cầu in lại** kèm **ghi chú** (bắt buộc) → Điều phối sản xuất mở vòng mẫu mới và ghi lý do in lại ở [17](../17-order-management/README.md).

    Thẻ cập nhật kết quả dù khách thao tác trên thẻ hay trên sàn.
13. Khách nhắn rằng cần **sửa thiết kế** (đổi logo, màu, nội dung — không phải lỗi in) → agent hướng dẫn khách tự **tạo bản sửa** từ bản `Approved` trong mục mẫu thiết kế của tôi ([13](../13-catalog/README.md)) và gửi duyệt ([12](../12-product-design/README.md)); bản sửa được duyệt sinh SKU riêng mới, agent đổi SKU dòng đơn theo [17](../17-order-management/README.md); thẻ duyệt mẫu in không dùng để sửa thiết kế.
14. **Tiến độ in** *(⚠️ trưởng nhóm chốt 2026-12-03 theo yêu cầu chủ dự án, chờ chủ dự án xem lại — [open-questions D101](../../open-questions/README.md))* — khi Đơn sản xuất của đơn khách được gửi cho đơn vị sản xuất, hệ thống đăng **thẻ "Tiến độ in đợt N đơn X"** vào hội thoại (ngữ cảnh Đơn sản xuất, liên quan đơn) và **cập nhật tại chỗ** theo các mốc: **đã đặt in → chờ duyệt mẫu → đang in → đã về một phần → đã về đủ**, hoặc **đã dừng**. Thẻ hiện ngày hoàn thành dự kiến, số thùng đặt và số thùng đã về; **không** hiện đơn vị sản xuất hay chi phí ([17](../17-order-management/README.md) BR-36); không có nút. Mỗi Đơn sản xuất một thẻ. Sale vẫn báo khách bằng tin nhắn khi cần (ví dụ trễ — do Điều phối sản xuất ghi nhận ở [17](../17-order-management/README.md)); Sale theo dõi trên màn **"Tiến độ đơn của khách"** (chỉ đọc) và mở thẳng hội thoại của đúng khách từ đó ([17](../17-order-management/README.md) §4.12 bước 47a, *✅ 2026-11-29*).

### 4.6. Sau bán, escalate & kết thúc

15. **Hỗ trợ sau bán** — khách nhắn về đơn đang giao / bị lỗi: agent tra [Order Management](../17-order-management/README.md), báo trạng thái đơn. Khách muốn **huỷ / trả hàng**: trong hội thoại về một đơn, khách có lối **"Yêu cầu huỷ / trả hàng cho đơn này"** mở trang đơn ở cổng, nơi có hộp gửi yêu cầu ([17](../17-order-management/README.md) §4.8, §4.10) *(✅ 2026-12-03)*; Sale cũng huỷ đơn thay khách ở trang đơn. Khách hỏi hoá đơn: agent gửi **thẻ hoá đơn** của hoá đơn đã phát hành (số, ký hiệu, ngày lập, tổng có thuế, link tải XML / PDF) — hoá đơn lập theo từng lần giao thành công ([21](../21-e-invoice/README.md)); Sale xem và gửi được hoá đơn của khách mình phụ trách / đang lo thay / chưa có người phụ trách ([21](../21-e-invoice/README.md) BR-13, *✅ 2026-11-29*); chat không phát hành hay sửa hoá đơn. Khách muốn đổi thiết kế của đơn đã chốt: đi theo quy trình thay đổi đơn ở [17](../17-order-management/README.md) (chỉ khi Đơn sản xuất liên quan chưa `In Production`).

    *(✅ Đã chốt 2026-12-03 — [open-questions D100](../../open-questions/README.md))* Việc sau bán hiện thành **thẻ** trong hội thoại về đơn (rơi theo §4.1 bước 2), do hệ thống đăng và **cập nhật tại chỗ** — mỗi chứng từ **một thẻ**, không đăng lại mỗi lần đổi. Thẻ **không có nút cho khách**: quyết định thuộc [17](../17-order-management/README.md) (BR-03). Nhân viên thấy lối mở đúng mục của trang đơn (theo quyền), khách thấy lối tới trang đơn. Hội thoại hệ thống mở để mang các thẻ này không chạy đồng hồ SLA.

    | Thẻ | Đăng khi | Cập nhật khi | Khách thấy |
    |-----|----------|--------------|------------|
    | **Yêu cầu huỷ đơn** | Khách gửi yêu cầu huỷ ([17](../17-order-management/README.md) §4.8 bước 28) | Sale duyệt / từ chối; yêu cầu hết hiệu lực; đơn bị huỷ | Trạng thái (chờ quyết / đã duyệt / từ chối / hết hiệu lực), lý do, ghi chú quyết định, số tiền giữ lại (phí huỷ) |
    | **Yêu cầu trả hàng** | Khách gửi yêu cầu trả hàng ([17](../17-order-management/README.md) §4.10) | Duyệt (RMA, hạn gửi hàng), từ chối, kho nhận hàng trả, chờ hoàn tiền, hoàn tất, đóng | Mã RMA, trạng thái, hạn gửi hàng, từng dòng (SKU, số yêu cầu, số được duyệt), số tiền đã hoàn |
    | **Giao không thành công** | Mở ca giao thất bại ([17](../17-order-management/README.md) §4.15 bước 62) | Sale quyết giao lại, đã giao lại, rút quyết định (về chờ), chấm dứt | Mã shipment, trạng thái ca, lý do, cách giao lại (riêng / kèm đợt), phí giao lại, mã shipment giao lại — **không** có ghi chú nội bộ, danh sách thùng |

    Sale huỷ đơn thẳng (không qua yêu cầu huỷ) → hệ thống đăng **thẻ trạng thái đơn** "Đã huỷ".
16. **Chờ bộ phận khác — câu hỏi nội bộ** *(✅ Đã chốt 2026-12-03 — thay "agent chuyển nội bộ, hội thoại sang `Waiting on Internal`" (một dấu đánh dấu không gửi gì cho ai) — [open-questions D89](../../open-questions/README.md))* — câu hỏi cần Kế toán / Quản lý kho / Điều phối sản xuất / Quản lý kinh doanh / một đồng nghiệp trả lời (BR-17):
    - **Hỏi** — agent đang giữ hội thoại (hoặc người giám sát chat) gửi **câu hỏi nội bộ** cho **một người cụ thể** giữ quyền `chat-internal-requests` (không hỏi chính mình), kèm chứng từ liên quan của hội thoại (tuỳ chọn). Hệ thống lưu câu hỏi, ghi **ghi chú nội bộ** "Đã hỏi [tên]: …" trong hội thoại và chuyển hội thoại sang **Chờ bộ phận khác** (`Waiting on Internal`); đang ở trạng thái đó thì chỉ thêm câu hỏi. Hỏi được nhiều người cùng lúc; mỗi người một câu đang mở trong một hội thoại.
    - **Người được hỏi** nhận **chuông**, mở **trang câu hỏi** — chỉ thấy câu hỏi, người hỏi, khách (mã, tên) và chứng từ liên quan (mở được nếu có quyền); **không thấy hội thoại** (BR-16). Người đó vốn đọc được hội thoại (đồng nghiệp Sale, quản lý) thì có thêm lối "Mở hội thoại".
    - **Trả lời** — chỉ người được hỏi, trên trang câu hỏi: câu trả lời thành ghi chú nội bộ trong hội thoại (đứng tên người trả lời), người hỏi nhận chuông; **hết câu hỏi đang mở** thì hội thoại về **Đang trao đổi**.
    - **Rút** — người hỏi, agent đang giữ hoặc người giám sát rút câu hỏi; người được hỏi được báo. Hội thoại **đã giải quyết** thì các câu hỏi còn mở tự rút.
    - **Khách nhắn** trong lúc chờ → hội thoại về **Đang trao đổi** ngay; câu hỏi vẫn mở, dòng hội thoại hiện "1 câu hỏi nội bộ đang chờ".

    ⚠️ Câu hỏi chỉ gửi **một người**, không gửi cả nhóm (ví dụ "phòng Kế toán"), và hệ thống **không tự nhắc** người được hỏi khi chờ lâu (thời gian chờ hiện cho agent và người giám sát — BR-21) — trưởng nhóm chốt 2026-12-03 theo yêu cầu chủ dự án, chờ chủ dự án xem lại ([open-questions D90, D91](../../open-questions/README.md)).
17. **Chuyển quản lý (escalate)** *(✅ Đã chốt 2026-12-03 — [open-questions D92](../../open-questions/README.md))* — vấn đề vượt thẩm quyền (ví dụ bồi thường; giá trên báo giá không phải escalate — giảm quá ngưỡng thì báo giá qua bước duyệt giá của 14, BR-04): agent chọn **một người giám sát chat** đang làm (hệ thống chọn sẵn một người) và **ghi lý do** → hội thoại **Chờ quản lý xử lý** (`Escalated`), ghi người nhận và thời điểm; người đó nhận **chuông** — "«Tên» sẽ nhận và xử lý tiếp". Người giám sát đưa hội thoại về **Đang trao đổi** hoặc **Đã giải quyết** thì agent được báo. Trong lúc chờ quản lý, agent đang được giao **vẫn trả lời khách** được; khách nhắn không đổi trạng thái này. **Ai trả lời khách** (⚠️ BR-12, [open-questions D93](../../open-questions/README.md)): agent đang được giao; người giám sát chỉ khi hội thoại đang chuyển cho chính mình (hội thoại chuyển quản lý trước 2026-12-03, không ghi người nhận: mọi người giám sát) hoặc chưa có agent — còn lại bấm **Tiếp quản** (giao hội thoại cho chính mình) rồi trả lời.
18. **Kết thúc & đánh giá** — agent đánh dấu **Đã giải quyết**; gửi khảo sát CSAT; câu hỏi nội bộ còn mở tự rút. Hội thoại **mở lại (reopen)** được nếu khách nhắn tiếp hoặc bấm "Mở lại" trong **thời hạn mở lại** (mặc định 14 ngày); quá hạn thì khách bấm "Mở lại cuộc trò chuyện" để mở **hội thoại mới nối tiếp**, mang theo chứng từ cũ, định tuyến lại cho người phụ trách hiện tại. **Tự đóng** chỉ áp cho hội thoại **Chờ khách phản hồi** khi khách im lặng **7 ngày lịch** (⚠️ ngày lịch, không phải ngày làm việc như hai đồng hồ SLA — [open-questions D105](../../open-questions/README.md)); hội thoại để ở trạng thái khác không tự đóng, chỉ bị cảnh báo quá hạn (BR-09).

    ⚠️ **Sale mở lại** *(trưởng nhóm chốt 2026-12-03 theo yêu cầu chủ dự án, chờ chủ dự án xem lại — thay "chỉ khách mở lại" — [open-questions D97](../../open-questions/README.md))*: agent đang lo khách (hoặc người giám sát chat) bấm **Mở lại** trên hội thoại `Resolved` / `Auto-Closed` còn trong thời hạn → hội thoại về **Đang trao đổi** (qua `Reopened`), đồng hồ giải quyết **không** chạy lại, phiếu CSAT còn mở bị đóng. Quá hạn hoặc đã **Đã đóng hẳn** → **"Tiếp tục trong hội thoại mới"**: hội thoại mới nối tiếp, mang theo chứng từ cũ, giao cho chính Sale đó khi Sale được mở hội thoại với khách (BR-12).
19. **Lưu vết** — toàn bộ hội thoại + hành động gắn vào [hồ sơ khách](../18-customer-information/README.md) và vào chứng từ ngữ cảnh (bản thiết kế, báo giá, đơn, hợp đồng, Đơn sản xuất).


### 4.7. Thẻ "Đơn thiếu N thùng" *(✅ Đã chốt 2026-11-28)*

20. **Gửi** — đơn của khách đang treo `INVENTORY` vì thiếu thùng mà Quản lý kho không phân bổ lại được ([17](../17-order-management/README.md) §4.14, [07](../../warehouse/07-picking/README.md) §4.4 bước 11). Agent đang được giao hội thoại (BR-12) bấm **"Gửi thẻ thiếu thùng"** trong hội thoại hoặc trên trang đơn; hệ thống lập thẻ từ đơn và gửi vào hội thoại gắn ngữ cảnh đơn. Thẻ hiện: tiêu đề "Đơn thiếu N thùng", mã đơn, đợt giao (cửa sổ giao hiệu lực), mỗi SKU thiếu (số thùng của đợt, đã có, thiếu), **các hướng làm được** kèm hệ quả tiền và ngày giao (hướng chờ sản xuất ghi **ngày giao dự kiến** — [17](../17-order-management/README.md) §4.14 bước 56), lời nhắn tuỳ chọn của agent. Không hiện lý do nội bộ, mã LPN, vị trí, ghi chú nội bộ (BR-07). Hội thoại sang `Waiting on Customer`.
21. **Khách chọn** — khách bấm một hướng ngay trên thẻ (hoặc trên trang đơn ở cổng — [17](../17-order-management/README.md) §5.2), xác nhận, kèm lời nhắn tuỳ chọn → thẻ hiện "Khách đã chọn: …" và thời điểm; agent được báo. Lựa chọn trên thẻ là bằng chứng khách đồng ý — agent không cần đính tin nhắn hay file khác; lựa chọn **chờ sản xuất** cũng là bằng chứng để dời cửa sổ giao tới ngày dự kiến trên thẻ ([17](../17-order-management/README.md) BR-28 — *✅ 2026-11-28*, D48).
22. **Thực hiện** — agent (hoặc Sale khác có quyền — ghi "làm hộ", [17](../17-order-management/README.md) BR-32) bấm **Thực hiện** trên thẻ hoặc trên trang đơn; hệ thống chạy đúng thao tác của [17](../17-order-management/README.md) cho hướng đó (BR-03) và thẻ hiện "Sale đã thực hiện" khi xong. Thẻ cập nhật dù thao tác làm trên thẻ hay trên trang đơn; thẻ **hết hiệu lực** khi không còn thiếu, đơn bị huỷ / đóng phần còn lại bằng đường khác hoặc agent xử lý không qua thẻ, và **bị thay** khi agent gửi thẻ mới cho cùng đợt ([17](../17-order-management/README.md) §5.6). Khách không trả lời: agent nhắc trong hội thoại; thẻ không tự hết hạn; agent được xử lý không qua thẻ kèm ghi chú căn cứ, thẻ → hết hiệu lực (*✅ 2026-11-28* — [open-questions D47](../../open-questions/README.md)).

> ⚠️ Thẻ "Đơn thiếu N thùng" **chưa làm** trong đợt làm lại chat 2026-12-03: để gói riêng của đơn hàng (đề xuất thiếu thùng, ba hướng có hệ quả tiền / ngày, lựa chọn của khách là bằng chứng, Sale Thực hiện — [17](../17-order-management/README.md) §4.14, §5.6) — trưởng nhóm chốt 2026-12-03 theo yêu cầu chủ dự án, chờ chủ dự án xem lại ([open-questions D102](../../open-questions/README.md)). Mục này và BR-15 giữ nguyên làm yêu cầu.

### 4.8. Gộp hội thoại, hẹn nhắc & hộp thư của Sale *(✅ Đã chốt 2026-12-03)*

23. **Gộp hội thoại** (BR-18, [open-questions D94](../../open-questions/README.md)) — khách mở nhiều hội thoại cho cùng một việc: người đang giữ **cả hai** hội thoại (cùng agent) hoặc người giám sát chat bấm **"Gộp vào…"** trên hội thoại thừa (**nguồn**), chọn hội thoại giữ lại (**đích**) trong các hội thoại đang mở khác của **cùng khách** — hệ thống chọn sẵn hội thoại **cũ nhất** để lịch sử dồn về một chỗ. Trong một thao tác:
    - nguồn nhận dòng hệ thống (khách thấy) "Cuộc trò chuyện này đã được gộp vào «chủ đề đích»" rồi **đóng hẳn**, ghi đã gộp vào đâu, lúc nào, ai gộp; đích nhận dòng "Đã gộp cuộc trò chuyện «chủ đề nguồn» vào đây";
    - chứng từ của nguồn gắn sang đích; **thẻ còn hiệu lực** của nguồn được đăng lại trong đích (khách vẫn thao tác được, thẻ cũ ghi "đã chuyển"); câu hỏi nội bộ đang mở chuyển sang đích;
    - đích giữ mã, trạng thái, agent, chủ đề của nó; thời điểm khách bắt đầu chờ lấy cái sớm hơn; nguồn có tin khách chưa được trả lời mà đích đang **Chờ khách phản hồi** thì đích về **Đang trao đổi**; hẹn nhắc của cả hai bị bỏ;
    - **tin nhắn không chuyển**: đích hiện khối **"Tin nhắn của cuộc trò chuyện đã gộp"** để xem lịch sử nguồn; ai đọc được đích thì đọc được nguồn đã gộp vào nó (BR-16). Khách nhắn vào nguồn bị từ chối và được đưa sang đích; "Mở lại" nguồn thì mở đích;
    - hai hội thoại khác agent: chỉ người giám sát gộp, hoặc agent của nguồn chuyển hội thoại trước. Không gộp hội thoại đã kết thúc, của khách khác hay đã gộp. Agent của nguồn được báo nếu không phải người gộp (BR-20). ⚠️ **Không tách lại** được sau khi gộp — trưởng nhóm chốt 2026-12-03 theo yêu cầu chủ dự án, chờ chủ dự án xem lại ([open-questions D95](../../open-questions/README.md)).
24. **Nhắc tôi sau** (BR-19, [open-questions D96](../../open-questions/README.md)) — agent đang được giao **hẹn nhắc** một hội thoại đang mở của mình: 1 giờ, 3 giờ, sáng mai lúc bắt đầu giờ làm việc, sáng thứ Hai lúc bắt đầu giờ làm việc, hoặc một thời điểm tự chọn (5 phút tới 30 ngày). Hội thoại **ẩn khỏi danh sách** của agent, nằm ở mục **"Đã hẹn"**; trạng thái **không đổi**, khách **không thấy gì**, **đồng hồ SLA vẫn chạy**. Tới giờ → hiện lại kèm chuông "Đến giờ nhắc"; hiện lại ngay khi khách nhắn, hội thoại đổi người giữ, kết thúc, bị gộp, hoặc agent bỏ hẹn.
25. **Hộp thư của Sale** (BR-21, [open-questions D104](../../open-questions/README.md)) — **"Khách đang chờ trả lời"** là hội thoại đang mở có tin khách **chưa được trả lời** (mở xem mà chưa trả lời thì vẫn trong danh sách). Mỗi dòng hiện **đang chờ ai** và **chờ bao lâu** ("chờ 2 giờ"; đỏ khi quá hạn SLA hoặc đã chờ ≥ 24 giờ); hộp thư sắp xếp được theo **"Khách chờ lâu nhất trước"**. Các mục: **Của tôi · Hàng chờ · Quá hạn · Được nhắc** (ghi chú nội bộ nhắc tên mình) **· Đã hẹn · Tất cả** (người giám sát chat), mỗi mục kèm số. Trong hội thoại, back office hiện các **mốc** (đổi trạng thái, giao, nhận, chuyển, gộp, gắn chứng từ, hẹn nhắc, câu hỏi nội bộ) xen giữa tin nhắn theo thời gian — khách không thấy — và **"Khách đã xem"** dưới tin cuối của nhân viên mà khách đã xem. ⚠️ Khách **không** thấy "Sale đã xem" — trưởng nhóm chốt 2026-12-03 theo yêu cầu chủ dự án, chờ chủ dự án xem lại ([open-questions D103](../../open-questions/README.md)).
---

## 5. Trạng thái / Vòng đời (Lifecycle)

### Trạng thái hội thoại (Conversation)

> ✅ Đã chốt 2026-12-03 ([open-questions D85, D86](../../open-questions/README.md)): mã trạng thái giữ nguyên; **tên hiển thị nói rõ đang chờ ai**, dùng thống nhất ở back office, cổng khách, thông báo và tài liệu. Bỏ "Đã giao" (tên cũ của `Assigned`, trùng nghĩa "đã giao hàng" ở [09](../../warehouse/09-shipping/README.md), [17](../17-order-management/README.md)), "Chờ nội bộ" và "Đã chuyển cấp" (không nói ai đang phải làm). ⚠️ Tên phía khách — nhất là "Quản lý đang xem xét" — trưởng nhóm chốt 2026-12-03 theo yêu cầu chủ dự án, chờ chủ dự án xem lại.

| Mã | Back office | Khách thấy | Đang chờ |
|----|-------------|------------|----------|
| `New` | Đang chuyển cho Sale | Đang tìm Sale hỗ trợ | Hệ thống (định tuyến) |
| `Queued` | Chờ Sale nhận | Chờ Sale nhận | Một Sale nhận / người giám sát chat phân công |
| `Assigned` | Chờ Sale trả lời | Chờ Sale trả lời | Câu trả lời đầu tiên của agent được giao |
| `Active` | Đang trao đổi | Đang trao đổi | Không ai cụ thể; dòng hội thoại hiện "Chờ Sale trả lời" khi tin cuối của khách chưa được trả lời (BR-21) |
| `Waiting on Customer` | Chờ khách phản hồi | Chờ bạn phản hồi | Khách |
| `Waiting on Internal` | Chờ bộ phận khác | Sale đang hỏi bộ phận liên quan | Người được hỏi (câu hỏi nội bộ — BR-17) |
| `Escalated` | Chờ quản lý xử lý | Quản lý đang xem xét | Người giám sát chat được chọn |
| `Resolved` | Đã giải quyết | Đã giải quyết | Không ai (mở lại được trong thời hạn) |
| `Reopened` | Khách mở lại, chờ Sale | Đã mở lại, chờ Sale trả lời | Agent |
| `Auto-Closed` | Tự đóng (khách không phản hồi) | Đã đóng (chưa nhận được phản hồi) | Không ai |
| `Closed` | Đã đóng hẳn | Đã đóng | Không ai |
| `Closed` đã gộp (BR-18) | Đã gộp vào hội thoại khác | Đã gộp vào cuộc trò chuyện khác | — |

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `New` | Vừa tạo, chưa gán agent | → `Assigned`, → `Queued` | Hệ thống |
| `Queued` | Khách chưa có người phụ trách, hoặc agent cũ bị khoá tài khoản (ưu tiên cao); chờ người giám sát phân công hoặc một Sale nhận (BR-13) | → `Assigned`; → `Closed` (gộp) | Người giám sát chat / Sales Manager (phân công); Sale (nhận); người gộp |
| `Assigned` | Đã gán agent, agent chưa trả lời | → `Active` (agent trả lời hoặc chọn "Tiếp tục trao đổi"); → `Queued` (agent bị khoá tài khoản); → `Closed` (gộp) | Hệ thống / Agent |
| `Active` | Đang trao đổi | → `Waiting on Customer`; → `Waiting on Internal` (chỉ khi có câu hỏi nội bộ đang mở — BR-17); → `Escalated` (chọn người giám sát); → `Resolved`; → `Queued` (agent bị khoá tài khoản); → `Closed` (gộp) | Agent; người giám sát chat; Hệ thống (khi khoá tài khoản) |
| `Waiting on Customer` | Chờ khách phản hồi (ví dụ chờ khách sửa và gửi duyệt lại thiết kế, chấp nhận báo giá, gửi hợp đồng đã ký, duyệt mẫu in, chọn hướng trên thẻ thiếu thùng) | → `Active` (khách nhắn / agent chọn); → `Auto-Closed` (im lặng 7 ngày lịch); → `Queued`; → `Closed` (gộp) | Hệ thống; Agent |
| `Waiting on Internal` | Chờ người được hỏi trả lời **câu hỏi nội bộ**; luôn có ít nhất một câu hỏi đang mở (BR-17) | → `Active` (câu hỏi cuối được trả lời / rút; **khách nhắn**; agent chọn); → `Queued`; → `Closed` (gộp) | Hệ thống; Agent |
| `Escalated` | Chờ người giám sát chat được chọn xử lý; agent vẫn trả lời khách được; khách nhắn không đổi trạng thái | → `Active`, → `Resolved`; → `Queued`; → `Closed` (gộp) | Người giám sát chat |
| `Resolved` | Đã xử lý xong | → `Reopened` (khách nhắn / bấm Mở lại; ⚠️ Sale bấm Mở lại — §4.6 bước 18), → `Closed` (hết thời hạn mở lại) | Agent; khách; Hệ thống |
| `Reopened` | Khách nhắn lại / bấm Mở lại sau khi đã giải quyết, hoặc ⚠️ Sale mở lại | → `Active`; → `Queued`; → `Closed` (gộp) | Hệ thống / Agent |
| `Auto-Closed` | Đóng do khách im lặng quá hạn ở `Waiting on Customer` | → `Reopened` (khách nhắn lại trong thời hạn; ⚠️ Sale mở lại), → `Closed` | Hệ thống |
| `Closed` | Đóng vĩnh viễn (hết thời hạn mở lại), hoặc **đã gộp** vào hội thoại khác (BR-18) | *(cuối)* | Hệ thống; người gộp |

> ✅ 2026-11-28: tài khoản agent bị khoá / vô hiệu hoá thì mọi hội thoại đang mở của agent đó (kể cả đang `Waiting on Customer` / `Waiting on Internal` / `Reopened`) về `Queued`, ưu tiên cao (§4.1 bước 3). Đổi người phụ trách khách thì hội thoại đang mở **giữ trạng thái**, chỉ đổi agent.
>
> ✅ 2026-12-03: **gộp** đóng nguồn từ mọi trạng thái đang mở (`New` trở đi, trừ `Resolved`, `Auto-Closed`, `Closed`), không đi qua `Resolved` (BR-18). **"Quá hạn"** (BR-09) và **"Đã hẹn"** (BR-19) không phải trạng thái. Từ `Waiting on Customer` / `Waiting on Internal` không chuyển thẳng sang `Resolved` hay `Escalated`: phải về `Active` trước.
>
> ⚠️ **Tự đóng tính theo ngày lịch** (mặc định 7 ngày im lặng ở `Waiting on Customer`; thời hạn mở lại mặc định 14 ngày), khác hai đồng hồ SLA tính theo giờ làm việc (BR-09); hội thoại `Active` / `Waiting on Internal` không tự đóng — quá hạn giải quyết thì người giám sát và agent được báo (BR-20) — trưởng nhóm chốt 2026-12-03 theo yêu cầu chủ dự án, chờ chủ dự án xem lại ([open-questions D105](../../open-questions/README.md)).

```mermaid
stateDiagram-v2
    state "Waiting on Customer" as WaitingOnCustomer
    state "Waiting on Internal" as WaitingOnInternal
    state "Auto-Closed" as AutoClosed

    [*] --> New: Khách / Sale mở hội thoại
    New --> Assigned: Định tuyến được agent
    New --> Queued: Chưa có agent
    Queued --> Assigned: Giám sát phân công / Sale nhận
    Assigned --> Active: Agent trả lời
    Assigned --> Queued: Agent bị khoá tài khoản
    Active --> Queued: Agent bị khoá tài khoản
    Active --> WaitingOnCustomer: Chờ khách phản hồi
    Active --> WaitingOnInternal: Gửi câu hỏi nội bộ
    Active --> Escalated: Chuyển quản lý, chọn người giám sát
    Active --> Resolved: Đã giải quyết
    WaitingOnCustomer --> Active: Khách phản hồi
    WaitingOnCustomer --> AutoClosed: Im lặng 7 ngày lịch
    WaitingOnInternal --> Active: Câu hỏi cuối được trả lời hoặc rút / khách nhắn
    Escalated --> Active: Người giám sát xử lý
    Escalated --> Resolved: Người giám sát xử lý
    Resolved --> Reopened: Khách nhắn lại / Sale mở lại
    AutoClosed --> Reopened: Khách nhắn lại / Sale mở lại
    Reopened --> Active
    Resolved --> Closed: Hết thời hạn mở lại
    AutoClosed --> Closed: Hết thời hạn mở lại
    Active --> Closed: Gộp vào hội thoại khác (từ mọi trạng thái đang mở)
    Closed --> [*]
```

---

## 6. Ràng buộc nghiệp vụ (Business Rules) & Edge case

### Business rules

- **BR-01:** Mọi hành động có hệ quả (khách gửi yêu cầu báo giá, lập báo giá từ thẻ yêu cầu báo giá, gửi báo giá, gửi hợp đồng, gửi thông tin chuyển khoản, khách chấp nhận báo giá trên thẻ, hệ thống đăng thẻ duyệt mẫu in, khách Duyệt / Yêu cầu in lại trên thẻ, gửi thẻ thiếu thùng, khách chọn hướng trên thẻ thiếu thùng, Sale Thực hiện hướng đó, tạo yêu cầu đổi / huỷ / trả; *✅ 2026-12-03:* gửi / trả lời / rút câu hỏi nội bộ, chuyển quản lý (kèm người nhận), Tiếp quản, gộp, hẹn nhắc / bỏ hẹn, Sale mở lại) phải **ghi log gắn hội thoại & gắn người thực hiện**.
- **BR-02:** **Ngữ cảnh phải thuộc đúng khách** của hội thoại. Khách chỉ gắn / xem được chứng từ và SKU của chính mình; Sale không gắn chứng từ của khách khác.
- **BR-03:** Chat **không tự thay đổi chứng từ**. Thẻ hành động gọi đúng thao tác của module sở hữu chứng từ, với đúng điều kiện và trạng thái ở đó: báo giá, hợp đồng ([14](../14-cart-and-order/README.md)); duyệt mẫu in, hướng xử lý thiếu thùng, đổi / huỷ / trả ([17](../17-order-management/README.md)). Trạng thái bản thiết kế trên thẻ yêu cầu báo giá chỉ đọc từ [12](../12-product-design/README.md); chat không gửi duyệt, không duyệt bản thiết kế. *(✅ 2026-12-03)* Thẻ yêu cầu huỷ đơn, yêu cầu trả hàng, giao không thành công, tiến độ in chỉ **đọc** từ [17](../17-order-management/README.md), mỗi chứng từ một thẻ, cập nhật tại chỗ; khách **không** thao tác trên các thẻ này.
- **BR-04:** **Giá chỉ có hiệu lực trên báo giá.** Sale nhập giá trên báo giá; báo giá có bậc **giảm quá ngưỡng** so với giá tham chiếu (cấu hình, mặc định 10%) hoặc không có giá tham chiếu phải được **Quản lý kinh doanh duyệt giá** trước khi tới khách — trong lúc chờ, khách chưa nhận thẻ báo giá ([14](../14-cart-and-order/README.md) BR-10, BR-24; *✅ Chốt lại 2026-11-26 — thay "Sale tự quyết giá, không có bước duyệt; chỉ báo Quản lý kinh doanh sau khi gửi" của 2026-11-25*). Giảm giá / ưu đãi chỉ có hiệu lực khi được ghi trên báo giá đã gửi khách, không hứa qua tin nhắn.
- **BR-05:** **Thiết kế không làm qua chat** *(✅ Đã chốt 2026-11-05)*: khách **tự** tạo, sửa, gửi duyệt bản thiết kế và tạo bản sửa trên app ([12](../12-product-design/README.md)); agent không tạo bản thiết kế hay bản sửa thay khách. Ảnh / file khách gửi qua chat chỉ để trao đổi, không thành file thiết kế. Chỉ bản thiết kế đã duyệt (`Approved`) mới dùng để báo giá, đặt hàng.
- **BR-06:** **Thông tin chuyển khoản chỉ gửi bằng thẻ do hệ thống sinh** từ đợt thanh toán của hợp đồng (tài khoản nhận là tài khoản doanh nghiệp đã cấu hình, số tiền và nội dung lấy từ đợt). Không gõ tay số tài khoản nhận vào tin nhắn.
- **BR-07:** Ghi chú nội bộ không hiển thị cho khách; tách biệt rõ trong giao diện & dữ liệu. Câu hỏi nội bộ, câu trả lời và các mốc của hội thoại (đổi trạng thái, giao, gộp, hẹn nhắc) cũng chỉ nhân viên thấy *(✅ 2026-12-03)*.
- **BR-08:** Thông tin nhạy cảm (số thẻ, mật khẩu) không được yêu cầu / nhập qua chat; hệ thống che (masking) các mẫu nhạy cảm.
- **BR-09:** SLA phản hồi (FRT) & thời gian giải quyết được đo và cảnh báo; hội thoại quá hạn nổi bật trong hàng đợi. *(✅ 2026-12-03)* Cảnh báo quá hạn gửi người giám sát chat **và agent đang được giao** (BR-20); hẹn nhắc không dừng đồng hồ (BR-19); hội thoại đã gộp vào hội thoại khác không tính vào FRT, thời gian giải quyết, CSAT (BR-18).
- **BR-10:** **Thẻ duyệt mẫu in chỉ do hệ thống sinh** từ vòng mẫu in đang chờ khách của Đơn sản xuất `Sample Pending` thuộc đúng khách ([17](../17-order-management/README.md)). Chỉ khách (chủ sở hữu) bấm **Duyệt** / **Yêu cầu in lại**; agent **không** duyệt thay khách dựa trên tin nhắn chữ. Yêu cầu in lại bắt buộc ghi chú.
- **BR-11:** **Thẻ yêu cầu báo giá chỉ do hệ thống sinh** khi khách (chủ sở hữu) bấm "Yêu cầu báo giá" trên bản thiết kế `Approved`, hoặc "Yêu cầu báo giá cả dự án" / gửi duyệt kèm yêu cầu báo giá trên một dự án thiết kế *(✅ Chốt lại 2026-12-01: không còn "Gửi duyệt và yêu cầu báo giá" từng bản — [12](../12-product-design/README.md) BR-19)* — khi đó thẻ có **nhiều dòng**, mỗi dòng một bản `Pending Review`, bị trả lại (`Draft`) hoặc `Approved` ([13](../13-catalog/README.md) BR-16, [12](../12-product-design/README.md) BR-25). Thẻ hiện **trạng thái hiện tại** của bản thiết kế (thẻ nhiều dòng: từng dòng, kèm lý do trả lại và "đã duyệt x/y"); agent chỉ **Lập báo giá** từ thẻ khi bản đã `Approved` (SKU riêng đã sinh) — thẻ nhiều dòng thì khi **mọi dòng** đã `Approved`, và hệ thống báo Sale lúc đó. Số thùng trên thẻ là gợi ý; ngày giao mong muốn điền vào ngày giao khách yêu cầu của báo giá ([14](../14-cart-and-order/README.md) BR-22). Yêu cầu báo giá không phải báo giá, không giữ hàng.
- **BR-12:** **Một khách, một đầu mối; chỉ người lo khách được chủ động chat** *(✅ Đã chốt 2026-11-28 — chế độ chặt)*. Hội thoại của khách đã có người phụ trách đang làm luôn giao cho **người phụ trách**, hoặc **người thay** trong lịch nghỉ phép ([18](../18-customer-information/README.md) BR-17), bất kể ngữ cảnh là chứng từ do ai gửi. Chỉ người phụ trách, người thay, Sales Manager (và System Admin) được **chủ động mở** hội thoại với khách đó; Sale khác bị chặn kèm thông báo "Khách này do [A] phụ trách. Nhờ A hoặc Sales Manager" ~~, nhưng vẫn **xem** được hội thoại ([18](../18-customer-information/README.md) BR-21)~~ *(✅ Chốt lại 2026-11-29)* và **không đọc** được hội thoại của khách đó (BR-16). Chỉ agent đang được giao hội thoại trả lời khách. ⚠️ *(trưởng nhóm chốt 2026-12-03 theo yêu cầu chủ dự án, chờ chủ dự án xem lại — [open-questions D93](../../open-questions/README.md); thay việc người giám sát trả lời được mọi hội thoại)* Người giữ quyền **giám sát chat** trả lời khách **chỉ khi** hội thoại đang `Escalated` cho chính mình (hội thoại chuyển quản lý trước 2026-12-03, không ghi người nhận: mọi người giám sát) hoặc hội thoại **chưa có agent**; còn lại bấm **Tiếp quản** — giao hội thoại cho chính mình — rồi mới trả lời. Người giám sát vẫn đổi trạng thái, giao / chuyển, gộp, gắn chứng từ, gửi câu hỏi nội bộ, ghi chú trên mọi hội thoại. Trong lúc `Escalated`, agent đang được giao vẫn trả lời khách.
- **BR-13:** **Nhận khách từ hàng chờ** *(✅ Đã chốt 2026-11-28)*. Chỉ hội thoại của khách **chưa có người phụ trách đang làm** (`UNASSIGNED` / `NEEDS_ASSIGNMENT`) mới vào hàng chờ và mới **nhận** được. **Nhân viên Sale** nhận → **thành người phụ trách** của khách (Sales Manager / System Admin không nhận để giữ khách mà phân công — [18](../18-customer-information/README.md) BR-26) (lý do "Nhận từ hàng chờ", ghi lịch sử phụ trách) và **Sales Manager được báo**; Manager đổi lại được. Hội thoại của khách đã có chủ không có trong hàng chờ; gọi nhận trực tiếp cũng bị từ chối — Sale không dùng "Nhận" để lấy khách của người khác. Quy tắc "nhận thì thành người phụ trách" bật mặc định, **tắt được bằng cấu hình**; khi tắt, chỉ Sales Manager giao người phụ trách.
- **BR-14:** **Hội thoại đi theo người phụ trách** *(✅ Đã chốt 2026-11-28)*. Đổi người phụ trách khách → mọi hội thoại đang mở của khách chuyển sang người mới, kèm ghi chú nội bộ "Chuyển từ A sang B: lý do", khách nhận tin hệ thống "Từ nay anh/chị được [B] hỗ trợ" trừ khi Manager tắt cho lần đổi nội bộ. Tài khoản Sale bị khoá / vô hiệu hoá → hội thoại đang mở của người đó về hàng chờ, ưu tiên cao, Sales Manager được báo. Khách viết lại sau khi hội thoại cũ đã đóng hẳn → hội thoại mới giao cho người phụ trách **hiện tại**, không phải agent của hội thoại cũ. *(✅ 2026-11-29)* Người phụ trách mới đọc được toàn bộ lịch sử; người cũ mất quyền đọc (BR-16). **Khách không tự chọn Sale trong chat**: muốn đổi người hỗ trợ thì gửi yêu cầu, Sales Manager quyết ([18](../18-customer-information/README.md) §4.7).
- **BR-15:** **Thẻ "Đơn thiếu N thùng" chỉ do hệ thống lập** *(✅ Đã chốt 2026-11-28)* từ đơn của đúng khách đang treo `INVENTORY` vì thiếu thùng không phân bổ lại được ([17](../17-order-management/README.md) §4.14, BR-33); agent chỉ thêm lời nhắn, không gõ số thùng hay số tiền. Chỉ agent đang được giao hội thoại gửi thẻ (BR-12). Thẻ chỉ có **ba hướng** — chờ sản xuất phần thiếu, giảm số thùng, giao một phần rồi đóng phần còn lại; **không có hướng huỷ đơn** *(✅ Chốt lại 2026-11-29 — thay "bốn hướng" của 2026-11-28)*: khách muốn huỷ thì gửi **yêu cầu huỷ** theo luồng thường ([17](../17-order-management/README.md) §4.8). **Chỉ khách** (chủ sở hữu) chọn hướng, một lần mỗi thẻ; agent **không** chọn thay dựa trên tin nhắn chữ. **Thực hiện** là thao tác của [17](../17-order-management/README.md) (BR-03), không phải của chat. Mỗi đợt giao của đơn chỉ một thẻ đang hiệu lực; thẻ mới thay thẻ cũ.
- **BR-16:** **Ai đọc được hội thoại** *(✅ Đã chốt 2026-11-29 — thay "mọi Sale vẫn xem được mọi hội thoại" của 2026-11-28)*. Một Nhân viên Sale chỉ đọc hội thoại của một khách khi đang là:
  - **người phụ trách** khách ([18](../18-customer-information/README.md) §4.5);
  - **người đang lo thay** trong lịch người thay hiệu lực hôm nay ([18](../18-customer-information/README.md) BR-17) — hết lịch thì thôi đọc;
  - **người đang được giao** hội thoại đó (ví dụ người giám sát chat chuyển hội thoại cho mình — BR-09), chỉ khi hội thoại **còn mở**; hội thoại đóng thì thôi đọc;
  - hoặc khách **chưa có người phụ trách** đang làm: mọi Sale đọc được các hội thoại của khách đó (để nhận khách — BR-13); khách có người phụ trách thì thu hẹp ngay.

  Người giữ quyền **giám sát chat** (mặc định Quản lý kinh doanh) và **System Admin** đọc mọi hội thoại. Kế toán, kho, Điều phối sản xuất giữ như hiện nay: **không có quyền chat** — *(✅ 2026-12-03)* họ nhận và trả lời **câu hỏi nội bộ** trên trang câu hỏi, không đọc hội thoại (BR-17). *(✅ 2026-12-03)* Ai đọc được một hội thoại thì đọc được các hội thoại **đã gộp vào** nó (BR-18). Quy tắc áp cho **mọi lối đọc**: danh sách hội thoại, nội dung tin nhắn, tệp đính kèm, tìm kiếm và thông báo tin mới theo thời gian thực — không lối nào lộ hội thoại mà danh sách đã ẩn: thông báo chung chỉ nói "có thay đổi", nội dung chỉ tới người được đọc. Hội thoại không được đọc hiện như **không tìm thấy**, không nói nó thuộc về ai. **Không nhắc tên (@)** được người không có quyền đọc hội thoại; muốn nhờ đồng nghiệp thì **chuyển hội thoại** hoặc gửi **câu hỏi nội bộ** (BR-17, *✅ 2026-12-03*) — với khách đã có người phụ trách, một Sale chỉ được đọc theo ba đường: phụ trách, lo thay, được giao hội thoại. Khi khách được **chuyển** cho Sale khác (Sale cũ nghỉ, Manager đổi, duyệt yêu cầu đổi Sale), Sale mới đọc được **toàn bộ lịch sử**, Sale cũ **mất quyền đọc** ngay — kể cả tin mới đang hiện trên màn của Sale cũ; người lo thay hết lịch thì thôi nhận tin mới chậm nhất khi phiên đăng nhập làm mới. Quy tắc chỉ áp cho chat: khách, báo giá, đơn vẫn mọi Sale xem được ([18](../18-customer-information/README.md) BR-21).
- **BR-17:** **"Chờ bộ phận khác" là câu hỏi nội bộ gửi một người cụ thể** *(✅ Đã chốt 2026-12-03 — [open-questions D89](../../open-questions/README.md); ⚠️ D90, D91)*. Hội thoại chỉ ở **Chờ bộ phận khác** (`Waiting on Internal`) khi có **ít nhất một câu hỏi nội bộ đang mở**; chuyển sang trạng thái này mà không kèm câu hỏi bị từ chối ("Hãy gửi câu hỏi cho một người cụ thể trước khi chuyển sang «Chờ bộ phận khác»"). Câu hỏi gửi **đích danh một người** (⚠️ không gửi nhóm) giữ quyền `chat-internal-requests` — mặc định Nhân viên Sale, Quản lý kinh doanh, System Admin, Kế toán, Quản lý kho, Điều phối sản xuất ([00 §2.3](../../00-system-overview/README.md)); người không giữ quyền bị từ chối ("Người này không nhận câu hỏi nội bộ"). Không hỏi chính mình; mỗi người **một câu đang mở** trong một hội thoại; hỏi được nhiều người. Người hỏi: agent đang giữ hội thoại hoặc người giám sát chat. Câu hỏi (≤ 2.000 ký tự) được che thông tin nhạy cảm như tin nhắn (BR-08); ai hỏi ai, hỏi gì, lúc nào **không đổi**; câu hỏi đã trả lời / đã rút không sửa được. **Chỉ người được hỏi trả lời.** Trả lời hoặc rút câu hỏi đang mở cuối cùng → hội thoại về `Active`; **khách nhắn** → `Active` ngay; hội thoại giải quyết → câu hỏi còn mở tự rút (người được hỏi được báo). Trang câu hỏi **không** cho người được hỏi đọc hội thoại (BR-16). Trạng thái câu hỏi: `Open` → `Answered` / `Withdrawn`.
- **BR-18:** **Gộp hội thoại** *(✅ Đã chốt 2026-12-03 — [open-questions D94](../../open-questions/README.md); ⚠️ D95)*. Chỉ gộp hai hội thoại **khác nhau**, **đang mở**, **cùng khách**, chưa gộp; người gộp giữ **cả hai** (cùng agent) hoặc giữ quyền giám sát chat. Nguồn **đóng hẳn** (`Closed`), ghi đã gộp vào đâu, lúc nào, ai gộp; đích giữ mã, trạng thái, agent, chủ đề. Thẻ còn hiệu lực đăng lại trong đích; chứng từ và câu hỏi nội bộ đang mở chuyển sang đích; **tin nhắn không chuyển** (tin nhắn không đổi hội thoại) — đích hiện lịch sử nguồn. Đã gộp thì luôn gộp — ⚠️ không tách lại. Khách nhắn vào nguồn bị từ chối, được đưa sang đích. Thao tác ghi nhật ký hệ thống.
- **BR-19:** **Nhắc tôi sau là lời nhắc riêng, không phải tạm dừng** *(✅ Đã chốt 2026-12-03 — [open-questions D96](../../open-questions/README.md))*. Chỉ **agent đang được giao** hẹn nhắc hội thoại **đang mở có agent** của mình, từ 5 phút tới 30 ngày (cấu hình). Hẹn nhắc không đổi trạng thái, khách không thấy, **không dừng đồng hồ SLA**, cảnh báo quá hạn vẫn gửi. Hẹn bị bỏ khi khách nhắn, hội thoại đổi người giữ, kết thúc, bị gộp, hoặc agent bỏ hẹn; tới giờ thì chuông "Đến giờ nhắc".
- **BR-20:** **Ai được báo (chuông)** *(✅ Đã chốt 2026-12-03 — [open-questions D98](../../open-questions/README.md); ⚠️ D99)*. Chuông chat cho nhân viên vào hộp thông báo ([00 §6](../../00-system-overview/README.md)); nội dung chỉ có **mã khách** và tên nhân viên — **không** tên khách, không nội dung tin nhắn (kể cả các chuông hàng chờ, nhận khách đã có); một sự việc không báo trùng một người:

  | Sự việc | Người nhận | Mức |
  |---------|-----------|-----|
  | Hội thoại **được giao cho mình** — định tuyến lúc mở, phân công, chuyển, đi theo người phụ trách, mở lại về mình | Agent mới, trừ khi tự làm | `INFO` |
  | **Khách vừa nhắn** | Agent đang được giao, ⚠️ **chỉ khi không trực tuyến**; tối đa một chuông mỗi 15 phút cho một hội thoại | `INFO` |
  | **Chuyển quản lý** | Người giám sát chat được chọn | `WARN` |
  | Người giám sát **xử lý xong** hội thoại chuyển quản lý (về Đang trao đổi / Đã giải quyết) | Agent đang được giao | `INFO` |
  | **Câu hỏi nội bộ** mới; câu hỏi bị **rút** | Người được hỏi | `INFO` |
  | Câu hỏi nội bộ **được trả lời** | Người hỏi | `INFO` |
  | **Nhắc tên (@)** trong ghi chú nội bộ | Từng người được nhắc, trừ người viết (người được nhắc phải đọc được hội thoại — BR-16) | `INFO` |
  | **Đến giờ nhắc** | Người hẹn | `INFO` |
  | Hội thoại của mình **bị gộp** vào hội thoại khác | Agent của nguồn, trừ khi chính họ gộp hoặc cũng là agent của đích | `INFO` |
  | **Quá hạn trả lời đầu / quá hạn giải quyết** (BR-09) | Người giám sát chat **và agent đang được giao** | `WARN` |
  | **Khách mở lại** (bấm Mở lại, không kèm tin) | Agent nhận hội thoại | `INFO` |

  Chuông hàng chờ và nhận khách từ hàng chờ (Sales Manager — §4.1, BR-13) giữ như cũ; chuông của khách không đổi.
- **BR-21:** **"Khách đang chờ trả lời" là chưa được trả lời, kèm thời gian chờ** *(✅ Đã chốt 2026-12-03 — thay "tin khách chưa đọc" — [open-questions D104](../../open-questions/README.md))*. Hội thoại **đang chờ trả lời** khi đang mở và có tin khách mà **sau nó chưa có tin nào của nhân viên khách đọc được** (tin, file, thẻ do nhân viên gửi); mở xem không làm hội thoại rời danh sách; ghi chú nội bộ và thẻ hệ thống tự đăng không tính là trả lời. Thời gian chờ tính từ **tin khách đầu tiên chưa được trả lời**; hội thoại kết thúc thì hết chờ; gộp thì lấy thời điểm sớm hơn. Mỗi hội thoại hiện **đang chờ ai** (Sale nhận / Sale trả lời / khách / người được hỏi — có tên / người giám sát — có tên) và **chờ từ lúc nào**; hộp thư sắp xếp được **"Khách chờ lâu nhất trước"**; chờ ≥ 24 giờ hoặc quá hạn SLA hiện màu cảnh báo đỏ.

### Edge case

| Tình huống | Hướng xử lý |
|------------|-------------|
| Khách rời trang giữa chừng | Lưu hội thoại; khách nhận thông báo khi Sale trả lời; mở lại thấy lịch sử |
| Nhiều agent cùng mở một hội thoại | Chỉ agent đang phụ trách được trả lời; người khác ở chế độ xem. ⚠️ Người giám sát chat phải **Tiếp quản** trước khi trả lời, trừ khi hội thoại chuyển quản lý cho chính mình hoặc chưa có agent (BR-12) |
| Khách mở nhiều hội thoại cho cùng một việc | Agent (hoặc người giám sát chat) **gộp** hội thoại thừa vào hội thoại giữ lại (mặc định hội thoại cũ nhất); thẻ còn hiệu lực, chứng từ, câu hỏi nội bộ chuyển sang; lịch sử nguồn xem được trong đích (§4.8 bước 23, BR-18) *(✅ 2026-12-03)* |
| Khách đã có 3 cuộc trò chuyện chung đang mở, bấm "Cuộc trò chuyện mới" | Bị từ chối; cổng liệt kê các cuộc đang mở để khách tiếp tục (⚠️ §4.1 bước 1) |
| Khách bấm "Chat với Sale" khi đã có cuộc trò chuyện chung đang mở | Tiếp tục cuộc đó, báo "Đang tiếp tục cuộc trò chuyện «chủ đề»", có lối "Bắt đầu cuộc trò chuyện mới" (§4.1 bước 1) |
| Thẻ hoá đơn / hợp đồng rơi vào cuộc trò chuyện chung | Cuộc đó vẫn là chung; lần sau "Chat với Sale" vẫn tiếp tục nó (§4.1 bước 2) |
| Khách nhắn vào hội thoại đã gộp | Bị từ chối; cổng đưa khách sang hội thoại đích (BR-18) |
| Agent nghỉ phép, đã có lịch người thay | Trong lịch, hội thoại của khách được định tuyến tới người thay, nhãn "Bạn đang lo thay cho A"; hết lịch tự về lại người phụ trách ([18](../18-customer-information/README.md) BR-17) *(✅ Chốt lại 2026-11-28)*. Lịch thay bắt đầu hay kết thúc **không chuyển hội thoại đang mở** nào: lịch chỉ áp cho định tuyến hội thoại **mới** và người nhận thông báo; cần thì Sales Manager chuyển hội thoại đang mở bằng tay *(✅ Đã chốt 2026-11-28 — [open-questions F9](../../open-questions/README.md))* |
| Agent nghỉ phép mà quên lập người thay | Hội thoại vẫn về người phụ trách; trả lời trễ SLA thì người giám sát chat được cảnh báo và chuyển tay (BR-09); Manager lập lịch thay hoặc đổi người phụ trách |
| Agent nghỉ việc / bị khoá tài khoản giữa hội thoại đang mở | Hội thoại về hàng chờ, ưu tiên cao, toàn bộ ngữ cảnh & ghi chú giữ nguyên; Sales Manager được báo; khách sang "Cần giao người phụ trách"; Sale nhận hội thoại thì thành người phụ trách (BR-13, BR-14) *(✅ Chốt lại 2026-11-28 — thay "định tuyến lại sang agent khác")* |
| Khách đổi Sale (Manager đổi người phụ trách, chuyển hàng loạt, hoặc duyệt yêu cầu đổi Sale của khách) | Hội thoại đang mở chuyển sang người mới kèm ghi chú nội bộ "Chuyển từ A sang B: lý do"; khách nhận tin hệ thống "Từ nay anh/chị được [B] hỗ trợ" (tắt được khi đổi nội bộ) (BR-14) *(✅ 2026-11-28)* |
| Khách nhắn "cho tôi đổi Sale khác" trong chat | Agent không đổi được; hướng dẫn khách gửi **"Yêu cầu đổi người hỗ trợ"** trên trang tài khoản, Sales Manager quyết ([18](../18-customer-information/README.md) §4.7) |
| Khách quen nhắn chung chung (không gắn chứng từ) | Về người phụ trách (BR-12) |
| Khách hỏi về báo giá do Sale khác gửi (người thay gửi, hoặc Sale cũ trước khi khách được chuyển) | Vẫn về người phụ trách: một khách một đầu mối; người gửi vẫn ghi trên báo giá (BR-12) |
| Khách chưa có người phụ trách (khách cũ chưa có chứng từ nào lúc điền dữ liệu ban đầu — hồ sơ tạo mới luôn có người phụ trách, [18](../18-customer-information/README.md) BR-14 *✅ Đã chốt 2026-11-28*) | Lần nhắn đầu vào hàng chờ; Manager giao hoặc một Sale nhận (BR-13) |
| Sale bấm "Nhận" hội thoại của khách đã có chủ (gọi thẳng, vượt giao diện) | Bị từ chối: chỉ khách chưa có người phụ trách mới nhận được (BR-13) |
| Sale khác chủ động mở chat với khách đã có chủ | Bị chặn, kèm tên người phụ trách; Sale đó **không đọc** được hội thoại của khách (BR-12, BR-16 — *✅ Chốt lại 2026-11-29*, trước đây "vẫn xem được") |
| Sale cũ mở lại hội thoại của khách vừa được chuyển cho Sale khác *(✅ 2026-11-29)* | Không đọc được nữa — cả danh sách, nội dung, tệp đính kèm, kết quả tìm kiếm; Sale mới đọc toàn bộ lịch sử (BR-16) |
| Lịch người thay kết thúc | Người thay thôi đọc hội thoại của khách đó; người phụ trách vẫn đọc như cũ (BR-16) |
| Sale tìm kiếm tin nhắn theo từ khoá | Kết quả chỉ gồm hội thoại Sale được đọc (BR-16) |
| Sale muốn đọc hội thoại của khách chưa có người phụ trách để quyết định nhận khách | Đọc được mọi hội thoại của khách đó; một Sale khác đã nhận thì khách có người phụ trách và chỉ người đó (cùng người lo thay, người giám sát chat) đọc tiếp (BR-13, BR-16) |
| Người giám sát chat chuyển hội thoại cho một Sale không phụ trách khách để nhờ hỗ trợ | Sale đó đọc và trả lời được hội thoại đó khi nó còn mở; hội thoại đóng thì thôi đọc (BR-16) |
| Sale nhắc tên (@) một đồng nghiệp không có quyền đọc hội thoại | Không được; chuyển hội thoại cho người đó nếu cần nhờ (BR-16) |
| Sale mở đường dẫn tới hội thoại mình không được đọc | Hiện "không tìm thấy", không nói hội thoại thuộc khách hay Sale nào (BR-16) |
| Người phụ trách chưa trả lời, khách hối | Cảnh báo SLA tới người giám sát chat (BR-09); chuyển hội thoại, Manager có thể đổi luôn người phụ trách |
| Khách viết lại sau khi hội thoại đã đóng hẳn | Hội thoại mới, giao người phụ trách **hiện tại** (BR-14) |
| Khách bị chặn / đóng | Không chat được nên không định tuyến; khách vẫn giữ người phụ trách ([18](../18-customer-information/README.md) BR-13) |
| Khách gửi file quá lớn / định dạng lạ | Từ chối theo giới hạn dung lượng & loại file của chat; hướng dẫn gửi lại |
| Khách gửi logo / file qua chat nhờ Sale thiết kế hộ | Agent hướng dẫn khách bấm "Thiết kế" trên quy cách và tự thiết kế trên app ([13](../13-catalog/README.md), [12](../12-product-design/README.md)); không thiết kế hộ (BR-05) |
| Agent muốn lập báo giá từ thẻ khi bản thiết kế còn `Pending Review` | Không lập được (BR-11); thẻ hiện "chờ duyệt thiết kế"; agent có thể gửi **câu hỏi nội bộ** cho một người Điều phối sản xuất để xem sớm (Chờ bộ phận khác — BR-17; *✅ Chốt lại 2026-11-20, 2026-12-03*) |
| Bản thiết kế bị trả lại sau khi gửi duyệt kèm yêu cầu báo giá | Thẻ hiện bản về `Draft` kèm lý do; agent giải thích cho khách, chờ khách sửa và gửi duyệt lại (`Waiting on Customer`) — ⚠️ giả định ở §4.2 |
| Thẻ yêu cầu báo giá cả dự án còn dòng chưa `Approved` | Agent không lập báo giá được, không báo giá một phần ([12](../12-product-design/README.md) BR-25.2); thẻ hiện "đã duyệt x/y" và dòng nào đang chặn |
| Một dòng của thẻ cả dự án bị trả lại | Dòng hiện `Draft` kèm lý do; yêu cầu vẫn mở. Khách sửa và gửi duyệt lại, hoặc bỏ dòng đó; agent giải thích và chờ (`Waiting on Customer`) |
| Khách để dòng bị trả lại mãi không sửa | Agent đóng yêu cầu kèm lý do ([12](../12-product-design/README.md) BR-25.3); khách muốn tiếp thì gửi yêu cầu mới |
| Khách bỏ dòng đúng lúc agent bấm Lập báo giá | Thao tác nào tới trước thì thắng: agent trước thì khách bị từ chối vì yêu cầu đã có báo giá; khách trước thì agent thấy thẻ mới và lập theo danh sách mới nếu mọi dòng còn lại đã `Approved` |
| Khách bấm chấp nhận trên thẻ báo giá đã hết hiệu lực / đã có bản sửa mới | Từ chối theo trạng thái báo giá ở [14](../14-cart-and-order/README.md); thẻ hiển thị trạng thái hiện tại |
| Khách nhắn "đồng ý báo giá" bằng chữ nhưng không bấm trên thẻ | Agent nhắc khách bấm Chấp nhận trên thẻ; không tự chấp nhận thay |
| Khách báo đã chuyển khoản, gửi ảnh biên lai qua chat | Agent gửi **câu hỏi nội bộ** cho một Kế toán, kèm hợp đồng / đơn liên quan (Chờ bộ phận khác — BR-17, *✅ 2026-12-03*); tiền chỉ được ghi nhận theo sao kê ở [15](../15-payment/README.md) |
| Agent chọn "Chờ bộ phận khác" mà không gửi câu hỏi | Bị từ chối: phải hỏi một người cụ thể (BR-17) |
| Agent hỏi người không giữ quyền câu hỏi nội bộ (ví dụ Nhân viên kho) | Bị từ chối: "Người này không nhận câu hỏi nội bộ" (BR-17) |
| Kế toán được hỏi mở đường dẫn tới hội thoại | "Không tìm thấy" — chỉ đọc được trang câu hỏi (BR-16, BR-17) |
| Khách nhắn trong lúc hội thoại Chờ bộ phận khác | Hội thoại về Đang trao đổi; câu hỏi vẫn mở, người được hỏi vẫn trả lời được (BR-17) |
| Hỏi hai người, một người đã trả lời | Vẫn Chờ bộ phận khác tới khi câu hỏi đang mở cuối cùng được trả lời hoặc rút (BR-17) |
| Hội thoại bị gộp khi đang có câu hỏi nội bộ mở | Câu hỏi chuyển sang hội thoại đích; câu trả lời vào đích (BR-18) |
| Chuyển quản lý mà không chọn người, hoặc chọn người không giữ quyền giám sát chat | Bị từ chối (§4.6 bước 17) |
| Người giám sát không được chuyển cho muốn trả lời khách | ⚠️ Bấm **Tiếp quản** trước (BR-12) |
| Khách nhắn khi hội thoại đang hẹn nhắc | Hẹn bị bỏ, hội thoại hiện lại trong danh sách của agent (BR-19) |
| Sale muốn mở lại hội thoại đã quá thời hạn mở lại | ⚠️ "Tiếp tục trong hội thoại mới": hội thoại nối tiếp, mang chứng từ cũ (§4.6 bước 18) |
| Sale mở hội thoại để xem nhưng chưa trả lời | Vẫn nằm trong "Khách đang chờ trả lời" (BR-21) |
| Khách hỏi về yêu cầu huỷ / trả hàng đã gửi | Thẻ tương ứng trong hội thoại hiện trạng thái hiện tại; Sale quyết ở trang đơn (§4.6 bước 15) |
| Khách muốn đổi thiết kế khi Đơn sản xuất đã `In Production` | Agent giải thích không đổi được; ghi nhận; đề xuất phương án (đơn mới với SKU từ bản sửa) |
| Khách nhắn "mẫu in ok" bằng chữ nhưng không bấm trên thẻ | Agent nhắc khách bấm **Duyệt** trên thẻ (hoặc ở mục mẫu thiết kế của tôi); không duyệt thay (BR-10) |
| Khách bấm trên thẻ duyệt mẫu in của vòng đã có kết quả / Đơn sản xuất đã huỷ | Từ chối theo trạng thái ở [17](../17-order-management/README.md); thẻ hiển thị kết quả / trạng thái hiện tại |
| Mẫu in lỗi rõ (lệch màu, sai vị trí) | Khách bấm **Yêu cầu in lại** kèm ghi chú; Điều phối sản xuất ghi lý do lỗi in của bên sản xuất (`PRINT_DEFECT`) ở [17](../17-order-management/README.md) (không tính vào số lần in mẫu miễn phí) |
| Khách nhắn "chờ sản xuất cũng được" bằng chữ nhưng không bấm thẻ thiếu thùng | Agent nhắc khách bấm trên thẻ; không chọn thay (BR-15). Cần xử lý ngay thì agent làm theo [17](../17-order-management/README.md) §4.14 bước 59 (không qua thẻ, ghi căn cứ) |
| Khách nhận thẻ thiếu thùng nhưng nhắn "huỷ đi" *(✅ Chốt lại 2026-11-29)* | Thẻ không có hướng huỷ. Agent hướng dẫn khách gửi **yêu cầu huỷ** trên trang đơn ở cổng (từ hội thoại: lối "Yêu cầu huỷ / trả hàng cho đơn này" — §4.6 bước 15) và xử lý theo luồng huỷ thường ([17](../17-order-management/README.md) §4.8; có phí thì chọn bên chịu phí); đơn huỷ thì thẻ hết hiệu lực |
| Khách bấm trên thẻ thiếu thùng đã hết hiệu lực / đã bị thay | Từ chối theo trạng thái ở [17](../17-order-management/README.md) §5.6; thẻ hiện trạng thái hiện tại, thẻ mới (nếu có) nằm cuối hội thoại |
| Sale khác (không được giao hội thoại) muốn gửi thẻ thiếu thùng | Không gửi được (BR-12, BR-15); vẫn **Thực hiện** được hướng khách đã chọn trên trang đơn, ghi "làm hộ" ([17](../17-order-management/README.md) BR-32) |
| Tranh chấp "đã hứa giảm giá qua chat" | Lịch sử hội thoại là bằng chứng; ưu đãi chỉ có hiệu lực khi đã ghi trên báo giá (BR-04) |
| Spam / lạm dụng | Chặn theo tài khoản; cảnh báo người giám sát chat |

---

## 7. Liên kết với các module khác

| Module | Quan hệ |
|--------|---------|
| [12 · Quản lý mẫu & thiết kế](../12-product-design/README.md) | Bản thiết kế hoặc **dự án thiết kế** khách tự làm là ngữ cảnh hội thoại; trạng thái bản thiết kế (chờ duyệt / đã duyệt / bị trả lại) hiện trên thẻ yêu cầu báo giá, từng dòng với thẻ cả dự án (BR-25 của 12); chat không thiết kế, không gửi duyệt, không duyệt |
| [13 · Catalog](../13-catalog/README.md) | Khách mở chat từ quy cách / SKU riêng / mẫu thiết kế / đơn cũ (hỏi hàng, đặt lại); **"Yêu cầu báo giá"** trên bản thiết kế / gửi duyệt kèm yêu cầu báo giá trong dự án và **"Yêu cầu báo giá cả dự án"** sinh thẻ yêu cầu báo giá; agent gửi link sản phẩm / SKU riêng; duyệt mẫu in làm được ở cả mục mẫu thiết kế của tôi và thẻ chat |
| [14 · Báo giá, Đơn hàng & Hợp đồng](../14-cart-and-order/README.md) | Lập báo giá từ thẻ yêu cầu báo giá (khi bản `Approved`; thẻ nhiều dòng của dự án → một báo giá nhiều dòng, khi mọi dòng đã `Approved`; số thùng gợi ý, ngày giao mong muốn → ngày giao khách yêu cầu); thẻ báo giá (khách chấp nhận / yêu cầu sửa); gửi hợp đồng, nhận file hợp đồng đã ký; giá trên báo giá do Sale nhập, giảm quá ngưỡng thì Quản lý kinh doanh duyệt giá trước khi gửi khách (BR-10, BR-24 của 14) |
| [15 · Thanh toán theo hợp đồng & Công nợ](../15-payment/README.md) | Thẻ thông tin chuyển khoản theo đợt; nhắc đợt đến hạn / quá hạn và công nợ phải thu |
| [21 · E-invoice](../21-e-invoice/README.md) | Thẻ hoá đơn (hoá đơn đã phát hành của từng lần giao, tải XML / PDF); chat không phát hành hay sửa hoá đơn |
| [17 · Order Management](../17-order-management/README.md) | Tra cứu đơn và trạng thái giao; tiến độ Đơn sản xuất; **thẻ duyệt mẫu in** (vòng mẫu, kết quả Duyệt / Yêu cầu in lại); **thẻ "Đơn thiếu N thùng"** (§4.14 của 17: khách chọn hướng, Sale Thực hiện bằng thao tác của 17); tạo yêu cầu đổi / huỷ / trả; đổi thiết kế của đơn theo quy trình thay đổi đơn; *(✅ 2026-12-03)* thẻ **yêu cầu huỷ đơn**, **yêu cầu trả hàng**, **giao không thành công**, ⚠️ **tiến độ in** (chỉ đọc, cập nhật tại chỗ — §4.5, §4.6 bước 15); lối từ hội thoại về đơn tới hộp yêu cầu huỷ / trả hàng của trang đơn |
| [18 · Customer Information](../18-customer-information/README.md) | Hồ sơ khách, lịch sử tương tác & mua hàng; lưu vết hội thoại. **Sale phụ trách khách**, người thay và quy tắc "ai lo khách này hôm nay" quyết định định tuyến (§4.1); nhận hội thoại từ hàng chờ làm Sale thành người phụ trách; đổi người phụ trách / khoá tài khoản Sale kéo hội thoại theo; người phụ trách / người đang lo thay quyết định ai đọc được hội thoại (BR-16); yêu cầu đổi Sale của khách đi qua 18 §4.7 |
| [09 · Shipping](../../warehouse/09-shipping/README.md) | Xử lý khiếu nại giao hàng, đơn trễ |
| [00 · Tổng quan hệ thống](../../00-system-overview/README.md) | Quyền `chat-internal-requests` và quyền giám sát chat (§2.3); chuông chat cho nhân viên (§6, BR-20) *(✅ 2026-12-03)* |
