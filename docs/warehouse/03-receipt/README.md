# 03 — Nhập kho thành phẩm (Finished Goods Receipt)

## 1. Mục đích (Purpose)

Ghi nhận việc **thùng thành phẩm về đến kho** và đưa chúng vào sự kiểm soát của kho. Có **hai loại phiếu nhập** *(Đã chốt 2026-11-05)*:

| Loại phiếu | Nguồn hàng | Chứng từ tham chiếu | Khu nhận | Bước tiếp theo |
|------------|------------|---------------------|----------|----------------|
| **Theo Đơn sản xuất** (`PRODUCTION`) | Đơn vị sản xuất giao thành phẩm mới | **Một** [Đơn sản xuất (Production Order)](../../ecommerce/17-order-management/README.md) — chứng từ thuộc module 17 | `RECEIVING` | Cất lên bin ([05](../05-putaway/README.md)) |
| **Hàng hoàn** (`RETURN`) | Hàng **xe của công ty chở về** kho xuất — shipment giao thất bại (hàng theo xe về; *11/12/2026: không còn giao lại tại chỗ*), thùng khách từ chối khi nhận *(✅ 10/12/2026 — XR-0, GT-8)* — hoặc **thùng khách gửi trả theo hồ sơ khiếu nại (mã RMA)** *(✅ 10/12/2026 — KN-8)* | Shipment `Delivery Failed` / shipment `Delivered with Exceptions` có thùng bị từ chối ([09](../09-shipping/README.md)) **hoặc** hồ sơ khiếu nại `Awaiting Return` (mã RMA) của đơn — chỉ các thùng trong hồ sơ ([17 §4.10](../../ecommerce/17-order-management/README.md), BR-47) | `QUARANTINE` | Quản lý kho quyết định gỡ cách ly hoặc ghi giảm có duyệt ([20](../20-inventory-control/README.md)); thùng khiếu nại: Quản lý kho **kiểm từng thùng** và ghi kết quả kiểm |

**Đơn vị sản xuất** là xưởng của công ty hoặc đối tác ngoài, khai báo trong danh mục Đơn vị sản xuất ([17](../../ecommerce/17-order-management/README.md)); sản xuất nằm ngoài hệ thống.

> ✅ **Đã chốt 10/12/2026 (chủ dự án — đội xe riêng & giao thất bại, đợt 1b và 2 làm lại giao / giao lại / trả hàng; [open-questions §M](../../open-questions/README.md) XR-0 … XR-6, GT-1 … GT-14):**
> 1. Hàng hoàn của shipment do **xe và tài xế của công ty** chở về kho xuất (XR-0) — không còn "bên vận chuyển hoàn hàng (RTO)". Tài xế ghi kết quả giao, thùng bị từ chối, thùng thiếu trên app ([09](../09-shipping/README.md) BR-50).
> 2. Phiếu hàng hoàn tham chiếu shipment `Delivery Failed` (xe chở về — GT-3; *11/12/2026: `Delivery Failed` là kết quả cuối trên chuyến, không giao lại tại chỗ*), shipment `Delivered with Exceptions` (chỉ các thùng bị từ chối), hoặc hồ sơ khiếu nại có mã RMA (đợt 3 — callout dưới). Xác nhận phiếu của shipment `Delivery Failed` → shipment **`Returned`**.
> 3. **Mọi thùng hàng hoàn vào `QUARANTINE`** → Quản lý kho gỡ cách ly hoặc ghi giảm có duyệt (GT-8). Ghi giảm thùng hư do vận chuyển phải tham chiếu **sự cố vận chuyển** (XR-5, [09](../09-shipping/README.md) BR-53). Thùng thiếu không có tồn để nhập — chỉ ghi sự cố.
> 4. Bỏ cách chia "lỗi do bên vận chuyển (`LOST` / `DAMAGED`) — tất toán ngay" và "không do lỗi bên vận chuyển — treo đơn `DELIVERY_FAILED`": phiếu hàng hoàn của shipment **chỉ nhập hàng**; ca giao thất bại mở từ lúc shipment `Delivery Failed`, đơn không treo ([17](../../ecommerce/17-order-management/README.md) BR-42, BR-43); thiếu do bên bán đi thẻ "Giao thiếu N thùng" (17 BR-41).

> ✅ **Đã chốt 10/12/2026 (chủ dự án — khiếu nại sau nhận & trả hàng, đợt 3 làm lại giao / giao lại / trả hàng; [open-questions §N](../../open-questions/README.md) KN-1 … KN-11):**
> 1. Bỏ "yêu cầu trả hàng" làm đổi trạng thái đơn: khách (hoặc Sale làm hộ) gửi **hồ sơ khiếu nại** cho các thùng lỗi đã nhận; Sale đề xuất in bù / bớt, khách đồng ý → hệ thống cấp **mã trả hàng (RMA)** ([17](../../ecommerce/17-order-management/README.md) §4.10, §5.9, BR-44 … BR-47).
> 2. **Khách tự gửi** các thùng lỗi về **kho xuất của đơn**, ghi mã RMA trên thùng / phiếu gửi (KN-8), theo hình thức **"người nhận trả cước"**: kho trả cước khi nhận, **ngoài hệ thống**, chi phí bên bán, **không thu lại** kể cả khi kiểm thấy không lỗi *(✅ 10/12/2026 — [open-questions TT-7](../../open-questions/README.md))*. Kho nhập bằng **phiếu Hàng hoàn tham chiếu hồ sơ khiếu nại**, quét LPN, **chỉ nhận thùng có trong hồ sơ**, vào `QUARANTINE`; xác nhận phiếu → hồ sơ `Received`. Đơn **không** đổi trạng thái.
> 3. **Quản lý kho kiểm từng thùng** như GT-8: thùng lỗi thật → **ghi giảm có duyệt** tham chiếu hồ sơ ([20](../20-inventory-control/README.md) §4.3); thùng không thấy lỗi → **gỡ cách ly** về tồn SKU riêng của chính khách. **Kết quả kiểm** từng thùng được ghi lại và là căn cứ để Sale giải quyết — chỉ thùng lỗi đã xác nhận được in bù / bớt, thùng không lỗi Sale từ chối kèm lý do (17 BR-47). Phiếu nhập không động tới tiền (BR-14).

Với phiếu **theo Đơn sản xuất**, kho:

- kiểm đếm **theo số thùng**: dán nhãn **LPN** cho từng thùng; mọi thùng nhận vào đúng **số cái chuẩn / thùng** của SKU;
- đối chiếu **số thùng** thực nhận với số thùng trên Đơn sản xuất (**đủ / thiếu / thừa**);
- gán **lô sản xuất** cho mọi thùng — lô = **mã Đơn sản xuất**, hệ thống tự gán (BR-03);
- đưa hàng vào **khu nhận hàng** (WH/Input — Area `RECEIVING`).

> **Đã chốt 2026-11-04:** kho chỉ là **kho thành phẩm**. Nhập thành phẩm mới chỉ theo **Đơn sản xuất**, **không kiểm tra chất lượng tại kho** (đơn vị sản xuất đã kiểm chất lượng) — kho chỉ đếm đủ / thiếu / thừa. Mọi thành phẩm về kho **đã được đơn vị sản xuất đóng thùng sẵn**; kho nhập **theo thùng**, không nhập hàng ngoài thùng.

> **Đã chốt 2026-11-05:** ly / bao bì **không có hạn dùng** — phiếu nhập không ghi hạn dùng, không có cảnh báo cận hạn. **Lô** là **lô sản xuất** gắn Đơn sản xuất, dùng để truy vết ([20](../20-inventory-control/README.md)).

> ✅ Đã chốt 2026-11-05: **lô bắt buộc** với mọi SKU riêng ([01](../01-product-creation/README.md) BR-17). Khi nhập theo Đơn sản xuất, hệ thống **tự gán lô = mã Đơn sản xuất** của phiếu cho mọi thùng; NV kho không nhập, không sửa lô. Thùng hàng hoàn **giữ lô gốc** (BR-03).

Nhập thành phẩm theo Đơn sản xuất đi **2 bước**:

