# 08 — Kiểm thùng & Dán nhãn giao hàng (Outbound Check & Labeling)

## 1. Mục đích (Purpose)

Kiểm lần cuối các **thùng thành phẩm (LPN)** đã [lấy](../07-picking/README.md) cho đơn — thùng lấy thẳng về khu xuất hàng (`DISPATCH`) hoặc chuyển từ **khu chờ xuất (`STAGING`)** sang. Sau đó **dán nhãn giao hàng** lên từng thùng và **gom các thùng thành shipment** để bàn giao [Shipping](../09-shipping/README.md).

Module đảm bảo: **đúng đơn – đúng SKU – đủ số thùng – mỗi thùng có kích thước, khối lượng và nhãn giao hợp lệ**. Đây là **chốt kiểm soát cuối** trước khi hàng rời kho.

> Đã chốt 2026-11-04: thành phẩm về kho đã được đơn vị sản xuất **đóng thùng sẵn** và chỉ xuất **nguyên thùng** ([07](../07-picking/README.md)). **Thùng LPN chính là kiện giao**: kho **không đóng lại hàng** — không chọn loại kiện, không cân đo, không niêm phong, không mở bộ kiện. Kích thước và khối lượng của thùng lấy từ **quy cách thùng** khai báo cho SKU ([01](../01-product-creation/README.md)). SKU in theo mẫu của khách đã mang thiết kế ([12](../../ecommerce/12-product-design/README.md)), nên chỉ kiểm **đúng SKU / đủ số thùng**. Thư mục giữ tên `08-packing`.

> **Đã chốt 2026-11-05:** không có khu kiểm thùng riêng (bỏ loại khu `PACKING`). Kiểm thùng & dán nhãn làm **tại khu xuất hàng (`DISPATCH`)**: thùng lấy xong đưa thẳng về đây, in và dán nhãn tại chỗ, bấm "Đã kiểm thùng", gom shipment, chờ xe ([09](../09-shipping/README.md)). Quy trình, trạng thái phiên kiểm thùng và thùng giao giữ nguyên. Khác với **khu chờ xuất (`STAGING`)** — nơi giữ thùng của đơn chưa được phép xuất, chưa trừ tồn ([07](../07-picking/README.md) §1).

> **Đã chốt 2026-11-05:** mọi thùng của một SKU đúng **số cái chuẩn / thùng** ([03](../03-receipt/README.md) BR-13), nên mọi thùng có **cùng kích thước và cùng khối lượng thùng đầy** theo quy cách thùng; không có thùng nhỏ hơn chuẩn, không tính khối lượng riêng cho từng thùng. Xem [open-questions B24, E14](../../open-questions/README.md).

> **Đã chốt 02/12/2026 tối (chủ dự án — mục 6, [open-questions LC-*](../../open-questions/README.md)):** mỗi thùng có **mã nhãn vận chuyển** riêng (`<mã đơn>-C<n>-V<v>`, §BR-13), **không còn dùng mã LPN làm mã kiện giao**. ~~Kiểm thùng thành một bước hai lần quét~~ *(thay bằng chốt 04/12/2026 bên dưới: kiểm thùng không quét)*. Nhãn do **máy chủ phát ngay khi bắt đầu phiên** — dù bắt đầu từ web hay từ ứng dụng di động — và **web in** sau đó (*LC-IN-0212*, *LC-MOBPHAT-0212*). Hàng hoàn vẫn chỉ quét LPN ([03](../03-receipt/README.md), *LC-HOAN*).

> ✅ **Đã chốt 04/12/2026 (chủ dự án — in thay quét, [open-questions §J](../../open-questions/README.md)):** **kiểm thùng không quét.** Bắt đầu phiên → máy chủ phát nhãn (giữ *LC-MOBPHAT-0212*) → **in bộ mẫu in vận chuyển** (nhãn 100 × 150 mm từng thùng + bảng "In toàn bộ", **một file PDF**; ghi người in, lúc in) → dán nhãn → bấm **"Đã kiểm thùng"**. Ô quét chỉ còn là **"Thử quét"**: cho biết một mã là gì, **không ghi gì** và không bước nào bắt quét. Thay *LC-KHOP-0212*, *LC-Q1-0212*, *LC-LPN-FIRST* và chữ "quét" trong *LC-IN-0212*. Bước lấy hàng ([07](../07-picking/README.md)) vẫn quét LPN.

---

## 2. Actor liên quan

| Actor | Vai trò |
|-------|---------|
| **Nhân viên kho (kiểm thùng)** | Bắt đầu phiên kiểm thùng, **in bộ mẫu in vận chuyển** và dán nhãn lên từng thùng, **Thử quét** khi cần, loại thùng hư hỏng, in lại nhãn hỏng (chỉ in), bấm **"Đã kiểm thùng"**. **Chỉ người bắt đầu phiên** được thao tác tiếp. |
| **Quản lý kho (Warehouse Manager)** — của kho xuất | **Cho chuyển cả tác vụ** của đơn từ khu chờ xuất sang khu xuất hàng ([07](../07-picking/README.md) §4.3); xử lý khi thiếu thùng (phân bổ lại — [07](../07-picking/README.md) §4.4); thao tác thay nhân viên trên mọi phiên; **giao phiên đang làm cho nhân viên kho khác** của kho xuất *(✅ 2026-12-02 — BR-12)*; cách ly thùng hư hỏng ([20](../20-inventory-control/README.md) §4.8); nhận cảnh báo đợt thanh toán `BEFORE_DELIVERY` chưa thu, kèm **thông báo trong ứng dụng** khi hoàn tất kiểm thùng (§4.4 bước 9). |
| **Nhân viên Sale (Sales Staff)** | Cho phép giao một phần; quyết định với khách khi thiếu thùng mà không phân bổ lại được — gửi thẻ "Đơn thiếu N thùng", khách chọn, Sale thực hiện ([17](../../ecommerce/17-order-management/README.md) §4.14); treo đơn lý do `ADDRESS` khi địa chỉ giao không hợp lệ; nhắc khách thanh toán đợt `BEFORE_DELIVERY` ([17](../../ecommerce/17-order-management/README.md)); nhận **thông báo trong ứng dụng** khi đơn hoàn tất kiểm thùng mà còn đợt `BEFORE_DELIVERY` chưa thu (§4.4 bước 9). |
| **Hệ thống** | Chỉ mở phiên khi đã lấy hàng xong. Lấy kích thước, khối lượng, cờ cho phép xoay của thùng từ quy cách thùng của SKU. Tính khối lượng quy đổi. Gom thùng thành shipment. Phát mã nhãn vận chuyển cho từng thùng **ngay khi bắt đầu phiên** (web hay mobile); ghi người in / lúc in bộ mẫu in; trả lời **Thử quét** (không ghi gì). Nhãn **không khoá** huỷ đơn hay đổi địa chỉ giao; hai việc này làm được tới khi **xe đầu tiên chở hàng của đơn bàn giao** (BR-04). Cảnh báo đợt `BEFORE_DELIVERY` chưa thu; gửi **thông báo trong ứng dụng** cho Quản lý kho của kho xuất và Sale phụ trách đơn (§4.4 bước 9). |

