---
tieu_de: "Nhật ký hoạt động Wiki"
loai: tong-hop
ngay_tao: 2026-08-10
ngay_cap_nhat: 2026-08-10
nguon: []
tags:
  - log
---

# Nhật ký (Log)

Nhật ký **CHỈ-THÊM** (append-only), sắp xếp theo thời gian, mục mới nhất ở **cuối file**.
Không bao giờ sửa hay xoá mục cũ.

Mỗi mục bắt đầu bằng tiền tố chuẩn để grep được:

```
## [YYYY-MM-DD] ingest | Tên nguồn
## [YYYY-MM-DD] query | Câu hỏi/chủ đề
## [YYYY-MM-DD] lint | Phạm vi rà soát
```

Xem 5 mục gần nhất bằng lệnh:

```
grep "^## \[" wiki/log.md | tail -5
```

---

## [2026-08-10] init | Khởi tạo hệ thống Bộ não thứ hai

Thiết lập toàn bộ khung wiki tri thức bền vững cho dự án: tạo `CLAUDE.md` (schema), cấu trúc
thư mục `raw/`, `wiki/` (với `thuc-the/`, `khai-niem/`, `tom-tat-nguon/`, `so-sanh/`),
`production/`, cùng các file khởi tạo `wiki/index.md`, `wiki/log.md`, `wiki/tong-quan.md`.
Tại thời điểm khởi tạo, `raw/` chưa có nguồn nào (0 file `.srt`) — hệ thống sẵn sàng nạp
nguồn đầu tiên. (nguồn: khởi tạo thủ công, không có file raw tham chiếu)