| Chặng | Từ → Đến | Module |
|-------|----------|--------|
| 1 | Đơn vị sản xuất → WH/Input (Area `RECEIVING`) | 03 (module này) |
| 2 | WH/Input → WH/Stock (bin), nguyên thùng | [05 · Putaway](../05-putaway/README.md) |

Hàng nhập là **SKU thành phẩm theo mẫu của khách** ([01](../01-product-creation/README.md)), đã mang thiết kế của khách. Tồn ghi theo đúng SKU trên dòng Đơn sản xuất.

Phiếu nhập kho là **điểm hàng hoá chính thức thuộc quyền kiểm soát của kho**, và là căn cứ để:

- cập nhật tiến độ Đơn sản xuất (đã nhận / còn thiếu) ở [17](../../ecommerce/17-order-management/README.md);
- sinh nhiệm vụ [Putaway](../05-putaway/README.md) — mỗi thùng một nhiệm vụ;
- với hàng hoàn: báo [17](../../ecommerce/17-order-management/README.md) hàng đã về kho — *(✅ 10/12/2026 — KN-1, KN-8)* với thùng của **hồ sơ khiếu nại** (mã RMA): hồ sơ → `Received`, và **kết quả kiểm từng thùng** của Quản lý kho là căn cứ để Sale giải quyết (in bù / bớt — 17 BR-47); phiếu không đổi trạng thái đơn, không động tới tiền; *(✅ 10/12/2026 — GT-8, GT-9)* với hàng xe công ty chở về (shipment giao thất bại, thùng bị từ chối) phiếu **chỉ nhập hàng**, không dẫn tới hoàn tiền: shipment `Delivery Failed` → `Returned`; Sale xử lý trên ca giao thất bại ([17](../../ecommerce/17-order-management/README.md) BR-43) hoặc thẻ "Giao thiếu N thùng" (17 BR-41).

> ⚠️ Giả định: Tồn kho khả dụng để bán (available-to-promise) chỉ được cộng **sau khi Putaway hoàn tất**, không phải ngay khi nhập. Hàng ở khu nhận hàng coi là "đã nhận, chưa khả dụng" (`Inbound`). Xem [open-questions](../../open-questions/README.md).

> **Đã chốt 2026-11-05:** số lượng trên Đơn sản xuất là **số thùng**. Đơn vị sản xuất đóng **mọi thùng đúng số cái chuẩn / thùng** của SKU ([01](../01-product-creation/README.md) BR-11). Kho đếm **số thùng**; thùng có số cái **khác số chuẩn thì không nhận** — trả lại đơn vị sản xuất, phần đó **vẫn mở** trên Đơn sản xuất (BR-13). Không có khái niệm thùng ít hơn số chuẩn. Xem [open-questions B24](../../open-questions/README.md).

> ✅ Đã chốt 2026-11-05: hàng lỗi phát hiện **sau khi** phiếu đã xác nhận được đổi trả với đơn vị sản xuất **ngoài hệ thống**; trong hệ thống chỉ ghi nhận bằng điều chỉnh tồn có duyệt hoặc chuyển sang khu cách ly (Area `QUARANTINE`) ở [20](../20-inventory-control/README.md). Xem [open-questions](../../open-questions/README.md).

---

## 2. Actor liên quan

| Actor | Vai trò |
|-------|---------|
| **Nhân viên kho (Warehouse Staff / Receiver)** | Tạo phiếu nhập (cả hai loại), kiểm đếm theo thùng, dán nhãn thùng LPN (in / in lại nhãn), quét LPN thùng hàng hoàn, xác nhận phiếu, huỷ phiếu nháp |
| **Quản lý kho (Warehouse Manager)** | Theo dõi phiếu nhập của kho; xử lý **nhận thiếu / thừa / thùng lệch số chuẩn**; **quyết định hàng hoàn trong khu cách ly** — gỡ cách ly đưa lại tồn khả dụng hoặc ghi giảm bằng điều chỉnh có duyệt ([20](../20-inventory-control/README.md)) — thùng hư do vận chuyển kèm tham chiếu **sự cố vận chuyển** *(✅ 10/12/2026 — XR-5)*; *(✅ 10/12/2026 — KN-8)* **kiểm từng thùng của hồ sơ khiếu nại** và ghi **kết quả kiểm** (lỗi xác nhận → ghi giảm có duyệt tham chiếu hồ sơ; không thấy lỗi → gỡ cách ly về tồn SKU riêng của khách); ghi sự cố vận chuyển khi hàng hoàn về thiếu thùng ([09](../09-shipping/README.md) BR-53); xử lý chênh lệch sau khi xác nhận bằng điều chỉnh tồn có duyệt. Có đủ quyền thao tác như nhân viên kho (làm thay khi cần) |
| **Điều phối sản xuất (Production Coordinator)** *(thay Sale từ 2026-11-07)* | Không thao tác phiếu nhập. Người lập và theo dõi Đơn sản xuất ([17](../../ecommerce/17-order-management/README.md)): theo dõi số đã nhận / còn thiếu, được báo khi nhận thiếu hoặc thùng bị từ chối nhận, làm việc lại với đơn vị sản xuất, quyết định **đóng thiếu** Đơn sản xuất |
| **Nhân viên Sale (Sales Staff)** | Không thao tác phiếu nhập; được báo khi hàng hoàn về thiếu thùng so với shipment / hồ sơ khiếu nại ([17 §4.10](../../ecommerce/17-order-management/README.md)) để làm việc với khách; *(✅ 10/12/2026 — KN-8)* được báo khi thùng khiếu nại đã về và đã có kết quả kiểm, rồi giải quyết hồ sơ theo kết quả đó (17 BR-47); *(✅ 10/12/2026)* "giao lại riêng" trên ca giao thất bại chỉ ghi được sau khi phiếu hàng hoàn của shipment đã xác nhận (GT-6, [17](../../ecommerce/17-order-management/README.md) BR-43) |
| **Đơn vị sản xuất** *(ngoài hệ thống)* | Giao thành phẩm **đã đóng thùng đúng số chuẩn** tới đúng **kho nhận** của Đơn sản xuất, kèm phiếu giao ghi số Đơn sản xuất và số thùng; nhận lại thùng thừa / thùng lỗi / thùng lệch số chuẩn bị từ chối |
| **Tài xế (Driver, `DRIVER`) / Khách hàng sỉ** *(hàng hoàn)* | *(✅ 10/12/2026 — XR-0, XR-3)* Tài xế của công ty chở về kho xuất các thùng không giao được (shipment giao thất bại) và thùng khách từ chối, bàn giao cho NV kho cùng biên bản giao nhận; không thao tác phiếu nhập. *(✅ 10/12/2026 — KN-8)* Khách **tự gửi** các thùng lỗi của hồ sơ khiếu nại về **kho xuất của đơn**, ghi mã RMA trên thùng / phiếu gửi ([17 §4.10](../../ecommerce/17-order-management/README.md)), hình thức "người nhận trả cước" — kho trả cước ngoài hệ thống, bên bán chịu (*✅ 10/12/2026 — TT-7*); không thao tác phiếu nhập |
| **Hệ thống** | Kiểm số thùng nhận luỹ kế không vượt số thùng của Đơn sản xuất; cấp mã LPN; **tự gán lô = mã Đơn sản xuất** cho thùng; ghi tồn `Inbound` theo thùng và sổ biến động; cập nhật trạng thái Đơn sản xuất; mở nhiệm vụ cất; đóng phiếu khi cất xong. Với hàng hoàn: chỉ nhận thùng LPN thuộc shipment / hồ sơ khiếu nại được tham chiếu, ghi tồn `Quarantine` tại khu cách ly, báo 17 (hồ sơ khiếu nại → `Received`) |

- Mọi thao tác chỉ trong phạm vi **kho được gán**.

---

## 3. Input / Output

### Input

**Phiếu theo Đơn sản xuất**

