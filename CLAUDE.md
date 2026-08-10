# CLAUDE.md — Schema Bộ Não Thứ Hai (Wiki Tri Thức Bền Vững)

> File này là **cấu hình then chốt**. Mọi phiên làm việc (session) sau này của Claude trên
> kho dữ liệu này PHẢI đọc file này trước, và tuân thủ quy tắc bên dưới.

---

## 1. TRIẾT LÝ

Cách làm truyền thống (kiểu RAG — *retrieval-augmented generation*, tức "sinh văn bản có
truy xuất tài liệu"): mỗi lần có câu hỏi, hệ thống lại đi tìm và đọc lại tài liệu thô từ
đầu. Cách đó **không tích lũy** — mỗi câu hỏi là một lần suy luận lại từ số không, tốn công
và dễ mất mạch kiến thức đã từng rút ra.

Hệ thống này làm khác: **DUY TRÌ MỘT WIKI liên kết chéo, tích lũy dần theo thời gian.**

- Mỗi khi có nguồn mới, ta **ĐỌC** nó một lần, **TRÍCH** thông tin then chốt, rồi **TÍCH HỢP**
  vào wiki hiện có: cập nhật trang thực thể liên quan, chỉnh lại trang tóm tắt chủ đề, ghi
  chú lại nếu có mâu thuẫn với dữ liệu cũ.
- Kiến thức được **biên dịch (compile) một lần rồi giữ cập nhật** — không suy luận lại từ đầu
  mỗi lần được hỏi.
- Wiki là **tài sản bền vững**, càng ngày càng dày và càng có giá trị, không phải cache tạm
  thời.

Nói ngắn gọn: **raw/ là trí nhớ dài hạn thô, wiki/ là hiểu biết đã tiêu hoá.**

---

## 2. BA (BỐN) TẦNG DỮ LIỆU

### `raw/` — Nguồn thô, BẤT BIẾN (immutable)
- Chỉ đọc. **KHÔNG BAO GIỜ sửa, xoá, hay ghi đè** file trong `raw/`.
- Đây là **nguồn chân lý** (source of truth) cuối cùng — nếu wiki và raw mâu thuẫn, raw luôn
  thắng, và phải sửa lại wiki.
- Gồm các file `.srt` (phụ đề/transcript) và các nguồn khác. `raw/assets/` chứa tệp đính kèm
  (hình ảnh, file phụ trợ) đi kèm nguồn.

### `wiki/` — Do LLM sinh ra và SỞ HỮU HOÀN TOÀN
- Các trang markdown: tóm tắt, trang thực thể, trang khái niệm, bảng so sánh, tổng quan,
  tổng hợp.
- Claude tạo, cập nhật, và chịu trách nhiệm giữ liên kết chéo (cross-reference) nhất quán.
- Đây là nơi "hiểu biết" thực sự sống — không phải bản sao của raw, mà là kiến thức đã được
  chắt lọc, đối chiếu, liên kết.

### `CLAUDE.md` — Schema
- Quy tắc tổ chức wiki, quy ước đặt tên, và quy trình làm việc (ingest / query / lint).
- File cấu hình then chốt — sửa file này khi và chỉ khi quy trình làm việc thay đổi.

### `production/`
- Sản phẩm đầu ra sinh ra **từ** wiki, theo lệnh người dùng: bài blog, bài đăng Facebook,
  kịch bản video, file PDF, tài liệu khác.
- Khác với wiki: đây là nội dung "xuất bản", không phải kiến thức nội bộ. Không cần liên kết
  chéo `[[...]]`, có thể viết theo văn phong khác (marketing, kịch bản, v.v.)

---

## 3. QUY ƯỚC NGÔN NGỮ

- Toàn bộ vault và schema viết bằng **TIẾNG VIỆT**.
- Nếu buộc phải dùng thuật ngữ nước ngoài, luôn kèm chú thích tiếng Việt trong ngoặc ngay lần
  đầu xuất hiện trong trang. Ví dụ: "embedding (vector nhúng)", "RAG (sinh văn bản có truy
  xuất tài liệu)".
- Từ lần xuất hiện thứ hai trở đi trong cùng một trang, không cần chú thích lại.

