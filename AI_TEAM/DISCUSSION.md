# DISCUSSION – Thảo luận, phản biện, quyết định

> Quy tắc: chỉ **thêm mục mới ở cuối** tệp, không xóa hay viết lại mục cũ. Có thể đổi **Trạng thái** của một mục, nhưng phải ghi thêm một dòng cập nhật kèm ngày và tên AI. Ghi ngắn gọn, tập trung vào thông tin có giá trị; không chép lại nội dung đã có trong `TASKS.md` hoặc `CODE_REVIEW.md` mà chỉ dẫn mã tham chiếu (T-xxx, R-xxx).

## Khi nào ghi vào đây (và khi nào không)

| Nội dung | Ghi ở |
|---|---|
| Kiến trúc, hướng triển khai, bất đồng giữa các AI, mâu thuẫn quy định, câu hỏi cần người dùng quyết | `DISCUSSION.md` |
| Lỗi/vấn đề gắn với tệp hoặc đoạn code cụ thể | `CODE_REVIEW.md` |
| Việc cần làm, người phụ trách, trạng thái | `TASKS.md` |
| Thay đổi đã thực sự thực hiện | `CHANGELOG.md` |

## Trạng thái của một mục thảo luận

| Trạng thái | Ý nghĩa |
|---|---|
| `OPEN` | Đang thảo luận hoặc chờ người dùng quyết định |
| `RESOLVED` | Đã có quyết định cuối cùng và đã xử lý xong |
| `DROPPED` | Không còn cần xử lý (ghi rõ lý do) |

## Mã mục

`D-001`, `D-002`, ... tăng dần, không dùng lại mã đã cấp.

## Mẫu mục thảo luận

```markdown
### D-XXX · [Tiêu đề ngắn]
- **Trạng thái:** OPEN
- **Mở bởi:** [AI] · DD/MM/YYYY HH:MM
- **Liên quan:** T-xxx / R-xxx / tệp
- **Vấn đề:**
- **Phân tích, nhận xét:**
- **Phương án đề xuất:**
  - A:
  - B:
- **Phản biện:** (ghi tên AI, ngày, nội dung; không ghi đè ý kiến của nhau)
- **Quyết định cuối cùng:** (người dùng hoặc người được người dùng ủy quyền)
- **Kết quả xử lý:**
- **Nhật ký cập nhật:**
  - DD/MM/YYYY HH:MM · [AI] · nội dung cập nhật
```

---

## Danh sách thảo luận

### D-001 · `AGENTS.md` có hai mục "Nhật ký thay đổi" và có thể trùng lặp với `AI_TEAM/CHANGELOG.md`
- **Trạng thái:** OPEN
- **Mở bởi:** Claude · 08/12/2026 (không rõ giờ)
- **Liên quan:** T-001, `AGENTS.md`, `AI_TEAM/CHANGELOG.md`
- **Vấn đề:**
  1. `AGENTS.md` có hai tiêu đề `## Nhật ký thay đổi` liên tiếp: mục đầu chỉ chứa quy định, mục thứ hai chứa toàn bộ lịch sử (từ 04/12/2026).
  2. `AGENTS.md` yêu cầu mỗi thay đổi code ghi vào mục "Nhật ký thay đổi" của chính nó, đồng thời quy định `AI_TEAM/CHANGELOG.md` là bản ghi thay đổi theo từng lượt phối hợp. Nếu ghi đầy đủ ở cả hai nơi, nội dung bị lặp và tốn token khi các AI phải đọc cả hai.
- **Phân tích, nhận xét:** Hai tệp có thể có vai trò khác nhau mà không mâu thuẫn: `AGENTS.md` là nhật ký chi tiết thay đổi code (đã có sẵn, được 4 AI đọc đầu mỗi lượt); `AI_TEAM/CHANGELOG.md` là nhật ký lượt phối hợp, ghi gọn và dẫn tham chiếu.
- **Phương án đề xuất:**
  - A (đề xuất): giữ nguyên `AGENTS.md` làm nhật ký chi tiết cho code. `AI_TEAM/CHANGELOG.md` chỉ ghi một mục ngắn cho mỗi lượt (ngày giờ, AI, nhiệm vụ T-xxx, tệp ảnh hưởng, lý do, kết quả) và ghi "chi tiết: xem `AGENTS.md`, mục ngày DD/MM". Thay đổi chỉ nằm trong `AI_TEAM/` (không phải code) thì ghi đầy đủ ở `CHANGELOG.md`.
  - B: ghi đầy đủ ở cả hai nơi. Dễ tra cứu từng nơi nhưng lặp nội dung và tốn token.
  - C: chuyển nhật ký sang `CHANGELOG.md` và rút gọn `AGENTS.md`. Cần sửa `AGENTS.md`, chưa được phép ở giai đoạn này và đi ngược lệnh "giữ nguyên các mục lịch sử" trong `AGENTS.md`.