| Trường | Mô tả | Bắt buộc |
|--------|-------|----------|
| Đơn sản xuất tham chiếu | **Một** Đơn sản xuất đang mở và **nhận được hàng** (BR-01, BR-15): `In Production` / `Partially Received`; hoặc `Sent` / `Accepted` nếu Đơn sản xuất **không bật** cờ cần duyệt mẫu in — có **kho nhận** là kho của phiếu ([17](../../ecommerce/17-order-management/README.md)). Kho nhận của Đơn sản xuất luôn là kho xuất của đơn bán liên quan | Có |
| Khu nhận hàng | Area loại `RECEIVING` của kho nhận (xem [06](../06-warehouse-map-slotting/README.md)) | Có (từng dòng) |
| **Dòng nhập (receipt lines)** | Theo **dòng Đơn sản xuất** (mỗi dòng Đơn sản xuất một dòng nhập; lô do hệ thống tự gán = mã Đơn sản xuất, không nhập — BR-03); 1–200 dòng. Số thực nhận của dòng = **số thùng** của dòng (kèm số cái = số thùng × số cái chuẩn / thùng) | Có |
| **Thùng LPN** | Mỗi dòng có **ít nhất một thùng**. Mỗi thùng: đơn vị thùng (theo **quy cách thùng** của SKU — [01](../01-product-creation/README.md)); số cái trong thùng **luôn bằng số cái chuẩn / thùng** (hệ thống gán, không nhập số khác — BR-13) | Có |

**Phiếu hàng hoàn**

| Trường | Mô tả | Bắt buộc |
|--------|-------|----------|
| Chứng từ tham chiếu | **Một** trong ba *(✅ 10/12/2026 — GT-3, GT-8)*: shipment `Delivery Failed` xe công ty chở về ([09](../09-shipping/README.md)); shipment `Delivered with Exceptions` có thùng bị từ chối (chỉ các thùng đó); hoặc *(✅ 10/12/2026 — KN-8)* **hồ sơ khiếu nại** ở `Awaiting Return` của đơn, tra theo **mã RMA** (chỉ các thùng trong hồ sơ — [17 §4.10](../../ecommerce/17-order-management/README.md), BR-47) | Có |
| Khu cách ly | Area loại `QUARANTINE` của kho ([06](../06-warehouse-map-slotting/README.md)) | Có |
| **Thùng LPN quét** | Mã LPN của từng thùng hoàn về. Chỉ nhận thùng **thuộc shipment được tham chiếu / có trong danh sách thùng của hồ sơ khiếu nại**; thùng giữ nguyên mã LPN, SKU, **lô gốc**, số cái chuẩn / thùng như khi xuất | Có (ít nhất một thùng) |
| Ghi chú tình trạng | Tình trạng bên ngoài của thùng (móp, ướt, đã mở…); thùng bị từ chối hiện sẵn lý do từ chối tài xế đã ghi (`WET` / `TORN` / `CRUSHED` / `WRONG_ITEM` — [09](../09-shipping/README.md) BR-52; *bỏ `CUSTOMER_OTHER` 11/12/2026, GT-15*); thùng khiếu nại hiện sẵn loại lỗi và ảnh / video của hồ sơ (*✅ 10/12/2026 — KN-2, KN-5*) | Không |

**Kết quả kiểm thùng khiếu nại** *(✅ 10/12/2026 — KN-8; sau khi phiếu hàng hoàn của hồ sơ khiếu nại đã xác nhận)*

| Trường | Mô tả | Bắt buộc |
|--------|-------|----------|
| Thùng LPN | Thùng của hồ sơ khiếu nại đang ở khu `QUARANTINE` | Có |
| Kết quả kiểm | **Lỗi xác nhận** (đúng loại lỗi của hồ sơ) / **Không thấy lỗi** — Quản lý kho ghi từng thùng | Có |
| Ghi chú, ảnh | Căn cứ kiểm; với thùng không thấy lỗi, Sale dùng làm căn cứ cho lý do từ chối gửi khách (⚠️ [open-questions KN-13](../../open-questions/README.md)) | Không |

### Output

| Kết quả | Dùng bởi |
|---------|----------|
| **Receipt number** (mã phiếu nhập, kèm loại phiếu) | 05 Putaway, 17 (tiến độ Đơn sản xuất; hàng hoàn về kho; hồ sơ khiếu nại), truy vết |
| **Kết quả kiểm đếm** theo dòng, tính theo **số thùng** (kèm số cái): số trên Đơn sản xuất, số đã nhận luỹ kế, số còn thiếu | Điều phối sản xuất ([17](../../ecommerce/17-order-management/README.md)), Quản lý kho |
| **Thùng LPN** — mã `LPN-yyyyMMdd-NNNNNN`, nhãn PDF (mã chữ, QR, Code 128) | Dán lên thùng; [05](../05-putaway/README.md), [07](../07-picking/README.md), [20](../20-inventory-control/README.md) |
| **Cập nhật Đơn sản xuất**: số thùng đã nhận, số thùng còn thiếu, trạng thái (`Partially Received` / `Received`) | [17](../../ecommerce/17-order-management/README.md) |
| **Tồn `Inbound` ở khu nhận hàng** theo SKU + lô, **nằm trong từng thùng** (thùng `In Stock`) khi phiếu theo Đơn sản xuất được xác nhận | 05 Putaway, báo cáo tồn |
| **Thùng sẵn sàng cất** — mọi thùng của phiếu theo Đơn sản xuất khi xác nhận | 05 Putaway |
| **Tồn `Quarantine` ở khu cách ly** — thùng hàng hoàn khi phiếu hàng hoàn được xác nhận; chờ Quản lý kho quyết định | [20 §4.4](../20-inventory-control/README.md), [05](../05-putaway/README.md) (cất lại sau khi gỡ cách ly) |
| **Sự kiện hàng hoàn đã về kho** (đơn, shipment / hồ sơ khiếu nại — mã RMA, các thùng nhận); shipment `Delivery Failed` → **`Returned`** *(✅ 10/12/2026)*; hồ sơ khiếu nại → **`Received`** *(✅ 10/12/2026 — KN-8)* | [09](../09-shipping/README.md), [17](../../ecommerce/17-order-management/README.md) (ca giao thất bại — "giao lại riêng" chỉ sau khi hàng đã nhập, BR-43; hồ sơ khiếu nại — §5.9). Phiếu hàng hoàn **không động tới tiền** với mọi nguồn (*✅ 10/12/2026 — GT-8, KN-8*); tiền của hướng bớt phát sinh khi Sale giải quyết hồ sơ ([15](../../ecommerce/15-payment/README.md) — ⚠️ [open-questions KN-17](../../open-questions/README.md)) |
| **Kết quả kiểm từng thùng khiếu nại** (lỗi xác nhận / không thấy lỗi) *(✅ 10/12/2026 — KN-8)* | [17](../../ecommerce/17-order-management/README.md) — Sale giải quyết hồ sơ cho thùng lỗi xác nhận, từ chối phần không lỗi (BR-47); [20](../20-inventory-control/README.md) (ghi giảm / gỡ cách ly tham chiếu hồ sơ) |

---

## 4. Luồng nghiệp vụ từng bước (Step-by-step)

### 4.1. Phiếu theo Đơn sản xuất

**Chặng 1 — Nhập vào WH/Input**

1. **Tạo phiếu nhập** — Đơn vị sản xuất giao các thùng thành phẩm kèm phiếu giao ghi số Đơn sản xuất. NV kho chọn **một Đơn sản xuất** nhận được hàng (BR-01, BR-15), kho nhận đúng kho mình → phiếu `Draft`.
   - Đơn sản xuất **bật cờ cần duyệt mẫu in** mà mẫu **chưa được khách duyệt** (đơn còn `Sent` / `Accepted` / `Sample Pending`) → **chặn** tạo phiếu; báo Điều phối sản xuất ([17](../../ecommerce/17-order-management/README.md)).
   - Kho đầy **không chặn nhận**: hàng vẫn nhận vào `RECEIVING`; thùng không còn bin hợp lệ được cất vào khu tạm `OVERFLOW` ([05](../05-putaway/README.md), [06 §4.6](../06-warehouse-map-slotting/README.md)).