---

## 3. Input / Output

### Input

| Trường | Mô tả | Bắt buộc |
|--------|-------|----------|
| Thùng đã lấy của đơn | Phần lấy hàng của task đã `Picked` ([07](../07-picking/README.md)); các thùng LPN nằm ở khu xuất hàng — lấy thẳng, hoặc đã chuyển từ khu chờ xuất | Có |
| **Bộ mẫu in vận chuyển** *(✅ 04/12/2026)* | Một file PDF gồm nhãn 100 × 150 mm của từng thùng + bảng "In toàn bộ"; hệ thống ghi **người in** và **lúc in** (§4.3 bước 6) | Có (trước "Đã kiểm thùng") |
| **Quy cách thùng của SKU** | Số cái chuẩn / thùng, kích thước D × R × C (cm), khối lượng thùng đầy (kg), cờ cho phép xoay (của Inventory Item) — khai báo ở [01](../01-product-creation/README.md) | Có |
| Thông tin giao hàng của đơn | Người nhận, điện thoại, địa chỉ giao ([17](../../ecommerce/17-order-management/README.md)); địa chỉ kho gửi / hoàn hàng ([06](../06-warehouse-map-slotting/README.md)) | Có |

### Output

| Kết quả | Dùng bởi |
|---------|----------|
| **Thùng giao (outbound carton)** — định danh bằng mã LPN, kèm mã nhãn vận chuyển; SKU, lô, số lượng, kích thước, khối lượng thực & quy đổi, cờ cho phép xoay | 09 Shipping (kế hoạch chuyến xe) |
| **Nhãn giao hàng (nhãn vận chuyển)** — mỗi thùng một **mã nhãn vận chuyển** riêng, phát khi bắt đầu phiên, in trong bộ mẫu in, dán lên thùng cạnh nhãn LPN | Dán lên thùng; đối chiếu bằng **Thử quét**; in kèm bộ chứng từ bàn giao ([09](../09-shipping/README.md)) không in lại nhãn |
| **Shipment** `Ready to Dispatch` — các thùng đã dán nhãn của lần hoàn tất, mã `<mã đơn>-S<n>` | 09 Shipping |
| **Cảnh báo đợt `BEFORE_DELIVERY` chưa thu** khi hoàn tất | Nhân viên kho, Quản lý kho, Sale |
| **Thông báo trong ứng dụng** (hộp thông báo — [00 §6](../../00-system-overview/README.md)) về đợt `BEFORE_DELIVERY` chưa thu, gửi khi hoàn tất | Mọi Quản lý kho của kho xuất; Sale phụ trách khách của đơn (quy tắc chung — [18](../../ecommerce/18-customer-information/README.md) BR-20, *2026-11-28*) |
| Cập nhật đơn: `Packed` (đã kiểm đủ thùng & dán nhãn) / `Partially Fulfilled` | 17 Order Management |

---

## 4. Luồng nghiệp vụ từng bước (Step-by-step)

### 4.1. Bắt đầu

1. **Hàng chờ kiểm** — đơn có phần lấy hàng `Picked`, thùng đã ở khu xuất hàng:
   - đơn lấy thẳng về `DISPATCH`; hoặc
   - đơn có thùng giữ ở khu chờ xuất, đã được Quản lý kho cho chuyển cả tác vụ sang khu xuất hàng ([07](../07-picking/README.md) §4.3).

   Đơn còn `Awaiting Stock` chỉ hiện khi Sale đã **cho phép giao một phần** (giao trước phần đã có).
2. **Bắt đầu** — nhân viên kho bấm bắt đầu → phiên `In Progress`, ghi người bắt đầu. Từ đây **chỉ người đó** (hoặc Quản lý kho) thao tác. Quản lý kho có thể **giao phiên** đang `In Progress` cho nhân viên kho khác *(✅ 2026-12-02 — BR-12)*.
   - **Bắt đầu cũng phát nhãn** *(✅ Đã chốt 03/12/2026 — LC-MOBPHAT-0212 "có")*: trong **cùng một lần bắt đầu**, máy chủ phát **mã nhãn vận chuyển phiên bản 1** cho mọi thùng của phiên chưa có nhãn (bước 6) — bắt đầu từ **web** hay từ **ứng dụng di động** đều như nhau. Ứng dụng di động **không in**; **web in** sau đó. Bắt đầu lại (gọi lần hai, mạng chập chờn gửi lại) **không đổi gì** nếu các thùng đã có nhãn.

### 4.2. Thử quét & loại thùng hư hỏng

> **Đã chốt 04/12/2026 (thay *LC-IN-0212* phần quét):** nhãn của cả phiên do máy chủ **phát ngay khi bắt đầu** và **web in ngay sau đó** trong **bộ mẫu in** (bước 2, 5–6, §4.3); nhân viên dán nhãn rồi bấm **"Đã kiểm thùng"** (§4.4). **Không có bước nào bắt quét.** Lỗi hiện **một câu ngắn ngay dưới ô**, không hiện thông báo lỗi kỹ thuật; lỗi mạng tự thử lại.

3. **Thử quét** *(✅ 04/12/2026)* — ô quét ở trạm (web và mobile) **chỉ để thử, không ghi gì** (không đổi trạng thái thùng, không ghi lịch sử, không khoá). Quét hoặc nhập một mã, hệ thống cho biết mã đó là gì:
   - **mã LPN** → thùng nào (C3), thuộc đơn nào, có thuộc phiên này không;
   - **mã nhãn vận chuyển** → thùng nào, đơn nào, phiên bản; "mới nhất" hoặc "nhãn cũ v{x}, mới nhất v{y}"; thùng đã loại; mã nhập tay thiếu `-V<v>` được hiểu là bản mới nhất (BR-13);
   - **mã lạ** hoặc không thuộc phiên này → "Không nhận ra mã" / "Không thuộc phiên này".
   - Thử quét **không phải điều kiện** của bước nào: không có ô nào khoá, không có nút xác nhận từng thùng.
   - Số cái trong thùng là số cái chuẩn / thùng của SKU; **không mở thùng để đếm**.
