# CODE_REVIEW – Kết quả đánh giá mã nguồn

> Quy tắc: chỉ **thêm mục mới ở cuối** tệp, không xóa hay viết lại mục cũ. Có thể đổi **Trạng thái xử lý** của một phát hiện, nhưng phải ghi thêm một dòng cập nhật kèm ngày và tên AI. Chỉ ghi phát hiện thực sự có giá trị, kèm tệp và vị trí cụ thể; không chép lại cả đoạn code, chỉ nêu tên tệp, hàm hoặc số dòng.

## Hai hướng đánh giá

| AI | Trọng tâm |
|---|---|
| **Codex** | Lỗi lập trình, logic, cấu trúc mã nguồn, tính nhất quán, khả năng bảo trì |
| **Grok Build** | Kiến trúc, thiết kế, hiệu năng, tính hợp lý của giải pháp, khả năng mở rộng, rủi ro tiềm ẩn |

Các AI khác (Claude, Antigravity) có thể ghi phát hiện khi gặp trong lúc làm việc, ghi rõ tên AI và hướng đánh giá. Ghi chú kiểm thử chức năng/giao diện của Antigravity ghi ở mục **Kiểm thử đã chạy** trong phiếu bàn giao (`TASKS.md`); chỉ lỗi cần theo dõi mới đưa vào đây. Code Review **không thay thế** kiểm thử thực tế (xem `README.md` mục 14): kết quả review ghi ở đây, kết quả kiểm thử ghi ở phiếu bàn giao.

## Mức độ nghiêm trọng

| Mức | Ý nghĩa |
|---|---|
| `CRITICAL` | Làm hỏng trang hoặc mất/sai dữ liệu, lỗ hổng bảo mật; cần xử lý ngay |
| `HIGH` | Lỗi chức năng rõ ràng hoặc rủi ro lớn, nên sửa trước khi phát hành |
| `MEDIUM` | Lỗi nhỏ, logic dễ gây lỗi về sau, khó bảo trì |
| `LOW` | Gợi ý cải thiện, đặt tên, trình bày, tối ưu nhỏ |

## Trạng thái xử lý

| Trạng thái | Ý nghĩa |
|---|---|
| `OPEN` | Mới phát hiện, chưa xử lý |
| `IN_PROGRESS` | Đang sửa (ghi nhiệm vụ T-xxx tương ứng) |
| `FIXED` | Đã sửa và **đã kiểm tra lại** |
| `WONTFIX` | Quyết định không sửa (ghi lý do và người quyết định) |
| `DISPUTED` | Có bất đồng; xem thảo luận ở `DISCUSSION.md` (ghi mã D-xxx) |

## Mã phát hiện

`R-001`, `R-002`, ... tăng dần, không dùng lại mã đã cấp.

## Mẫu phát hiện

```markdown
### R-XXX · [Tiêu đề ngắn]
- **Tệp/thành phần:** `tên-tệp` (hàm hoặc dòng liên quan)
- **AI đánh giá:** [Codex / Grok Build / khác] · **Hướng:** [Lỗi code / Kiến trúc]
- **Ngày:** DD/MM/YYYY HH:MM
- **Liên quan:** T-xxx / D-xxx
- **Mức độ:** CRITICAL / HIGH / MEDIUM / LOW
- **Vấn đề:**
- **Nguyên nhân:**
- **Phương án khắc phục:**
- **Trạng thái xử lý:** OPEN
- **Nhật ký cập nhật:**
  - DD/MM/YYYY HH:MM · [AI] · OPEN → FIXED · nội dung
```

## Tổng quan nhanh

| Mã | Tiêu đề | Tệp | Mức độ | Trạng thái |
|---|---|---|---|---|
| _(chưa có đánh giá nào)_ | | | | |

## Danh sách phát hiện

_(Chưa có đánh giá nào được ghi nhận. Các phát hiện sẽ được thêm vào đây khi có nhiệm vụ review.)_