2. **Kiểm đếm theo thùng** — với từng dòng (dòng Đơn sản xuất): chọn khu nhận hàng, rồi **liệt kê các thùng** nhận; hệ thống tự gán **lô = mã Đơn sản xuất** cho mọi thùng của dòng (BR-03). Mỗi thùng mang đúng số cái chuẩn / thùng của SKU; thùng có số cái **khác số chuẩn** thì **không liệt kê, không nhận** — trả lại đơn vị sản xuất (BR-13). Hệ thống:
   - cấp **mã LPN** cho thùng mới → thùng `Receiving`; thùng đã liệt kê trước được đếm lại; thùng có trên lần lưu trước mà lần này không còn → `Void`;
   - tính **số thực nhận của dòng = số thùng** (kèm số cái).

   **Mỗi lần lưu là thay toàn bộ** bản đếm; dòng đếm lại giữ nguyên mã dòng. Hệ thống kiểm:
   - dòng thuộc Đơn sản xuất và còn mở; mỗi dòng Đơn sản xuất một dòng nhập;
   - khu nhận là Area `RECEIVING` của kho nhận. Mọi lỗi trả về cùng lúc, theo từng trường;
   - **không nhận vượt** số thùng trên Đơn sản xuất (BR-02).
3. **Đối chiếu đủ / thiếu / thừa** — hệ thống hiện, theo từng dòng, **số thùng** thực nhận so với số thùng còn mở của dòng Đơn sản xuất:

   | Kết quả | Điều kiện | Xử lý |
   |---------|-----------|-------|
   | **Đủ** | Số thùng nhận luỹ kế = số thùng trên Đơn sản xuất | Dòng Đơn sản xuất nhận xong |
   | **Thiếu** | Số thùng nhận luỹ kế < số thùng trên Đơn sản xuất (kể cả do thùng lệch số chuẩn bị trả lại) | Nhận các thùng đúng chuẩn thực có; phần thiếu **vẫn mở** trên Đơn sản xuất (BR-10, BR-13); Điều phối sản xuất được báo |
   | **Thừa** | Số thùng nhận luỹ kế > số thùng trên Đơn sản xuất | **Chặn**; không nhận thùng làm vượt số còn mở — trả nguyên thùng lại đơn vị sản xuất (BR-02) |

4. **In & dán nhãn LPN** — NV kho **in nhãn** theo dòng nhập, hoặc **in lại** theo mã LPN (tối đa 500 nhãn một lần; không in thùng `Void` hoặc thất lạc; thùng đã lấy cho đơn vẫn in lại được khi nhãn LPN rách / mất — xem vòng đời thùng ở [20](../20-inventory-control/README.md)), rồi dán lên từng thùng.
5. **Bỏ dòng** — dòng **đã từng có thùng** (kể cả thùng `Void`) không bỏ được, cũng không đổi đơn vị thùng được khi còn thùng cũ. Muốn làm lại thì huỷ phiếu và đếm lại.
6. **Xác nhận phiếu nhập** — hệ thống kiểm mỗi dòng có ít nhất một thùng và kiểm lại số nhận luỹ kế (BR-02). Sau đó:
   - ghi tồn **`Inbound`** tại khu nhận hàng: **mỗi thùng một dòng tồn bên trong thùng**, thùng → `In Stock`;
   - cập nhật *số thùng đã nhận* và trạng thái Đơn sản xuất ở [17](../../ecommerce/17-order-management/README.md): `Partially Received` / `Received`. Đơn sản xuất không bật cờ duyệt mẫu in mà còn `Sent` / `Accepted` thì hệ thống tự chuyển qua `In Production` trước (BR-15);
   - mọi thùng → **sẵn sàng cất** ([05](../05-putaway/README.md));
   - phiếu → **`In Putaway`**.

**Chặng 2 — Bàn giao cho Putaway và đóng phiếu**

7. **Bàn giao cho Putaway** — hệ thống mở **nhiệm vụ cất hàng** ([05](../05-putaway/README.md)): **mỗi thùng một nhiệm vụ**, cất nguyên thùng.
8. **Đóng phiếu nhập** — khi mọi thùng của phiếu đã được cất → `Closed` tự động. Hàng cất xong thành tồn `Available`; [17](../../ecommerce/17-order-management/README.md) dùng tồn này để đưa đơn `Awaiting Stock` sang `Ready to Fulfill`.

> ✅ Đã chốt 2026-11-05: Đơn sản xuất **không bật** cờ cần duyệt mẫu in mà hàng về khi còn `Sent` / `Accepted` (bên sản xuất chưa báo / Điều phối sản xuất chưa ghi nhận tiến độ) vẫn được nhận; lúc xác nhận phiếu, hệ thống tự chuyển Đơn sản xuất qua `In Production` rồi `Partially Received` / `Received`. Đơn sản xuất **bật** cờ mà mẫu chưa được khách duyệt thì **chặn** nhập: hàng in hàng loạt chưa được khách chấp thuận mẫu. Xem [open-questions](../../open-questions/README.md).

### 4.2. Phiếu hàng hoàn

*(Đã chốt 2026-11-05; ✅ cập nhật 10/12/2026 — XR-0, GT-3, GT-8, KN-8)* Hàng hoàn gồm ba nguồn, đều nhập qua phiếu này, không cộng thẳng tồn:

| Nguồn | Chứng từ tham chiếu | Thùng nhận |
|-------|---------------------|------------|
| **Shipment giao thất bại, xe chở về** — tài xế ghi `Delivery Failed` (kết quả cuối của shipment trên chuyến), hàng theo xe về **kho xuất** (GT-3; *✅ 11/12/2026 — bỏ giao lại tại chỗ*) | Shipment `Delivery Failed` ([09](../09-shipping/README.md) BR-54) | Mọi thùng của shipment có trên xe |
| **Thùng khách từ chối khi nhận** — shipment `Delivered with Exceptions` ([09](../09-shipping/README.md) §4.3, BR-46), lý do từ chối theo tiêu chí (`WET` / `TORN` / `CRUSHED` / `WRONG_ITEM`) ~~hoặc ngoài tiêu chí (`CUSTOMER_OTHER`)~~ *(bỏ 11/12/2026 — GT-15)* | Shipment `Delivered with Exceptions` | **Chỉ các thùng đã ghi từ chối**; thùng ghi **thiếu** (`MISSING`) không có trên xe nên không nhập — chỉ ghi sự cố vận chuyển (XR-5) |
| **Thùng khách gửi trả theo hồ sơ khiếu nại (mã RMA)** *(✅ 10/12/2026 — KN-8)* — khách đồng ý đề xuất của Sale, hệ thống cấp mã RMA, **khách tự gửi** các thùng lỗi về **kho xuất của đơn** | Hồ sơ khiếu nại `Awaiting Return` ([17 §4.10](../../ecommerce/17-order-management/README.md), §5.9, BR-47) | **Chỉ các thùng có trong hồ sơ** (thùng khách đã nhận, khách khai lỗi) |

> ✅ **Đã chốt 10/12/2026 (GT-8 — thay chờ đợt 2 của [open-questions GN-8](../../open-questions/README.md))**: nguồn thứ hai (GN-3) giữ nguyên; **khu nhận của mọi thùng hàng hoàn là `QUARANTINE`**, kể cả thùng bị từ chối. Phần bên bán còn nợ khách (thùng từ chối trong tiêu chí, thùng thiếu) đi thẻ **"Giao thiếu N thùng"** ([17](../../ecommerce/17-order-management/README.md) BR-41 — giao bù kèm đợt sau, giao bù riêng hoặc bớt — *giao bù riêng ✅ 11/12/2026*); ~~thùng `CUSTOMER_OTHER` đi **ca giao thất bại** của riêng số thùng đó (17 BR-43)~~ *(bỏ 11/12/2026 — GT-15: mọi thùng từ chối của shipment này đều do bên bán)*. Phiếu nhập không động tới tiền.

> *(Lỗi thời 10/12/2026 — GT-8)* Chốt D115 (thùng hoàn về không do lỗi bên vận chuyển về lại khu xuất hàng `DISPATCH`, nhiệm vụ cất `CARRIER_RETURN`) và D117 (chọn khu cách ly từng thùng trên phiếu, thùng nguyên về khu xuất hàng chờ giao lại) **không còn áp dụng**: mọi thùng hàng hoàn vào `QUARANTINE`; giao lại đi lại đủ bước release → lấy hàng từ tồn đã gỡ cách ly và cất. Phiếu cũ đã xác nhận theo D115 / D117 giữ nguyên (chỉ đọc). Xem [open-questions D115, D117](../../open-questions/README.md).