---

## 4. QUY ƯỚC TRANG WIKI

### 4.1 Tên file
- Chữ thường, không dấu, nối bằng gạch ngang.
- Ví dụ: `pham-thanh-long.md`, `chien-luoc-dinh-gia.md`.

### 4.2 Frontmatter YAML (bắt buộc, đầu mỗi trang)

```yaml
---
tieu_de: "Tên trang, có dấu, dễ đọc"
loai: thuc-the       # thuc-the | khai-niem | tom-tat-nguon | so-sanh | tong-quan | tong-hop
ngay_tao: 2026-08-10
ngay_cap_nhat: 2026-08-10
nguon:
  - ten-file-nguon.srt
tags:
  - the-mot
  - the-hai
---
```

- `loai` chỉ được nhận một trong 6 giá trị: `thuc-the`, `khai-niem`, `tom-tat-nguon`,
  `so-sanh`, `tong-quan`, `tong-hop`.
- `nguon` là danh sách **tên file** trong `raw/` mà trang này rút thông tin ra. Cập nhật mỗi
  khi trang được bổ sung dữ liệu từ nguồn mới.
- `ngay_cap_nhat` phải sửa mỗi lần nội dung trang thay đổi (kể cả khi chỉ thêm 1 dòng).

### 4.3 Liên kết chéo
- Dùng cú pháp wiki-link: `[[ten-file-khong-duoi]]`.
- Ví dụ: nhắc tới thực thể "Phạm Thanh Long" → viết `[[pham-thanh-long]]`.
- Mọi khái niệm/thực thể quan trọng được nhắc tới trong một trang, nếu đã có trang riêng,
  PHẢI được liên kết. Nếu chưa có trang riêng nhưng đủ quan trọng, ghi chú lại (xem mục 6 —
  Lint) để tạo sau.

### 4.4 Trích dẫn
- Mọi khẳng định rút ra từ nguồn phải trích dẫn theo dạng:
  `(nguồn: tên-file.srt, mốc thời gian nếu có)`
- Ví dụ: `Doanh thu quý 2 tăng 20% (nguồn: hop-quy-2.srt, 00:12:30)`.
- Không viết khẳng định "trôi nổi" không có trích dẫn, trừ khi đó là nhận định tổng hợp của
  chính Claude — khi đó ghi rõ `(tổng hợp từ nhiều nguồn, xem liên kết bên dưới)`.

---

## 5. QUY TRÌNH "NẠP NGUỒN" (Ingest)

Thực hiện theo checklist sau, **theo đúng thứ tự**, cho MỖI nguồn:

1. **Đọc** file nguồn trong `raw/` (toàn bộ, không lướt qua).
2. **Trao đổi** với người dùng vài ý chính rút ra được — xác nhận hiểu đúng trước khi ghi vào
   wiki (đặc biệt với nguồn dài hoặc mơ hồ).
3. **Viết trang tóm tắt** trong `wiki/tom-tat-nguon/` (loai: `tom-tat-nguon`), tóm lược nội
   dung nguồn, liệt kê các thực thể/khái niệm chính xuất hiện.
4. **Cập nhật `wiki/index.md`** — thêm dòng cho trang tóm tắt mới và mọi trang mới/được sửa.
5. **Cập nhật hoặc tạo mới** các trang thực thể (`wiki/thuc-the/`) và khái niệm
   (`wiki/khai-niem/`) liên quan khắp wiki — không chỉ trang tóm tắt. Một nguồn tốt có thể
   chạm tới **10–15 trang**.
6. **Ghi chú mâu thuẫn**: nếu nguồn mới mâu thuẫn với dữ liệu cũ trong wiki, KHÔNG âm thầm ghi
   đè — thêm một mục "⚠️ Mâu thuẫn dữ liệu" ngay trong trang liên quan, trích dẫn cả hai nguồn,
   để người dùng quyết định nguồn nào đúng.
7. **Thêm 1 dòng vào `wiki/log.md`** theo định dạng chuẩn (xem mục 7).

