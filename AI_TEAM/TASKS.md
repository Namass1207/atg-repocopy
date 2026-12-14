# TASKS – Quản lý nhiệm vụ

> Quy tắc: chỉ thêm nhiệm vụ mới ở cuối mục "Danh sách nhiệm vụ". Không xóa nhiệm vụ cũ. Khi đổi trạng thái, cập nhật trường **Trạng thái** và **Cập nhật**, đồng thời ghi một dòng vào "Nhật ký trạng thái" của nhiệm vụ đó. Chỉ người dùng có quyền xác nhận cuối cùng và chuyển nhiệm vụ sang `DONE`. Claude (hoặc AI khác) có thể kiểm tra kết quả, đánh giá mức độ hoàn thành và đề xuất chuyển `DONE`, nhưng phải chờ người dùng xác nhận.

## Trạng thái thống nhất

| Trạng thái | Ý nghĩa |
|---|---|
| `TODO` | Đã tạo, chưa bắt đầu |
| `IN_PROGRESS` | Đang thực hiện |
| `REVIEW` | Đã làm xong, đang chờ kiểm tra/review |
| `BLOCKED` | Bị chặn (ghi rõ lý do và cần gì để gỡ) |
| `DONE` | Hoàn thành, **đã kiểm tra kết quả thực tế và được người dùng xác nhận** |

## Mức độ ưu tiên

`P0` Khẩn cấp (lỗi nghiêm trọng, site hỏng) · `P1` Cao · `P2` Trung bình · `P3` Thấp

## Quy ước mã nhiệm vụ

`T-001`, `T-002`, ... tăng dần, không dùng lại mã đã cấp.

## Quyền cập nhật nhiệm vụ

- **AI được giao nhiệm vụ** được cập nhật trạng thái (`TODO`, `IN_PROGRESS`, `REVIEW`, `BLOCKED`), kết quả, ghi chú, nhật ký trạng thái và phiếu bàn giao của **chính nhiệm vụ đó**.
- **Claude** điều phối, theo dõi và tổng hợp tiến độ toàn hệ thống (tạo/phân công nhiệm vụ, cập nhật "Tổng quan nhanh" cho khớp từng nhiệm vụ).
- Mỗi AI chỉ cập nhật nội dung thuộc phạm vi nhiệm vụ của mình. AI **không tự ý thay đổi nhiệm vụ, kết quả hoặc dữ liệu làm việc của AI khác** khi chưa được phân công hoặc cho phép (ghi trong nhiệm vụ tương ứng).
- **Chỉ người dùng** chuyển trạng thái sang `DONE`. Quyền thực hiện (cập nhật nội dung, báo cáo hoàn thành về kỹ thuật ở trạng thái `REVIEW`) khác quyền nghiệm thu (xác nhận hoàn thành chính thức). Chi tiết: `README.md` mục 10.
- **Trường hiện hành và dữ liệu lịch sử:** trường hiện hành (Trạng thái, Kết quả, Ghi chú, Cập nhật, Tổng quan nhanh) được cập nhật tại chỗ theo quyền hạn trên, kèm dòng nhật ký; nhật ký trạng thái, phiếu bàn giao và ghi chú đính chính chỉ thêm mới (append-only). Hai trường **Nhánh** và **Phạm vi chỉnh sửa** không được tự ý đổi theo hướng mở rộng quyền hạn: mọi thay đổi ảnh hưởng đến nhánh làm việc hoặc phạm vi được phép chỉnh sửa cần người dùng phê duyệt và phải ghi vào nhật ký trạng thái. Chi tiết: `README.md` mục 7.

## Nhánh của nhiệm vụ (Task-Based Branch Assignment)

Chi tiết: `README.md` mục 13.5–13.8. Chiến lược này do người dùng đề xuất và đang chờ phê duyệt chính thức (`DISCUSSION.md` D-004, `OPEN`).

**Cập nhật 12/12/2026 (bổ sung; câu trên được giữ nguyên làm lịch sử):** người dùng đã chính thức phê duyệt **mô hình** Task-Based Branch Assignment: nhánh gắn với nhiệm vụ, Claude đề xuất, người dùng phê duyệt từng nhánh, thao tác Git thay đổi repository cần phép trước (chi tiết và phạm vi: `SUMMARIES/DECISIONS.md` dòng ngày 12/12/2026; `README.md` mục 13.5, khối cập nhật 12/12/2026). Vẫn chờ theo D-004 (`OPEN`): bảng vai trò từng nhánh và điều kiện tích hợp vào `custom` (riêng phần "Bảo vệ `custom`" đã phê duyệt ngày 11/12/2026); quy trình quản lý nhánh cho tài liệu `AI_TEAM/` và quyền commit; cơ chế khóa tệp và việc làm tuần tự trên cùng nhánh; cách phê duyệt "Phạm vi chỉnh sửa"; Git Worktree. Các gạch đầu dòng dưới đây về nhánh hiện có, nhánh riêng, khóa tệp và Worktree chưa phải là phê duyệt riêng cho từng chi tiết đó. Phê duyệt mô hình không phải phê duyệt nhánh cụ thể cho nhiệm vụ cụ thể nào; tại thời điểm ghi, không nhiệm vụ nào có trường "Nhánh" ở trạng thái "Đã phê duyệt" (T-001 ghi "Chưa áp dụng").

- Mỗi nhiệm vụ có trường **Nhánh**. Claude ghi nhánh đề xuất (trạng thái "Đề xuất"); chỉ khi người dùng phê duyệt ("Đã phê duyệt", kèm ngày) AI mới được sửa mã nguồn trên nhánh đó.
- Nhánh hiện có theo mô tả của người dùng: `main` (cấm mọi thao tác), `custom` (chỉ tích hợp/triển khai, không sửa trực tiếp), `feature/fix_update` (sửa lỗi, tính năng mới), `feature/giaodien` (giao diện). Nhiệm vụ độc lập hoặc phạm vi lớn: Claude đề xuất nhánh riêng, gợi ý `feature/T-xxx-ten-ngan`.
- Không tự ý tạo, chuyển nhánh hay thực hiện thao tác Git làm thay đổi trạng thái repository. Không chuyển nhánh khi AI khác đang làm việc. Nhánh hiện tại của working tree phải trùng nhánh đã phê duyệt của nhiệm vụ; nếu không, dừng và báo cáo.
- Chưa dùng Git Worktree (chỉ là đề xuất tương lai, cần người dùng đồng ý).
- Quyền sửa mã nguồn gắn đồng thời với **mã nhiệm vụ**, **nhánh đã phê duyệt**, **AI được giao** và **phạm vi chỉnh sửa cụ thể** (trường "Phạm vi chỉnh sửa"). Phê duyệt một nhánh không đồng nghĩa AI được tự do sửa toàn bộ mã nguồn trên nhánh đó; thiếu một yếu tố thì không có quyền. Phân biệt với quyền đọc, sửa tài liệu và thao tác Git: `README.md` mục 16.

## Khóa tệp (tệp đang được sửa)

Ghi vào đây trước khi sửa tệp mã nguồn, gỡ ngay khi xong. Tệp đang bị khóa thì AI khác không sửa; cần sửa thì ghi vào `DISCUSSION.md` để phối hợp.

Quy trình đầy đủ (đăng ký, cập nhật, giải phóng, khóa bị bỏ quên, xử lý xung đột): `README.md` mục 12. Tóm tắt:

- Đọc bảng trước khi sửa. Không sửa tệp/phạm vi có hàng `ACTIVE` của AI khác.
- Trước khi sửa: **thêm** một hàng mới `ACTIVE` (không ghi đè hàng của AI khác).
- Khi xong việc hoặc **khi kết thúc lượt**: đổi hàng của mình sang `RELEASED` và điền thời điểm giải phóng; ghi "Khóa tệp đã giải phóng" trong phiếu bàn giao.
- **Không giải phóng khóa của AI khác.** Khóa nghi bị bỏ quên: Claude kiểm tra, ghi đề xuất vào `DISCUSSION.md` và chờ người dùng quyết định.
- Phát hiện xung đột: dừng sửa, kiểm tra `git diff`, không ghi đè/hoàn nguyên/xóa thay đổi của AI khác, chỉ tiếp tục sau khi thống nhất phương án.
- Trạng thái khóa: `ACTIVE` (đang giữ) hoặc `RELEASED` (đã giải phóng). Hàng `RELEASED` giữ nguyên làm lịch sử, không xóa.

| AI giữ khóa | Tệp/phạm vi | Mã nhiệm vụ | Bắt đầu | Trạng thái | Giải phóng lúc |
|---|---|---|---|---|---|
| _(chưa có khóa nào; hàng này được thay bằng hàng khóa thực đầu tiên)_ | | | | | |

## Mẫu nhiệm vụ

```markdown
### T-XXX · [Tên nhiệm vụ]
- **Mô tả:**
- **AI chính:**
- **AI phối hợp:**
- **Ưu tiên:** P0 / P1 / P2 / P3
- **Quy trình:** Đầy đủ (5 giai đoạn) / Rút gọn (nêu giai đoạn bỏ qua)
- **Trạng thái:** TODO
- **Ngày tạo:** DD/MM/YYYY · **Cập nhật:** DD/MM/YYYY
- **Nhánh:** [tên nhánh] · Đề xuất (chờ người dùng phê duyệt) / Đã phê duyệt (người dùng, DD/MM/YYYY)
- **Phạm vi chỉnh sửa:** [tệp/thư mục/phần được phép sửa] · Đề xuất / Đã phê duyệt (người dùng, DD/MM/YYYY)
- **Tệp liên quan:**
- **Kết quả:**
- **Ghi chú:**
- **Nhật ký trạng thái:**
  - DD/MM/YYYY HH:MM · [AI] · TODO → IN_PROGRESS · lý do
- **Phiếu bàn giao:** (dùng mẫu trong README.md, mục 6)
```

## Tổng quan nhanh