9. **Tạo phiếu hàng hoàn** — khi xe về kho, NV kho chọn **shipment `Delivery Failed`**, **shipment `Delivered with Exceptions`** có thùng bị từ chối; hoặc khi thùng khách gửi trả tới kho, NV kho tra **mã RMA** ghi trên thùng / phiếu gửi để chọn **hồ sơ khiếu nại** đang `Awaiting Return` *(✅ 10/12/2026 — KN-8)*; **kho nhận là kho đã xuất shipment** (với hồ sơ khiếu nại: kho xuất của đơn) — hệ thống tự điền, không chọn kho khác (D117 giữ phần này); chọn khu `QUARANTINE` của kho → phiếu `Draft`.
10. **Quét LPN từng thùng** — hệ thống chỉ nhận thùng **thuộc shipment được tham chiếu** (thùng đã xuất cho đơn đó), hoặc **có trong danh sách thùng của hồ sơ khiếu nại**; thùng khác bị từ chối. Mỗi thùng giữ nguyên mã LPN, SKU, **lô gốc** (mã Đơn sản xuất của lần nhập đầu — BR-03), số cái chuẩn / thùng; không cấp mã mới, không gán lô mới, nhãn rách thì in lại theo mã LPN (bước 4). NV kho ghi chú tình trạng bên ngoài nếu có.
11. **Đối chiếu** — hệ thống hiện số thùng đã quét so với số thùng cần về (mọi thùng của shipment `Delivery Failed`; các thùng bị từ chối của shipment `Delivered with Exceptions`; các thùng trong hồ sơ khiếu nại). Thiếu thùng → phiếu vẫn xác nhận được với các thùng thực có. *(✅ 10/12/2026 — XR-5)* Thiếu thùng của shipment (mất trên xe công ty): Quản lý kho ghi **sự cố vận chuyển** loại `LOST` cho các thùng đó ([09](../09-shipping/README.md) BR-53); với khách đó là thiếu do bên bán (GT-2) — đi thẻ "Giao thiếu N thùng" ([17](../../ecommerce/17-order-management/README.md) BR-41). *(✅ 10/12/2026 — KN-8; thay "thiếu thùng của RMA xử lý với khách ngoài hệ thống" của 2026-11-05)* Khách gửi thiếu thùng của hồ sơ khiếu nại: phiếu xác nhận các thùng đã về, báo Sale; **chỉ thùng đã về kho được kiểm và giải quyết** (⚠️ [open-questions KN-15](../../open-questions/README.md)).
12. **Xác nhận phiếu hàng hoàn** — hệ thống:
    - đưa từng thùng vào khu **`QUARANTINE`**: thùng `Consumed` → `In Stock` (giữ mã LPN gốc), tồn ở trạng thái **`Quarantine`** (không thuộc ATP), ghi dòng sổ biến động có chứng từ nguồn là phiếu hàng hoàn ([20](../20-inventory-control/README.md));
    - *(✅ 10/12/2026 — KN-1, KN-8)* **hồ sơ khiếu nại**: hồ sơ → **`Received`**, báo Sale ([17](../../ecommerce/17-order-management/README.md) §5.9); **đơn không đổi trạng thái**; phiếu **chỉ nhập hàng**, không động tới tiền — Sale chỉ giải quyết sau khi Quản lý kho kiểm từng thùng (bước 13);
    - *(✅ 10/12/2026 — GT-8, GT-9)* **shipment `Delivery Failed`**: shipment → **`Returned`** ([09](../09-shipping/README.md)); phiếu **chỉ nhập hàng** — không đóng số lượng trên đơn, không động tới tiền, **không treo đơn** (bỏ treo `DELIVERY_FAILED` — 17 BR-42). Ca giao thất bại đã mở từ lúc tài xế ghi giao thất bại; hạn khách trả lời tính từ **ngày giao thất bại**, không từ ngày xác nhận phiếu (GT-4); Sale chỉ ghi "giao lại riêng" sau khi phiếu này xác nhận (GT-6, [17](../../ecommerce/17-order-management/README.md) BR-43). Sale đã chấm dứt ca trước khi hàng về thì phiếu vẫn chỉ nhập hàng;
    - **shipment `Delivered with Exceptions`**: shipment giữ trạng thái; phiếu chỉ nhập hàng; phần thiếu xử lý ở thẻ "Giao thiếu N thùng" ~~/ ca giao thất bại~~ như bảng trên (*11/12/2026 — GT-15*);
    - phiếu → **`Closed`** (không mở nhiệm vụ cất).
13. **Quản lý kho quyết định** từng thùng trong khu cách ly ([20 §4.4](../20-inventory-control/README.md)):
    - **gỡ cách ly** → thùng được cất lại lên bin qua [05](../05-putaway/README.md), trở thành tồn `Available` của SKU riêng — dùng được cho **lần giao lại / giao bù của chính đơn** (đi lại release → lấy hàng — [17](../../ecommerce/17-order-management/README.md) BR-41, BR-43) hoặc **đơn sau của chính khách sở hữu** *(✅ 10/12/2026 — GT-8)*; Sale chấm dứt thì thùng là tồn tự do của SKU khách;
    - **ghi giảm** cả thùng bằng **điều chỉnh tồn có duyệt** (lý do `DAMAGED`…) ở [20 §4.3](../20-inventory-control/README.md); *(✅ 10/12/2026 — XR-5)* thùng hư do vận chuyển (bị từ chối `WET` / `TORN` / `CRUSHED`, hoặc NV kho ghi hư khi nhận) phải **tham chiếu sự cố vận chuyển** của chuyến ([09](../09-shipping/README.md) BR-53, [20](../20-inventory-control/README.md) BR-23). Trách nhiệm tài xế, bảo hiểm xử lý ngoài hệ thống.
    - *(✅ 10/12/2026 — KN-8, như GT-8)* **thùng của hồ sơ khiếu nại**: Quản lý kho **kiểm từng thùng** đối chiếu loại lỗi, ảnh / video của hồ sơ, rồi ghi **kết quả kiểm** (Input — Kết quả kiểm thùng khiếu nại): **lỗi xác nhận** → ghi giảm cả thùng bằng điều chỉnh có duyệt (`DAMAGED`) **tham chiếu hồ sơ khiếu nại** ([20 §4.3](../20-inventory-control/README.md), BR-21); **không thấy lỗi** → gỡ cách ly, cất lại về **tồn SKU riêng của chính khách** ([05](../05-putaway/README.md)). Ghi xong kết quả mọi thùng đã về, hệ thống báo Sale; Sale thực hiện hướng đã thống nhất (in bù / bớt) **chỉ cho thùng lỗi xác nhận**, thùng không lỗi bị từ chối kèm lý do ([17](../../ecommerce/17-order-management/README.md) BR-47). Không truy xuất / khoá lô từ khiếu nại (KN-10); đòi đơn vị sản xuất làm ngoài hệ thống (KN-11).

> ✅ Đã chốt 2026-11-05: phiếu hàng hoàn lập tại **kho xuất của đơn** (hàng hoàn về kho đã gửi); thùng hàng hoàn giữ nguyên mã LPN gốc; phiếu hàng hoàn đóng ngay khi xác nhận, việc gỡ cách ly / ghi giảm theo dõi ở [20](../20-inventory-control/README.md). Xem [open-questions](../../open-questions/README.md).

---

## 5. Trạng thái / Vòng đời (Lifecycle)

### Trạng thái phiếu nhập (Receipt status)