- **Phản biện:** _(chưa có)_
- **Quyết định cuối cùng:** Người dùng quyết định ngày 08/12/2026: (1) tạm thời giữ nguyên hoàn toàn `AGENTS.md`, không sửa, xóa, di chuyển hay thay đổi nội dung nào; (2) vấn đề trùng tiêu đề "Nhật ký thay đổi" sẽ xử lý ở một giai đoạn riêng, sau khi người dùng kiểm tra toàn bộ cấu trúc dự án; (3) `CHANGELOG.md` tiếp tục là nhật ký tổng hợp các thay đổi của dự án, không thay đổi cách tổ chức nhật ký trong `AGENTS.md`. Các phương án A, B, C chưa được chọn ở giai đoạn này.
- **Kết quả xử lý:** Mục giữ `OPEN` vì vấn đề tiêu đề trùng chưa được xử lý. Trong thời gian này, thay đổi code vẫn ghi ở `AGENTS.md` theo quy định hiện hành và ghi tổng hợp ở `CHANGELOG.md` (xem `README.md` mục 5 và 6). Không AI nào sửa `AGENTS.md` để gộp tiêu đề; chờ giai đoạn riêng do người dùng quyết định.
- **Nhật ký cập nhật:**
  - 08/12/2026 · Claude · mở mục thảo luận
  - 08/12/2026 · Claude · ghi quyết định của người dùng; trạng thái giữ `OPEN` (chờ giai đoạn xử lý riêng)
  - 08/12/2026 · Claude · người dùng xác nhận lại: tiếp tục giữ nguyên `AGENTS.md`, D-001 giữ `OPEN` cho đến khi người dùng quyết định ở giai đoạn riêng

### D-002 · T-001 ghi đã tạo đủ 5 tệp nhưng thực tế chỉ có 2 tệp
- **Trạng thái:** RESOLVED
- **Mở bởi:** Claude · 08/12/2026 (không rõ giờ)
- **Liên quan:** T-001
- **Vấn đề:** Khi kiểm tra ngày 08/12/2026, thư mục `AI_TEAM/` chỉ có `README.md` và `TASKS.md`; `DISCUSSION.md`, `CODE_REVIEW.md`, `CHANGELOG.md` chưa tồn tại dù `TASKS.md` ghi "Đã tạo đủ 5 tệp" và dẫn tới `D-001` ở `DISCUSSION.md`. Nguyên nhân chưa rõ (có thể lượt làm việc trước bị gián đoạn trước khi ghi xong).
- **Phân tích, nhận xét:** `README.md` và `TASKS.md` đầy đủ và dùng được, nên giữ nguyên, không ghi đè.
- **Phương án đề xuất:** Chỉ tạo ba tệp còn thiếu theo đúng cấu trúc đã mô tả trong `README.md`; ghi lại sự việc trong `TASKS.md` (nhật ký T-001) và `CHANGELOG.md`.
- **Quyết định cuối cùng:** Thực hiện như phương án đề xuất (nằm trong yêu cầu thiết lập của người dùng ngày 08/12/2026).
- **Kết quả xử lý:** Đã tạo 3 tệp thiếu; `AI_TEAM/` hiện đủ 5 tệp. Mục `D-001` được tạo cùng lúc vì `TASKS.md` đã dẫn tới nó.
- **Nhật ký cập nhật:**
  - 08/12/2026 · Claude · mở mục và đánh dấu RESOLVED sau khi tạo đủ tệp