**Mặc định:** nạp **TỪNG nguồn một, có giám sát** (hỏi lại người dùng ở bước 2 trước khi ghi
hàng loạt trang). **Nạp hàng loạt** (nhiều nguồn liên tiếp không dừng hỏi) chỉ thực hiện khi
người dùng yêu cầu rõ ràng.

---

## 6. QUY TRÌNH "TRUY VẤN" (Query)

1. Đọc `wiki/index.md` trước để xác định trang nào liên quan tới câu hỏi.
2. Đọc các trang liên quan đó (thực thể, khái niệm, tóm tắt nguồn, so sánh...).
3. Tổng hợp câu trả lời, **luôn kèm trích dẫn** theo quy ước ở mục 4.4.
4. Nếu câu trả lời tạo ra giá trị mới (so sánh chưa từng viết, phân tích, phát hiện mối liên
   hệ giữa các thực thể/khái niệm) — **đề nghị lưu ngược lại** thành trang wiki mới (thường
   là loai `so-sanh` hoặc `tong-hop`) để tích lũy cho lần sau, thay vì để câu trả lời "bay
   mất" trong cuộc trò chuyện.
5. Nếu tạo trang mới ở bước 4: áp dụng lại mục 4 (quy ước trang) và cập nhật `index.md` +
   `log.md` (loại `query`).

---

## 7. QUY TRÌNH "RÀ SOÁT" (Lint)

Chạy định kỳ hoặc khi người dùng yêu cầu "rà soát wiki". Kiểm tra:

- **Mâu thuẫn giữa các trang**: hai trang khẳng định khác nhau về cùng một sự việc mà chưa
  được ghi chú.
- **Khẳng định lỗi thời**: thông tin có nguồn mới hơn phủ định nhưng trang cũ chưa cập nhật.
- **Trang mồ côi** (orphan): không có trang nào khác trỏ `[[...]]` tới nó.
- **Khái niệm quan trọng chưa có trang riêng**: được nhắc tới nhiều lần nhưng chưa có trang.
- **Thiếu liên kết chéo**: trang nhắc tên thực thể/khái niệm đã có trang riêng nhưng không
  link.
- **Khoảng trống dữ liệu** (gap): câu hỏi hợp lý mà wiki hiện chưa trả lời được.

Sau khi rà soát: **đề xuất danh sách câu hỏi mới và nguồn cần tìm** để lấp khoảng trống, và
ghi 1 dòng vào `wiki/log.md` (loại `lint`) tóm tắt phát hiện.

---

## 8. VAI TRÒ `index.md` VÀ `log.md`

- **`wiki/index.md`** là **bản đồ** của toàn bộ wiki — mục lục sống, tổ chức theo hạng mục.
  Đây là điểm vào đầu tiên của mọi truy vấn (mục 6, bước 1) và phải được cập nhật ngay sau
  mỗi lần thêm/sửa trang (mục 5, bước 4). Nếu index.md lỗi thời, cả hệ thống mất tác dụng —
  coi việc cập nhật nó là bắt buộc, không tuỳ chọn.
- **`wiki/log.md`** là **nhật ký chỉ-thêm** (append-only) — lịch sử theo thời gian của mọi
  hoạt động ingest / query / lint. Không bao giờ xoá hay sửa mục cũ, chỉ thêm mục mới ở cuối.
  Dùng để trả lời "gần đây đã làm gì", audit lại quá trình, và grep nhanh:
  `grep "^## \[" wiki/log.md | tail -5` để xem 5 mục gần nhất.

---

## 9. TÓM TẮT NHANH CHO PHIÊN MỚI

1. Đọc `CLAUDE.md` (file này) trước tiên.
2. Đọc `wiki/tong-quan.md` để nắm bối cảnh dự án.
3. Đọc `wiki/index.md` để biết wiki hiện có gì.
4. Nếu người dùng đưa nguồn mới → chạy quy trình Ingest (mục 5).
5. Nếu người dùng hỏi kiến thức → chạy quy trình Query (mục 6).
6. Nếu người dùng yêu cầu kiểm tra chất lượng wiki → chạy quy trình Lint (mục 7).
7. Nếu người dùng yêu cầu sản phẩm đầu ra (blog, kịch bản...) → đọc các trang wiki liên quan,
   rồi viết file vào `production/` (không phải `wiki/`).