| Trạng thái | Ý nghĩa | Chuyển tiếp cho phép | Ai thực hiện |
|------------|---------|----------------------|--------------|
| `Draft` | Đang kiểm đếm, dán thùng (theo Đơn sản xuất) hoặc quét thùng (hàng hoàn); sửa được | → `In Putaway` (xác nhận phiếu theo Đơn sản xuất); → `Closed` (xác nhận phiếu hàng hoàn); → `Cancelled` | NV kho / Quản lý kho |
| `In Putaway` | Chỉ phiếu theo Đơn sản xuất: đã xác nhận; tồn `Inbound` trong các thùng ở khu nhận hàng; đang cất hàng | → `Closed` | Hệ thống (khi cất xong) |
| `Closed` | Phiếu theo Đơn sản xuất: mọi thùng đã cất. Phiếu hàng hoàn: đã xác nhận, thùng ở khu cách ly chờ Quản lý kho quyết định | *(cuối)* | Hệ thống |
| `Cancelled` | Huỷ khi còn `Draft`; thùng mới cấp mã → `Void` (thùng hàng hoàn giữ nguyên trạng thái cũ) | *(cuối)* | NV kho / Quản lý kho |

> Xác nhận là một bước, không phải trạng thái lưu lại. Vòng đời thùng LPN (`Receiving` → `In Stock` …) mô tả ở [20](../20-inventory-control/README.md).

```mermaid
stateDiagram-v2
    [*] --> Draft: Tạo phiếu theo Đơn sản xuất / hàng hoàn
    Draft --> InPutaway: Xác nhận phiếu theo Đơn sản xuất (tồn Inbound, cập nhật Đơn sản xuất)
    Draft --> Closed: Xác nhận phiếu hàng hoàn (tồn Quarantine ở khu cách ly)
    Draft --> Cancelled: Huỷ
    InPutaway --> Closed: Cất xong mọi thùng
    Closed --> [*]
    Cancelled --> [*]
```

---

## 6. Ràng buộc nghiệp vụ (Business Rules) & Edge case

### Business rules

- **BR-01:** Phiếu theo Đơn sản xuất chỉ tạo cho Đơn sản xuất **nhận được hàng** (BR-15), **chỉ tại đúng kho nhận** của Đơn sản xuất. **Một phiếu nhập = một Đơn sản xuất.** Đơn sản xuất `Draft`, `Pending Approval` (chỉ còn trong lịch sử — *✅ Chốt lại 2026-11-20*), `Received`, `Closed`, `Cancelled` không nhận được.
- **BR-02:** Tổng **số thùng** nhận luỹ kế của một dòng Đơn sản xuất ≤ **số thùng trên dòng**. Tổng tính trên **mọi phiếu nhập chưa huỷ** của Đơn sản xuất, kể cả phiếu nháp. Kiểm khi đếm và khi xác nhận. Vượt → **chặn**; thùng làm vượt không được nhận (không mở thùng để nhận một phần). ✅ Đã chốt 2026-11-05: không có dung sai nhận vượt (tính theo số thùng); dung sai cấu hình được là phạm vi sau. Xem [open-questions](../../open-questions/README.md).
- **BR-03:** **Lô bắt buộc, tự gán** *(✅ Đã chốt 2026-11-05)*: mọi SKU riêng theo dõi theo lô ([01](../01-product-creation/README.md) BR-17). Lô của thùng nhập theo Đơn sản xuất = **mã Đơn sản xuất** của phiếu, hệ thống tự gán; người dùng không nhập, không sửa. Mọi thùng của một Đơn sản xuất — kể cả nhận qua nhiều phiếu — cùng một lô. Thùng hàng hoàn **giữ lô gốc**, không gán lô mới.
- **BR-04:** Hàng chưa qua Putaway (`Inbound` ở khu nhận hàng) và hàng hoàn ở khu cách ly (`Quarantine`) **không** được tính vào tồn khả dụng bán.
- **BR-05:** Chỉ phiếu `Draft` được huỷ (thùng mới cấp mã → `Void`). Phiếu đã xác nhận không xoá, không huỷ; sai sót xử lý bằng **điều chỉnh tồn có duyệt** ([20 §4.3](../20-inventory-control/README.md)).
- **BR-06:** **Không theo dõi hạn dùng** *(Đã chốt 2026-11-05)*: phiếu nhập không ghi hạn dùng, không cảnh báo cận hạn. Lô là lô sản xuất gắn Đơn sản xuất, dùng để truy vết.
- **BR-07:** **Không kiểm tra chất lượng tại kho** *(Đã chốt 2026-11-04)* với thành phẩm theo Đơn sản xuất. Kho chỉ kiểm đếm số thùng và thùng đúng số cái chuẩn (lô do hệ thống gán — BR-03). Xác nhận phiếu → mọi thùng sẵn sàng cất ngay từ khu `RECEIVING`.
- **BR-08:** Mọi lần hàng đổi chỗ trong luồng nhập (khu nhận hàng → bin; nhập hàng hoàn vào khu cách ly) đều ghi **dòng sổ biến động** có chứng từ nguồn là phiếu nhập hoặc nhiệm vụ cất ([20](../20-inventory-control/README.md)); không sửa tồn trực tiếp.
- **BR-09:** **Thùng LPN:**
  - Thùng dán nhãn trên dòng nhập của phiếu theo Đơn sản xuất `Draft` → `Receiving`.
  - Thùng → `In Stock` khi phiếu xác nhận.
  - Thùng luôn được cất **nguyên thùng** ([05](../05-putaway/README.md)).
  - Dòng đã có thùng không bỏ được.
  - Mã LPN không trùng; có thể có khoảng trống trong dãy số. Thùng hàng hoàn giữ mã LPN gốc.
- **BR-10:** **Nhận thiếu** không đóng dòng Đơn sản xuất: phần thiếu vẫn mở để nhận ở phiếu sau. Chỉ **Điều phối sản xuất** **đóng thiếu** Đơn sản xuất ở [17](../../ecommerce/17-order-management/README.md); phiếu nhập không tự đóng Đơn sản xuất.
- **BR-11:** Hàng nhập ghi tồn theo **đúng SKU trên dòng Đơn sản xuất**. Tồn thuộc SKU, **không gắn sẵn với đơn** (gắn đơn là việc phân bổ ở [17](../../ecommerce/17-order-management/README.md) / [20](../20-inventory-control/README.md)).
- **BR-12:** **Chỉ nhập theo thùng** *(Đã chốt 2026-11-04)*: mọi hàng nhận đều nằm trong một thùng LPN; mỗi dòng nhập có ít nhất một thùng; số thực nhận của dòng bằng số thùng. Không có tồn ngoài thùng.
- **BR-13:** **Mọi thùng đúng số cái chuẩn** *(Đã chốt 2026-11-05)*: số cái trong mỗi thùng nhận vào bằng **số cái chuẩn / thùng** của SKU ([01](../01-product-creation/README.md) BR-11). Thùng có số cái khác số chuẩn (thiếu hay thừa) **không được nhận**: trả nguyên thùng lại đơn vị sản xuất, phần tương ứng **vẫn mở** trên Đơn sản xuất. *(✅ Chốt lại 2026-11-22)* Thùng nhập theo Đơn sản xuất phải có **quy cách thùng đủ kích thước và khối lượng thùng đầy** ([01](../01-product-creation/README.md) BR-03): thiếu thì dòng nhập bị từ chối, vì Inventory Item không còn số đo nào thay thế. Thùng hàng hoàn (BR-14) không kiểm điều này.
- **BR-14:** **Hàng hoàn** *(Đã chốt 2026-11-05; ✅ cập nhật 10/12/2026 — XR-0, XR-5, GT-8, GT-9, KN-8)*: nhập qua phiếu hàng hoàn tham chiếu **một** shipment `Delivery Failed` (xe công ty chở về), **một** shipment `Delivered with Exceptions` có thùng bị từ chối (chỉ các thùng bị từ chối), hoặc **một hồ sơ khiếu nại** ở `Awaiting Return` (mã RMA — thùng khách tự gửi về kho xuất của đơn; chỉ các thùng có trong hồ sơ — [17](../../ecommerce/17-order-management/README.md) BR-47); chỉ nhận thùng LPN thuộc chứng từ đó, thùng giữ mã LPN và **lô gốc** (BR-03); nhập **thẳng vào khu `QUARANTINE`** (tồn `Quarantine`, không qua `RECEIVING`, không mở nhiệm vụ cất). **Quản lý kho** quyết định gỡ cách ly (cất lại qua [05](../05-putaway/README.md)) hoặc ghi giảm bằng điều chỉnh có duyệt ([20](../20-inventory-control/README.md)); ghi giảm thùng hư do vận chuyển phải tham chiếu sự cố vận chuyển ([09](../09-shipping/README.md) BR-53). Phiếu của shipment **chỉ nhập hàng**, không động tới tiền, không treo đơn; xác nhận phiếu của shipment `Delivery Failed` → shipment `Returned`. Thùng của shipment không về đủ: ghi sự cố vận chuyển cho thùng thiếu, không nhập tồn. *(✅ 10/12/2026 — KN-1, KN-8; bỏ "hoàn tiền khi nhập hàng chỉ áp dụng cho RMA")* Phiếu của hồ sơ khiếu nại cũng **chỉ nhập hàng**: hồ sơ → `Received`, đơn không đổi trạng thái, không động tới tiền; **Quản lý kho kiểm từng thùng** và ghi kết quả kiểm — lỗi xác nhận → ghi giảm có duyệt tham chiếu hồ sơ, không thấy lỗi → gỡ cách ly về tồn SKU của chính khách; kết quả kiểm là căn cứ Sale giải quyết (17 BR-47). **Không phiếu nhập nào dẫn tới hoàn tiền.**
- **BR-15:** **Trạng thái Đơn sản xuất nhận được hàng:** `In Production` / `Partially Received`. Đơn sản xuất **bật cờ cần duyệt mẫu in** mà mẫu chưa được khách duyệt (`Sent` / `Accepted` / `Sample Pending`) → **chặn** nhập kho. Đơn sản xuất **không bật** cờ mà còn `Sent` / `Accepted` → nhận được; lúc xác nhận phiếu, hệ thống tự chuyển Đơn sản xuất qua `In Production` rồi `Partially Received` / `Received` (✅ đã chốt 2026-11-05, §4.1).

