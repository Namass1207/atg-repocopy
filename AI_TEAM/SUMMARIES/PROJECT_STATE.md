# PROJECT_STATE – Trạng thái hiện tại của dự án

> Tài liệu tổng hợp ngắn, **Claude** chịu trách nhiệm cập nhật (xem `../README.md` mục 15.5). Không thay thế tài liệu gốc: khi cần xác minh, đọc tài liệu được dẫn ở từng dòng. Chỉ ghi điều có căn cứ; điều chưa xác minh được ghi rõ là chưa xác minh.
>
> **Cập nhật lần cuối:** 13/12/2026 07:48 · Claude (lần cập nhật này chỉ phản ánh phê duyệt mô hình Task-Based Branch Assignment ngày 12/12/2026; D-004 vẫn `OPEN`; các nội dung khác giữ nguyên). **Lần cập nhật trước:** 11/12/2026 (không rõ giờ) · Claude (chỉ phản ánh phê duyệt `../README.md` mục 13.6; các nội dung khác giữ nguyên). **Đính chính cùng ngày (không rõ giờ):** phê duyệt chỉ gồm quy định bảo vệ nhánh `custom` của mục 13.6, xem mục Git

## Dự án
- ATG Repocopy: website tĩnh (HTML/CSS/JS, dữ liệu `data/*.json`, `scripts/` đồng bộ dữ liệu). Quy định chung của dự án: `AGENTS.md` (thư mục gốc).
- Hệ thống phối hợp 4 AI (Claude, Codex, Antigravity, Grok Build) nằm ở `AI_TEAM/`; vai trò: `../README.md` mục 3.

## Git
- Nhánh hiện tại quan sát được: `custom` (đọc tệp `.git/HEAD` ngày 09/12/2026); **không phải** `main`.
- Các nhánh trong chiến lược đã xác nhận tồn tại trong `.git/refs/heads` (08/12/2026): `main`, `custom`, `feature/fix_update`, `feature/giaodien`.
- **Đã được người dùng phê duyệt (11/12/2026):** `../README.md` mục 13.6: vai trò các nhánh `main`, `custom`, `feature/fix_update`, `feature/giaodien`; điều kiện tích hợp vào `custom`; bảo vệ `custom` (`custom` chỉ tích hợp/triển khai; không AI nào tự ý chỉnh sửa trực tiếp, merge hay đưa thay đổi vào; tích hợp chỉ sau kiểm tra cần thiết và có phép rõ ràng của người dùng cho từng lần). Phê duyệt chỉ áp dụng cho mục 13.6 (xem `DECISIONS.md`).
- **Đính chính 11/12/2026 (không rõ giờ), áp dụng cho dòng ngay trên:** người dùng đã trực tiếp phê duyệt **quy định bảo vệ nhánh `custom`** tại `../README.md` mục 13.6 (phần "Bảo vệ `custom`"), và chỉ có vậy. Dòng ngay trên ghi rộng hơn (vai trò các nhánh, điều kiện tích hợp vào `custom`); phần mở rộng đó không nằm trong xác nhận của người dùng và không được coi là đã phê duyệt: bảng vai trò các nhánh và "Điều kiện tích hợp vào `custom`" giữ trạng thái như trước ngày 11/12/2026 (chờ theo D-004, chưa có xác nhận phê duyệt riêng). Không phải phê duyệt mục 13.5, 13.7, 13.8 hay D-004. Lý do: người dùng yêu cầu thu hẹp phạm vi ghi nhận (xem dòng đính chính trong `DECISIONS.md`); dòng cũ được giữ để lưu lịch sử, khi khác nhau thì dòng đính chính này là căn cứ.
- Phần còn lại của chiến lược nhánh do người dùng đề xuất (08/12/2026) **vẫn chờ phê duyệt chính thức** (`../DISCUSSION.md` D-004, `OPEN`): phân công nhánh theo nhiệm vụ (Claude đề xuất, người dùng phê duyệt; `../README.md` mục 13.5); chuyển nhánh trong working tree chung và cách xử lý nhánh cho thay đổi tài liệu `AI_TEAM/` (mục 13.7); Git Worktree chỉ là đề xuất tương lai (mục 13.8). `main` cấm mọi thao tác (mục 13.4).
- **Cập nhật 13/12/2026 (bổ sung; các dòng ngay trên được giữ nguyên làm lịch sử, khi khác nhau thì dòng này là căn cứ):** ngày 12/12/2026 người dùng đã chính thức phê duyệt **mô hình** Task-Based Branch Assignment (`../README.md` mục 13.5, khối cập nhật 12/12/2026; `DECISIONS.md`): nhánh gắn với nhiệm vụ, không gắn với AI; Claude đề xuất nhánh; trường "Nhánh" có hai trạng thái, chỉ người dùng phê duyệt, AI chỉ làm trên nhánh được phép; tạo/chuyển nhánh và thao tác Git đổi repository cần phép trước. Phê duyệt này không phải phê duyệt nhánh cụ thể cho nhiệm vụ nào và không cho AI quyền sửa mã nguồn. **Vẫn chờ (D-004 `OPEN`, chưa được giải quyết toàn bộ):** bảng vai trò từng nhánh và điều kiện tích hợp vào `custom` (riêng phần "Bảo vệ `custom`" đã phê duyệt ngày 11/12/2026); quy trình quản lý nhánh cho tài liệu `AI_TEAM/` và quyền commit (mục 13.7); cơ chế khóa tệp và việc làm tuần tự trên cùng nhánh; cách phê duyệt "Phạm vi chỉnh sửa" (mục 16.3); Git Worktree (mục 13.8); bảng "Gợi ý phân nhóm" và cơ chế Claude đánh giá, đề xuất nhánh riêng cho nhiệm vụ song song (người dùng xác nhận ngày 13/12/2026 giữ ở trạng thái chờ).
- Nhánh đã phê duyệt cho từng nhiệm vụ: chưa có (T-001 chỉ sửa tài liệu, xem D-004). Vì working tree đang ở `custom`, AI chưa được sửa mã nguồn.
- Chưa xác minh: tình trạng `git status` / `git diff` (công cụ hiện có không chạy lệnh Git), tức chưa biết tệp nào chưa commit. Reflog HEAD: mục cuối là `pull` lúc 07/12/2026 19:21; các tệp `AI_TEAM/` được tạo sau đó nên nhiều khả năng chưa commit (danh sách tệp: `../DISCUSSION.md` D-004).
- Chỉ đạo của người dùng (09/12/2026): trước mắt giữ nguyên trạng thái repository (không thao tác Git làm thay đổi trạng thái, không hoàn nguyên hay di chuyển thay đổi hiện có); người dùng sẽ tự kiểm tra Git và quyết định phương án xử lý.