### D-003 · Vai trò 4 AI trong `AI_TEAM` có chỗ khác mô tả vai trò trong `AGENTS.md`
- **Trạng thái:** RESOLVED
- **Mở bởi:** Claude · 08/12/2026 (không rõ giờ)
- **Liên quan:** T-001, `AGENTS.md` (mục "Vai trò tham khảo của các Agent"), `README.md` mục 3
- **Vấn đề:** Trước đó `README.md` quy định khi có mâu thuẫn thì `AGENTS.md` được ưu tiên và phải ghi vào `DISCUSSION.md` (câu này đã được thay bằng nguyên tắc mới ở `README.md` mục 2 theo quyết định bên dưới). Vai trò theo yêu cầu của người dùng cho `AI_TEAM` có điểm khác so với `AGENTS.md`:

| AI | `AGENTS.md` | `AI_TEAM` (`README.md`) |
|---|---|---|
| Claude | "Claude Code": hỗ trợ lập trình, phân tích, review khi được giao | Điều phối và phân tích: lập kế hoạch, chia nhiệm vụ, theo dõi tiến độ, tổng hợp |
| Codex | Phân tích yêu cầu, kiểm tra logic, tìm lỗi, review, đề xuất cải thiện | Thêm: viết, sửa, tối ưu code (Developer & Code Reviewer) |
| Antigravity | Triển khai tính năng, sửa nhiều file, việc phát triển chính | Giống, thêm: kiểm thử chức năng và giao diện (Developer & Tester) |
| Grok Build | Đánh giá độc lập, phản biện, đề xuất hướng khác | Thêm: kiến trúc, hiệu năng, khả năng mở rộng, rủi ro; có thể trực tiếp lập trình |

- **Phân tích, nhận xét:** Các điểm khác chủ yếu là **bổ sung** chứ không đối nghịch. `AGENTS.md` ghi rõ các vai trò đó "chỉ là cách phân công mặc định; người dùng có thể thay đổi tùy nhiệm vụ", nên vai trò `AI_TEAM` do người dùng chỉ định có thể coi là cấu hình của người dùng. Ngoài ra `AGENTS.md` dùng tên "Claude Code" còn `AI_TEAM` dùng "Claude"; lịch sử trong `AGENTS.md` cũng có các nhãn như "Antigravity (Gemini)" và "Cursor (Grok)".
- **Phương án đề xuất:**
  - A: giữ vai trò như `README.md` hiện tại, coi là phần bổ sung do người dùng quy định; `AGENTS.md` không đổi.
  - B: đồng bộ mô tả vai trò trong `AGENTS.md` ở giai đoạn riêng, khi người dùng cho phép sửa tệp đó (cùng lúc với D-001).
- **Phản biện:** _(chưa có)_
- **Quyết định cuối cùng:** Người dùng chọn phương án A ngày 08/12/2026: giữ nguyên vai trò đã thiết lập trong `AI_TEAM/README.md`. Nguyên tắc: (1) `AGENTS.md` là tài liệu quy định chung của dự án; (2) `AI_TEAM/README.md` là tài liệu phân công vai trò cụ thể cho hệ thống 4 AI theo quyết định của người dùng; (3) nhiệm vụ bổ sung trong `AI_TEAM` là phân công riêng cho dự án, không tự ý thay đổi quy tắc bắt buộc trong `AGENTS.md`; (4) nếu phát hiện mâu thuẫn thực sự giữa các quy định bắt buộc, AI phải báo cáo và chờ người dùng quyết định, không tự ý diễn giải hay thay đổi quy định.
- **Kết quả xử lý:** Đã ghi nguyên tắc trên vào `README.md` mục 2 ("Quan hệ giữa `AGENTS.md` và `AI_TEAM/`"). Vai trò trong `README.md` mục 3 giữ nguyên. Không sửa `AGENTS.md`; phương án B không được chọn.
- **Nhật ký cập nhật:**
  - 08/12/2026 · Claude · mở mục thảo luận
  - 08/12/2026 · Claude · ghi quyết định của người dùng (phương án A); đánh dấu RESOLVED