| Mã | Tên | AI chính | Ưu tiên | Trạng thái | Cập nhật |
|---|---|---|---|---|---|
| T-001 | Thiết lập hệ thống AI_TEAM | Claude | P1 | REVIEW | 13/12/2026 |

## Danh sách nhiệm vụ

### T-001 · Thiết lập hệ thống AI_TEAM
- **Mô tả:** Tạo bộ tệp phối hợp dùng chung (README, TASKS, DISCUSSION, CODE_REVIEW, CHANGELOG) cho 4 AI: Claude, Codex, Antigravity, Grok Build.
- **AI chính:** Claude
- **AI phối hợp:** _(chưa có; giai đoạn cấu hình Codex, Antigravity, Grok Build sẽ làm sau khi người dùng xác nhận)_
- **Ưu tiên:** P1
- **Quy trình:** Rút gọn (chỉ giai đoạn 1 và chờ người dùng xác nhận)
- **Trạng thái:** REVIEW
- **Ngày tạo:** 07/12/2026 · **Cập nhật:** 13/12/2026
- **Nhánh:** Chưa áp dụng (nhiệm vụ chỉ sửa tài liệu `AI_TEAM/`); cách xử lý nhánh cho thay đổi tài liệu đang chờ người dùng quyết định ở `DISCUSSION.md` D-004.
- **Phạm vi chỉnh sửa:** Tài liệu `AI_TEAM/` (README, TASKS, DISCUSSION, CODE_REVIEW, CHANGELOG, `SUMMARIES/`); không gồm mã nguồn và `AGENTS.md`. Chỉ chỉnh sửa khi người dùng yêu cầu rõ trong từng lượt (`README.md` mục 13.7, 16.1).
- **Tệp liên quan:** `AI_TEAM/README.md`, `AI_TEAM/TASKS.md`, `AI_TEAM/DISCUSSION.md`, `AI_TEAM/CODE_REVIEW.md`, `AI_TEAM/CHANGELOG.md`, `AI_TEAM/ARCHIVE/`, `AI_TEAM/SUMMARIES/` (gồm 3 tệp)
- **Kết quả:** Đã có đủ 5 tệp (3 tệp tạo bổ sung ngày 08/12/2026, xem `DISCUSSION.md` D-002). Đã bổ sung mục Token Optimization & Cost Management vào `README.md`. Đã bổ sung các quy định quản lý (README mục 10–15) và tạo `ARCHIVE/`, `SUMMARIES/`. Không sửa `AGENTS.md`, không sửa mã nguồn dự án.
- **Ghi chú:** Chờ người dùng kiểm tra và xác nhận trước khi chuyển sang giai đoạn cấu hình các AI còn lại. Chỉ người dùng mới chuyển sang `DONE`.
- **Nhật ký trạng thái:**
  - 07/12/2026 · Claude · TODO → IN_PROGRESS → REVIEW · tạo xong các tệp, chờ người dùng duyệt (không rõ giờ)
  - 08/12/2026 · Claude · REVIEW (giữ nguyên) · kiểm tra thấy mới có `README.md`, `TASKS.md`; đã tạo bổ sung `DISCUSSION.md`, `CODE_REVIEW.md`, `CHANGELOG.md` (xem `DISCUSSION.md` D-002); chờ người dùng duyệt (không rõ giờ)
  - 08/12/2026 · Claude · REVIEW (giữ nguyên) · bổ sung mục Token Optimization vào `README.md`, ghi quyết định D-001, mở D-003; theo yêu cầu người dùng không chuyển DONE (không rõ giờ)
  - 08/12/2026 · Claude · REVIEW (giữ nguyên) · thống nhất quyền xác nhận `DONE` (chỉ người dùng), ghi quyết định D-003 (phương án A); chờ người dùng nghiệm thu (không rõ giờ)
  - 08/12/2026 · Claude · REVIEW (giữ nguyên) · bổ sung các quy định quản lý (quyền cập nhật, đính chính, khóa tệp, Git/bảo vệ `main`, kiểm thử so với review, lưu trữ và Quality-First) và tạo `ARCHIVE/`, `SUMMARIES/`; chờ người dùng nghiệm thu (không rõ giờ)
  - 08/12/2026 · Claude · REVIEW (giữ nguyên) · bổ sung quy định Task-Based Branch Assignment (README mục 13.5–13.8), trường "Nhánh" cho nhiệm vụ, cập nhật D-004 (giữ `OPEN`); chờ người dùng phê duyệt và nghiệm thu (không rõ giờ)
  - 09/12/2026 14:11 · Claude · REVIEW (giữ nguyên) · bổ sung phân biệt các loại quyền (`README.md` mục 16), quyền sửa mã nguồn gắn với nhiệm vụ/nhánh/AI/phạm vi, bảo vệ `custom`, trường "Phạm vi chỉnh sửa"; xác định các tệp `AI_TEAM/` đã thay đổi; theo yêu cầu người dùng giữ nguyên trạng thái repository, không chuyển DONE (D-004 giữ `OPEN`)
  - 09/12/2026 19:55 · Claude · REVIEW (giữ nguyên) · làm rõ append-only và quy trình archive theo phương án A (R-01) ở `README.md` mục 7, 12.3, 15.2; không chuyển DONE; D-001, D-004 giữ `OPEN`
  - 10/12/2026 13:32 · Claude · REVIEW (giữ nguyên) · làm rõ append-only so với đính chính và archive (`README.md` mục 5, 11), thống nhất việc archive hàng khóa `RELEASED` cùng lịch sử nhiệm vụ (mục 12.3, 15.2), phân biệt trường hiện hành và dữ liệu lịch sử (mục 7); không sửa D-004; không chuyển DONE; D-001, D-004 giữ `OPEN`
  - 11/12/2026 (không rõ giờ) · Claude · REVIEW (giữ nguyên, không chuyển trạng thái) · ghi nhận phê duyệt phần bảo vệ `custom` (`README.md` mục 13.6) vào `SUMMARIES/DECISIONS.md`, `SUMMARIES/PROJECT_STATE.md` và đoạn dẫn nhập `README.md` mục 13.5 (lượt 1; phạm vi ghi nhận rộng hơn xác nhận của người dùng, đã đính chính ở lượt 2 và 3); không chuyển DONE; D-001, D-004 giữ `OPEN` (ghi bổ sung ngày 11/12/2026)
  - 11/12/2026 09:03 · Claude · REVIEW (giữ nguyên, không chuyển trạng thái) · đính chính phạm vi phê duyệt theo cách bổ sung (append-only) trong `SUMMARIES/DECISIONS.md` và `SUMMARIES/PROJECT_STATE.md`: chỉ phần "Bảo vệ `custom`" của mục 13.6 đã được phê duyệt (lượt 2); không chuyển DONE; D-001, D-004 giữ `OPEN` (ghi bổ sung ngày 11/12/2026)
  - 11/12/2026 13:37 · Claude · REVIEW (giữ nguyên, không chuyển trạng thái) · đồng bộ đoạn dẫn nhập `README.md` mục 13.5 với phạm vi phê duyệt đã đính chính (lượt 3); không chuyển DONE; D-001, D-004 giữ `OPEN` (ghi bổ sung ngày 11/12/2026)
  - 11/12/2026 18:35 · Claude · REVIEW (giữ nguyên, không chuyển trạng thái) · ghi bổ sung nhật ký cho ba lượt chỉnh sửa ngày 11/12/2026 (`CHANGELOG.md`, nhật ký trên, phiếu bàn giao lượt hoàn thiện 9–12 kèm khối đính chính) và cập nhật trường "Cập nhật" của T-001 (thân nhiệm vụ và "Tổng quan nhanh") sang 11/12/2026 (lượt 4); không chuyển DONE; D-001, D-004 giữ `OPEN`
  - 12/12/2026 18:48 · Claude · REVIEW (giữ nguyên, không chuyển trạng thái) · theo yêu cầu của người dùng ngày 12/12/2026, ghi nhận phê duyệt mô hình Task-Based Branch Assignment vào `SUMMARIES/DECISIONS.md`, `DISCUSSION.md` (nhật ký D-004), `README.md` mục 13.5 (khối bổ sung), `TASKS.md` (mục "Nhánh của nhiệm vụ", ngày cập nhật) và `CHANGELOG.md`; không mở rộng sang bảng vai trò từng nhánh, điều kiện tích hợp `custom`, quy trình quản lý nhánh cho tài liệu, khóa tệp, mục 16.3 hay Git Worktree; không chuyển DONE; D-001, D-004 giữ `OPEN` (lượt 13)
  - 13/12/2026 07:48 · Claude · REVIEW (giữ nguyên, không chuyển trạng thái) · cập nhật `SUMMARIES/PROJECT_STATE.md` để phản ánh phê duyệt mô hình Task-Based Branch Assignment ngày 12/12/2026; đây là lượt cập nhật tài liệu tổng hợp trạng thái dự án, không phải nhiệm vụ mới và không có nghiệm thu nào; không chuyển DONE; D-001, D-004 giữ `OPEN` (lượt 14; ghi bổ sung ngày 13/12/2026 ở lượt 15)
  - 13/12/2026 07:51 · Claude · REVIEW (giữ nguyên, không chuyển trạng thái) · lượt cập nhật riêng theo quyền người dùng cấp ngày 13/12/2026: thêm khối đính chính mốc thời gian lượt 13 (phân biệt bắt đầu 12/12/2026 18:48 và hoàn thành khoảng 13/12/2026 07:46; đính chính câu "muộn hơn vài phút"), ghi bổ sung lượt 14 (cập nhật `PROJECT_STATE.md`, lượt cập nhật trạng thái dự án, không phải nhiệm vụ mới hay nghiệm thu) vào `TASKS.md` và `CHANGELOG.md`; đổi trường "Cập nhật" của T-001 sang 13/12/2026; không chuyển DONE; D-001, D-004 giữ `OPEN` (lượt 15; giờ là mốc bắt đầu lượt)