## Nhiệm vụ
| Mã | Tên | AI chính | Trạng thái | Ghi chú |
|---|---|---|---|---|
| T-001 | Thiết lập hệ thống AI_TEAM | Claude | `REVIEW` | Chờ người dùng nghiệm thu; chỉ người dùng chuyển `DONE` (`../TASKS.md`) |

Khóa tệp đang `ACTIVE`: không có (`../TASKS.md`, mục "Khóa tệp").

## Vấn đề tồn đọng
- `../DISCUSSION.md` D-001 (`OPEN`): `AGENTS.md` có hai tiêu đề "Nhật ký thay đổi"; giữ nguyên `AGENTS.md`, xử lý ở giai đoạn riêng do người dùng quyết định.
- `../DISCUSSION.md` D-004 (`OPEN`): chờ người dùng phê duyệt chiến lược phân công nhánh theo nhiệm vụ, quyết định nhánh cho thay đổi tài liệu `AI_TEAM/` và xác nhận cách phê duyệt "Phạm vi chỉnh sửa" (mục 13.6 đã được phê duyệt riêng ngày 11/12/2026, không thuộc phần chờ này; đính chính cùng ngày: chỉ phần bảo vệ `custom` của mục 13.6 đã được phê duyệt, xem mục Git). **Cập nhật 13/12/2026:** phần mô hình phân công nhánh theo nhiệm vụ đã được phê duyệt ngày 12/12/2026 nên không còn chờ; D-004 vẫn `OPEN` với các phần chưa giải quyết nêu ở mục Git (không phải toàn bộ D-004 đã được giải quyết).
- `../CODE_REVIEW.md`: chưa có phát hiện nào (chưa có nhiệm vụ review).
- Chưa cấu hình Codex, Antigravity, Grok Build (chờ nghiệm thu T-001).
- Dung lượng tài liệu: chưa đếm số dòng các tệp Tầng 1 nên chưa đối chiếu ngưỡng ở `../README.md` mục 15.4.
- `ARCHIVE/` hiện trống (chưa lưu trữ nội dung nào; xem `ARCHIVE_INDEX.md`).

## Việc tiếp theo (chờ người dùng quyết định)
1. Nghiệm thu T-001.
2. Phê duyệt chiến lược nhánh và các câu hỏi đi kèm (D-004; không gồm mục 13.6, đã phê duyệt ngày 11/12/2026; đính chính cùng ngày: chỉ phần bảo vệ `custom` của mục 13.6 đã phê duyệt, các phần khác của mục 13.6 chưa có xác nhận riêng, xem mục Git). **Cập nhật 13/12/2026:** phần mô hình phân công nhánh theo nhiệm vụ đã phê duyệt ngày 12/12/2026; còn lại các phần chờ nêu ở mục Git (D-004 vẫn `OPEN`).
3. Giai đoạn riêng để xử lý D-001 (`AGENTS.md`).
4. Sau nghiệm thu: cấu hình Codex, Antigravity, Grok Build.