### D-004 · Chưa có chỉ định chính thức về nhánh làm việc chung
- **Trạng thái:** OPEN
- **Mở bởi:** Claude · 08/12/2026 (không rõ giờ)
- **Liên quan:** T-001, `README.md` mục 13, `SUMMARIES/PROJECT_STATE.md`
- **Vấn đề:** `README.md` mục 13.4 quy định mọi thay đổi chỉ thực hiện trên "nhánh làm việc chung do người dùng chỉ định" và cấm mọi thao tác với `main`. Tài liệu hiện chưa có tên nhánh do người dùng chỉ định. Khi kiểm tra ngày 08/12/2026 (đọc `.git/HEAD`, không chạy lệnh Git), working tree đang ở nhánh `custom`, không phải `main`.
- **Phân tích, nhận xét:** Chưa đủ căn cứ để coi `custom` là nhánh làm việc chung chính thức. Theo `README.md` mục 13.4, khi chưa có chỉ định chính thức, AI hỏi người dùng trước khi sửa mã nguồn. Hiện chưa có nhiệm vụ nào sửa mã nguồn nên chưa bị chặn công việc nào.
- **Phương án đề xuất:**
  - A (phương án ban đầu 08/12/2026, **đã được thay thế** bởi chiến lược nhánh bên dưới, giữ để lưu lịch sử): người dùng xác nhận `custom` là nhánh làm việc chung; Claude ghi tên nhánh vào `SUMMARIES/PROJECT_STATE.md`.
  - B (phương án ban đầu 08/12/2026, **đã được thay thế** bởi chiến lược nhánh bên dưới, giữ để lưu lịch sử): người dùng chỉ định nhánh khác; các AI không tự tạo hay chuyển nhánh, người dùng tự thực hiện việc chuyển nhánh.
- **Chiến lược phân chia nhánh do người dùng đề xuất (08/12/2026, chờ phê duyệt chính thức):**
  - Nhánh hiện có (theo mô tả của người dùng): `main` (cấm mọi thao tác), `custom` (tích hợp từ các nhánh con, đang dùng để hiển thị website), `feature/fix_update` (sửa lỗi, tính năng mới), `feature/giaodien` (giao diện); có thể bổ sung nhánh con sau này.
  - Áp dụng **Task-Based Branch Assignment** thay vì cố định mỗi AI một nhánh: Claude đề xuất nhánh theo nội dung, phạm vi, mức độ độc lập của nhiệm vụ; AI chỉ làm trên nhánh được người dùng cho phép hoặc xác định rõ trong nhiệm vụ. Nhiệm vụ độc lập hoặc phạm vi lớn có thể dùng nhánh riêng (ví dụ `feature/T-004-quan-ly-sach`).
  - Tạo nhánh, chuyển nhánh và mọi thao tác Git làm thay đổi trạng thái repository: người dùng cho phép trước.
  - `custom` chỉ tích hợp và triển khai: không AI nào tự ý chỉnh sửa trực tiếp, merge hay đưa thay đổi vào; tích hợp chỉ sau khi kiểm tra cần thiết và có sự cho phép của người dùng. `main` bảo vệ nghiêm ngặt (`README.md` 13.4).
  - Nhiều AI có thể phối hợp tuần tự trên cùng một nhánh khi phạm vi chia rõ và khóa tệp đầy đủ; nhiệm vụ song song có nguy cơ xung đột thì Claude đánh giá nhánh riêng.
  - Cùng một working tree: không chuyển nhánh khi AI khác đang làm việc; ưu tiên tuần tự + khóa tệp. Git Worktree chỉ là đề xuất, chưa triển khai.
  - Đã ghi vào `README.md` mục 13.5–13.8 và `TASKS.md` (mục "Nhánh của nhiệm vụ", trường "Nhánh").
- **Chỉ đạo của người dùng (09/12/2026):**
  - Trước mắt giữ nguyên trạng thái repository: không chuyển nhánh, commit, merge, pull, push hay thao tác Git làm thay đổi trạng thái; không hoàn nguyên hoặc di chuyển các thay đổi `AI_TEAM/` hiện có.
  - Người dùng sẽ tự kiểm tra trạng thái Git và quyết định phương án xử lý sau. `custom` đang dùng để tích hợp và hiển thị website nên AI không thực hiện thay đổi không cần thiết trên nhánh này.
  - Đồng ý cách hiểu: trường "Nhánh" ở trạng thái "Đề xuất" chưa cho AI sửa mã nguồn, chỉ "Đã phê duyệt" mới cho phép; quyền sửa gắn với mã nhiệm vụ, nhánh đã phê duyệt, AI được giao và phạm vi chỉnh sửa cụ thể; phê duyệt một nhánh không đồng nghĩa AI được tự do sửa toàn bộ mã nguồn trên nhánh đó.
  - Đã ghi vào `README.md` mục 13.6, 13.7, 16 và `TASKS.md`.