### Edge case

| Tình huống | Hướng xử lý |
|------------|-------------|
| Hàng về không có Đơn sản xuất | Chưa hỗ trợ nhận không chứng từ; mọi phiếu nhập thành phẩm phải theo một Đơn sản xuất đang mở (Đơn sản xuất chỉ phát sinh từ đơn bán — [17](../../ecommerce/17-order-management/README.md)). ⚠️ Giả định: nhận không chứng từ (blind receipt) là phạm vi sau — [open-questions C19](../../open-questions/README.md) |
| Một chuyến giao hàng của nhiều Đơn sản xuất | Mỗi Đơn sản xuất một phiếu nhập |
| Đơn vị sản xuất giao tới kho khác kho nhận của Đơn sản xuất | Không tạo được phiếu tại kho đó (BR-01); đơn vị sản xuất phải giao đúng kho nhận; báo Điều phối sản xuất |
| Giao SKU không có trên Đơn sản xuất | Không nhận các thùng đó; trả lại đơn vị sản xuất; báo Điều phối sản xuất |
| Hàng giao rời, chưa đóng thùng | Không nhận (BR-12); đơn vị sản xuất đóng thùng rồi giao lại |
| Thùng có số cái khác số chuẩn / thùng (thiếu hoặc thừa) | Không nhận thùng đó, trả lại đơn vị sản xuất; phần đó vẫn mở trên Đơn sản xuất để nhận ở phiếu sau (BR-13); Quản lý kho xử lý, báo Điều phối sản xuất |
| Giao vượt số trên Đơn sản xuất | Chặn; nhận các thùng trong phạm vi số còn mở, thùng làm vượt trả nguyên thùng lại đơn vị sản xuất (BR-02) |
| Giao thiếu | Nhận các thùng thực có; Đơn sản xuất → `Partially Received`; lần giao sau là phiếu nhập mới, hoặc Điều phối sản xuất đóng thiếu ở 17 |
| Hàng về khi Đơn sản xuất còn `Sent` / `Accepted`, không bật cờ duyệt mẫu in | Nhận bình thường; Đơn sản xuất tự qua `In Production` khi xác nhận phiếu (BR-15) |
| Hàng về khi Đơn sản xuất bật cờ duyệt mẫu in mà mẫu chưa được khách duyệt (`Sent` / `Accepted` / `Sample Pending`) | **Chặn** nhập (BR-15); không nhận hàng, báo Điều phối sản xuất xử lý với đơn vị sản xuất (Sale xử lý với khách) ở [17](../../ecommerce/17-order-management/README.md) |
| Kho đầy khi hàng về | Không chặn nhận; thùng không còn bin hợp lệ được cất vào khu `OVERFLOW` ([05](../05-putaway/README.md)); Bảng sức chứa kho đã cảnh báo từ lúc lập Đơn sản xuất ([06](../06-warehouse-map-slotting/README.md)) |
| Thùng lỗi thấy rõ khi kiểm đếm (móp, in sai, bẩn) | ✅ Đã chốt 2026-11-05: không nhận thùng lỗi, trả nguyên thùng lại đơn vị sản xuất ngay khi giao; phần đó vẫn mở trên Đơn sản xuất. Xem [open-questions](../../open-questions/README.md) |
| Hàng lỗi phát hiện sau khi đã xác nhận phiếu | Điều chỉnh tồn có duyệt hoặc chuyển thùng sang khu `QUARANTINE` ([20](../20-inventory-control/README.md)); đổi trả với đơn vị sản xuất ngoài hệ thống (✅ đã chốt 2026-11-05, §1) |
| Đếm lại một dòng đã dán thùng | Lưu lại bản đếm: thùng còn liệt kê được đếm lại, thùng bỏ ra thành `Void` |
| Nhãn LPN bị rách / mất trước khi cất | In lại theo mã LPN |
| Sau khi xác nhận mới phát hiện một thùng lệch số cái chuẩn | ✅ Đã chốt 2026-11-05: thùng lệch không được phân bổ — chuyển thùng sang khu `QUARANTINE` rồi loại cả thùng khỏi tồn bằng điều chỉnh tồn có duyệt ([20 §4.3](../20-inventory-control/README.md)); đổi trả với đơn vị sản xuất ngoài hệ thống; báo Điều phối sản xuất — lập Đơn sản xuất bù nếu đơn bán còn thiếu ([17 §4.13](../../ecommerce/17-order-management/README.md)). Xem [open-questions](../../open-questions/README.md) |
| Huỷ hoặc đóng thiếu Đơn sản xuất khi đang có phiếu nhập nháp | Chặn; xác nhận hoặc huỷ phiếu nháp trước |
| Quét thùng hàng hoàn không thuộc shipment / hồ sơ khiếu nại được tham chiếu | Từ chối thùng đó (BR-14); kiểm lại chứng từ tham chiếu. *(✅ 10/12/2026 — KN-8)* Khách gửi kèm thùng không có trong hồ sơ khiếu nại: không nhận thùng đó; Quản lý kho báo Sale |
| Hàng hoàn về thiếu thùng so với shipment / hồ sơ khiếu nại | ✅ Đã chốt 2026-11-05: xác nhận các thùng thực có; báo Sale. *(✅ 10/12/2026 — XR-5)* Shipment: thùng mất trên xe công ty → Quản lý kho ghi **sự cố vận chuyển** `LOST` ([09](../09-shipping/README.md) BR-53); với khách là thiếu do bên bán → thẻ "Giao thiếu N thùng" ([17](../../ecommerce/17-order-management/README.md) BR-41). *(✅ 10/12/2026 — KN-8)* Hồ sơ khiếu nại: khách gửi thiếu → chỉ giải quyết các thùng đã về (⚠️ [open-questions KN-15](../../open-questions/README.md)) |
| Thùng hàng hoàn đã bị mở / nghi thiếu cái | Vẫn nhận cả thùng vào `QUARANTINE`, ghi chú tình trạng; Quản lý kho ghi giảm bằng điều chỉnh có duyệt nếu không dùng được ([20](../20-inventory-control/README.md)). Thùng khiếu nại đã mở / đã dùng một phần (khách trả cả phần còn lại của thùng — KN-9) cũng nhận cả thùng và kiểm như mọi thùng khiếu nại |
| Thùng khiếu nại kiểm thấy **lỗi đúng như hồ sơ** *(✅ 10/12/2026 — KN-8)* | Quản lý kho ghi kết quả "lỗi xác nhận" → đề nghị ghi giảm cả thùng (`DAMAGED`) tham chiếu hồ sơ khiếu nại, qua duyệt ([20 §4.3](../20-inventory-control/README.md)); Sale thực hiện in bù / bớt cho thùng đó (17 BR-47) |
| Thùng khiếu nại kiểm **không thấy lỗi** *(✅ 10/12/2026 — KN-8)* | Quản lý kho ghi kết quả "không thấy lỗi" kèm căn cứ → gỡ cách ly, cất lại về tồn SKU riêng của chính khách ([05](../05-putaway/README.md)); Sale từ chối phần đó kèm lý do (⚠️ KN-13); cước gửi trả thùng đó **vẫn do bên bán chịu, không thu lại** của khách *(✅ 10/12/2026 — [open-questions TT-7](../../open-questions/README.md); thay giả định KN-14 "khách chịu")* |
| Khách gửi thùng về khi hồ sơ khiếu nại chưa ở `Awaiting Return` (chưa có mã RMA) hoặc gửi tới kho khác kho xuất của đơn *(✅ 10/12/2026 — KN-8)* | Không lập được phiếu hàng hoàn tham chiếu hồ sơ đó (BR-14); Quản lý kho báo Sale để làm việc với khách |
| Thùng hàng hoàn nguyên vẹn | Quản lý kho gỡ cách ly → cất lại lên bin ([05](../05-putaway/README.md)); dùng cho lần giao lại / giao bù của chính đơn (release lại — [17](../../ecommerce/17-order-management/README.md) BR-41, BR-43) hoặc đơn sau của chính khách sở hữu SKU (*✅ 10/12/2026 — GT-8*) |
| Hàng hoàn về sau khi Sale đã chấm dứt ca (khách huỷ khi hàng còn trên xe) *(✅ 2026-12-01; cập nhật 10/12/2026)* | Phiếu hàng hoàn chỉ nhập hàng vào `QUARANTINE`; không mở ca mới, không thu phí lần hai; gỡ cách ly thì là tồn tự do của SKU riêng của khách ([17](../../ecommerce/17-order-management/README.md) BR-43) |
| Thùng bị từ chối vì hư do vận chuyển (`WET` / `TORN` / `CRUSHED`) *(✅ 10/12/2026 — XR-5, GT-8)* | Nhập vào `QUARANTINE` như mọi thùng hàng hoàn; Quản lý kho chỉ ghi giảm được sau khi chuyến đã có **sự cố vận chuyển** cho thùng đó ([09](../09-shipping/README.md) BR-53, [20](../20-inventory-control/README.md) BR-23); thùng còn dùng được thì gỡ cách ly |
| ~~Shipment giao thất bại nhưng xe chờ và **giao lại được tại chỗ** *(✅ 10/12/2026 — GT-3)*~~ | ~~Không lập phiếu hàng hoàn; tài xế ghi lần giao mới trên cùng shipment~~ *(bỏ 11/12/2026 — không giao lại tại chỗ trên app; shipment `Delivery Failed` luôn theo xe về và nhập phiếu hàng hoàn — [09](../09-shipping/README.md) BR-54)* |
| Phiếu hàng hoàn của shipment `Delivery Failed` đã xác nhận | Shipment `Returned`; giao lại chỉ qua quyết định của Sale trên ca giao thất bại ([17](../../ecommerce/17-order-management/README.md) BR-43) |