4. **Thùng hư hỏng bên ngoài** (móp, rách, ướt) → nhân viên **loại thùng** khỏi đơn → thùng `Removed`. Thùng vào hàng chờ cất lại của [07](../07-picking/README.md) §4.5 và được cất nguyên thùng vào khu `QUARANTINE` ([20](../20-inventory-control/README.md) §4.8). Phần thiếu của dòng đơn xử lý như thiếu hàng ([07](../07-picking/README.md) §4.4) hoặc giao một phần; không phân bổ lại được thì khách chọn hướng trên thẻ "Đơn thiếu N thùng" ([17](../../ecommerce/17-order-management/README.md) §4.14) *(✅ 2026-11-28)*.
   - **Lịch sử đơn:** mỗi lần kho loại thùng, lịch sử đơn có thêm một dòng *"Kho loại thùng LPN… (hư hỏng) – giao một phần"* (đơn đã cho giao một phần) hoặc *"… – đơn treo, chờ Sale quyết"* (đơn bị treo), kèm ghi chú của kho; nhân viên thấy, khách không thấy *(Quyết định 28/11/2026, WF4-F2C)*.
   - **Đơn chưa cho giao một phần:** loại thùng **treo đơn lý do `INVENTORY`** ngay lúc loại ([07](../07-picking/README.md) §4.4 bước 9); quản lý kho phân bổ lại thùng thay thế thì đơn tự gỡ treo. Khi Sale **cho phép giao một phần** mà đơn đang treo **chỉ vì thùng bị loại** (không còn dòng lấy hàng thiếu / báo thiếu, không treo vì lý do nào khác), hệ thống **tự gỡ treo** — ghi vào lịch sử đơn, đơn về đúng trạng thái trước khi treo — để dán nhãn và hoàn tất một phần tiếp được *(Quyết định 28/11/2026, WF4-F2)*. Đơn treo vì lý do khác, hoặc còn dòng thiếu, thì giữ nguyên treo.
   - **Đơn đã cho giao một phần:** loại thùng **không treo đơn** — chỉ ghi lại việc loại (người loại, lúc nào, ghi chú — trên thùng, trong nhật ký thao tác và thành một dòng của lịch sử đơn); kho dán nhãn và hoàn tất một phần ngay, phần thiếu giao sau *(Quyết định 28/11/2026, WF4-F2B)*.

### 4.3. Phát nhãn, in bộ mẫu in & dán nhãn vận chuyển

5. **Kích thước & khối lượng** — khi **phát nhãn**, hệ thống ghi cho thùng theo **quy cách thùng của SKU** ([01](../01-product-creation/README.md)): kích thước D × R × C, khối lượng thùng đầy, cờ cho phép xoay — giống nhau cho mọi thùng của SKU (§1). Tính **khối lượng quy đổi** = D × R × C / 6.000 (BR-09). **Tất cả hoặc không:** có SKU thiếu quy cách thùng → không phát được nhãn cho cả phiên, màn hình liệt kê SKU thiếu (BR-07).
6. **Phát nhãn khi bắt đầu phiên, in bộ mẫu in** *(✅ Đã chốt 02/12/2026 tối — LC-IN-0212 "đầu phiên", LC-TEN-0212; cập nhật 04/12/2026)* — **máy chủ phát khi bắt đầu phiên** (bước 2, *LC-MOBPHAT-0212* — bắt đầu từ web hay mobile đều phát) **mã nhãn vận chuyển phiên bản 1** cho mọi thùng chưa có nhãn; việc phát nhãn **không đổi trạng thái thùng**. **Web in một lượt cho cả phiên** bằng nút **"In bộ mẫu in"** *(✅ 04/12/2026)*: **một file PDF** gồm nhãn 100 × 150 mm của mọi thùng chưa loại + bảng "In toàn bộ"; hệ thống **phát nhãn còn thiếu** rồi in (đơn đang treo hoặc SKU thiếu quy cách thùng → chặn — BR-07), và **ghi người in, lúc in**. Mobile **không in**. Phát lại khi nhãn đã có là **không làm gì** (không thêm nhãn, không tăng phiên bản, không ghi thêm lịch sử in). Đơn đang treo thì bắt đầu vẫn được nhưng **chưa có nhãn**; khi đã gỡ treo, web bấm "In nhãn" (hoặc bắt đầu lại) để máy chủ phát. Thùng nhận thêm sau khi đã in bộ (lấy bổ sung) làm **mẫu in cũ** → **"Tạo lại mẫu in"** (bên dưới) *(✅ 05/12/2026, thay "In nhãn thùng mới (n)" của 04/12/2026)*. Nhân viên **dán nhãn lên thùng** cạnh nhãn LPN.
   - **Tạo một lần, in bao nhiêu lần cũng được** *(✅ Đã chốt 05/12/2026 — chủ dự án duyệt bản vẽ "Trạm kiểm thùng — nút lên góc phải trên")*: nút ở **góc phải trên cùng, cùng hàng số đơn** (như "Biên bản bàn giao" của trang chuyến), theo thứ tự **"＋ Tạo mẫu in" → "🖨 In mẫu in" → "✓ Đã kiểm thùng"**. Lần in đầu **tạo mẫu in** (phát nhãn còn thiếu như trên); sau đó **"In mẫu in" in lại đúng mẫu đó không giới hạn số lần**, kể cả **sau "Đã kiểm thùng"**, **tới khi lô giao của thùng được bàn giao** (thùng đã bàn giao không in nữa). In lại **giữ phiên bản nhãn hiện tại** — **không tăng phiên bản, không vô hiệu nhãn nào**, không cần lý do; **mỗi lần in đều được ghi** (ai in, lúc nào, bao nhiêu nhãn) và xem được ở **"Lịch sử in (n lần)"**. Dưới nút ghi "Tạo lúc … · người tạo · đã in n lần". Đây khác **"In lại nhãn"** một thùng (bên dưới: phiên bản +1, nhãn cũ vô hiệu).
   - **Mẫu in cũ → "Tạo lại mẫu in"** *(✅ 05/12/2026)*: sau lần in gần nhất mà **có thùng nhận thêm, có thùng bị loại** (hư hỏng, hoặc rời khỏi đơn theo shipment bị huỷ), **hoặc nhãn một thùng được in lại lên phiên bản mới** (in lại nhãn, đổi địa chỉ giao) thì mẫu in **đã cũ**: nút chính đổi thành **"↻ Tạo lại mẫu in"** và **"Đã kiểm thùng" bị chặn tới khi tạo lại**. Tạo lại là in lại cả mẫu theo thùng hiện có (thùng mới có nhãn, thùng đã loại không còn, nhãn ở phiên bản mới nhất) và cũng được ghi vào lịch sử in. Hệ thống tự biết mẫu cũ từ dữ liệu sẵn có (lúc phát từng phiên bản nhãn, lúc loại thùng, lúc in), không cần ai đánh dấu.
   - **Nội dung nhãn 100 × 150 mm:** mã vạch (QR góc trên, Code 128 dưới cùng) mang **mã nhãn vận chuyển**; mã đầy đủ in **chữ to** dưới mã vạch để nhập tay khi mã vạch hỏng; dòng "mã + phiên bản"; dòng **"LPN: …" chữ nhỏ, không có mã vạch** (*LC-MA*); mã đơn, người nhận, điện thoại, địa chỉ giao, kho gửi / địa chỉ hoàn hàng, SKU, số cái, khối lượng, khối lượng quy đổi, kích thước, ký hiệu không xoay. **Không in:** mã shipment, mã chuyến, số điểm giao, giá. *(✅ 10/12/2026 — XR-2)* Không còn mã vận đơn; **mã chuyến** (kèm mã vạch) chỉ in trên **biên bản bàn giao vận chuyển** của chuyến ([09](../09-shipping/README.md) BR-24).
   - Các **chú thích cố định** trên nhãn (tên từng trường) ghi **song ngữ: tiếng Việt trước, tiếng Anh sau** *(✅ Đã chốt 2026-11-19)*.
   - Thuật ngữ trên màn hình: **"Mã nhãn vận chuyển"** — là mã của **từng thùng**, không phải **mã chuyến** của xe ([09](../09-shipping/README.md) BR-24 — mã chuyến thay mã vận đơn, *✅ 10/12/2026 — XR-2*) *(✅ Đã chốt 02/12/2026 tối — LC-TEN-0212)*.
   - **Bảng "In toàn bộ" của phiên** *(✅ Đã chốt 02/12/2026 tối — LC-SHEET-0212 "cả hai")*: ngoài nhãn 100 × 150 mm từng thùng (**giữ nguyên, không bị thay**), phiên có nút **"In toàn bộ"** in một bảng cả phiên giống phiếu lấy hàng ([07](../07-picking/README.md)): mỗi thùng một dòng, **cột trái là LPN, cột phải là mã nhãn vận chuyển**. Bảng giúp nhân viên đối chiếu nhanh, không thay nhãn dán trên thùng; từ 04/12/2026 bảng nằm **trong bộ mẫu in**, không cần quét. *(✅ Đã chốt 02/12/2026 tối — LC-INALL2-0212)* Bảng **luôn hiện phiên bản nhãn mới nhất** của từng thùng, **không có thùng đã loại** (`Removed`), và **in được tới khi xe bàn giao** (xác nhận bàn giao — [09](../09-shipping/README.md)).