- **Quan sát (đọc `.git/HEAD` và `.git/refs/heads` ngày 08/12/2026, không chạy lệnh Git):**
  - Working tree hiện ở `custom`. Theo chiến lược trên, `custom` không được sửa trực tiếp, nên AI chưa được sửa mã nguồn trên working tree này (hiện chưa có nhiệm vụ nào cần sửa mã nguồn).
  - Cập nhật 09/12/2026 14:11 (đọc `.git/HEAD`, `.git/logs/HEAD` và siêu dữ liệu tệp; không chạy lệnh Git): working tree vẫn ở `custom`; mục cuối của reflog HEAD là `pull: Fast-forward` lúc 07/12/2026 19:21 (+0700); chưa có commit, checkout hay pull mới sau đó.
  - Tệp `AI_TEAM/` đã được tạo hoặc thay đổi (giờ +0700). Tình trạng commit chưa xác minh; nhiều khả năng chưa commit vì tệp được tạo sau mục reflog cuối:
    - `README.md`: tạo 07/12 21:59; sửa gần nhất 09/12.
    - `TASKS.md`: tạo 07/12 22:00; sửa gần nhất 09/12.
    - `DISCUSSION.md`: tạo 08/12 08:37; sửa gần nhất 09/12.
    - `CODE_REVIEW.md`: tạo 08/12 08:37; sửa lần cuối 08/12 13:36 (không đổi từ đó).
    - `CHANGELOG.md`: tạo 08/12 08:38; sửa gần nhất 09/12.
    - `SUMMARIES/PROJECT_STATE.md`, `SUMMARIES/DECISIONS.md`: tạo 08/12 13:34; sửa gần nhất 09/12.
    - `SUMMARIES/ARCHIVE_INDEX.md`: tạo và sửa lần cuối 08/12 13:34 (không đổi từ đó).
    - Thư mục `ARCHIVE/` (trống) và `SUMMARIES/`: tạo 08/12, trước khi tạo các tệp trong `SUMMARIES/`.
  - Ngoài `AI_TEAM/`: `AGENTS.md` có thời điểm sửa 07/12 19:54, sau mục reflog cuối, nên có thể có thay đổi chưa commit (tôi không sửa tệp này; chưa xác minh).
  - Chưa đối chiếu vai trò các nhánh với lịch sử repository.
- **Cần người dùng quyết định:**
  1. Phê duyệt chính thức chiến lược này (hoặc yêu cầu điều chỉnh).
  2. Thay đổi tài liệu `AI_TEAM/` thuộc nhánh nào, và ai/khi nào thực hiện việc chuyển nhánh hoặc commit (các AI không tự làm; người dùng đã cho biết sẽ tự kiểm tra Git và quyết định sau).
  3. Cách phê duyệt "Phạm vi chỉnh sửa": Claude ghi đề xuất khi phân công và người dùng phê duyệt (cùng lúc với nhánh hay riêng)? Hiện `README.md` mục 16.3 ghi như vậy và đánh dấu chờ người dùng xác nhận.