---

## 7. Liên kết với các module khác

| Module | Quan hệ |
|--------|---------|
| [17 · Order Management](../../ecommerce/17-order-management/README.md) | Phiếu theo Đơn sản xuất tham chiếu một Đơn sản xuất (phát sinh từ đơn bán, kho nhận = kho xuất của đơn); cập nhật số thùng đã nhận & trạng thái Đơn sản xuất (tự qua `In Production` nếu không bật cờ duyệt mẫu in, rồi `Partially Received` / `Received`); cờ duyệt mẫu in chưa được khách duyệt chặn nhập; phiếu nháp chặn huỷ / đóng thiếu Đơn sản xuất; hàng cất xong là căn cứ đưa đơn `Awaiting Stock` sang `Ready to Fulfill`. *(✅ 10/12/2026 — KN-1, KN-8)* Phiếu hàng hoàn tham chiếu **hồ sơ khiếu nại** `Awaiting Return` (mã RMA — §4.10, §5.9, BR-47), chỉ các thùng trong hồ sơ; xác nhận phiếu → hồ sơ `Received`; kết quả kiểm từng thùng của Quản lý kho là căn cứ Sale giải quyết (in bù / bớt); đơn không đổi trạng thái. *(✅ 10/12/2026)* Hàng xe công ty chở về chỉ nhập hàng: ca giao thất bại (BR-43 — "giao lại riêng" sau khi hàng đã nhập), thẻ "Giao thiếu N thùng" (BR-41), đơn không treo (BR-42) |
| [09 · Shipping](../09-shipping/README.md) | *(✅ 10/12/2026)* Shipment `Delivery Failed` xe công ty chở về và shipment `Delivered with Exceptions` (thùng bị từ chối, BR-46, BR-52) là chứng từ tham chiếu của phiếu hàng hoàn; xác nhận phiếu → shipment `Delivery Failed` thành `Returned`; thùng thiếu và thùng hư do vận chuyển có **sự cố vận chuyển** (BR-53) |
| [05 · Putaway](../05-putaway/README.md) | Xác nhận phiếu theo Đơn sản xuất mở nhiệm vụ cất (mỗi thùng một nhiệm vụ); cất xong mọi thùng → phiếu `Closed`; thùng hàng hoàn gỡ cách ly được cất lại lên bin; kho đầy → cất vào `OVERFLOW` |
| [01 · Product Creation](../01-product-creation/README.md) | SKU thành phẩm theo mẫu của khách; quy cách thùng (số cái chuẩn / thùng) là căn cứ nhận — thùng lệch số chuẩn không nhận; mọi SKU riêng bắt buộc theo dõi theo lô (lô = mã Đơn sản xuất, tự gán) |
| [06 · Warehouse Map & Slotting](../06-warehouse-map-slotting/README.md) | Khu nhận hàng (`RECEIVING`); khu cách ly (`QUARANTINE`) cho hàng hoàn và hàng lỗi phát hiện sau khi nhập; khu `OVERFLOW`; Bảng sức chứa kho (Sắp về giảm khi nhận) |
| [07 · Picking](../07-picking/README.md) | Thùng LPN dán khi nhập là đơn vị lấy hàng (nguyên thùng) |
| [15 · Payment](../../ecommerce/15-payment/README.md) | Phiếu hàng hoàn **không động tới tiền** với mọi nguồn (*✅ 10/12/2026 — GT-8, KN-8*); tiền của hướng bớt phát sinh khi Sale giải quyết hồ sơ khiếu nại — "giảm do bớt", còn dư thì khách chọn hoàn hoặc khoản trừ ([15](../../ecommerce/15-payment/README.md) BR-36, BR-37); hoá đơn điều chỉnh giảm mỗi hồ sơ một nháp ([21](../../ecommerce/21-e-invoice/README.md) BR-18) *(✅ 10/12/2026 — [open-questions TT-1 … TT-3](../../open-questions/README.md))*. Cước khách gửi trả kho trả ngoài hệ thống (TT-7) |
| [20 · Inventory Control](../20-inventory-control/README.md) | Thùng LPN và vòng đời thùng; cách ly, gỡ cách ly, ghi giảm hàng hoàn (thùng hư do vận chuyển tham chiếu sự cố vận chuyển — BR-23; thùng khiếu nại tham chiếu hồ sơ khiếu nại — BR-21, *✅ 10/12/2026 — KN-8*); sai lệch, hàng lỗi sau khi xác nhận xử lý bằng điều chỉnh tồn có duyệt / khu cách ly; phiếu nhập là nguồn gốc cho truy xuất lô |