7. **Nhãn không khoá đơn** *(✅ Đã chốt 02/12/2026 tối — LC-KHOA2-0212 "bỏ hẳn"; mốc cập nhật 04/12/2026)* — phát nhãn, in nhãn hay Thử quét **không** làm đơn mất quyền huỷ hoặc đổi địa chỉ giao; mốc là **bàn giao xe đầu tiên chở hàng của đơn** (BR-04). Nhãn rách, mất, hoặc địa chỉ giao đổi sau khi in → **in lại** (bên dưới).
   - **In lại:** nhãn rách, mất, mờ, hoặc đổi quy cách → **in lại** từng thùng, kèm lý do (`TORN` / `LOST` / `UNREADABLE` / `SPEC_CHANGED` / `OTHER`): **phiên bản +1, nhãn cũ vô hiệu**, ghi lịch sử in. **In lại chỉ là in** — không quét lại (BR-08). Thùng đã vào shipment / đã trên xe thì in lại nhãn không bắt in lại bộ chứng từ bàn giao ([09](../09-shipping/README.md) BR-37), nhưng bàn giao bị chặn tới khi nhãn mới đã in.
   - **Thùng kiểu cũ:** thùng đã `Labeled` theo cách cũ (mã vạch là LPN) mà chưa bàn giao được đánh dấu **"Cần in lại nhãn"** *(✅ Đã chốt 02/12/2026 — LC-CU-b)*; in lại là có mã nhãn mới, in xong là hết đánh dấu.

### 4.4. Hoàn tất

8. **"Đã kiểm thùng"** *(✅ 04/12/2026 — một nút, thay "Hoàn tất kiểm thùng")* — hệ thống kiểm theo thứ tự:
   1. phiên `In Progress`, đúng người bắt đầu hoặc Quản lý kho (BR-06), đơn **không treo**;
   2. **bộ mẫu in đã in ít nhất một lần** (chưa in → chặn tới khi in) **và chưa cũ** (mẫu cũ → chặn tới khi "Tạo lại mẫu in", §4.3 bước 6 — *✅ 05/12/2026*);
   3. mọi thùng chưa loại và chưa vào shipment **đã có nhãn và nhãn phiên bản hiện tại đã được in** (BR-08), ít nhất một thùng;
   4. thiếu thùng so với dòng đơn **trong đợt giao của task** (thùng bị loại, dòng lấy hàng bị thiếu) thì phải chọn **giao một phần** kèm **ghi chú**, và đơn phải được Sale cho phép giao một phần. Các thùng thuộc đợt giao sau không tính là thiếu ([17](../../ecommerce/17-order-management/README.md) BR-29).

   Các thùng của lần "Đã kiểm thùng" chuyển `Labeled` và gom thành **một shipment** `Ready to Dispatch`:
   - đủ thùng → phiên `Completed`, đơn `Packed`;
   - một phần → phiên vẫn `In Progress`, đơn `Partially Fulfilled`. Phần còn lại kiểm tiếp khi thùng được lấy bổ sung ([07](../07-picking/README.md) §4.3).