- **Phản biện:** _(chưa có)_
- **Quyết định cuối cùng:** _(chờ người dùng)_
- **Kết quả xử lý:** Chưa xử lý (chờ phê duyệt chính thức). Các quy định tương ứng đã được ghi vào `README.md` mục 13.5–13.8 và `TASKS.md` theo yêu cầu của người dùng; D-004 giữ `OPEN`.
- **Nhật ký cập nhật:**
  - 08/12/2026 · Claude · mở mục thảo luận
  - 08/12/2026 · Claude · mở rộng mục theo chiến lược nhánh của người dùng (Task-Based Branch Assignment); giữ `OPEN` cho đến khi người dùng phê duyệt chính thức. Đính chính: câu trích về "nhánh làm việc chung do người dùng chỉ định" ở mục "Vấn đề" phản ánh `README.md` 13.4 trước lần điều chỉnh này; nội dung hiện hành nằm ở `README.md` 13.4–13.5. Tiêu đề mục giữ nguyên để bảo toàn lịch sử.
  - 09/12/2026 14:11 · Claude · cập nhật theo chỉ đạo của người dùng: giữ nguyên trạng thái repository; ghi danh sách tệp `AI_TEAM/` đã thay đổi và quan sát reflog; bỏ nội dung về một nhánh cục bộ không còn dùng khỏi mục này (xem đính chính trong `TASKS.md`, phiếu lượt 6); ghi quyền sửa mã nguồn gắn với nhiệm vụ, nhánh, AI và phạm vi. D-004 giữ `OPEN`.
  - 12/12/2026 18:48 · Claude · ghi nhận quyết định của người dùng ngày 12/12/2026: chính thức phê duyệt mô hình Task-Based Branch Assignment (căn cứ: yêu cầu và xác nhận trực tiếp của người dùng ngày 12/12/2026, chỉ có trong trao đổi). Nội dung đã phê duyệt: (1) nhánh gắn với nhiệm vụ, không gắn với AI, không mặc định mỗi AI một nhánh riêng; (2) Claude đề xuất nhánh cho từng nhiệm vụ và ghi vào trường "Nhánh"; (3) trường "Nhánh" có hai trạng thái "Đề xuất" và "Đã phê duyệt", chỉ người dùng phê duyệt, AI chỉ làm việc trên nhánh người dùng cho phép hoặc xác định rõ trong nhiệm vụ; (4) tạo nhánh, chuyển nhánh và thao tác Git làm thay đổi repository phải được người dùng cho phép trước. Không thuộc phê duyệt này, vẫn chờ: bảng vai trò từng nhánh (kể cả "Gợi ý phân nhóm" ở `README.md` mục 13.5) và "Điều kiện tích hợp vào `custom`" (mục 13.6); quy trình quản lý nhánh cho thay đổi tài liệu `AI_TEAM/` và quyền commit; cơ chế khóa tệp và việc làm tuần tự trên cùng nhánh; cách phê duyệt "Phạm vi chỉnh sửa" (mục 16.3); `README.md` mục 13.7; Git Worktree (mục 13.8). Phê duyệt mô hình không phải phê duyệt một nhánh cụ thể cho một nhiệm vụ cụ thể và không cho AI quyền sửa mã nguồn (quyền sửa vẫn theo mục 16.3). Thân mục D-004 (gồm các trường "Quyết định cuối cùng", "Kết quả xử lý" và mục "Cần người dùng quyết định") được giữ nguyên làm lịch sử, không sửa tại chỗ; khi khác thân mục, dòng nhật ký này là căn cứ: câu hỏi 1 của mục "Cần người dùng quyết định" (phê duyệt chiến lược) đã được trả lời ở phần mô hình, câu hỏi 2 và 3 vẫn chờ. D-004 giữ `OPEN`.
  - 14/12/2026 10:03 · Claude · ghi nhận sáu nguyên tắc người dùng phê duyệt ngày 14/12/2026 về quản lý và phát triển tài liệu `AI_TEAM/` trên `feature/ai-team-docs` (căn cứ: yêu cầu trực tiếp của người dùng ngày 14/12/2026, chỉ có trong trao đổi; ghi tại `README.md` mục 13.9 và `SUMMARIES/DECISIONS.md`; giờ là mốc bắt đầu lượt 16): (1) `feature/ai-team-docs` là nhánh quản lý tài liệu, cả bốn AI chỉnh sửa theo nhiệm vụ được giao, không tự ý tạo hoặc chuyển nhánh; (2) Claude điều phối và phân công, mỗi việc có nhiệm vụ, AI phụ trách, phạm vi tệp và nội dung cụ thể, người dùng xác nhận trước khi thực hiện; (3) mỗi thời điểm chỉ một AI được ghi vào working tree, AI khác chỉ đọc, phân tích, review, không tạo nhánh riêng cho từng AI; (4) khóa logic trong `TASKS.md`, giải phóng khi hoàn thành, không tự ý giải phóng khi chưa xác minh trạng thái công việc; (5) AI không tự ý stage, commit, push, pull, merge, rebase, cherry-pick, người dùng quyết định và thực hiện thao tác Git; (6) phân biệt `COMPLETED`, `REVIEW`, `ACCEPTED`; chấp nhận không đồng nghĩa commit hay `DONE`, chỉ người dùng xác nhận `DONE`. Git Worktree: chưa cần thiết hiện tại, không triển khai. Đã trả lời một phần câu hỏi 2 của mục "Cần người dùng quyết định" (nhánh cho thay đổi tài liệu là `feature/ai-team-docs`; thao tác Git do người dùng). Chưa ghi nhận thành quy định: các nội dung khác của bản tổng hợp D-004 ngày 13/12/2026 (người dùng cho biết đã phê duyệt trong trao đổi; bản tổng hợp chỉ có trong trao đổi), gồm vai trò từng nhánh và điều kiện, quyền hạn tích hợp vào `custom`, đồng bộ Git Merge và xử lý xung đột, cách phê duyệt phạm vi chỉnh sửa mã nguồn (câu hỏi 3); và quy trình tích hợp tài liệu người dùng nêu ngày 14/12/2026 (review, push lên Fork, Pull Request, merge vào `custom`, do người dùng thực hiện). Thân mục D-004 được giữ nguyên làm lịch sử, không sửa tại chỗ; khi khác thân mục thì dòng nhật ký này là căn cứ. D-004 giữ `OPEN`.
  - 14/12/2026 14:09 · Claude · ghi nhận hai quyết định người dùng xác nhận ngày 14/12/2026 (đồng ý với hai phương án do Claude đề xuất) để làm rõ nguyên tắc 6 (`COMPLETED`/`REVIEW`/`ACCEPTED`) của dòng nhật ký 14/12/2026 10:03 ngay trên (căn cứ: xác nhận trực tiếp của người dùng, chỉ có trong trao đổi; ghi tại `README.md` mục 13.9 và `SUMMARIES/DECISIONS.md`; giờ là mốc bắt đầu lượt 17): (1) AI được giao tự chuyển nhiệm vụ của mình sang `COMPLETED` sau khi hoàn tất và bàn giao; Claude (Project Coordinator & Analyst) kiểm tra kết quả bàn giao và chuyển sang `REVIEW` khi sẵn sàng đánh giá; nếu Claude là AI thực hiện thì phân biệt rõ vai trò thực hiện và điều phối, không tự xem kết quả của mình là đã được nghiệm thu; người dùng quyết định `ACCEPTED`, AI không tự ý xác nhận thay; (2) `COMPLETED` và `ACCEPTED` áp dụng chung cho tất cả nhiệm vụ trong `TASKS.md` (mã nguồn, kiểm thử, đánh giá, tài liệu), không hồi tố với nhiệm vụ đã tồn tại trước ngày 14/12/2026, T-001 giữ `REVIEW`. Không giải quyết thêm nội dung D-004 nào khác; thân mục D-004 giữ nguyên. D-004 giữ `OPEN`.
  - 14/12/2026 18:47 · Claude · ghi nhận quyết định người dùng ngày 14/12/2026 (đồng ý với phương án xử lý hai vấn đề còn tồn tại sau lượt 17; phương án do Claude nêu, quy định là quyết định của người dùng, sau các dòng nhật ký 10:03 và 14:09 ngay trên; căn cứ: xác nhận trực tiếp của người dùng, chỉ có trong trao đổi; ghi tại `README.md` mục 13.9 và `SUMMARIES/DECISIONS.md`; giờ là mốc bắt đầu lượt 18): (1) `README.md` mục 6 và 14 có ghi chú bổ sung dẫn tới mục 13.9, nội dung cũ giữ nguyên; quy định hiện hành: AI được giao chuyển nhiệm vụ của mình sang `COMPLETED` sau khi hoàn tất và bàn giao, Claude kiểm tra bàn giao rồi chuyển `REVIEW` nếu đã sẵn sàng, người dùng quyết định `ACCEPTED`; (2) khi bàn giao chưa đạt: nhiệm vụ chưa sang `REVIEW`; Claude ghi rõ nội dung còn thiếu, lý do và yêu cầu bổ sung; AI được giao tự chuyển `COMPLETED` về `IN_PROGRESS`, bổ sung, chuyển lại `COMPLETED` và bàn giao để Claude kiểm tra lại; Claude chỉ chuyển `REVIEW` khi đạt; AI chỉ cập nhật trạng thái và nội dung nhiệm vụ được giao cho mình; người dùng là người duy nhất quyết định `ACCEPTED` và `DONE`; không bổ sung quyền cho AI khác; không hồi tố, T-001 giữ `REVIEW`. Không giải quyết thêm nội dung D-004 nào khác; thân mục D-004 giữ nguyên. D-004 giữ `OPEN`.