- **Phiếu bàn giao:**
  - **Bàn giao T-001 · Claude → Người dùng · 07/12/2026**
    - Đã làm: tạo 5 tệp trong `AI_TEAM/` (thư mục trước đó rỗng).
    - Tệp đã đọc/sửa: đọc `AGENTS.md`; tạo mới 5 tệp trong `AI_TEAM/`; không sửa tệp nào khác.
    - Kiểm thử đã chạy: chỉ kiểm tra tệp đã được ghi (không có mã để kiểm thử).
    - Vấn đề đã phát hiện: `AGENTS.md` có hai tiêu đề "Nhật ký thay đổi" liền nhau (xem `DISCUSSION.md` D-001).
    - Việc chưa xong: cấu hình Codex, Antigravity, Grok Build.
    - Cần xử lý tiếp: người dùng duyệt; quyết định cách đồng bộ `AGENTS.md` với `AI_TEAM/CHANGELOG.md` (D-001).
  - **Bàn giao T-001 · Claude → Người dùng · 08/12/2026 (không rõ giờ)**
    - Đã làm: bổ sung mục 9 "Token Optimization & Cost Management" và một câu về vai trò điều phối của Claude vào `README.md`; ghi quyết định D-001, mở D-003; thống nhất ghi chú đầu trang `CHANGELOG.md`; kiểm tra chéo cả 5 tệp.
    - Tệp đã đọc/sửa: đọc cả 5 tệp `AI_TEAM/` và tham chiếu `AGENTS.md` (không sửa); sửa `README.md`, `TASKS.md`, `DISCUSSION.md`, `CHANGELOG.md`, `CODE_REVIEW.md`.
    - Kiểm thử đã chạy: đọc lại 5 tệp, đối chiếu mã tham chiếu (T-001, D-001..D-003), trạng thái, tên AI và vai trò; không có mã để chạy kiểm thử.
    - Vấn đề đã phát hiện: D-001 (tiêu đề trùng trong `AGENTS.md`, giữ `OPEN`); D-003 (vai trò `AI_TEAM` khác mô tả trong `AGENTS.md`).
    - Việc chưa xong: cấu hình Codex, Antigravity, Grok Build; xử lý `AGENTS.md` ở giai đoạn riêng.
    - Cần xử lý tiếp: người dùng kiểm tra và xác nhận; quyết định D-003.
  - **Bàn giao T-001 · Claude → Người dùng · 08/12/2026 (không rõ giờ) · lượt điều chỉnh 3**
    - Đã làm: thống nhất quyền xác nhận `DONE` (chỉ người dùng) trong `TASKS.md` và `README.md`; ghi quyết định D-003 (phương án A) và làm rõ quan hệ `AGENTS.md` / `AI_TEAM/` trong `README.md` mục 2; giữ D-001 `OPEN`.
    - Tệp đã đọc/sửa: đọc cả 5 tệp `AI_TEAM/`; sửa `README.md`, `TASKS.md`, `DISCUSSION.md`, `CHANGELOG.md`; `CODE_REVIEW.md` không đổi; không sửa `AGENTS.md`.
    - Kiểm thử đã chạy: đọc lại 5 tệp, đối chiếu các điểm nhắc tới `DONE`, vai trò Claude, mã D-001..D-003 và trạng thái T-001; không có mã để chạy kiểm thử.
    - Vấn đề đã phát hiện: không có mâu thuẫn mới.
    - Việc chưa xong: cấu hình Codex, Antigravity, Grok Build; xử lý `AGENTS.md` (D-001) ở giai đoạn riêng.
    - Cần xử lý tiếp: người dùng nghiệm thu `AI_TEAM`; chỉ người dùng chuyển T-001 sang `DONE`.
  - **Bàn giao T-001 · Claude → Người dùng · 08/12/2026 (không rõ giờ) · lượt hoàn thiện 4**
    - Đã làm: bổ sung vào `README.md` các mục 10 (quyền cập nhật), 11 (đính chính), 12 (khóa tệp, xung đột), 13 (Git, bảo vệ `main`), 14 (kiểm thử so với review), 15 (vòng đời tài liệu, Quality-First); cập nhật bảng "Khóa tệp" và mẫu phiếu bàn giao; tạo `ARCHIVE/` (trống) và `SUMMARIES/` (3 tệp); mở D-004.
    - Tệp đã đọc/sửa: đọc `AGENTS.md` (chỉ đọc, không sửa) và `.git/HEAD` (chỉ đọc); sửa `README.md`, `TASKS.md`, `DISCUSSION.md`, `CODE_REVIEW.md`, `CHANGELOG.md`; tạo `SUMMARIES/PROJECT_STATE.md`, `SUMMARIES/DECISIONS.md`, `SUMMARIES/ARCHIVE_INDEX.md`; tạo thư mục `ARCHIVE/`, `SUMMARIES/`. Không di chuyển hay xóa dữ liệu lịch sử.
    - Tình trạng Git: nhánh hiện tại `custom` (đọc `.git/HEAD`; không phải `main`). Công cụ hiện có không chạy được `git status`/`git diff`, nên chưa xác minh tình trạng commit của các tệp đã sửa/tạo. Không commit, không đổi nhánh.
    - Khóa tệp đã giải phóng: không đăng ký khóa nào (chỉ sửa tài liệu `AI_TEAM/`, không có AI khác hoạt động); bảng "Khóa tệp" không có hàng `ACTIVE`.
    - Kiểm thử đã chạy: đọc lại toàn bộ `AI_TEAM/` và kiểm tra chéo (quyền hạn, khóa, Git, kiểm thử so với review, mã T/D/R, đường dẫn `SUMMARIES/` và `ARCHIVE/`); không có mã để chạy kiểm thử.
    - Vấn đề đã phát hiện: D-004 (chưa có chỉ định chính thức nhánh làm việc chung; quan sát được `custom`).
    - Việc chưa xong: cấu hình Codex, Antigravity, Grok Build; xử lý `AGENTS.md` (D-001); chưa đếm số dòng các tệp để đối chiếu ngưỡng ở `README.md` mục 15.4.
    - Cần xử lý tiếp: người dùng nghiệm thu `AI_TEAM` và quyết định D-004; chỉ người dùng chuyển T-001 sang `DONE`.
    - **Đính chính · Claude · 08/12/2026 (không rõ giờ)**
      - Nội dung cần sửa: phiếu bàn giao 07/12/2026 của T-001 ghi "tạo 5 tệp trong `AI_TEAM/` (thư mục trước đó rỗng)" và "tạo mới 5 tệp trong `AI_TEAM/`".
      - Thông tin chính xác: tại thời điểm kiểm tra ngày 08/12/2026, thư mục `AI_TEAM/` chỉ có 2/5 tệp (`README.md`, `TASKS.md`), nên không phải "rỗng"; ba tệp còn lại (`DISCUSSION.md`, `CODE_REVIEW.md`, `CHANGELOG.md`) được tạo bổ sung sau đó trong ngày 08/12/2026.
      - Xác minh: 08/12/2026 (không rõ giờ), liệt kê thư mục bằng công cụ Filesystem trước khi tạo ba tệp.
      - Tài liệu liên quan: `DISCUSSION.md` D-002; `CHANGELOG.md` (mục 08/12/2026 "Bổ sung ba tệp còn thiếu và chỉnh lỗi chính tả trong TASKS.md").
  - **Bàn giao T-001 · Claude → Người dùng · 08/12/2026 (không rõ giờ) · lượt hoàn thiện 5**
    - Đã làm: thêm `README.md` mục 13.5 (Task-Based Branch Assignment), 13.6 (vai trò các nhánh, điều kiện tích hợp vào `custom`), 13.7 (chuyển nhánh trong working tree chung), 13.8 (Git Worktree, chỉ đề xuất); chỉnh 13.1, 13.3, 13.4, mục 6 (bước 2), mục 10 và 15.6; thêm trường "Nhánh" vào mẫu nhiệm vụ và T-001 cùng mục "Nhánh của nhiệm vụ" trong `TASKS.md`; cập nhật D-004 (giữ `OPEN`), `SUMMARIES/PROJECT_STATE.md`, `SUMMARIES/DECISIONS.md`.
    - Tệp đã đọc/sửa: đọc `.git/HEAD` và danh sách `.git/refs/heads` (chỉ đọc); sửa `README.md`, `TASKS.md`, `DISCUSSION.md`, `CHANGELOG.md`, `SUMMARIES/PROJECT_STATE.md`, `SUMMARIES/DECISIONS.md`; `CODE_REVIEW.md` và `SUMMARIES/ARCHIVE_INDEX.md` không đổi; không sửa `AGENTS.md`.
    - Tình trạng Git: nhánh hiện tại `custom` (đọc `.git/HEAD`). Theo mô tả của người dùng, `custom` là nhánh tích hợp nên không AI nào được sửa mã nguồn trên working tree hiện tại; tài liệu `AI_TEAM/` chỉ được chỉnh sửa vì người dùng yêu cầu rõ trong lượt này. Các nhánh cục bộ thấy trong `.git/refs/heads`: `main`, `custom`, `feature/fix_update`, `feature/giaodien`, `feature/sualoi`. Công cụ hiện có không chạy được `git status`/`git diff` nên tình trạng commit của các tệp đã sửa chưa được xác minh. Không commit, không đổi nhánh.
    - Khóa tệp đã giải phóng: không đăng ký khóa nào (chỉ sửa tài liệu `AI_TEAM/`, không có AI khác hoạt động); bảng "Khóa tệp" không có hàng `ACTIVE`.
    - Kiểm thử đã chạy: đọc lại các tài liệu đã thay đổi và kiểm tra chéo (nhánh, quyền hạn, khóa tệp, Git, Quality-First, tham chiếu mục `13.x`); không có mã để chạy kiểm thử.
    - Vấn đề đã phát hiện: D-004 mở rộng (chiến lược nhánh chờ phê duyệt; thay đổi tài liệu `AI_TEAM/` hiện nằm trên working tree đang ở `custom`); có nhánh `feature/sualoi` không nằm trong mô tả của người dùng.
    - Việc chưa xong: người dùng phê duyệt D-004; cấu hình Codex, Antigravity, Grok Build; xử lý `AGENTS.md` (D-001) ở giai đoạn riêng.
    - Cần xử lý tiếp: người dùng quyết định D-004 và nghiệm thu `AI_TEAM`; chỉ người dùng chuyển T-001 sang `DONE`.
  - **Bàn giao T-001 · Claude → Người dùng · 09/12/2026 14:11 · lượt hoàn thiện 6**
    - Đã làm: thêm `README.md` mục 16 (phân biệt 4 loại quyền: đọc repository, sửa tài liệu `AI_TEAM/`, sửa mã nguồn, thao tác Git làm thay đổi repository); quy định quyền sửa mã nguồn gắn đồng thời với mã nhiệm vụ, nhánh đã phê duyệt, AI được giao và phạm vi chỉnh sửa cụ thể; thêm mục "Bảo vệ `custom`" ở 13.6; chỉnh 12.3, 13.2, 13.5, 13.7, mục 6 (bước 5), mục 10; thêm trường "Phạm vi chỉnh sửa" vào mẫu nhiệm vụ và T-001; cập nhật D-004 (giữ `OPEN`), `PROJECT_STATE.md`, `DECISIONS.md`.
    - Tệp đã đọc/sửa: đọc (chỉ đọc) `.git/HEAD`, `.git/logs/HEAD` và siêu dữ liệu các tệp `AI_TEAM/`; sửa `README.md`, `TASKS.md`, `DISCUSSION.md`, `CHANGELOG.md`, `SUMMARIES/PROJECT_STATE.md`, `SUMMARIES/DECISIONS.md`; `CODE_REVIEW.md` và `SUMMARIES/ARCHIVE_INDEX.md` không đổi; không sửa `AGENTS.md`. Danh sách tệp `AI_TEAM/` đã thay đổi kèm thời điểm tạo/sửa: xem `DISCUSSION.md` D-004, mục "Quan sát".
    - Tình trạng Git: nhánh hiện tại `custom` (`.git/HEAD`, 09/12/2026). Mục cuối của reflog HEAD là `pull: Fast-forward` lúc 07/12/2026 19:21 (+0700); không có commit, checkout hay pull nào sau đó. Mọi tệp `AI_TEAM/` được tạo từ 07/12/2026 21:59 trở đi, sau mục reflog cuối, nên nhiều khả năng chưa nằm trong commit nào (suy luận từ reflog; chưa xác minh bằng `git status`, và chưa biết tệp đã được `git add` hay chưa). Công cụ hiện có không chạy được `git status`/`git diff`. Không commit, không đổi nhánh, không hoàn nguyên hay di chuyển tệp.
    - Khóa tệp đã giải phóng: không đăng ký khóa nào (chỉ sửa tài liệu `AI_TEAM/`, không có AI khác hoạt động); bảng "Khóa tệp" không có hàng `ACTIVE`.
    - Kiểm thử đã chạy: đọc lại các tài liệu đã thay đổi và kiểm tra chéo (quyền hạn, khóa tệp, bảo vệ `main`/`custom`, chiến lược nhánh, phân biệt 4 loại quyền, mã tham chiếu mục `13.x`/`16.x`); không có mã để chạy kiểm thử.
    - Vấn đề đã phát hiện: `AGENTS.md` có thời điểm sửa 07/12/2026 19:54, sau mục reflog cuối, nên có thể có thay đổi chưa commit (tôi không sửa tệp này; chưa xác minh bằng Git); D-004 còn các câu hỏi chờ người dùng.
    - Việc chưa xong: người dùng kiểm tra trạng thái Git và quyết định phương án xử lý; phê duyệt D-004; cấu hình Codex, Antigravity, Grok Build; xử lý `AGENTS.md` (D-001) ở giai đoạn riêng.
    - Cần xử lý tiếp: người dùng quyết định D-004 và nghiệm thu `AI_TEAM`; chỉ người dùng chuyển T-001 sang `DONE`.
    - **Đính chính · Claude · 09/12/2026 14:11**
      - Nội dung cần sửa: phiếu bàn giao lượt 5 (mục "Tình trạng Git" và "Vấn đề đã phát hiện") và mục `CHANGELOG.md` "Bổ sung chiến lược phân công nhánh theo nhiệm vụ" (phần "Kết quả sau thay đổi") có nhắc tới một nhánh cục bộ nằm ngoài danh sách nhánh của chiến lược.
      - Thông tin chính xác: theo xác nhận của người dùng, nhánh đó không còn được sử dụng và nằm ngoài chiến lược quản lý Git và quy trình phân công nhiệm vụ; AI bỏ qua nhánh đó (không kiểm tra, không xác định vai trò, không dùng, không xóa). Nội dung về nhánh này đã được bỏ khỏi các tài liệu tổng hợp và D-004; các mục lịch sử cũ ở trên giữ nguyên theo nguyên tắc append-only.
      - Xác minh: yêu cầu của người dùng, lượt làm việc ngày 09/12/2026.
      - Tài liệu liên quan: `DISCUSSION.md` D-004; `SUMMARIES/PROJECT_STATE.md`; `CHANGELOG.md` (mục 09/12/2026).
  - **Bàn giao T-001 · Claude → Người dùng · 09/12/2026 19:55 · lượt hoàn thiện 7**
    - Đã làm: giải quyết R-01 theo phương án A bằng cách chỉnh đúng ba vị trí trong `README.md`: mục 7 (nguyên tắc append-only, ba ngoại lệ có kiểm soát, nhật ký bắt buộc), mục 12.3 (ngoại lệ đối với hàng khóa của chính AI giữ khóa), mục 15.2 (quy trình archive 5 bước, dừng nếu xác minh thất bại, không archive chỉ vì tài liệu dài hoặc vượt ngưỡng).
    - Tệp đã đọc/sửa: đọc `.git/HEAD`, `.git/logs/HEAD` (chỉ đọc) và toàn bộ `README.md`; sửa `README.md` (ba vị trí trên), `CHANGELOG.md` (thêm mục ngày 09/12 19:55), `TASKS.md` (dòng nhật ký và phiếu này). Không sửa `AGENTS.md`, mã nguồn, `DISCUSSION.md` (D-001, D-004 giữ nguyên trạng thái), `CODE_REVIEW.md`, `SUMMARIES/`.
    - Tình trạng Git: nhánh hiện tại `custom` (`.git/HEAD`); reflog HEAD vẫn kết thúc bằng `pull: Fast-forward` lúc 07/12/2026 19:21, không có hoạt động Git mới. Các tệp `AI_TEAM/` nhiều khả năng chưa commit (suy luận từ reflog; chưa xác minh bằng `git status`). Công cụ hiện có không chạy được `git status`/`git diff`. Không commit, không đổi nhánh, không hoàn nguyên hay di chuyển tệp.
    - Khóa tệp đã giải phóng: không đăng ký khóa nào (chỉ sửa tài liệu `AI_TEAM/`, không có AI khác hoạt động); bảng "Khóa tệp" không có hàng `ACTIVE`.
    - Kiểm thử đã chạy: đọc lại toàn bộ `README.md`, kiểm tra chéo mục 7, 12 và 15, đối chiếu với mục 11 (đính chính lịch sử), mục 5 (quy tắc 10, 11), mục 10, mục 16; không có mã để chạy kiểm thử. Mục 7, 12.3, 15.2 nhất quán với nhau; quy trình đính chính ở mục 11 không bị ảnh hưởng.
    - Vấn đề đã phát hiện (ngoài phạm vi ba vị trí được giao, chưa sửa): (1) mục 5 quy tắc 11 và mục 11 (bullet đầu) nêu append-only ở dạng tuyệt đối, chưa dẫn tới các ngoại lệ ở mục 7; (2) mục 12.3 bước 4 cho phép lưu trữ hàng khóa `RELEASED` theo mục 15 nhưng bảng ở 15.2 chưa có loại này; (3) mục 7 chưa nói rõ các trường hiện hành của nhiệm vụ (Kết quả, Ghi chú, Nhánh, Phạm vi chỉnh sửa, Cập nhật, Tổng quan nhanh) có thuộc "nội dung lịch sử" hay không; (4) một số phần thân của D-004 từng được sửa tại chỗ (đánh dấu phương án cũ, bỏ nội dung theo yêu cầu người dùng ngày 09/12) trước khi quy tắc ở mục 7 được làm rõ.
    - Việc chưa xong: người dùng quyết định các vấn đề trên; kiểm tra Git và phê duyệt D-004; cấu hình Codex, Antigravity, Grok Build; xử lý `AGENTS.md` (D-001) ở giai đoạn riêng. Chưa thực hiện lần archive nào.
    - Cần xử lý tiếp: người dùng nghiệm thu `AI_TEAM`; chỉ người dùng chuyển T-001 sang `DONE`.
  - **Bàn giao T-001 · Claude → Người dùng · 10/12/2026 13:32 · lượt hoàn thiện 8**
    - Đã làm: theo chỉ đạo của người dùng, làm rõ ba vấn đề trong `README.md`: (1) quy tắc append-only ở mục 5 (quy tắc 11) và mục 11 (phân biệt đính chính với archive, mục 11 không có ngoại lệ nào); (2) việc archive hàng khóa `RELEASED` ở mục 12.3 và 15.2 (giữ trong `TASKS.md` cùng lịch sử nhiệm vụ, không archive riêng từng hàng, khi archive nhiệm vụ thì lưu nguyên văn cả lịch sử khóa); (3) phân biệt trường hiện hành và dữ liệu lịch sử ở mục 7 (kèm một ý tương ứng trong mục "Quyền cập nhật nhiệm vụ" của `TASKS.md`; hai trường Nhánh và Phạm vi chỉnh sửa không được tự ý đổi theo hướng mở rộng quyền hạn). Đã lập báo cáo đối chiếu các thay đổi trong thân D-004 gửi người dùng; D-004 chưa bị chỉnh sửa.
    - Tệp đã đọc/sửa: đọc `DISCUSSION.md` (để đối chiếu D-004, không sửa), `.git/HEAD`, `.git/logs/HEAD` và siêu dữ liệu tệp (chỉ đọc); sửa `README.md` (mục 5, 7, 11, 12.3, 15.2), `TASKS.md` (mục "Quyền cập nhật nhiệm vụ", ngày cập nhật, dòng nhật ký, phiếu này), `CHANGELOG.md`. Không sửa `DISCUSSION.md`, `AGENTS.md`, mã nguồn, `CODE_REVIEW.md`, `SUMMARIES/`.
    - Tình trạng Git: nhánh hiện tại `custom` (`.git/HEAD`, 10/12/2026); reflog HEAD vẫn kết thúc bằng `pull: Fast-forward` lúc 07/12/2026 19:21, không có hoạt động Git mới. Các tệp `AI_TEAM/` nhiều khả năng chưa commit (suy luận từ reflog; chưa xác minh bằng `git status`). Công cụ hiện có không chạy được `git status`/`git diff`. Không commit, không đổi nhánh, không hoàn nguyên hay di chuyển tệp.
    - Khóa tệp đã giải phóng: không đăng ký khóa nào (chỉ sửa tài liệu `AI_TEAM/`, không có AI khác hoạt động); bảng "Khóa tệp" không có hàng `ACTIVE`.
    - Kiểm thử đã chạy: đọc lại các vị trí đã sửa và đối chiếu với mục 5, 7, 10, 11, 12, 13.5, 15, 16; không có mã để chạy kiểm thử. Không phát hiện mâu thuẫn mới giữa các mục này.
    - Vấn đề đã phát hiện: `SUMMARIES/DECISIONS.md` chưa ghi các quyết định của người dùng ngày 09/12 và 10/12 về R-01 và ba điểm trên (ngoài phạm vi lượt này, chưa sửa); căn cứ cho các chỉnh sửa thân D-004 ngày 09/12 đang chờ người dùng xác nhận (xem báo cáo đối chiếu).
    - Việc chưa xong: người dùng quyết định về D-004 sau báo cáo đối chiếu; kiểm tra Git và phê duyệt D-004; cấu hình Codex, Antigravity, Grok Build; xử lý `AGENTS.md` (D-001) ở giai đoạn riêng. Chưa thực hiện lần archive nào.
    - Cần xử lý tiếp: người dùng nghiệm thu `AI_TEAM`; chỉ người dùng chuyển T-001 sang `DONE`.
  - **Bàn giao T-001 · Claude → Người dùng · 11/12/2026 (không rõ giờ) · lượt hoàn thiện 9 (ghi bổ sung)**
    - Đã làm: theo yêu cầu của người dùng, ghi nhận quyết định "người dùng đã đọc và trực tiếp phê duyệt README mục 13.6 – Bảo vệ nhánh `custom`" vào `SUMMARIES/DECISIONS.md` và `SUMMARIES/PROJECT_STATE.md`, và chỉnh đoạn dẫn nhập `README.md` mục 13.5. Claude diễn giải phê duyệt này rộng hơn thực tế (gồm cả vai trò các nhánh và điều kiện tích hợp vào `custom`); xem lượt 10 và 11. Chi tiết và nguyên văn nội dung cũ đã bị thay: `CHANGELOG.md`, mục 11/12/2026 (không rõ giờ).
    - Tệp đã đọc/sửa: đọc `README.md`, `SUMMARIES/DECISIONS.md`, `SUMMARIES/PROJECT_STATE.md`, `.git/HEAD`, `.git/logs/HEAD` và siêu dữ liệu tệp (chỉ đọc); sửa `README.md` (chỉ đoạn dẫn nhập mục 13.5), `SUMMARIES/DECISIONS.md`, `SUMMARIES/PROJECT_STATE.md`. Không sửa `TASKS.md`, `CHANGELOG.md` (ngoài phạm vi được cấp phép lúc đó), `DISCUSSION.md`, `AGENTS.md`, mã nguồn.
    - Tình trạng Git: nhánh hiện tại `custom` (`.git/HEAD`, 11/12/2026); mục cuối reflog HEAD vẫn là `pull: Fast-forward` lúc 07/12/2026 19:21, không có hoạt động Git mới. Chưa xác minh `git status`/`git diff` (công cụ hiện có không chạy lệnh Git), nên chưa biết tệp nào đã stage hoặc commit. Không stage, không commit, không đổi nhánh, không hoàn nguyên hay di chuyển tệp.
    - Khóa tệp đã giải phóng: không đăng ký khóa nào (chỉ sửa tài liệu `AI_TEAM/`, không có AI khác hoạt động); bảng "Khóa tệp" không có hàng `ACTIVE`.
    - Kiểm thử đã chạy: đối chiếu nội dung sau sửa bằng diff do lệnh sửa trả về; kiểm tra siêu dữ liệu sau sửa (`README.md` 08:49:45; `TASKS.md` 10/12 13:32:37 không đổi); không có mã để chạy kiểm thử.
    - Vấn đề đã phát hiện (ghi bổ sung): phạm vi ghi nhận ở lượt này rộng hơn xác nhận thực tế của người dùng (chỉ phần "Bảo vệ `custom`"); người dùng chỉ ra và xử lý ở lượt 10 và 11. Khi kết thúc lượt, mục "Nhánh của nhiệm vụ" trong `TASKS.md` và thân D-004 vẫn xếp `custom` trong chiến lược chờ phê duyệt, chưa sửa (ngoài phạm vi).
    - Việc chưa xong: ghi nhận lượt này vào `CHANGELOG.md` và `TASKS.md` (cần người dùng cấp phép); người dùng quyết định D-004 (phê duyệt chiến lược phân nhánh, nhánh cho thay đổi tài liệu `AI_TEAM/`, quyền commit, cách phê duyệt trường "Phạm vi chỉnh sửa"); phê duyệt riêng các phần còn lại của mục 13.6 (bảng vai trò các nhánh, điều kiện tích hợp vào `custom`) và mục 13.5, 13.7, 13.8; ghi quyết định R-01 và các điểm ngày 10/12/2026 vào `SUMMARIES/DECISIONS.md`, cập nhật `SUMMARIES/PROJECT_STATE.md` tương ứng; cấu hình Codex, Antigravity, Grok Build; xử lý `AGENTS.md` (D-001) ở giai đoạn riêng. Chưa thực hiện lần archive nào.
    - Cần xử lý tiếp: người dùng nghiệm thu `AI_TEAM`; chỉ người dùng chuyển T-001 sang `DONE`.
  - **Bàn giao T-001 · Claude → Người dùng · 11/12/2026 09:03 · lượt hoàn thiện 10 (ghi bổ sung)**
    - Đã làm: theo yêu cầu của người dùng, đính chính phạm vi phê duyệt theo cách bổ sung (append-only) trong `SUMMARIES/DECISIONS.md` và `SUMMARIES/PROJECT_STATE.md`: người dùng chỉ phê duyệt phần "Bảo vệ `custom`" của mục 13.6; bảng vai trò các nhánh và phần "Điều kiện tích hợp vào `custom`" giữ trạng thái chờ theo D-004; không phải phê duyệt mục 13.5, 13.7, 13.8 hay D-004. Các dòng của lượt 9 giữ nguyên làm lịch sử. Chi tiết: `CHANGELOG.md`, mục 11/12/2026 09:03.
    - Tệp đã đọc/sửa: đọc `SUMMARIES/DECISIONS.md`, `SUMMARIES/PROJECT_STATE.md` (trước khi sửa), `.git/HEAD`, `.git/logs/HEAD` và siêu dữ liệu `README.md`, `TASKS.md`, `CHANGELOG.md`, `DISCUSSION.md` (chỉ đọc); sửa `SUMMARIES/DECISIONS.md`, `SUMMARIES/PROJECT_STATE.md`. Không sửa `README.md`, `TASKS.md`, `CHANGELOG.md`, `DISCUSSION.md`, `AGENTS.md`, mã nguồn.
    - Tình trạng Git: nhánh hiện tại `custom` (`.git/HEAD`, 11/12/2026); mục cuối reflog HEAD vẫn là `pull: Fast-forward` lúc 07/12/2026 19:21, không có hoạt động Git mới. Chưa xác minh `git status`/`git diff` (công cụ hiện có không chạy lệnh Git). Không stage, không commit, không đổi nhánh, không hoàn nguyên hay di chuyển tệp.
    - Khóa tệp đã giải phóng: không đăng ký khóa nào (chỉ sửa tài liệu `AI_TEAM/`, không có AI khác hoạt động); bảng "Khóa tệp" không có hàng `ACTIVE`.
    - Kiểm thử đã chạy: đọc lại hai tệp trước khi sửa và đối chiếu bằng diff do lệnh sửa trả về; siêu dữ liệu sau sửa: `DECISIONS.md` 09:03:43, `PROJECT_STATE.md` 09:03:59 (là cơ sở của giờ ghi ở phiếu này); `README.md` 08:49:45, `TASKS.md` 10/12 13:32:37, `CHANGELOG.md` 10/12 13:32:46, `DISCUSSION.md` 09/12 14:12:54 không đổi; không có mã để chạy kiểm thử.
    - Vấn đề đã phát hiện: đoạn dẫn nhập `README.md` mục 13.5 (do lượt 9 viết) vẫn ghi phạm vi rộng hơn xác nhận; chưa sửa vì ngoài phạm vi được cấp phép lúc đó (xử lý ở lượt 11). `TASKS.md` mục "Nhánh của nhiệm vụ" và thân D-004 chưa phản ánh phần bảo vệ `custom` đã phê duyệt (chưa sửa).
    - Việc chưa xong: ghi nhận lượt 9 và 10 vào `CHANGELOG.md` và `TASKS.md` (cần người dùng cấp phép); các việc chờ người dùng như ở phiếu lượt 9 (D-004; phê duyệt riêng các phần còn lại của mục 13.6 và mục 13.5, 13.7, 13.8; ghi quyết định R-01 và các điểm ngày 10/12/2026; cấu hình Codex, Antigravity, Grok Build; xử lý `AGENTS.md` (D-001)).
    - Cần xử lý tiếp: người dùng nghiệm thu `AI_TEAM`; chỉ người dùng chuyển T-001 sang `DONE`.
  - **Bàn giao T-001 · Claude → Người dùng · 11/12/2026 13:37 · lượt hoàn thiện 11 (ghi bổ sung)**
    - Đã làm: theo yêu cầu của người dùng, chỉnh đoạn dẫn nhập ngay dưới tiêu đề `README.md` mục 13.5 để đồng bộ với phạm vi phê duyệt đã đính chính: chỉ phần "Bảo vệ `custom`" của mục 13.6 đã được phê duyệt; bảng vai trò các nhánh, điều kiện tích hợp vào `custom` và mục 13.5, 13.7, 13.8 vẫn chờ theo D-004; các hạn chế ở 13.3, 13.4 và quy định bảo vệ `custom` ở 13.6 tiếp tục áp dụng. Claude thêm một vế (các tham chiếu trong phần bảo vệ tới điều kiện tích hợp hoặc mục 13.7 không kéo theo phê duyệt các nội dung đó) nằm ngoài năm ý người dùng nêu. Chi tiết và nguyên văn đoạn mới: `CHANGELOG.md`, mục 11/12/2026 13:37.
    - Tệp đã đọc/sửa: đọc `README.md` (đoạn dẫn nhập hiện tại trước khi sửa), `.git/HEAD`, `.git/logs/HEAD` và siêu dữ liệu `SUMMARIES/DECISIONS.md`, `SUMMARIES/PROJECT_STATE.md`, `TASKS.md`, `CHANGELOG.md`, `DISCUSSION.md` (chỉ đọc); sửa `README.md` (chỉ đoạn dẫn nhập mục 13.5). Không sửa nội dung bên trong mục 13.6, các mục 13.7, 13.8, `SUMMARIES/`, `TASKS.md`, `CHANGELOG.md`, `DISCUSSION.md`, `AGENTS.md`, mã nguồn.
    - Tình trạng Git: nhánh hiện tại `custom` (`.git/HEAD`, 11/12/2026); mục cuối reflog HEAD vẫn là `pull: Fast-forward` lúc 07/12/2026 19:21, không có hoạt động Git mới. Chưa xác minh `git status`/`git diff` (công cụ hiện có không chạy lệnh Git). Không stage, không commit, không đổi nhánh, không hoàn nguyên hay di chuyển tệp.
    - Khóa tệp đã giải phóng: không đăng ký khóa nào (chỉ sửa tài liệu `AI_TEAM/`, không có AI khác hoạt động); bảng "Khóa tệp" không có hàng `ACTIVE`.
    - Kiểm thử đã chạy: diff của lệnh sửa chỉ có một đoạn thay đổi; `README.md` 13:37:22 (là cơ sở của giờ ghi ở phiếu này); `DECISIONS.md` 09:03:43, `PROJECT_STATE.md` 09:03:59, `TASKS.md` 10/12 13:32:37, `CHANGELOG.md` 10/12 13:32:46, `DISCUSSION.md` 09/12 14:12:54 không đổi; không có mã để chạy kiểm thử.
    - Vấn đề đã phát hiện: `TASKS.md` mục "Nhánh của nhiệm vụ" và thân D-004 vẫn xếp `custom` trong chiến lược chờ phê duyệt, chưa phản ánh phần bảo vệ `custom` đã phê duyệt (chưa sửa, ngoài phạm vi). Ba lượt chỉnh sửa ngày 11/12/2026 chưa có bản ghi trong `CHANGELOG.md` và `TASKS.md` vì ngoài phạm vi được cấp phép.
    - Việc chưa xong: ghi nhận ba lượt ngày 11/12/2026 vào `CHANGELOG.md` và `TASKS.md` (cần người dùng cấp phép); các việc chờ người dùng như ở phiếu lượt 9.
    - Cần xử lý tiếp: người dùng nghiệm thu `AI_TEAM`; chỉ người dùng chuyển T-001 sang `DONE`.
  - **Bàn giao T-001 · Claude → Người dùng · 11/12/2026 18:35 · lượt hoàn thiện 12**
    - Đã làm: theo yêu cầu và quyền người dùng cấp ngày 11/12/2026 (chỉ cho `CHANGELOG.md` và `TASKS.md`), ghi bổ sung hồ sơ cho ba lượt chỉnh sửa trước đó trong ngày và cho chính lượt này: (1) `CHANGELOG.md`: thêm bốn mục ngày 11/12/2026 ở cuối tệp (lượt 1 không rõ giờ, lượt 2 lúc 09:03, lượt 3 lúc 13:37, lượt 4 lúc 18:35), nêu nguyên văn các đoạn nội dung cũ đã bị ghi đè kèm nguồn; (2) `TASKS.md`: đổi trường "Cập nhật" của T-001 (thân nhiệm vụ và "Tổng quan nhanh") từ 10/12/2026 sang 11/12/2026; thêm bốn dòng nhật ký trạng thái ("REVIEW (giữ nguyên, không chuyển trạng thái)"); thêm các phiếu bàn giao lượt hoàn thiện 9–12 và khối đính chính ở cuối phiếu này. Trạng thái T-001, D-001, D-004 không đổi.
    - Tệp đã đọc/sửa: đọc `README.md` (toàn bộ, để đối chiếu đoạn dẫn nhập mục 13.5 và các mục 6, 7, 11), `CHANGELOG.md`, `TASKS.md`, `SUMMARIES/DECISIONS.md`, `SUMMARIES/PROJECT_STATE.md`, `.git/HEAD`, `.git/logs/HEAD` và siêu dữ liệu `README.md`, `SUMMARIES/DECISIONS.md`, `SUMMARIES/PROJECT_STATE.md`, `DISCUSSION.md` (chỉ đọc); sửa `CHANGELOG.md`, `TASKS.md`. Không sửa `README.md`, `SUMMARIES/DECISIONS.md`, `SUMMARIES/PROJECT_STATE.md`, `DISCUSSION.md`, thân D-004, `AGENTS.md`, mã nguồn; không archive.
    - Tình trạng Git: nhánh hiện tại `custom` (`.git/HEAD`, 11/12/2026 18:35); mục cuối reflog HEAD vẫn là `pull: Fast-forward` lúc 07/12/2026 19:21, không có hoạt động Git mới. Chưa xác minh `git status`/`git diff` (công cụ hiện có không chạy lệnh Git), nên chưa biết tệp nào đã stage hoặc commit và chưa thể khẳng định không có thay đổi ngoài dự kiến bằng Git. Không stage, không commit, không đổi nhánh, không hoàn nguyên hay di chuyển tệp.
    - Khóa tệp đã giải phóng: không đăng ký khóa nào (chỉ sửa tài liệu `AI_TEAM/`, không có AI khác hoạt động); bảng "Khóa tệp" không có hàng `ACTIVE`.
    - Kiểm thử đã chạy: đối chiếu đoạn dẫn nhập mục 13.5 trong `README.md` hiện tại với đoạn trích ở `CHANGELOG.md` (khớp); đọc lại phần cuối `CHANGELOG.md` sau khi thêm ba mục đầu (đúng thứ tự, đúng ranh giới mục) và phần cuối `TASKS.md` sau khi thêm phiếu 9–11; đối chiếu diff của lệnh sửa `TASKS.md`; siêu dữ liệu sau sửa: `README.md` 13:37:22, `SUMMARIES/DECISIONS.md` 09:03:43, `SUMMARIES/PROJECT_STATE.md` 09:03:59, `DISCUSSION.md` 09/12 14:12:54, không đổi. Không có mã để chạy kiểm thử. Việc đọc lại toàn bộ hai tệp sau khi ghi xong được thực hiện và báo cáo riêng cho người dùng trong phản hồi của lượt này.
    - Vấn đề đã phát hiện: (1) `TASKS.md` mục "Nhánh của nhiệm vụ" và thân D-004 vẫn xếp `custom` trong chiến lược chờ phê duyệt, chưa phản ánh phần bảo vệ `custom` đã phê duyệt (chưa sửa, ngoài phạm vi). (2) Trường "Kết quả" của T-001 ghi "README mục 10–15" trong khi `README.md` hiện có thêm mục 16 (chưa sửa, ngoài phạm vi). (3) Dòng quyết định ngày 11/12/2026 trong `SUMMARIES/DECISIONS.md` ghi nguồn xác nhận "chỉ có trong trao đổi, chưa ghi ở `../DISCUSSION.md` hay `../TASKS.md`": đúng tại thời điểm ghi, được giữ nguyên làm lịch sử theo chỉ đạo của người dùng. (4) Văn bản nguyên văn của các đoạn đã bị ghi đè ở lượt 9 được lấy từ tham số lệnh sửa trong bản ghi phiên làm việc; không có Git diff hay bản sao lưu độc lập để đối chiếu.
    - Việc chưa xong: người dùng quyết định D-004 (phê duyệt chiến lược phân nhánh, nhánh cho thay đổi tài liệu `AI_TEAM/`, quyền commit, cách phê duyệt trường "Phạm vi chỉnh sửa"); phê duyệt riêng các phần còn lại của mục 13.6 (bảng vai trò các nhánh, điều kiện tích hợp vào `custom`) và mục 13.5, 13.7, 13.8; ghi quyết định R-01 và các điểm ngày 10/12/2026 vào `SUMMARIES/DECISIONS.md`, cập nhật `SUMMARIES/PROJECT_STATE.md` tương ứng; xác nhận của người dùng về căn cứ các chỉnh sửa thân D-004 ngày 09/12/2026 và (theo phiếu bàn giao đầu phiên làm việc) hai điểm Claude bổ sung ngày 10/12/2026 (ý "Đính chính khác archive" ở `README.md` mục 11; chữ "Cập nhật" trong danh sách trường hiện hành ở mục 7); chưa giải thích được mốc sửa 09/12/2026 19:04–19:05 quan sát ở lượt rà soát ngày 11/12/2026 của hai tệp `SUMMARIES/` (khác dòng "Cập nhật lần cuối" 09/12/2026 14:11 lúc đó); cấu hình Codex, Antigravity, Grok Build; xử lý `AGENTS.md` (D-001) ở giai đoạn riêng. Chưa thực hiện lần archive nào.
    - Cần xử lý tiếp: người dùng kiểm tra hồ sơ ngày 11/12/2026 và nghiệm thu `AI_TEAM`; chỉ người dùng chuyển T-001 sang `DONE`.
    - **Đính chính · Claude · 11/12/2026 18:35**
      - Nội dung cần sửa: (1) `SUMMARIES/DECISIONS.md`, `SUMMARIES/PROJECT_STATE.md` và `README.md` mục 13.5 (đoạn dẫn nhập) do lượt chỉnh sửa 1 ngày 11/12/2026 viết, nêu người dùng đã phê duyệt toàn bộ mục 13.6 (vai trò các nhánh, điều kiện tích hợp vào `custom` và bảo vệ `custom`). (2) Nhật ký trạng thái và phiếu bàn giao của T-001 cùng `CHANGELOG.md` không có bản ghi nào cho ba lượt chỉnh sửa ngày 11/12/2026 cho tới lượt hoàn thiện 12; trường "Cập nhật" của T-001 vẫn ghi 10/12/2026 trong thời gian đó.
      - Thông tin chính xác: (1) người dùng chỉ đọc và trực tiếp phê duyệt quy định bảo vệ nhánh `custom` (phần "Bảo vệ `custom`") tại `README.md` mục 13.6. Bảng vai trò các nhánh và phần "Điều kiện tích hợp vào `custom`" vẫn chờ phê duyệt theo D-004; mục 13.5, 13.7, 13.8 và chiến lược phân nhánh tại D-004 vẫn chờ; phần đính chính đã có trong `SUMMARIES/DECISIONS.md`, `SUMMARIES/PROJECT_STATE.md` (lượt 2) và `README.md` mục 13.5 (lượt 3). (2) ba lượt diễn ra theo thứ tự: lượt 1 (không rõ giờ; `README.md` sửa lúc 08:49:45), lượt 2 (09:03) và lượt 3 (13:37); mốc 09:03 và 13:37 lấy từ siêu dữ liệu tệp, không phải giờ được ghi lại tại thời điểm làm việc; các phiếu lượt hoàn thiện 9–11 và ba mục `CHANGELOG.md` tương ứng là bản ghi bổ sung, viết ở lượt 12 ngày 11/12/2026 18:35. Dòng quyết định ngày 11/12/2026 trong `SUMMARIES/DECISIONS.md` (nguồn xác nhận chỉ có trong trao đổi) và các dòng lượt 1 được giữ nguyên làm lịch sử.
      - Xác minh: 11/12/2026 18:35; đọc nội dung hiện tại của `README.md` (đoạn dẫn nhập mục 13.5), `SUMMARIES/DECISIONS.md`, `SUMMARIES/PROJECT_STATE.md`, `CHANGELOG.md`, `TASKS.md`; đối chiếu siêu dữ liệu tệp; theo yêu cầu và xác nhận trực tiếp của người dùng ngày 11/12/2026 (chỉ có trong trao đổi); chưa kiểm tra bằng Git.
      - Tài liệu liên quan: `SUMMARIES/DECISIONS.md` (dòng đính chính 11/12/2026); `SUMMARIES/PROJECT_STATE.md` (mục Git); `README.md` mục 13.5, 13.6; `CHANGELOG.md` (các mục ngày 11/12/2026); `DISCUSSION.md` D-004 (`OPEN`, không sửa).
    - **Đính chính · Claude · 11/12/2026 (không rõ giờ)**
      - Nội dung cần sửa: phiếu lượt hoàn thiện 12, trường "Tệp đã đọc/sửa", ghi `SUMMARIES/DECISIONS.md` và `SUMMARIES/PROJECT_STATE.md` là tệp đã được đọc (đọc nội dung).
      - Thông tin chính xác: trong lượt hoàn thiện 12, hai tệp này chỉ được kiểm tra siêu dữ liệu (mtime); nội dung của chúng không được đọc trong lượt đó. Nội dung hai tệp được đọc ở lượt rà soát ngay trước lượt 12 (cùng ngày 11/12/2026). Các nội dung khác của phiếu 12 không bị ảnh hưởng bởi đính chính này; phiếu 12 được giữ nguyên.
      - Xác minh: 11/12/2026 (không rõ giờ); đối chiếu với các thao tác đã thực hiện trong lượt 12 (chỉ đọc siêu dữ liệu của hai tệp) và với xác nhận của Claude trong báo cáo cuối lượt 12. Siêu dữ liệu kiểm tra lại sau lần ghi cuối của lượt 12: `SUMMARIES/DECISIONS.md` 11/12/2026 09:03:43, `SUMMARIES/PROJECT_STATE.md` 11/12/2026 09:03:59, `DISCUSSION.md` 09/12/2026 14:12:54, phù hợp với các mốc đã ghi ở phiếu 12 và `CHANGELOG.md`, không thay đổi. Đính chính theo yêu cầu của người dùng ngày 11/12/2026.
      - Tài liệu liên quan: phiếu lượt hoàn thiện 12 trong `TASKS.md` (trường "Tệp đã đọc/sửa"); mục `CHANGELOG.md` ngày 11/12/2026 18:35.
  - **Bàn giao T-001 · Claude → Người dùng · 12/12/2026 18:48 · lượt hoàn thiện 13**
    - Đã làm: theo yêu cầu của người dùng ngày 12/12/2026, ghi nhận việc người dùng chính thức phê duyệt mô hình Task-Based Branch Assignment (bốn nội dung: nhánh gắn với nhiệm vụ; Claude đề xuất; hai trạng thái "Đề xuất"/"Đã phê duyệt" do người dùng phê duyệt; thao tác Git đổi repository cần phép trước) vào `SUMMARIES/DECISIONS.md`, `DISCUSSION.md` (nhật ký D-004), `README.md` mục 13.5 (khối bổ sung phân biệt đã phê duyệt / giới hạn / còn chờ), `TASKS.md` và `CHANGELOG.md`. Chi tiết và định dạng từng thay đổi: `CHANGELOG.md`, mục 12/12/2026 18:48.
    - Tệp đã đọc/sửa: đọc toàn bộ `SUMMARIES/DECISIONS.md`, `DISCUSSION.md`, `README.md`, `TASKS.md`, đầu và cuối `CHANGELOG.md`, `.git/HEAD`, `.git/logs/HEAD` (mục cuối) và siêu dữ liệu tệp (chỉ đọc); sửa `SUMMARIES/DECISIONS.md`, `DISCUSSION.md`, `README.md` (chỉ thêm khối trong mục 13.5), `TASKS.md`, `CHANGELOG.md`. Không sửa `AGENTS.md`, mã nguồn, `SUMMARIES/PROJECT_STATE.md`, `CODE_REVIEW.md`, `SUMMARIES/ARCHIVE_INDEX.md`, thân D-004.
    - Tình trạng Git: nhánh hiện tại `custom` (`.git/HEAD`, 12/12/2026); mục cuối reflog HEAD vẫn là `pull: Fast-forward` lúc 07/12/2026 19:21, không có hoạt động Git mới. Chưa xác minh `git status`/`git diff` (công cụ hiện có không chạy lệnh Git), nên chưa biết tệp nào đã stage hoặc commit. Không stage, không commit, không đổi nhánh, không hoàn nguyên hay di chuyển tệp.
    - Khóa tệp đã giải phóng: không đăng ký khóa nào (chỉ sửa tài liệu `AI_TEAM/`, không có AI khác hoạt động); bảng "Khóa tệp" không có hàng `ACTIVE`.
    - Kiểm thử đã chạy: đối chiếu diff của từng lệnh sửa (mỗi lệnh chỉ thêm nội dung hoặc đổi đúng các trường "Cập nhật"/dòng "Cập nhật lần cuối"); đọc lại các phần đã ghi sau khi ghi xong và báo cáo riêng cho người dùng trong phản hồi của lượt này; không có mã để chạy kiểm thử.
    - Vấn đề đã phát hiện: (1) `SUMMARIES/PROJECT_STATE.md` chưa phản ánh phê duyệt ngày 12/12/2026 (không sửa vì ngoài phạm vi được cấp). (2) Thân D-004 (mục "Cần người dùng quyết định", "Quyết định cuối cùng") và phần bảng "Gợi ý phân nhóm"/các gạch đầu dòng của `README.md` mục 13.5 và `TASKS.md` mục "Nhánh của nhiệm vụ" giữ nguyên văn cũ, chỉ có khối/đoạn cập nhật bổ sung nêu trạng thái hiện hành. (3) Siêu dữ liệu `TASKS.md` trước lượt này là 12/12/2026 18:27:09, muộn hơn mốc 11/12/2026 trong phiếu bàn giao đầu phiên; nội dung cuối tệp khớp phiếu đó, nguyên nhân mốc chưa giải thích được. (4) Hai nội dung (bảng "Gợi ý phân nhóm", đánh giá nhánh riêng cho nhiệm vụ song song) được xếp vào nhóm còn chờ theo cách hiểu thận trọng, chờ người dùng xác nhận.
    - Việc chưa xong: người dùng quyết định các phần D-004 còn lại (bảng vai trò từng nhánh, điều kiện tích hợp `custom`, nhánh cho thay đổi tài liệu `AI_TEAM/` và quyền commit, khóa tệp/làm tuần tự, cách phê duyệt "Phạm vi chỉnh sửa", Git Worktree, mục 13.7); căn cứ các chỉnh sửa thân D-004 ngày 09/12/2026; ghi R-01 và các điểm ngày 10/12/2026 vào `SUMMARIES/DECISIONS.md`; cập nhật `SUMMARIES/PROJECT_STATE.md`; cấu hình Codex, Antigravity, Grok Build; xử lý `AGENTS.md` (D-001). Chưa thực hiện lần archive nào.
    - Cần xử lý tiếp: người dùng kiểm tra hồ sơ và nghiệm thu `AI_TEAM`; chỉ người dùng chuyển T-001 sang `DONE`.
    - **Đính chính · Claude · 13/12/2026 07:51**
      - Nội dung cần sửa: (1) mốc "12/12/2026 18:48" trong tiêu đề mục `CHANGELOG.md` lượt hoàn thiện 13, trong dòng nhật ký trạng thái T-001 ngày 12/12/2026 18:48 và trong tiêu đề phiếu lượt 13: các chỗ này không nêu đây là mốc bắt đầu hay hoàn thành. (2) câu trong mục `CHANGELOG.md` lượt 13, trường "Kết quả sau thay đổi": "các lần ghi sau trong cùng lượt có thể muộn hơn vài phút".
      - Thông tin chính xác: 12/12/2026 18:48 là mốc **bắt đầu** lượt 13 (lần ghi đầu tiên: `SUMMARIES/DECISIONS.md` lúc 18:48:11), không phải mốc hoàn thành. Giai đoạn ghi đầu diễn ra trong vài phút: `DECISIONS.md` 18:48:11–18:48:17, `DISCUSSION.md` 18:48:34, `README.md` 18:48:52, rồi các sửa nội dung đầu tiên của `TASKS.md` (mục "Nhánh của nhiệm vụ", trường "Cập nhật", dòng nhật ký; không đo riêng được giờ vì tệp sau đó bị ghi tiếp). Hai lần ghi hoàn tất là mục `CHANGELOG.md` (13/12/2026 07:45:37) và phiếu lượt 13 trong `TASKS.md` (13/12/2026 07:46:09), tức muộn hơn mốc bắt đầu khoảng 13 giờ (phiên bị gián đoạn giữa chừng). Vì vậy lượt 13 hoàn thành khoảng 07:46 ngày 13/12/2026. Câu "muộn hơn vài phút" không chính xác: chỉ đúng cho giai đoạn ghi đầu. Các dòng ghi 18:48 ở `DECISIONS.md`, `DISCUSSION.md`, `README.md` phù hợp với thời điểm ghi từng tệp. Các dòng/tiêu đề cũ được giữ nguyên; khi khác nhau thì khối đính chính này là căn cứ.
      - Xác minh: 13/12/2026 07:51; đọc siêu dữ liệu (mtime) của `SUMMARIES/DECISIONS.md` (18:48:17), `DISCUSSION.md` (18:48:34), `README.md` (18:48:52), `CHANGELOG.md` (07:45:37) và `TASKS.md` (07:46:09) trước khi ghi đính chính. Giờ chỉ có từ mtime, không phải giờ ghi lại tại thời điểm làm việc.
      - Tài liệu liên quan: mục `CHANGELOG.md` "12/12/2026 18:48 ... lượt hoàn thiện 13"; phiếu lượt 13 (trên); mục `CHANGELOG.md` ngày 13/12/2026 07:51 (đính chính mốc thời gian).
  - **Bàn giao T-001 · Claude → Người dùng · 13/12/2026 07:48 · lượt hoàn thiện 14 (ghi bổ sung ở lượt 15; lượt cập nhật trạng thái dự án)**
    - Đã làm: theo yêu cầu và quyền người dùng cấp ngày 13/12/2026, cập nhật `SUMMARIES/PROJECT_STATE.md` để phản ánh phê duyệt mô hình Task-Based Branch Assignment ngày 12/12/2026: thêm dòng "Cập nhật 13/12/2026" ở mục Git, thêm câu cập nhật ở dòng D-004 (mục "Vấn đề tồn đọng") và ở mục 2 của "Việc tiếp theo", đổi dòng "Cập nhật lần cuối" (giữ nội dung lần trước). Ghi nhận các nội dung vẫn chờ, trong đó bảng "Gợi ý phân nhóm" và cơ chế đề xuất nhánh riêng cho nhiệm vụ song song (người dùng xác nhận ngày 13/12/2026 giữ ở trạng thái chờ). Đây là cập nhật tài liệu tổng hợp (`README.md` mục 15.5), không phải nhiệm vụ mới và không có nghiệm thu nào.
    - Tệp đã đọc/sửa: đọc toàn bộ `PROJECT_STATE.md` trước khi sửa và siêu dữ liệu `CHANGELOG.md`, `TASKS.md`, `DISCUSSION.md`, `README.md`, `SUMMARIES/DECISIONS.md`; sửa `PROJECT_STATE.md`. Không sửa tệp nào khác trong lượt đó; lượt đó không ghi `CHANGELOG.md` và `TASKS.md` vì ngoài phạm vi được cấp lúc đó.
    - Tình trạng Git: không thao tác Git; không đọc lại `.git` trong lượt đó (tình trạng gần nhất đã đọc: ghi ở phiếu lượt 13).
    - Khóa tệp đã giải phóng: không đăng ký khóa nào; bảng "Khóa tệp" không có hàng `ACTIVE`.
    - Kiểm thử đã chạy: đối chiếu diff của từng lệnh sửa (chỉ thêm nội dung hoặc đổi dòng "Cập nhật lần cuối"); đọc lại đầu tệp sau khi sửa; không có mã để chạy kiểm thử. Giờ 07:48 lấy theo siêu dữ liệu `PROJECT_STATE.md` sau lần ghi đầu (07:48:45), là mốc bắt đầu lượt.
    - Vấn đề đã phát hiện: mốc thời gian của lượt 13 chưa phân biệt bắt đầu và hoàn thành (xem khối đính chính ở cuối phiếu lượt 13).
    - Việc chưa xong: như phiếu lượt 13 (các phần D-004 còn chờ, trong đó bảng "Gợi ý phân nhóm" và đề xuất nhánh riêng cho nhiệm vụ song song; ghi R-01 và các điểm ngày 10/12 vào `DECISIONS.md`; cấu hình ba AI còn lại; D-001). Chưa archive.
    - Cần xử lý tiếp: người dùng kiểm tra hồ sơ và nghiệm thu `AI_TEAM`; chỉ người dùng chuyển T-001 sang `DONE`.
  - **Bàn giao T-001 · Claude → Người dùng · 13/12/2026 07:51 (mốc bắt đầu) · lượt hoàn thiện 15 (đính chính mốc thời gian và ghi bổ sung lượt 14)**
    - Đã làm: theo quyền người dùng cấp ngày 13/12/2026: (1) thêm khối đính chính ở cuối phiếu lượt 13 phân biệt mốc bắt đầu (12/12/2026 18:48) và hoàn thành (khoảng 13/12/2026 07:46) của lượt 13 và đính chính câu "muộn hơn vài phút"; (2) thêm mục `CHANGELOG.md` tương ứng; (3) ghi bổ sung lượt 14 (cập nhật `SUMMARIES/PROJECT_STATE.md` ngày 13/12/2026) vào `TASKS.md` (dòng nhật ký, phiếu lượt 14) và `CHANGELOG.md`, phân biệt rõ đây là lượt cập nhật trạng thái dự án, không phải nhiệm vụ mới và không có nghiệm thu. Đổi trường "Cập nhật" của T-001 (thân nhiệm vụ và "Tổng quan nhanh") sang 13/12/2026. Giờ ở tiêu đề là mốc bắt đầu (mtime `TASKS.md` sau lần ghi đầu: 07:51:29); mốc hoàn thành không ghi ở đây vì chính việc ghi làm đổi mtime, tra siêu dữ liệu tệp sau lượt.
    - Tệp đã đọc/sửa: đọc `PROJECT_STATE.md` (đầu tệp), `CHANGELOG.md` (đầu và cuối), `TASKS.md`, `.git/HEAD`, `.git/logs/HEAD` (mục cuối) và siêu dữ liệu tệp (chỉ đọc); sửa `TASKS.md` và `CHANGELOG.md`. Không sửa `SUMMARIES/PROJECT_STATE.md`, `SUMMARIES/DECISIONS.md`, `DISCUSSION.md`, `README.md`, `AGENTS.md`, mã nguồn, thân D-004.
    - Tình trạng Git: nhánh hiện tại `custom` (`.git/HEAD`, 13/12/2026); mục cuối reflog HEAD vẫn là `pull: Fast-forward` lúc 07/12/2026 19:21, không có hoạt động Git mới. Chưa xác minh `git status`/`git diff` (công cụ hiện có không chạy lệnh Git), nên chưa biết tệp nào đã stage hoặc commit. Không stage, không commit, không đổi nhánh, không hoàn nguyên hay di chuyển tệp.
    - Khóa tệp đã giải phóng: không đăng ký khóa nào; bảng "Khóa tệp" không có hàng `ACTIVE`.
    - Kiểm thử đã chạy: đối chiếu diff của từng lệnh sửa; đọc lại các phần đã ghi sau khi ghi xong và báo cáo riêng cho người dùng trong phản hồi của lượt này; không có mã để chạy kiểm thử.
    - Vấn đề đã phát hiện: các dòng/tiêu đề gốc của lượt 13 giữ nguyên văn cũ (không sửa), chỉ có khối đính chính bổ sung; mục `CHANGELOG.md` và phiếu lượt 14 là bản ghi bổ sung viết ở lượt này.
    - Việc chưa xong: như phiếu lượt 13 (các phần D-004 còn chờ, trong đó bảng "Gợi ý phân nhóm" và đề xuất nhánh riêng cho nhiệm vụ song song; ghi R-01 và các điểm ngày 10/12 vào `DECISIONS.md`; cấu hình ba AI còn lại; D-001). Chưa archive.
    - Cần xử lý tiếp: người dùng kiểm tra hồ sơ và nghiệm thu `AI_TEAM`; chỉ người dùng chuyển T-001 sang `DONE`.