9. **Cảnh báo thanh toán** — nếu hợp đồng của đơn còn **đợt `BEFORE_DELIVERY` chưa thu đủ** ([15](../../ecommerce/15-payment/README.md)), kết quả hoàn tất kèm **cảnh báo số tiền** (không chặn). Đồng thời hệ thống gửi **thông báo trong ứng dụng** (hộp thông báo — [00 §6](../../00-system-overview/README.md)) cho **Quản lý kho của kho xuất** và **Sale phụ trách khách** của đơn *(✅ Đã chốt 2026-11-19; người nhận phía Sale theo quy tắc chung từ 2026-11-28 — [00 §6](../../00-system-overview/README.md))*. Bàn giao sẽ bị chặn tới khi đợt đó đã thu ([09](../09-shipping/README.md)), trừ khi Sale **cho phép giao trước khi trả** đợt giao đó ([15](../../ecommerce/15-payment/README.md) §4.14). *(✅ 2026-12-05)* **Khách** cũng nhận nhắc "Hàng đã sẵn sàng, thanh toán để giao" ([15](../../ecommerce/15-payment/README.md) §4.12 bước 41). Đợt giao đã được cho phép giao trước khi trả thì thông báo cho Quản lý kho / Sale và lời nhắc khách ghi rằng hàng **được giao trước khi thanh toán** và khoản tiền **vẫn còn phải thu** *(cho phép giao trước khi trả: backend PR #646, chưa merge)*.
10. Shipment nằm tại khu xuất hàng (`DISPATCH`), chờ bàn giao → [Shipping](../09-shipping/README.md). **Mọi đơn giao nguyên chuyến**, nên shipment đi tiếp vào kế hoạch xếp hàng lên xe (Load Planning) ở [09](../09-shipping/README.md) *(✅ Đã chốt 2026-11-05: bỏ gửi kiện qua hãng; ✅ 10/12/2026 — XR-0: mọi chuyến do xe và tài xế của công ty chở)*. *(✅ 11/12/2026 — [open-questions XR-7](../../open-questions/README.md))* Shipment sinh ở đây có thể được **tách** ở 09: khi chốt kế hoạch xếp xe, phần thùng trên mỗi xe khác thành shipment mới cùng đơn, mã `<mã đơn>-S<n>` kế tiếp — **mỗi xe một shipment** ([09](../09-shipping/README.md) BR-56); kiện để lại cũng tách như cũ. Nhãn không ghi mã shipment nên không in lại.

---

## 5. Trạng thái / Vòng đời (Lifecycle)

### 5.1. Phiên kiểm thùng (theo đơn)

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Pending` | Chờ lấy hàng xong / chờ bắt đầu | → `In Progress`, → `Cancelled` | Nhân viên kho |
| `In Progress` | Đang in nhãn & dán nhãn; chỉ người bắt đầu (hoặc Quản lý kho) thao tác | → `Completed` ("Đã kiểm thùng" đủ), → `In Progress` ("Đã kiểm thùng" một phần; hoặc Quản lý kho **giao phiên** cho người khác — BR-12), → `Cancelled` | Nhân viên kho; Quản lý kho (giao phiên) |
| `Completed` | Đã kiểm đủ thùng & dán nhãn; mọi thùng đã có shipment | *(cuối)*; → `Cancelled` khi đơn bị huỷ trước khi xe đầu tiên chở hàng của đơn bàn giao (BR-04); → `In Progress` **chỉ khi** một shipment `Ready to Dispatch` của đơn bị huỷ ([09](../09-shipping/README.md) §5.1), để kiểm các thùng thay thế *(✅ Đã chốt 2026-11-19)* | Nhân viên kho |
| `Cancelled` | Đơn bị huỷ **trước khi xe đầu tiên chở hàng của đơn bàn giao** (BR-04) — kể cả sau khi đã kiểm thùng; thùng vào hàng chờ cất lại | *(cuối)* | Hệ thống |

```mermaid
stateDiagram-v2
    state "In Progress" as InProgress
    [*] --> Pending
    Pending --> InProgress: Bắt đầu (lấy hàng đã xong)
    InProgress --> InProgress: Đã kiểm thùng một phần / Quản lý kho giao phiên
    InProgress --> Completed: Đã kiểm thùng (đủ thùng)
    Pending --> Cancelled: Đơn huỷ
    InProgress --> Cancelled: Đơn huỷ (trước khi bàn giao xe đầu tiên)
    Completed --> Cancelled: Đơn huỷ (trước khi bàn giao xe đầu tiên)
    Completed --> InProgress: Huỷ shipment Ready to Dispatch (kiểm thùng thay thế)
    Completed --> [*]
    Cancelled --> [*]
```

### 5.2. Thùng giao (Outbound carton)

Thùng có **bốn trạng thái** đang dùng (`Checked` chỉ còn trong lịch sử — từ 04/12/2026 không còn bước quét); nhãn có **phiên bản** (`V1`, `V2`…) và dấu **"đã in"** (phiên bản đã in, người in, lúc in) đi kèm. Nghĩa *(✅ Đã chốt 02/12/2026 tối — mục 6; cập nhật 04/12/2026)*:

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `To Check` | Thùng đã lấy cho đơn, đang ở khu xuất hàng, **chưa "Đã kiểm thùng"**. Nhãn có thể **đã phát** và **đã in** (phát / in nhãn không đổi trạng thái) | → `Labeled` ("Đã kiểm thùng"), → `Removed` | Nhân viên kho |
| `Checked` | *(Chỉ còn trong lịch sử, 04/12/2026 — trước đây: đã quét LPN, chờ quét nhãn.)* Không còn thùng mới vào trạng thái này | → `Labeled`, → `Removed` | — |
| `Labeled` | **"Đã kiểm":** thùng có nhãn **phiên bản hiện tại đã in** khi bấm "Đã kiểm thùng"; gom vào shipment. **In lại nhãn** (phiên bản +1) thì thùng vẫn `Labeled`, hiện **"Cần in lại nhãn"** tới khi nhãn mới được in | → `Removed` (thùng hư hỏng, khi chưa thuộc shipment); in lại nhãn (ở lại `Labeled`) | Nhân viên kho |
| `Removed` | Bị loại khỏi đơn (hư hỏng; hoặc đơn huỷ); **nhãn bị vô hiệu**; thùng vào hàng chờ cất lại — nhân viên **bóc nhãn vận chuyển khi cất lại** | *(cuối)* | Nhân viên kho / Hệ thống |

Chữ hiển thị trên màn hình: `To Check` = "Chưa kiểm"; `Labeled` = "Đã kiểm"; thùng bị loại = "Đã loại"; thùng kiểu cũ, thùng đã in lại hoặc thùng có nhãn mới do đổi địa chỉ mà chưa in = "Cần in lại nhãn" (kèm nút "In lại").

```mermaid
stateDiagram-v2
    [*] --> ToCheck: Thùng đã lấy về khu xuất hàng
    ToCheck --> Labeled: Đã kiểm thùng (bộ mẫu in đã in)
    Labeled --> Labeled: In lại nhãn (phiên bản +1) rồi in
    ToCheck --> Removed: Loại thùng / đơn huỷ
    Labeled --> Removed: Loại thùng hư hỏng (chưa thuộc shipment)
    Labeled --> [*]: Gom vào shipment (09)
    Removed --> [*]
```

> Sau khi vào shipment, vòng đời của thùng theo shipment ở [09](../09-shipping/README.md).

---

## 6. Ràng buộc nghiệp vụ (Business Rules) & Edge case

### Business rules

- **BR-01:** Chỉ kiểm thùng khi phần lấy hàng của task đã `Picked` và thùng đã ở khu xuất hàng (thùng ở khu chờ xuất phải được chuyển sang trước — [07](../07-picking/README.md) BR-11). Hoàn tất khi thiếu thùng chỉ được nếu đơn **cho phép giao một phần**, kèm ghi chú.
- **BR-02:** **Thùng LPN là kiện giao.** Kho không mở thùng, không đóng lại hàng, không gộp nhiều thùng thành một kiện. Không chọn loại kiện, không cân đo, không niêm phong tại kho.
- **BR-03:** Mỗi thùng và mỗi shipment chỉ thuộc **một đơn**.
- **BR-04:** **Mốc huỷ đơn và đổi địa chỉ giao là xe đầu tiên chở hàng của đơn được bàn giao; nhãn không khoá đơn** *(✅ Đã chốt 02/12/2026 tối — LC-KHOA2-0212 "bỏ hẳn"; mốc đổi 04/12/2026 — XUAT3-HUY, thay LC-HUY-0212 "trước xếp"; thay luật 2026-11-04 "khoá từ thùng đầu tiên dán nhãn")*. Phát, in, Thử quét nhãn không khoá gì. Đơn **huỷ được và đổi địa chỉ giao được** cho tới khi **xe đầu tiên chở hàng của đơn được xác nhận bàn giao** ([09](../09-shipping/README.md) §4.2 bước 8; [17](../../ecommerce/17-order-management/README.md) BR-12). **Huỷ sau khi đã kiểm thùng:** phiên → `Cancelled` (kể cả phiên đã `Completed`), shipment `Ready to Dispatch` (nếu có) bị huỷ và gỡ khỏi kế hoạch xe, thùng → `Removed`, **nhãn vô hiệu**, thùng vào hàng chờ cất lại ([07](../07-picking/README.md) §4.5), nhân viên **bóc nhãn khi cất lại**. **Đổi địa chỉ giao sau khi nhãn đã in** *(✅ Đã chốt 02/12/2026 tối — LC-DOIDC-0212)*: **hệ thống tự phát phiên bản nhãn +1** cho các thùng đã có nhãn (lý do `SPEC_CHANGED`); thùng hiện **"Cần in lại nhãn"** kèm nút **"In lại"** — ở trạm kiểm thùng và ở trang chuyến; bàn giao bị chặn tới khi nhãn mới đã in (BR-08). **Đổi địa chỉ khi đơn đã trên chuyến** *(✅ 04/12/2026)*: ngoài "Cần in lại nhãn", **bộ chứng từ bàn giao của chuyến phải in lại** ([09](../09-shipping/README.md) BR-37). **Sau khi xe đầu tiên chở hàng của đơn đã bàn giao** *(✅ Đã chốt 02/12/2026 tối — LC-SAUXEP-0212; cập nhật 04/12/2026)*: nút **Huỷ** và **Đổi địa chỉ** của đơn bị **ẩn**, chỉ còn một dòng "Đơn đã bàn giao, không huỷ hay đổi địa chỉ được".
- **BR-05:** Chỉ thùng **đã lấy cho chính task đó** mới được kiểm; mỗi thùng kiểm một lần ("Đã kiểm thùng" không làm lại cho thùng đã `Labeled`).
- **BR-06:** Chỉ **người bắt đầu phiên** thao tác trên phiên đó; Quản lý kho được thao tác thay. Người bắt đầu có thể được đổi bằng **giao phiên** (BR-12).
- **BR-07:** **Kích thước & khối lượng thùng lấy từ quy cách thùng của SKU** ([01](../01-product-creation/README.md)); không nhập tay tại kho. SKU thiếu quy cách thùng thì không in được nhãn và không hoàn tất được tới khi quy cách được bổ sung. Đây là đầu vào của nhãn, bàn giao và kế hoạch xếp hàng ([09](../09-shipping/README.md)).
- **BR-08:** **Nhãn có phiên bản; nhãn cũ vô hiệu; in lại chỉ là in** *(✅ Đã chốt 02/12/2026 — LC-REPRINT-XE; thay 04/12/2026 bằng XUAT3-KT "in, không quét")*. Nhãn phát cho thùng chưa loại (phiên bản 1). In lại một thùng → phiên bản +1, nhãn cũ vô hiệu, ghi lịch sử in (lúc nào, ai, lý do) và **in nhãn mới — không quét lại**. "Đã kiểm thùng" và xác nhận bàn giao ([09](../09-shipping/README.md) BR-18) **bị chặn khi còn thùng "Cần in lại nhãn"** (phiên bản hiện tại chưa in). Thử quét nhãn cũ cho biết "nhãn cũ v{x}, mới nhất v{y}".
- **BR-09:** Khối lượng quy đổi = D × R × C (cm) / 6.000 (hệ số cấu hình được).
- **BR-10:** Kiểm thùng **không trừ tồn**: tồn đã trừ khi lấy thùng sang khu xuất hàng, hoặc khi chuyển cả tác vụ từ khu chờ xuất sang khu xuất hàng ([07](../07-picking/README.md)).
- **BR-11:** Đợt thanh toán `BEFORE_DELIVERY` chưa thu **không chặn kiểm thùng**, chỉ sinh cảnh báo khi hoàn tất; việc chặn nằm ở bàn giao ([09](../09-shipping/README.md)).
- **BR-13:** **Cấu trúc mã nhãn vận chuyển** *(✅ Đã chốt 02/12/2026 tối — LC-MA, LC-TEN-0212)*: `<mã đơn>-C<n>-V<v>` (ví dụ `SO-20261126-000001-C3-V2`) — `C<n>` là số thứ tự thùng của đơn, `V<v>` là phiên bản nhãn. Mã vạch trên nhãn mang **mã đầy đủ có `-V<v>`**; *(✅ Đã chốt 02/12/2026 tối — LC-Q5-0212)* mã nhập tay vào **Thử quét** **thiếu `-V<v>`** được hiểu là **phiên bản mới nhất** của thùng đó. **LPN in trên nhãn chỉ là chữ nhỏ, không có mã vạch.** Thùng loại rồi thay bằng thùng mới thì có số `C<n+1>` và mã mới.
- **BR-14:** *(Bỏ — Quyết định 04/12/2026 XUAT3-KT: không còn quét đối chiếu cặp LPN – nhãn nên không còn mức khớp; Thử quét chỉ báo thông tin, không ghi gì. Thay LC-Q1-0212, LC-KHOP-0212. Mã BR-14 không dùng lại.)*

- **BR-12 *(✅ 2026-12-02)*:** **Giao phiên.** Quản lý kho của kho xuất có thể giao một phiên đang `In Progress` cho **nhân viên kho khác** để người đó làm tiếp (nhân viên nghỉ giữa chừng, đổi ca, quá tải…). (a) Người nhận phải đang hoạt động, được gán vào kho xuất của đơn và khác người đang giữ phiên — cùng điều kiện người nhận task lấy hàng ([07](../07-picking/README.md)). (b) Phiên `Pending` (chưa ai bắt đầu), `Completed`, `Cancelled` thì không có gì để giao. (c) Hiệu lực: người nhận trở thành **người bắt đầu** của phiên theo BR-06 — từ đó chỉ người đó (và Quản lý kho) thao tác, người cũ không thao tác được nữa; thùng đã quét / dán nhãn, shipment đã tạo và trạng thái phiên **giữ nguyên**; người được gán lấy hàng của task ([07](../07-picking/README.md)) không đổi. (d) Hệ thống ghi **nhật ký** ai giao, giao cho ai, lúc nào. Quyền riêng `fulfillment-packing-assignment:UPDATE`, mặc định Quản lý kho và System Admin ([00 §2.3](../../00-system-overview/README.md)); phạm vi theo kho được gán.

### Edge case

| Tình huống | Hướng xử lý |
|------------|-------------|
| Thiếu thùng so với dòng đơn (lấy sót, dòng lấy hàng `Short`) | Không hoàn tất đủ được. Đơn cho phép giao một phần → hoàn tất một phần kèm ghi chú; nếu không → xử lý thiếu ở [07](../07-picking/README.md) |
| Thùng hư hỏng bên ngoài khi kiểm | Loại thùng (`Removed`); cất nguyên thùng vào khu `QUARANTINE` ([20](../20-inventory-control/README.md)); xử lý như thiếu hàng. Đơn chưa cho giao một phần: đơn treo `INVENTORY`, Sale cho phép giao một phần thì tự gỡ treo; đơn đã cho giao một phần: không treo, chỉ ghi việc loại (§4.2 bước 4) |
| Thử quét thùng không thuộc đơn / mã lạ | Chỉ báo "Không thuộc phiên này" / "Không nhận ra mã", không ghi gì; nghi thiếu thùng thì Quản lý kho kiểm lại phần lấy hàng ([07](../07-picking/README.md)) và tồn ([20](../20-inventory-control/README.md)) |
| Nhãn LPN rách | Quản lý kho in lại nhãn LPN theo mã ([03](../03-receipt/README.md)) |
| Nhân viên khác muốn làm tiếp phiên của người đã bắt đầu | Bị chặn; Quản lý kho làm thay hoặc **giao phiên** cho người đó / người khác (BR-12) |
| Giao phiên cho người không thuộc kho xuất, đã bị khoá, hoặc chính người đang giữ phiên | Hệ thống từ chối (BR-12 a); Quản lý kho chọn người khác |
| Khách muốn huỷ đơn hoặc đổi địa chỉ sau khi đã kiểm / dán nhãn thùng | Làm được tới khi xe đầu tiên chở hàng của đơn bàn giao (BR-04). Huỷ → thùng `Removed`, nhãn vô hiệu, cất lại và bóc nhãn. Đổi địa chỉ → hệ thống tự phát nhãn phiên bản +1, thùng hiện "Cần in lại nhãn" + nút "In lại", in lại (BR-04); đơn đã trên chuyến thì in lại cả bộ chứng từ bàn giao. Từ khi xe đầu tiên chở hàng của đơn đã bàn giao: nút Huỷ / Đổi địa chỉ bị ẩn, hiện dòng "Đơn đã bàn giao, không huỷ hay đổi địa chỉ được" — Sale xử lý theo [17](../../ecommerce/17-order-management/README.md) (trả hàng) |
| SKU chưa khai báo quy cách thùng | Không in được nhãn; Quản lý kho bổ sung quy cách thùng ở [01](../01-product-creation/README.md) rồi in |
| Kích thước thực của thùng khác quy cách khai báo | Quản lý kho sửa quy cách thùng ở [01](../01-product-creation/README.md); thùng đã kiểm dùng quy cách mới khi in lại nhãn / lập kế hoạch xe |
| Đơn còn chờ hàng từ Đơn sản xuất (`Awaiting Stock`) | Chỉ kiểm & giao trước phần đã có khi Sale cho phép giao một phần; nếu không, Quản lý kho giữ thùng ở khu chờ xuất hoặc chờ đủ hàng ([07](../07-picking/README.md)) |
| Địa chỉ giao không hợp lệ | Sale treo đơn lý do `ADDRESS` ([17](../../ecommerce/17-order-management/README.md)), liên hệ khách sửa rồi gỡ treo; nhãn đã in mang địa chỉ cũ thì hệ thống tự phát nhãn +1 (`SPEC_CHANGED`), thùng hiện "Cần in lại nhãn" + "In lại", rồi in lại. Xe đầu tiên chở hàng của đơn đã bàn giao: không đổi được; xử lý theo kết quả giao ([09](../09-shipping/README.md)) |
| Đơn đang treo (On Hold, mọi lý do) khi kiểm thùng | Vẫn **bắt đầu phiên** và Thử quét được; chỉ **chặn in bộ mẫu in, dán nhãn giao hàng và "Đã kiểm thùng"** cho tới khi Sale gỡ treo ([17](../../ecommerce/17-order-management/README.md) §4.9). Hàng chờ kiểm thùng vẫn hiện đơn treo, kèm **lý do treo** và người gỡ treo (Sale) — không ẩn đơn *(Quyết định 25/11/2026, WF4-K2)* |
| Hợp đồng còn đợt `BEFORE_DELIVERY` chưa thu | Hoàn tất vẫn được, kèm cảnh báo; bàn giao bị chặn tới khi đợt đó đã thu |
| **Dán nhầm nhãn** sang thùng khác | Nhân viên đối chiếu bằng bảng "In toàn bộ" hoặc **Thử quét** (cho biết nhãn của thùng nào); bóc nhãn, dán đúng nhãn của thùng. Không đổi chỗ nhãn, không cần in lại |
| **Thử quét nhãn cũ** sau khi in lại | Báo "Nhãn cũ v{x}, mới nhất v{y}"; nhân viên bóc nhãn cũ, dán nhãn mới (đã in) |
| Thử quét nhãn của thùng đã loại / không thuộc phiên này | Báo "Thùng đã loại" / "Không thuộc phiên này"; không ghi gì |
| **Thùng bị loại sau khi đã in nhãn** | Nhãn của thùng bị vô hiệu; **bóc nhãn khi cất lại**; thùng thay thế là dòng lấy hàng mới, mã nhãn mới `C<n+1>` |
| **In lại nhãn khi thùng đã trên xe** | In nhãn mới và dán; **không** bắt in lại bộ chứng từ bàn giao nhưng xác nhận bàn giao chặn tới khi nhãn mới đã in (BR-08, [09](../09-shipping/README.md) BR-37) |
| Đơn đang treo khi bắt đầu phiên *(bổ sung cho dòng "Đơn đang treo" về chặn dán nhãn)* | Vẫn bắt đầu phiên; **máy chủ chưa phát được nhãn, chưa in được bộ mẫu in** (màn hình ghi "Đơn đang tạm giữ ({lý do}). Chờ Sale gỡ rồi in nhãn"); gỡ treo xong nút "In bộ mẫu in" hiện ra. Nhãn không khoá đơn (BR-04), nên đơn treo vẫn huỷ / đổi địa chỉ được tới khi xe đầu tiên chở hàng của đơn bàn giao |
| **Bắt đầu phiên lần hai** (gọi lại, mạng chập chờn; hoặc Quản lý kho vào phiên) *(✅ 03/12/2026 — LC-MOBPHAT-0212)* | Không đổi gì nếu mọi thùng đã có nhãn: cùng mã nhãn, phiên bản 1, không ghi thêm lịch sử in. Thùng nào còn chưa có nhãn (đơn vừa gỡ treo) thì được phát lúc này |
| **Thùng nhận thêm, thùng bị loại, hoặc nhãn in lại lên phiên bản mới sau khi đã in bộ mẫu in** *(✅ 05/12/2026, thay dòng 04/12/2026 "chỉ in nhãn thùng mới")* | Mẫu in **cũ**: nút chính "Tạo lại mẫu in"; "Đã kiểm thùng" chặn tới khi tạo lại (§4.3 bước 6). Tạo lại in cả mẫu theo thùng hiện có |
| **In lại mẫu in sau "Đã kiểm thùng"** *(✅ 05/12/2026)* | Được, không giới hạn, tới khi lô giao được bàn giao: in đúng phiên bản nhãn hiện tại, không tăng phiên bản, không vô hiệu nhãn, không cần lý do; mỗi lần được ghi vào "Lịch sử in". Nút chính lúc này là "→ Lập kế hoạch xếp xe" (lô vừa tạo); "In mẫu in (in lại)", "Về đơn", "Mở lô giao", "In toàn bộ", "Lịch sử in" nằm trong ▾ |
| **Thùng kiểu cũ** (đã `Labeled` bằng mã vạch LPN, chưa bàn giao) | Hiện **"Cần in lại nhãn"**; in lại → nhãn mới (phiên bản +1) và dán; bàn giao chặn tới khi đã in (*LC-CU-b*) |
| Hàng hoàn về kho | Chỉ quét LPN ([03](../03-receipt/README.md)); không dùng mã nhãn vận chuyển (*LC-HOAN*) |
| **"Đã kiểm thùng" khi chưa in bộ mẫu in** *(✅ 04/12/2026)* | Chặn: "Chưa in bộ mẫu in". Thùng hết hàng phải in lại → "Còn {k} thùng cần in lại nhãn". Mẫu in cũ → "Mẫu in đã cũ … Tạo lại mẫu in" *(✅ 05/12/2026)* |
| **Mobile** *(✅ 04/12/2026)* | Thử quét, xem danh sách thùng, "Đã kiểm thùng" (khi web đã in bộ mẫu in); chưa in → "In bộ mẫu in trên web trước". Mobile không in |

---

## 7. Liên kết với các module khác

| Module | Quan hệ |
|--------|---------|
| [07 · Picking](../07-picking/README.md) | Task `Picked` mở phiên kiểm thùng; thùng lấy thẳng về `DISPATCH` hoặc chuyển từ khu chờ xuất; lấy bổ sung cho đơn giao một phần; thùng bị loại / đơn huỷ (trước khi xe đầu tiên chở hàng của đơn bàn giao) → hàng chờ cất lại |
| [09 · Shipping](../09-shipping/README.md) | Nhận shipment `Ready to Dispatch` (thùng LPN, kích thước, khối lượng, cờ xoay, mã nhãn vận chuyển); kế hoạch xếp hàng lên xe — mọi đơn giao nguyên chuyến; bàn giao in **bộ chứng từ** (biên bản bàn giao mang mã chuyến và mã vạch mã chuyến — BR-24, *✅ 10/12/2026*) và xác nhận, **không quét** (in lại nhãn thì chỉ in; BR-08) |
| [01 · Product Creation](../01-product-creation/README.md) | Quy cách thùng của SKU: số cái chuẩn / thùng, kích thước, khối lượng thùng đầy, cờ cho phép xoay |
| [17 · Order Management](../../ecommerce/17-order-management/README.md) | Đơn `Packed` / `Partially Fulfilled`; giao một phần do Sale quyết; thông tin giao hàng in trên nhãn; mốc huỷ đơn / đổi địa chỉ giao là **xe đầu tiên chở hàng của đơn bàn giao**, nhãn không khoá (BR-04, *✅ 04/12/2026*) |
| [15 · Payment](../../ecommerce/15-payment/README.md) | Cảnh báo đợt `BEFORE_DELIVERY` của hợp đồng chưa thu khi hoàn tất |
| [20 · Inventory Control](../20-inventory-control/README.md) | Thùng LPN; thùng hư hỏng cách ly ở khu `QUARANTINE` |
| [03 · Receipt](../03-receipt/README.md) | Nhãn LPN cấp khi nhập kho; in lại nhãn LPN; hàng hoàn chỉ quét LPN (không dùng mã nhãn vận chuyển) |
| [06 · Warehouse Map & Slotting](../06-warehouse-map-slotting/README.md) | Khu xuất hàng `DISPATCH` (kiểm & dán nhãn, gom shipment, chờ xe), khu chờ xuất `STAGING`; địa chỉ kho in trên nhãn |
| [00 · System Overview §5](../../00-system-overview/README.md) | Bước 2 của luồng Fulfillment |
