# AI_TEAM – Hệ thống phối hợp 4 AI

Thư mục này là nơi trao đổi chung giữa bốn AI làm việc trong repo ATG (Repocopy): **Claude**, **OpenAI Codex**, **Google Antigravity** và **Grok Build**.

> Các AI **không** tự động nhắn tin hay gọi nhau theo thời gian thực. Mọi thông tin phối hợp và bàn giao đều phải được ghi vào các tệp Markdown trong thư mục này, qua Git và thư mục dự án cục bộ.

## 1. Mục đích

- Có một nơi duy nhất để biết: ai đang làm gì, đã làm gì, còn gì chưa xong.
- Ghi lại thảo luận, review và thay đổi để AI tiếp theo (và người dùng) tra cứu được.
- Giảm xung đột khi nhiều AI cùng làm việc trên một thư mục dự án.
- Phù hợp với gói **Free** của cả bốn công cụ: không phụ thuộc API trả phí, không chạy vòng lặp tự động.

## 2. Cấu trúc thư mục

```
AI_TEAM/
├── README.md        # Tài liệu này: mục đích, vai trò, quy trình, nguyên tắc
├── TASKS.md         # Bảng nhiệm vụ, người phụ trách, trạng thái
├── DISCUSSION.md    # Thảo luận, phản biện, quyết định
├── CODE_REVIEW.md   # Kết quả review mã nguồn
├── CHANGELOG.md     # Lịch sử thay đổi theo từng lượt làm việc
├── ARCHIVE/         # Lưu trữ nội dung cũ (mục 15); thư mục con tạo khi có lần lưu trữ đầu tiên
└── SUMMARIES/       # Tài liệu tổng hợp: PROJECT_STATE.md, DECISIONS.md, ARCHIVE_INDEX.md (mục 15)
```

**Quan hệ giữa `AGENTS.md` và `AI_TEAM/`:**

- `AGENTS.md` (thư mục gốc) là tài liệu quy định chung của dự án.
- `AI_TEAM/README.md` là tài liệu phân công vai trò cụ thể cho hệ thống 4 AI theo quyết định của người dùng (xem `DISCUSSION.md` D-003).
- Những nhiệm vụ bổ sung trong `AI_TEAM` là phân công riêng cho dự án, không tự ý thay đổi các quy tắc bắt buộc trong `AGENTS.md`.
- Nếu phát hiện mâu thuẫn thực sự giữa các quy định bắt buộc, AI phải báo cáo (ghi vào `DISCUSSION.md`) và chờ người dùng quyết định; không tự ý diễn giải hay thay đổi quy định.

## 3. Vai trò của từng AI

Vai trò là **ưu tiên, không phải giới hạn cứng**. Các AI có thể hỗ trợ lẫn nhau khi nhiệm vụ yêu cầu và đã được ghi trong `TASKS.md`.

| AI | Vai trò | Nhiệm vụ chính |
|---|---|---|
| **Claude** | Project Coordinator & Analyst (Điều phối và phân tích) | Đọc hiểu dự án, phân tích yêu cầu, lập kế hoạch và chia nhiệm vụ, theo dõi tiến độ, tổng hợp kết quả, kiểm tra và đánh giá mức độ hoàn thành, đề xuất chuyển `DONE` (người dùng xác nhận) |
| **OpenAI Codex** | Developer & Code Reviewer (Lập trình và kiểm tra mã) | Phân tích logic, viết/sửa/tối ưu code, sửa lỗi, kiểm tra chất lượng và khả năng bảo trì, Code Review |
| **Google Antigravity** | Developer & Tester (Phát triển và kiểm thử) | Phát triển tính năng, chỉnh sửa và tích hợp thành phần, kiểm thử chức năng và giao diện, báo lỗi |
| **Grok Build** | Technical Consultant & Independent Reviewer (Tư vấn kỹ thuật và đánh giá độc lập) | Đánh giá kiến trúc, phản biện giải pháp, đánh giá hiệu năng, khả năng mở rộng, rủi ro; có thể trực tiếp lập trình hoặc kiểm thử khi được giao |

Claude là điều phối chính nhưng không mặc định phải trực tiếp làm mọi việc lập trình; việc lập trình giao cho AI phù hợp nhất với nhiệm vụ (xem mục 9).

### Hai hướng review

- **Codex:** lỗi lập trình, logic, cấu trúc mã nguồn, khả năng bảo trì.
- **Grok Build:** kiến trúc, thiết kế, hiệu năng, tính hợp lý của giải pháp, rủi ro tiềm ẩn.

## 4. Quy trình phối hợp mặc định

| Giai đoạn | AI phụ trách | Nội dung | Ghi vào |
|---|---|---|---|
| 1. Phân tích | Claude | Tiếp nhận yêu cầu, phân tích dự án, lập kế hoạch, tạo nhiệm vụ | `TASKS.md` |
| 2. Phát triển | Antigravity hoặc Codex | Triển khai theo nhiệm vụ được giao | `CHANGELOG.md`, `TASKS.md` |
| 3. Kiểm tra | Codex | Code Review, kiểm tra logic và chất lượng | `CODE_REVIEW.md` |
| 4. Phản biện | Grok Build | Đánh giá độc lập kiến trúc, hiệu năng, rủi ro, đề xuất cải thiện | `CODE_REVIEW.md`, `DISCUSSION.md` |
| 5. Tổng hợp | Claude | Tổng hợp kết quả, kiểm tra vấn đề tồn đọng, cập nhật trạng thái, đề xuất `DONE` để người dùng xác nhận | `TASKS.md`, `CHANGELOG.md` |

**Quy trình rút gọn:** công việc nhỏ (sửa văn bản, chỉnh CSS nhỏ, đổi một giá trị) không cần đủ 5 giai đoạn. Ghi rõ trong `TASKS.md` mục "Quy trình" là `Rút gọn` và nêu những giai đoạn được bỏ qua.

## 5. Nguyên tắc làm việc chung

1. Cả bốn AI tuân thủ `AGENTS.md` và các quy định trong `AI_TEAM/`.
2. Mọi thông tin phối hợp phải được ghi vào các tệp quản lý dùng chung.
3. Không tự ý làm việc chưa được giao hoặc chưa được phê duyệt.
4. Không để nhiều AI cùng sửa một tệp khi chưa phối hợp. Dùng mục "Khóa tệp" trong `TASKS.md` để báo tệp đang được sửa (cơ chế chi tiết: mục 12).
5. Trước khi sửa mã nguồn, kiểm tra trạng thái hiện tại của tệp và thay đổi gần nhất (`git status`, `git diff`, `git log --oneline -10`; chi tiết: mục 13).
6. Không tự ý đổi kiến trúc hoặc cấu trúc dự án ngoài phạm vi nhiệm vụ.
7. Mọi thay đổi mã nguồn phải được ghi trong `CHANGELOG.md` (và theo `AGENTS.md`, mục "Nhật ký thay đổi").
8. Phản biện và đề xuất cải thiện ghi vào `DISCUSSION.md` (mang tính chủ đề, kiến trúc) hoặc `CODE_REVIEW.md` (gắn với tệp/đoạn code cụ thể).
9. Khi bất đồng, ghi lại các phương án và lý do lựa chọn, không ghi đè ý kiến của nhau. Quyết định cuối cùng thuộc về người dùng; Claude tổng hợp để trình.
10. Chỉ người dùng có quyền xác nhận cuối cùng và chuyển nhiệm vụ sang `DONE`. Claude (hoặc AI khác) có thể kiểm tra kết quả thực tế, đánh giá mức độ hoàn thành và đề xuất `DONE`, nhưng phải chờ người dùng xác nhận; không đề xuất `DONE` khi chưa kiểm tra kết quả thực tế.
11. Không xóa lịch sử trao đổi hoặc lịch sử thay đổi; chỉ thêm mục mới (append-only). Các ngoại lệ có kiểm soát (gồm việc lưu trữ và thay nội dung đã archive bằng con trỏ) chỉ theo mục 7 và mục 15.2; đính chính theo mục 11 không phải là ngoại lệ.
12. Ưu tiên tính nhất quán, an toàn và khả năng khôi phục mã nguồn.
13. Không tự commit, push, deploy hoặc đổi cấu hình dịch vụ bên ngoài nếu người dùng chưa yêu cầu.
14. Không tạo API key, không xin mật khẩu/token. Nếu hết quota Free thì dừng và báo người dùng.

## 6. Quy trình bàn giao

### Khi BẮT ĐẦU một lượt làm việc (mọi AI)

1. Đọc `AGENTS.md`.
2. Chạy `git status` và `git log --oneline -10`; đối chiếu nhánh hiện tại với trường "Nhánh" của nhiệm vụ (mục 13.5, 13.7).
3. Đọc `TASKS.md` (nhiệm vụ của mình, mục "Khóa tệp"), mục mới nhất của `CHANGELOG.md`, và các mục `OPEN` liên quan trong `DISCUSSION.md` / `CODE_REVIEW.md` (xem mục 15.3).
4. Đọc ghi chú bàn giao của AI trước đó. Nếu tệp cần sửa đã có thay đổi mới từ AI khác, đọc và hiểu thay đổi đó trước.
5. Nếu sắp sửa mã nguồn: kiểm tra đủ điều kiện ở mục 16.3, ghi khóa tệp vào `TASKS.md` và chuyển nhiệm vụ sang `IN_PROGRESS`.

### Khi KẾT THÚC một lượt làm việc (mọi AI)

1. Cập nhật trạng thái nhiệm vụ trong `TASKS.md` (làm xong thì chuyển `REVIEW`; chỉ người dùng chuyển `DONE`), gỡ khóa tệp.
2. Thêm mục vào `CHANGELOG.md` (và `AGENTS.md` mục "Nhật ký thay đổi" nếu có sửa code, theo quy định hiện hành).
3. Ghi **phiếu bàn giao** (mẫu bên dưới) vào cuối nhiệm vụ trong `TASKS.md`.
4. Ghi phát hiện review vào `CODE_REVIEW.md`, vấn đề cần bàn vào `DISCUSSION.md`.

**Ghi chú bổ sung 14/12/2026 (lượt 18; các bước ngay trên được giữ nguyên làm lịch sử):** câu "làm xong thì chuyển `REVIEW`" ở bước 1 phần "Khi KẾT THÚC" không còn là quy định hiện hành về chuyển trạng thái. Quy định hiện hành nằm ở mục 13.9 (đoạn bổ sung lượt 17 và lượt 18) và là căn cứ khi có nội dung khác nhau: AI được giao chuyển nhiệm vụ của mình sang `COMPLETED` sau khi hoàn tất và bàn giao; Claude kiểm tra kết quả bàn giao, sau đó chuyển sang `REVIEW` nếu nhiệm vụ đã sẵn sàng để đánh giá; người dùng quyết định `ACCEPTED`, AI không được tự xác nhận thay người dùng. Các việc còn lại ở bước 1 (gỡ khóa tệp) và bước 2–4 vẫn áp dụng. Khi bàn giao chưa đạt yêu cầu: xem mục 13.9, đoạn bổ sung lượt 18.

### Mẫu phiếu bàn giao

```markdown
**Bàn giao [Mã nhiệm vụ] · [AI giao] → [AI nhận] · DD/MM/YYYY HH:MM**
- Đã làm:
- Tệp đã đọc/sửa:
- Tình trạng Git (nhánh hiện tại; từng tệp đã thay đổi: chưa commit / đã commit):
- Khóa tệp đã giải phóng (hoặc còn giữ và lý do):
- Kiểm thử đã chạy (và kết quả):
- Vấn đề đã phát hiện:
- Việc chưa xong:
- Cần AI tiếp theo xử lý:
```

## 7. Quy ước chung cho mọi tệp

- Ngôn ngữ: tiếng Việt. Tên tệp, tên hàm, thuật ngữ kỹ thuật giữ nguyên.
- Ngày giờ: `DD/MM/YYYY HH:MM` (giờ Việt Nam). Nếu AI không biết giờ chính xác, ghi `DD/MM/YYYY` và ghi chú "không rõ giờ"; không bịa giờ.
- Tên AI viết thống nhất: `Claude`, `Codex`, `Antigravity`, `Grok Build`. Người dùng ghi là `Người dùng`.
- **Nguyên tắc append-only:** nội dung lịch sử (mục nhật ký, phiếu bàn giao, mục `CHANGELOG.md`, nội dung thảo luận và phát hiện đã ghi) **không được tự ý sửa hoặc xóa**; chỉ **thêm mục mới**. Cần đính chính thông tin lịch sử thì chỉ bổ sung ghi chú đính chính theo mục 11.
- **Ngoại lệ được phép (có kiểm soát):**
  1. Cập nhật **trạng thái** của nhiệm vụ và vấn đề (thảo luận, phát hiện review) theo đúng quy trình tương ứng (mục 10; `TASKS.md`, `DISCUSSION.md`, `CODE_REVIEW.md`).
  2. Cập nhật **hàng khóa tệp** của chính AI đang giữ khóa, theo mục 12.3.
  3. **Thay nội dung đã archive bằng con trỏ**, chỉ sau khi hoàn thành quy trình archive (mục 15.2) và có sự cho phép của người dùng. Việc này không phải đính chính và không dùng để sửa thông tin sai.
- **Trường hiện hành và dữ liệu lịch sử trong `TASKS.md`:**
  - **Trường hiện hành** (Trạng thái, Kết quả, Ghi chú, Cập nhật, bảng "Tổng quan nhanh") được cập nhật tại chỗ theo quyền hạn ở mục 10 và mục 16; mỗi lần cập nhật phải có dòng nhật ký.
  - **Dữ liệu lịch sử** (nhật ký trạng thái, phiếu bàn giao, ghi chú đính chính và các nội dung ghi nhận lịch sử khác) tuân thủ append-only.
  - Hai trường **Nhánh** và **Phạm vi chỉnh sửa** không được tự ý thay đổi theo cách làm mở rộng quyền hạn của AI. Mọi thay đổi ảnh hưởng đến nhánh làm việc hoặc phạm vi được phép chỉnh sửa chỉ có hiệu lực khi có sự phê duyệt phù hợp của người dùng (mục 13.5, 16.3) và phải ghi vào nhật ký trạng thái.
  - Cập nhật trường hiện hành **không** phải là quyền tự ý thay đổi nhiệm vụ, phạm vi công việc hoặc quyền hạn đã được phê duyệt.
- **Nhật ký bắt buộc:** mọi lần cập nhật trạng thái phải có nhật ký ghi nhận **thời điểm, AI thực hiện và nội dung thay đổi** (ví dụ nhật ký trạng thái của nhiệm vụ, "Nhật ký cập nhật" của thảo luận hoặc phát hiện).
- Mỗi AI chỉ ký tên cho nội dung của chính mình.

## 8. Cách dùng với người dùng

Người dùng giao việc cho từng AI riêng lẻ. Khi mở một AI mới, hãy nhắc: *"Đọc `AGENTS.md` và `AI_TEAM/README.md`, rồi kiểm tra `AI_TEAM/TASKS.md` trước khi làm."* Claude là điểm tổng hợp khi người dùng muốn biết tình hình chung.

## 9. Token Optimization & Cost Management

Mục tiêu: giảm token tiêu thụ và chi phí sử dụng các AI mà **không làm giảm chất lượng công việc**. Mỗi nền tảng có hạn mức và cách tính phí riêng; không giả định các nền tảng giống nhau.

### 9.1 Phân công và chọn AI/model

- Chỉ giao nhiệm vụ cho những AI **thực sự cần thiết**. Không mặc định dùng cả bốn AI cho mọi nhiệm vụ.
- Chọn AI và model theo độ phức tạp của nhiệm vụ:

| Độ phức tạp | Ví dụ | Cách làm |
|---|---|---|
| Đơn giản | Sửa chữ, chỉnh CSS nhỏ, đổi một giá trị | Một AI, model/mức suy luận thấp, quy trình rút gọn |
| Trung bình | Sửa lỗi trong một vài tệp, thêm tính năng nhỏ | AI chính phù hợp, thêm một lượt kiểm tra khi cần |
| Phức tạp | Nhiều tệp, đổi kiến trúc, lỗi khó tìm | Model/mức suy luận cao hơn, quy trình đầy đủ |

- Không dùng mức suy luận cao nhất cho mọi nhiệm vụ; chỉ nâng lên khi độ phức tạp đòi hỏi.
- **Không yêu cầu nhiều AI làm trùng một việc** nếu không có mục đích rõ ràng (đánh giá độc lập hoặc đối chiếu kết quả). Khi cần đánh giá chéo, ghi lý do vào nhiệm vụ trong `TASKS.md`.

### 9.2 Tối ưu ngữ cảnh

- Chỉ đọc những tệp **liên quan** đến nhiệm vụ; không đọc lại toàn bộ dự án khi không cần.
- Ưu tiên đọc **phần thay đổi (diff)** (`git diff`, `git log`) thay vì đọc lại toàn bộ mã nguồn.
- Hạn chế lặp lại thông tin đã có trong `AGENTS.md` và `AI_TEAM/`; dẫn mã tham chiếu (T-xxx, D-xxx, R-xxx) hoặc tên tệp thay vì chép lại.
- Chỉ đọc phần cần thiết của tệp nhật ký: bảng "Tổng quan nhanh" (`TASKS.md`, `CODE_REVIEW.md`), mục mới nhất, các mục đang `OPEN`.

### 9.3 Báo cáo, trao đổi và bàn giao

- Ngắn gọn nhưng **đầy đủ thông tin cần thiết** để AI tiếp theo làm tiếp được (theo mẫu phiếu bàn giao ở mục 6).
- Nêu tên tệp và vị trí thay đổi thay vì chép nguyên code hoặc log dài.
- Không yêu cầu AI phân tích lại công việc đã hoàn thành nếu không có lý do cụ thể; nếu có, ghi lý do.

### 9.4 Số liệu token và chi phí

- **Không suy đoán hoặc bịa số liệu** token và chi phí.
- Chỉ ghi nhận mức sử dụng khi nền tảng **cung cấp dữ liệu thực tế**, kèm AI, nhiệm vụ và nguồn số liệu; ghi ngắn vào mục "Ghi chú" của nhiệm vụ trong `TASKS.md`.
- Nền tảng không cung cấp số liệu thì không ghi gì và không tốn công thống kê thêm.

### 9.5 Giới hạn: không đánh đổi chất lượng

Tối ưu tài nguyên **không được** làm giảm chất lượng code, độ chính xác, khả năng bảo trì và kiểm thử. Không bỏ qua bước kiểm tra quan trọng chỉ để tiết kiệm token. Với nhiệm vụ phức tạp, ưu tiên chất lượng; khi hai mục tiêu xung đột, chất lượng được ưu tiên. Nguyên tắc bắt buộc về chất lượng khi tối ưu token: xem mục 15.6.

## 10. Quyền cập nhật và quản lý nhiệm vụ

- **AI được giao nhiệm vụ** có quyền cập nhật trạng thái (`TODO`, `IN_PROGRESS`, `REVIEW`, `BLOCKED`), kết quả, ghi chú, nhật ký trạng thái và phiếu bàn giao của **chính nhiệm vụ đó** trong `TASKS.md`.
- **Claude** chịu trách nhiệm điều phối, theo dõi và tổng hợp tiến độ toàn hệ thống: tạo và phân công nhiệm vụ, cập nhật bảng "Tổng quan nhanh" cho khớp với nội dung từng nhiệm vụ.
- Mỗi AI chỉ cập nhật nội dung thuộc phạm vi nhiệm vụ của mình. AI **không tự ý thay đổi nhiệm vụ, kết quả hoặc dữ liệu làm việc của AI khác** nếu chưa được phân công hoặc cho phép. Việc phân công hoặc cho phép được ghi trong nhiệm vụ tương ứng ở `TASKS.md`.
- **Chỉ người dùng** có quyền chuyển nhiệm vụ sang `DONE`.

**Quyền thực hiện khác quyền nghiệm thu.** AI được báo cáo công việc đã hoàn thành về mặt kỹ thuật (chuyển nhiệm vụ sang `REVIEW`, ghi kết quả và các kiểm tra đã chạy) nhưng không được tự xác nhận nhiệm vụ đã hoàn thành chính thức. Nghiệm thu thuộc về người dùng. Các loại quyền khác (đọc repository, sửa tài liệu `AI_TEAM/`, sửa mã nguồn, thao tác Git) được phân biệt ở mục 16.

**Cập nhật 14/12/2026 (bổ sung):** AI được giao có thêm quyền đặt trạng thái `COMPLETED` (đã hoàn thành chỉnh sửa); `ACCEPTED` (người dùng chấp nhận kết quả) và `DONE` chỉ do người dùng quyết định. Chi tiết: mục 13.9, nguyên tắc 6.

**Bổ sung ngày 14/12/2026 (lượt 17):** quyền đặt `REVIEW` do Claude (Project Coordinator & Analyst) đảm nhận sau khi kiểm tra kết quả bàn giao; AI được giao tự đặt `COMPLETED` cho nhiệm vụ của mình. Khi khác với câu ngay trên, đoạn này là căn cứ. Xem mục 13.9, đoạn bổ sung lượt 17.

## 11. Đính chính thông tin lịch sử

- Khi phát hiện thông tin lịch sử sai hoặc lỗi thời, AI **chỉ bổ sung ghi chú đính chính**, không viết lại, sửa hay xóa nội dung cũ.
- Ghi chú đính chính đặt ở cuối phiếu bàn giao mới nhất của nhiệm vụ liên quan (và ghi vào `CHANGELOG.md` nếu có thay đổi thực tế).
- Mọi đính chính phải ghi rõ: **nội dung cần sửa**, **thông tin chính xác**, **thời điểm và cách xác minh**, **tài liệu liên quan**.
- **Đính chính khác archive.** Đính chính chỉ bổ sung ghi chú; không bao giờ sửa, xóa hay thay nội dung cũ bằng con trỏ, và mục này không có ngoại lệ nào. Archive là quy trình lưu trữ riêng, có kiểm soát, do người dùng cho phép và theo mục 15.2 (mục 7); không được dùng để sửa hay che thông tin sai. Bản lưu trữ trong `ARCHIVE/` cũng không được sửa: cần đính chính nội dung đã archive thì bổ sung ghi chú đính chính theo mục này, dẫn tới mã và đường dẫn lưu trữ.

```markdown
**Đính chính · [AI] · DD/MM/YYYY HH:MM**
- Nội dung cần sửa: [tài liệu, mục, nội dung bị sai hoặc lỗi thời]
- Thông tin chính xác:
- Xác minh (thời điểm, cách xác minh):
- Tài liệu liên quan: [D-xxx, mục CHANGELOG, ...]
```

## 12. Khóa tệp và xử lý xung đột

### 12.1 Nguyên tắc

- Không chỉnh sửa tệp hoặc phạm vi đang được AI khác khóa (hàng `ACTIVE` trong bảng "Khóa tệp" của `TASKS.md`). Cần sửa thì ghi vào `DISCUSSION.md` để phối hợp và chờ.
- Mặc định khóa **cả tệp** để tránh ghi đè lẫn nhau. Chỉ khóa theo phạm vi nhỏ hơn (ví dụ một hàm) khi các AI đã thống nhất trong `DISCUSSION.md`.
- Tệp `AI_TEAM/` dùng chung: khi nhiều AI hoạt động đồng thời, cũng đăng ký khóa như tệp mã nguồn (xem mục 5, quy tắc 4).

### 12.2 Thông tin của một khóa

Mỗi hàng trong bảng "Khóa tệp" gồm: **AI giữ khóa**, **tệp/phạm vi**, **mã nhiệm vụ**, **thời điểm bắt đầu**, **trạng thái** (`ACTIVE` hoặc `RELEASED`), **thời điểm giải phóng**.

### 12.3 Đăng ký, cập nhật, giải phóng

1. **Đăng ký (trước khi sửa tệp mã nguồn):** đọc bảng khóa; nếu có hàng `ACTIVE` trùng tệp/phạm vi thì dừng. Chỉ đăng ký khóa cho tệp nằm trong phạm vi chỉnh sửa đã phê duyệt của nhiệm vụ (mục 16.3); không dùng khóa để mở rộng phạm vi. Nếu không trùng khóa nào, **thêm** một hàng mới (không ghi đè hàng của AI khác) với trạng thái `ACTIVE`, cột giải phóng để `—`. Hàng giữ chỗ ban đầu được thay bằng hàng khóa thực đầu tiên.
2. **Cập nhật:** muốn mở rộng tệp/phạm vi khóa (vẫn nằm trong phạm vi chỉnh sửa đã phê duyệt, mục 16.3) thì kiểm tra không trùng khóa khác, sửa cột "Tệp/phạm vi" của hàng mình và ghi một dòng vào nhật ký trạng thái của nhiệm vụ. Nếu cần vượt phạm vi đã phê duyệt thì dừng và báo cáo (mục 16.3).
3. **Giải phóng:** khi xong việc **hoặc khi kết thúc lượt làm việc** (kể cả nhiệm vụ chưa xong), đổi hàng của mình sang `RELEASED` và điền thời điểm giải phóng. Việc dở dang ghi trong phiếu bàn giao.
4. Hàng `RELEASED` giữ nguyên làm lịch sử, không xóa, và được giữ lại trong `TASKS.md` cùng lịch sử của nhiệm vụ liên quan. **Không tự ý archive riêng từng hàng khóa.** Khi nhiệm vụ chứa các hàng đó đủ điều kiện archive và được người dùng cho phép, toàn bộ lịch sử nhiệm vụ, gồm cả lịch sử khóa tệp, được lưu trữ nguyên văn theo mục 15.2. Phiếu bàn giao phải có dòng "Khóa tệp đã giải phóng" để kiểm tra không bỏ sót.
5. Ngày giờ theo mục 7; không biết giờ thì ghi "không rõ giờ".

**Ngoại lệ append-only đối với hàng khóa (mục 7):** việc cập nhật hàng khóa của **chính AI đang giữ khóa** là ngoại lệ được phép. AI chỉ được:

- cập nhật phạm vi khóa của chính mình theo điều kiện ở bước 2;
- chuyển khóa của mình từ `ACTIVE` sang `RELEASED`;
- bổ sung thời điểm giải phóng và ghi nhật ký trạng thái tương ứng vào nhiệm vụ (thời điểm, AI, nội dung thay đổi).

Không được sửa các cột khác của hàng (AI giữ khóa, mã nhiệm vụ, thời điểm bắt đầu). **Không được sửa hoặc giải phóng khóa của AI khác** (xem 12.4).

### 12.4 Khóa bị bỏ quên

- **Không tự ý giải phóng khóa của AI khác.**
- Nếu một hàng `ACTIVE` còn tồn tại sau khi chủ khóa đã kết thúc lượt (đã có phiếu bàn giao hoặc không còn hoạt động) mà chưa `RELEASED`, **Claude** kiểm tra và ghi đề xuất xử lý vào `DISCUSSION.md`, rồi chờ người dùng quyết định. Không thay đổi trạng thái khóa trước khi có quyết định.
- AI khác phát hiện khóa nghi bị bỏ quên thì báo cho Claude hoặc người dùng qua `DISCUSSION.md`.

### 12.5 Khi phát hiện xung đột

Xung đột gồm: tệp bị sửa bởi AI khác trong lúc mình làm, hoặc hai AI cùng sửa một tệp.

1. **Dừng chỉnh sửa** tệp đó.
2. Kiểm tra `git diff` (và `git status`), đối chiếu bảng khóa, nhật ký trạng thái và `CHANGELOG.md` để xác định thay đổi nào của ai.
3. **Không ghi đè, hoàn nguyên hoặc xóa** thay đổi của AI khác.
4. Ghi vấn đề và các phương án vào `DISCUSSION.md`. Chỉ tiếp tục sau khi đã xác định và thống nhất phương án (người dùng quyết định khi có bất đồng).

## 13. Quy định Git và bảo vệ nhánh `main`

### 13.1 Một working tree chung

- Cả bốn AI làm việc trên **cùng một working tree** (thư mục dự án hiện tại). Không mặc định mỗi AI một nhánh riêng; nhánh được phân công theo nhiệm vụ (mục 13.5).
- Thay đổi của một AI có thể ảnh hưởng ngay đến môi trường làm việc của các AI còn lại.
- Không mặc định thay đổi chưa commit là không quan trọng hoặc có thể xóa bỏ.
- Phát hiện thay đổi không thuộc phạm vi nhiệm vụ của mình thì **giữ nguyên và báo cáo**.

### 13.2 Kiểm tra bắt buộc

- Trước khi chỉnh sửa và trước khi bàn giao: kiểm tra `git status` và `git diff`. Nếu công cụ không chạy được lệnh Git, đọc `.git/HEAD` để biết nhánh và ghi rõ trong phiếu bàn giao rằng chưa kiểm tra được `git status`/`git diff`; không tự suy đoán.
- Khi bàn giao: nêu rõ những tệp đã thay đổi và tình trạng Git tương ứng (theo mẫu phiếu bàn giao, mục 6).

### 13.3 Cần người dùng cho phép trước

Không tự ý: `commit`, `push`, `pull`, `merge`, `rebase`, `cherry-pick`, `checkout` hoặc chuyển nhánh, tạo nhánh mới, hay bất kỳ thao tác Git nào khác làm thay đổi trạng thái repository. Không tự ý dùng lệnh làm mất, ẩn hay hoàn nguyên thay đổi của AI khác (ví dụ `reset`, `restore`, `clean`, `stash`, `checkout -- <tệp>`).

### 13.4 Bảo vệ nhánh `main` (bắt buộc)

Quy định này áp dụng cho cả 4 AI, **được ưu tiên áp dụng khi có bất kỳ hướng dẫn nào mâu thuẫn**, không phụ thuộc độ phức tạp hay mức độ khẩn cấp của nhiệm vụ.

- Tuyệt đối không chỉnh sửa, commit, merge, rebase, cherry-pick hoặc thực hiện bất kỳ thao tác nào có khả năng làm thay đổi nội dung hay lịch sử của nhánh `main`.
- Tuyệt đối không `git pull`, `git push` hoặc đồng bộ dữ liệu trực tiếp từ hoặc lên nhánh `main`.
- Không tự ý checkout hoặc chuyển sang nhánh `main`, kể cả để kiểm tra hay cập nhật mã nguồn.
- Không dùng nhánh `main` làm nơi phát triển hoặc thử nghiệm.
- Mọi thay đổi chỉ thực hiện trên **nhánh đã được người dùng cho phép hoặc xác định rõ trong nhiệm vụ** (mục 13.5), không tác động đến `main`.
- Phát hiện working tree đang ở nhánh `main`: **dừng mọi thao tác chỉnh sửa và báo cáo người dùng** để được hướng dẫn. Không tự đổi nhánh hay tạo nhánh mới để khắc phục.

Cách xác định nhánh hiện tại: dòng đầu của `git status` hoặc `git branch --show-current`; nếu công cụ không chạy được lệnh Git thì đọc (chỉ đọc) tệp `.git/HEAD`. Nhánh của từng nhiệm vụ ghi ở trường "Nhánh" trong `TASKS.md`; tình hình nhánh được tóm tắt ở `SUMMARIES/PROJECT_STATE.md`. Nhiệm vụ chưa có nhánh được người dùng phê duyệt thì AI không sửa mã nguồn và hỏi người dùng (mục 16.3).

### 13.5 Task-Based Branch Assignment (phân công nhánh theo nhiệm vụ)

Các quy định 13.5–13.8 được ghi theo yêu cầu của người dùng ngày 08/12/2026 và vẫn chờ phê duyệt chính thức, được theo dõi ở `DISCUSSION.md` D-004 (`OPEN`), **trừ phần "Bảo vệ `custom`" của mục 13.6**: phần này đã được người dùng đọc và trực tiếp phê duyệt ngày 11/12/2026. Việc phê duyệt chỉ áp dụng cho nội dung bảo vệ nhánh `custom`; bảng vai trò các nhánh và phần "Điều kiện tích hợp vào `custom`" của mục 13.6 vẫn chờ phê duyệt theo D-004, và các tham chiếu trong phần bảo vệ tới điều kiện tích hợp hoặc mục 13.7 không kéo theo phê duyệt các nội dung đó. Nội dung tại mục 13.5, 13.7 và 13.8 vẫn chờ quyết định tương ứng. Trong lúc chờ, các hạn chế an toàn ở 13.3, 13.4 và quy định bảo vệ `custom` ở 13.6 tiếp tục áp dụng đầy đủ.

**Cập nhật phê duyệt ngày 12/12/2026 (bổ sung; đoạn dẫn nhập ngay trên được giữ nguyên làm lịch sử, khi hai đoạn khác nhau thì khối này là căn cứ):** ngày 12/12/2026 người dùng chính thức phê duyệt **mô hình Task-Based Branch Assignment** (xem `SUMMARIES/DECISIONS.md`, `DISCUSSION.md` D-004, vẫn `OPEN`). Phân biệt như sau:

- **Đã phê duyệt (mô hình):** (1) nhánh gắn với nhiệm vụ, không gắn với AI; không cố định hay mặc định mỗi AI một nhánh riêng; (2) Claude đề xuất nhánh cho từng nhiệm vụ dựa trên nội dung, phạm vi và mức độ độc lập, ghi vào trường "Nhánh"; (3) trường "Nhánh" có hai trạng thái "Đề xuất" và "Đã phê duyệt"; chỉ người dùng phê duyệt; AI chỉ làm việc trên nhánh người dùng cho phép hoặc xác định rõ trong nhiệm vụ; (4) tạo nhánh, chuyển nhánh và mọi thao tác Git làm thay đổi trạng thái repository phải được người dùng cho phép trước (trùng với 13.3).
- **Giới hạn của phê duyệt mô hình:** không phải phê duyệt một nhánh cụ thể cho một nhiệm vụ cụ thể, và không cho AI quyền sửa mã nguồn. Quyền sửa mã nguồn vẫn gắn đồng thời với mã nhiệm vụ, nhánh đã phê duyệt, AI được giao và phạm vi chỉnh sửa cụ thể (quyết định ngày 09/12/2026; mục 16.3).
- **Vẫn chờ phê duyệt (không nằm trong phê duyệt ngày 12/12/2026):** bảng vai trò từng nhánh ở mục 13.6 và bảng "Gợi ý phân nhóm" bên dưới (loại nhiệm vụ gắn với nhánh đề xuất); phần "Điều kiện tích hợp vào `custom`" của mục 13.6; quy trình quản lý nhánh cho thay đổi tài liệu `AI_TEAM/` và quyền commit (mục 13.7, D-004); cơ chế khóa tệp và việc nhiều AI làm tuần tự trên cùng một nhánh (mục 12); cách phê duyệt "Phạm vi chỉnh sửa" (mục 16.3); Git Worktree (mục 13.8); và các quy trình chi tiết khác của mục 13.5 mà bốn ý đã phê duyệt không nêu (gồm việc Claude đánh giá nhánh riêng cho nhiệm vụ triển khai song song). Phần "Bảo vệ `custom`" của mục 13.6 đã được phê duyệt riêng ngày 11/12/2026 và giữ nguyên; các hạn chế an toàn ở 13.3, 13.4 tiếp tục áp dụng đầy đủ.

**Cập nhật 14/12/2026 (bổ sung):** mục 13.9 ghi nhận thêm các nội dung đã phê duyệt ngày 14/12/2026 về nhánh `feature/ai-team-docs` và quy trình chỉnh sửa tài liệu; với các nội dung đó, đoạn dẫn nhập và khối 12/12/2026 ngay trên được giữ nguyên làm lịch sử, mục 13.9 là căn cứ.

- **Nhánh gắn với nhiệm vụ, không gắn với AI.** Không cố định mỗi AI một nhánh và không mặc định mỗi AI có nhánh riêng.
- **Claude đề xuất nhánh** cho từng nhiệm vụ dựa trên nội dung, phạm vi và mức độ độc lập của nhiệm vụ, ghi vào trường "Nhánh" của nhiệm vụ trong `TASKS.md`.
- Trường "Nhánh" có hai trạng thái: **Đề xuất** (chưa có hiệu lực, AI chưa được sửa mã nguồn) và **Đã phê duyệt** (ghi rõ người dùng cho phép và ngày). **AI chỉ được làm việc trên nhánh đã được người dùng cho phép hoặc đã được xác định rõ trong nhiệm vụ.** Chỉ Claude ghi/điều chỉnh đề xuất; chỉ người dùng phê duyệt. Quyền sửa mã nguồn còn gắn với mã nhiệm vụ, AI được giao và phạm vi chỉnh sửa cụ thể; phê duyệt một nhánh **không** đồng nghĩa AI được tự do chỉnh sửa toàn bộ mã nguồn trên nhánh đó (mục 16.3).
- Gợi ý phân nhóm:

| Loại nhiệm vụ | Nhánh đề xuất |
|---|---|
| Sửa lỗi, phát triển tính năng mới | `feature/fix_update` |
| Phát triển, chỉnh sửa giao diện | `feature/giaodien` |
| Độc lập hoặc phạm vi thay đổi lớn | Nhánh riêng do Claude đề xuất, gợi ý dạng `feature/T-xxx-ten-ngan` (ví dụ `feature/T-004-quan-ly-sach`) |
| Tích hợp, triển khai | `custom`, chỉ theo 13.6 |

- **Nhiều AI trên cùng một nhánh** được phép nếu làm **tuần tự**, phạm vi chỉnh sửa được chia rõ và cơ chế khóa tệp (mục 12) được áp dụng đầy đủ.
- Nhiệm vụ cần triển khai **song song** và có nguy cơ xung đột: Claude đánh giá khả năng dùng nhánh riêng cho từng nhiệm vụ và ghi đề xuất vào `DISCUSSION.md`.
- Tạo nhánh mới, chuyển nhánh và mọi thao tác Git làm thay đổi trạng thái repository **phải được người dùng cho phép trước** (mục 13.3).

### 13.6 Vai trò các nhánh hiện tại

Nguồn: mô tả của người dùng ngày 08/12/2026. Vai trò các nhánh chưa được đối chiếu với lịch sử repository.

| Nhánh | Vai trò | Quy tắc |
|---|---|---|
| `main` | Nhánh chính | Bảo vệ nghiêm ngặt theo 13.4; không AI nào được chỉnh sửa hay thao tác làm thay đổi |
| `custom` | Tích hợp tính năng từ các nhánh con; hiện dùng để hiển thị website | Chỉ tích hợp và triển khai. Không AI nào tự ý chỉnh sửa trực tiếp, merge hay đưa thay đổi vào nhánh này |
| `feature/fix_update` | Sửa lỗi và phát triển tính năng mới | Dùng cho nhóm việc tương ứng theo 13.5 |
| `feature/giaodien` | Phát triển và chỉnh sửa giao diện | Dùng cho nhóm việc tương ứng theo 13.5 |
| Nhánh con tương lai | Theo nhu cầu phát triển | Claude đề xuất, người dùng phê duyệt |

**Điều kiện tích hợp vào `custom`:** (1) thay đổi đã trải qua kiểm tra cần thiết, phù hợp phạm vi nhiệm vụ (mục 14); (2) người dùng cho phép rõ ràng cho lần tích hợp đó. Thiếu một trong hai thì không tích hợp.

**Bảo vệ `custom`:**

- Không AI nào tự ý chỉnh sửa trực tiếp, commit, merge, rebase, cherry-pick, pull, push hay đưa thay đổi vào `custom`. Chỉ thực hiện khi người dùng cho phép rõ ràng cho lần tích hợp hoặc thao tác đó, và sự cho phép không kế thừa sang lần sau.
- Không tự ý chuyển sang `custom` hoặc rời khỏi `custom` bằng checkout (mục 13.7).
- Khi working tree đang ở `custom`, AI không sửa mã nguồn (mục 13.7); chỉ chỉnh sửa tài liệu `AI_TEAM/` khi người dùng yêu cầu rõ và tránh thay đổi không cần thiết.
- Khác với `main` (cấm tuyệt đối, mục 13.4), việc tích hợp vào `custom` có thể được người dùng cho phép nhưng chỉ theo điều kiện trên.

### 13.7 Chuyển nhánh trong working tree chung

- Cả bốn AI dùng chung một working tree, nên chuyển nhánh làm đổi toàn bộ tệp đang làm việc và ảnh hưởng ngay đến AI khác.
- **Không tự ý chuyển nhánh; không chuyển nhánh khi AI khác đang thực hiện nhiệm vụ** (còn khóa `ACTIVE` hoặc nhiệm vụ `IN_PROGRESS` của AI khác). Việc chuyển nhánh chỉ thực hiện khi người dùng cho phép.
- Trước khi sửa mã nguồn, nhánh hiện tại của working tree phải trùng với nhánh đã phê duyệt của nhiệm vụ. Nếu không trùng (kể cả đang ở `custom` hoặc `main`), **dừng và báo cáo người dùng**, không tự chuyển nhánh.
- Ưu tiên hiện tại: phối hợp **tuần tự** kết hợp khóa tệp. Bảng khóa áp dụng cho working tree chung, không phụ thuộc nhánh.
- Tài liệu `AI_TEAM/` nằm trong repository nên cũng thuộc phạm vi quy định này. Cách xử lý nhánh cho thay đổi tài liệu đang chờ người dùng quyết định ở D-004; trong lúc chờ, chỉ chỉnh sửa tài liệu `AI_TEAM/` khi người dùng yêu cầu rõ trong lượt làm việc, tránh thay đổi không cần thiết, và không hoàn nguyên hay di chuyển các thay đổi tài liệu hiện có khi chưa được người dùng cho phép.
- **Cập nhật 14/12/2026 (bổ sung; bullet ngay trên được giữ nguyên làm lịch sử):** nhánh cho tài liệu `AI_TEAM/` là `feature/ai-team-docs`, và việc chỉnh sửa tài liệu thực hiện theo mục 13.9 (nhiệm vụ được giao và người dùng xác nhận trước, một AI ghi tại một thời điểm, khóa tệp, thao tác Git do người dùng). Các phần còn lại của mục 13.7 chưa thay đổi.

### 13.8 Git Worktree (chỉ đề xuất, chưa triển khai)

- Trong tương lai có thể nghiên cứu Git Worktree để mỗi nhánh có một thư mục làm việc riêng, giúp nhiều AI triển khai song song an toàn hơn.
- **Chỉ đề xuất.** Không tạo worktree, không đổi cấu hình hay cách làm việc khi chưa có sự đồng ý của người dùng. Nếu cần đánh giá, Claude ghi vào `DISCUSSION.md`.
- **Cập nhật 14/12/2026 (bổ sung; nội dung trên được giữ nguyên làm lịch sử):** Git Worktree chưa cần thiết trong giai đoạn hiện tại (một working tree chung, làm tuần tự; mục 13.9) và không được triển khai.

### 13.9 Quản lý và phát triển tài liệu `AI_TEAM/` trên nhánh `feature/ai-team-docs`

Ghi nhận ngày 14/12/2026 theo yêu cầu của người dùng (`SUMMARIES/DECISIONS.md`, `DISCUSSION.md` D-004). Mục này bổ sung và không thay đổi các quy định đã được phê duyệt. Với các nội dung nêu ở đây, khi khác với đoạn dẫn nhập hoặc khối 12/12/2026 của mục 13.5, hoặc câu về tài liệu ở mục 13.7, mục 13.9 là căn cứ (các đoạn cũ được giữ nguyên làm lịch sử).

**Phân biệt trạng thái phê duyệt**

- **Đã phê duyệt trước đây, giữ nguyên:** bảo vệ `main` (mục 13.4); bảo vệ `custom` (mục 13.6, 11/12/2026); mô hình Task-Based Branch Assignment (12/12/2026); quyền sửa mã nguồn gắn đồng thời với mã nhiệm vụ, nhánh đã phê duyệt, AI được giao và phạm vi cụ thể (mục 16.3, 09/12/2026); bốn loại quyền (mục 16); chỉ người dùng chuyển `DONE` (mục 10). Nhánh `feature/ai-team-docs` do người dùng tạo từ `custom`.
- **Phê duyệt trong nhiệm vụ ngày 14/12/2026:** sáu nguyên tắc bên dưới. Git Worktree: chưa cần thiết trong giai đoạn hiện tại, không triển khai (mục 13.8).
- **Chưa ghi nhận thành quy định trong tài liệu, không được suy ra từ mục này:** các nội dung khác của bản tổng hợp D-004 ngày 13/12/2026 (người dùng cho biết đã phê duyệt trong trao đổi; bản tổng hợp chỉ có trong trao đổi), gồm vai trò từng nhánh và điều kiện, quyền hạn tích hợp vào `custom`, cơ chế đồng bộ tài liệu bằng Git Merge và xử lý xung đột, cách phê duyệt phạm vi chỉnh sửa mã nguồn (mục 16.3); quy trình tích hợp tài liệu sang nhánh khác mà người dùng nêu ngày 14/12/2026 (review, push lên Fork, Pull Request, merge vào `custom`; do người dùng thực hiện). Bảng "Gợi ý phân nhóm" và việc đề xuất nhánh riêng cho nhiệm vụ song song ở mục 13.5 cũng chưa được ghi nhận lại. D-004 vẫn `OPEN`.

**Sáu nguyên tắc (đã phê duyệt ngày 14/12/2026)**

1. **Nhánh quản lý tài liệu.** `feature/ai-team-docs` là nhánh quản lý tài liệu `AI_TEAM/`; tài liệu chỉ được chỉnh sửa chính thức trên nhánh này. Cả bốn AI có thể tham gia chỉnh sửa theo nhiệm vụ được giao; tệp nào do AI nào sửa theo phạm vi của nhiệm vụ (mục 15.5 vẫn là mặc định: Claude chịu trách nhiệm chính `SUMMARIES/`). Không tự ý tạo hoặc chuyển nhánh (mục 13.3). Khi cần sửa tài liệu mà working tree không ở nhánh này thì dừng và báo cáo người dùng, theo cách áp dụng mục 13.7.
2. **Phân công nhiệm vụ.** Claude điều phối, phân tích và phân công. Mỗi lượt chỉnh sửa tài liệu phải có mã nhiệm vụ, AI phụ trách, phạm vi tệp và nội dung cụ thể. Người dùng xác nhận phân công trước khi thực hiện; xác nhận chỉ có hiệu lực cho lượt và các tệp nêu rõ (mục 13.7).
3. **Chỉnh sửa tuần tự.** Mỗi thời điểm chỉ một AI được ghi vào working tree (cả tài liệu lẫn mã nguồn). Các AI khác được đọc, phân tích và review nhưng không được ghi đồng thời. Không tạo nhánh riêng cho từng AI (mục 13.5).
4. **Khóa tệp.** Dùng khóa logic trong `TASKS.md`, mục "Khóa tệp": ghi tệp, mã nhiệm vụ, AI phụ trách, thời điểm bắt đầu và trạng thái (mục 12.2). Mỗi lượt chỉnh sửa tài liệu đăng ký khóa trước khi sửa (kể cả khi chỉ một AI hoạt động) và giải phóng khi hoàn thành công việc. Không tự ý giải phóng khóa khi chưa xác minh trạng thái công việc; khóa của AI khác không được giải phóng (mục 12.4). Khóa logic không thay thế nguyên tắc 3.
5. **Quyền thao tác Git.** AI được chỉnh sửa tài liệu trong phạm vi nhiệm vụ đã được phê duyệt. AI không tự ý stage (`git add`), commit, push, pull, merge, rebase, cherry-pick hay thao tác Git làm thay đổi repository (mục 13.3, 16.4). Người dùng trực tiếp quyết định và thực hiện các thao tác Git. Cần thao tác khác thì đề xuất và chờ cho phép (từng thao tác, từng lần).
6. **Review và nghiệm thu.** Phân biệt ba trạng thái: `COMPLETED` (AI được giao đã hoàn thành chỉnh sửa trong phạm vi nhiệm vụ, đã giải phóng khóa và ghi phiếu bàn giao), `REVIEW` (chờ kiểm tra, đánh giá) và `ACCEPTED` (người dùng chấp nhận kết quả). `ACCEPTED` và `DONE` chỉ do người dùng quyết định; AI chỉ ghi nhận khi người dùng đã nói rõ, kèm ngày. Chấp nhận nội dung không đồng nghĩa với commit (thao tác Git thuộc người dùng, nguyên tắc 5) hoặc chuyển nhiệm vụ sang `DONE`. Cách áp dụng với quy định cũ: AI được giao được đặt `COMPLETED` và `REVIEW` (mục 10); các chỗ ghi AI báo hoàn thành kỹ thuật bằng `REVIEW` (mục 6, 10, 14; quyết định 08/12/2026) vẫn đúng về nguyên tắc AI không tự xác nhận hoàn thành; nhiệm vụ đang ở `REVIEW` trước ngày 14/12/2026 (T-001) giữ nguyên, không đổi hồi tố.

**Không thay đổi bởi mục này:** vai trò của bốn AI (mục 3); bảo vệ `main` và `custom`; mô hình Task-Based Branch Assignment; điều kiện sửa mã nguồn (mục 16.3); trạng thái T-001 (`REVIEW`) và D-004 (`OPEN`); `AGENTS.md`.

**Bổ sung ngày 14/12/2026 (lượt 17): quy định chuyển trạng thái `COMPLETED`, `REVIEW` và phạm vi áp dụng.** Người dùng đã xác nhận đồng ý với hai phương án do Claude đề xuất (phương án là đề xuất của AI; quy định dưới đây là quyết định của người dùng). Đoạn này làm rõ nguyên tắc 6 ngay trên; với các nội dung nêu ở đây, khi khác với câu "AI được giao được đặt `COMPLETED` và `REVIEW`" ở nguyên tắc 6, đoạn bổ sung 14/12/2026 ở mục 10, hoặc các chỗ ghi AI chuyển `REVIEW` khi xong (mục 6, 10, 14), thì đoạn này là căn cứ (các đoạn cũ được giữ nguyên làm lịch sử):

1. **Quyền chuyển trạng thái.** AI được giao nhiệm vụ tự chuyển nhiệm vụ của mình sang `COMPLETED` sau khi hoàn tất công việc và bàn giao kết quả. Claude, với vai trò Project Coordinator & Analyst, kiểm tra kết quả bàn giao và chuyển nhiệm vụ sang `REVIEW` khi nhiệm vụ đã sẵn sàng để đánh giá. Nếu Claude là AI trực tiếp thực hiện nhiệm vụ, Claude vẫn phải phân biệt rõ vai trò thực hiện (đặt `COMPLETED`) và vai trò điều phối (đặt `REVIEW`), và không được tự xem kết quả của mình là đã được người dùng nghiệm thu; cách áp dụng: nhật ký trạng thái ghi hai dòng riêng và nêu rõ vai trò trong từng dòng. Người dùng quyết định việc chấp nhận kết quả (`ACCEPTED`); AI không được tự ý xác nhận thay người dùng.
2. **Phạm vi áp dụng.** `COMPLETED` và `ACCEPTED` áp dụng chung cho tất cả nhiệm vụ được quản lý trong `TASKS.md`, gồm nhiệm vụ phát triển mã nguồn, kiểm thử, đánh giá và quản lý tài liệu; không giới hạn ở nhiệm vụ chỉnh sửa tài liệu `AI_TEAM/`. Không hồi tố với nhiệm vụ đã tồn tại trước khi quy định được bổ sung (ngày 14/12/2026; hiện chỉ có T-001): giữ nguyên trạng thái hiện có, đặc biệt T-001 giữ `REVIEW`.

**Bổ sung ngày 14/12/2026 (lượt 18): xử lý khi bàn giao chưa đạt yêu cầu và liên kết ở mục 6, 14.** Người dùng đã đồng ý với phương án xử lý hai vấn đề còn tồn tại sau lượt 17 (phương án do Claude nêu; quy định dưới đây là quyết định của người dùng ngày 14/12/2026, sau các quyết định ở lượt 16 và 17). Đoạn này bổ sung cho đoạn lượt 17; với các nội dung nêu ở đây, khi khác với các câu cũ ở mục 6, 10, 14 hoặc nguyên tắc 6, đoạn lượt 17 và đoạn này là căn cứ áp dụng hiện hành (các đoạn cũ được giữ nguyên làm lịch sử):

1. **Liên kết ở mục 6 và mục 14.** Mục 6 (bước 1 phần "Khi KẾT THÚC") và mục 14 (bullet về `REVIEW`) có ghi chú bổ sung ngày 14/12/2026 (lượt 18) dẫn tới mục này; nội dung cũ ở hai mục được giữ nguyên. Quy định hiện hành: AI được giao chuyển nhiệm vụ của mình sang `COMPLETED` sau khi hoàn tất và bàn giao; Claude kiểm tra kết quả bàn giao, sau đó chuyển sang `REVIEW` nếu nhiệm vụ đã sẵn sàng để đánh giá; người dùng quyết định `ACCEPTED`, AI không được tự xác nhận thay người dùng.
2. **Khi bàn giao chưa đạt yêu cầu.**
   - Khi Claude kiểm tra bàn giao và phát hiện thiếu sót, nhiệm vụ **chưa** được chuyển sang `REVIEW`.
   - Claude ghi rõ nội dung còn thiếu, lý do chưa đạt và yêu cầu bổ sung. Nơi ghi theo quy tắc hiện có (mục 5, quy tắc 8): `DISCUSSION.md`, hoặc `CODE_REVIEW.md` với phát hiện gắn với tệp/đoạn code cụ thể. Claude không sửa nội dung hay trạng thái của nhiệm vụ được giao cho AI khác.
   - AI được giao nhiệm vụ chịu trách nhiệm bổ sung và tự chuyển trạng thái nhiệm vụ của mình từ `COMPLETED` về `IN_PROGRESS`.
   - Sau khi hoàn tất bổ sung, AI phụ trách chuyển lại `COMPLETED` và bàn giao để Claude kiểm tra lần nữa.
   - Claude chỉ chuyển sang `REVIEW` khi kết quả bàn giao đã đáp ứng yêu cầu kiểm tra; nếu vẫn chưa đạt thì lặp lại quy trình trên.
   - Tóm tắt luồng trạng thái: `IN_PROGRESS` → `COMPLETED` (AI được giao) → đạt: `REVIEW` (Claude); chưa đạt: `IN_PROGRESS` (AI được giao) → `COMPLETED` (AI được giao) → Claude kiểm tra lại. `ACCEPTED` và `DONE` do người dùng quyết định.
3. **Giới hạn quyền.** AI chỉ được cập nhật trạng thái và nội dung của nhiệm vụ được giao cho mình. Claude thực hiện vai trò điều phối, kiểm tra và cập nhật trạng thái `REVIEW` theo quy định đã duyệt. Người dùng là người duy nhất có quyền quyết định `ACCEPTED` và chuyển nhiệm vụ sang `DONE`. Không bổ sung quyền cho AI khác sửa nhiệm vụ hoặc đổi trạng thái của nhiệm vụ không được giao cho mình.
4. **Không hồi tố.** Quy định này không hồi tố T-001 hay nhiệm vụ đã tồn tại trước ngày 14/12/2026; T-001 tiếp tục giữ `REVIEW`.

## 14. Kiểm thử và Code Review

- **Code Review** đánh giá tính đúng đắn, khả năng bảo trì, chất lượng và rủi ro tiềm ẩn của code.
- **Testing** xác minh hành vi thực tế của chương trình bằng cách thực thi và kiểm tra kết quả.
- Hai hoạt động **bổ trợ cho nhau, không thay thế nhau**. Code Review không thay thế kiểm thử thực tế.

Phân công giữ nguyên: **Codex** kiểm tra logic và chất lượng code; **Antigravity** kiểm thử chức năng và giao diện; **Grok Build** đánh giá kiến trúc, hiệu năng và rủi ro; **Claude** tổng hợp và đánh giá kết quả.

- Chỉ thực hiện những bước đánh giá thực sự cần thiết theo độ phức tạp của nhiệm vụ (xem mục 9.1).
- Không coi nhiệm vụ là hoàn thành chỉ vì code đã được viết hoặc đã được review. `REVIEW` nghĩa là đã làm xong về kỹ thuật và đang chờ kiểm tra; chỉ đề xuất `DONE` khi đã có kết quả kiểm tra phù hợp với phạm vi nhiệm vụ, và việc chuyển `DONE` vẫn thuộc về người dùng.
- **Ghi chú bổ sung 14/12/2026 (lượt 18; bullet ngay trên được giữ nguyên làm lịch sử):** `REVIEW` được hiểu theo mục 13.9: nhiệm vụ chờ kiểm tra, đánh giá, do Claude chuyển sang sau khi kiểm tra kết quả bàn giao (AI được giao đặt `COMPLETED` trước đó). Khi khác với bullet ngay trên, đoạn bổ sung lượt 17 và lượt 18 ở mục 13.9 là căn cứ áp dụng hiện hành. Người dùng quyết định `ACCEPTED`; chỉ người dùng chuyển `DONE`.
- Nhiệm vụ không liên quan đến code (tài liệu, cấu hình tài liệu, cấu trúc thư mục): dùng cách xác minh phù hợp (đọc lại nội dung, đối chiếu tham chiếu, kiểm tra tệp tồn tại) thay vì kiểm thử phần mềm; ghi cách xác minh vào mục "Kiểm thử đã chạy" của phiếu bàn giao.
- Chưa thể kiểm thử thì nêu rõ lý do, không ghi như đã kiểm thử.

## 15. Documentation Lifecycle & Context Optimization

Mục tiêu: giữ các tệp đang dùng gọn, dễ tra cứu, không lãng phí token, nhưng **không mất dữ liệu**. Ở giai đoạn này đây là quy trình **bán tự động** do AI thực hiện thủ công; chưa có hệ thống tự động lưu trữ hay quản lý token.

### 15.1 Ba tầng tài liệu

| Tầng | Vị trí | Nội dung |
|---|---|---|
| 1. Active Documents | `README.md`, `TASKS.md`, `DISCUSSION.md`, `CODE_REVIEW.md`, `CHANGELOG.md` | Thông tin đang cần theo dõi và cần để AI làm việc |
| 2. Archives | `ARCHIVE/` | Nhiệm vụ, thảo luận, phát hiện review, nhật ký thay đổi đã cũ hoặc không cần theo dõi thường xuyên |
| 3. Summaries | `SUMMARIES/` | Bản tổng hợp ngắn để tra cứu nhanh, không thay thế tài liệu gốc |

Cấu trúc dự kiến của `ARCHIVE/` (thư mục con tạo khi có lần lưu trữ đầu tiên được người dùng cho phép):

```
ARCHIVE/
├── TASKS/
├── DISCUSSION/
├── CODE_REVIEW/
└── CHANGELOG/
```

Tệp lưu trữ đặt tên theo tháng hoặc giai đoạn, ví dụ `ARCHIVE/TASKS/2026-12.md`.

`SUMMARIES/` gồm:
- `PROJECT_STATE.md`: trạng thái hiện tại, nhiệm vụ đang thực hiện, vấn đề tồn đọng, việc tiếp theo.
- `DECISIONS.md`: các quyết định quan trọng còn hiệu lực, kèm tài liệu gốc.
- `ARCHIVE_INDEX.md`: mục lục tra cứu nội dung đã lưu trữ (mã T-xxx / D-xxx / R-xxx, đường dẫn).

Các tài liệu tổng hợp phải ngắn gọn, đúng thực tế và không sao chép toàn bộ nội dung từ tài liệu gốc.

### 15.2 Quy tắc lưu trữ

| Loại | Giữ trong tệp đang dùng | Có thể lưu trữ |
|---|---|---|
| Nhiệm vụ (`TASKS.md`) | `TODO`, `IN_PROGRESS`, `REVIEW`, `BLOCKED` | `DONE`, sau khi người dùng xác nhận hoàn thành; lưu kèm toàn bộ lịch sử nhiệm vụ, gồm cả lịch sử khóa tệp |
| Thảo luận (`DISCUSSION.md`) | `OPEN` | `RESOLVED`, `DROPPED`, khi không còn cần theo dõi thường xuyên |
| Code Review (`CODE_REVIEW.md`) | `OPEN`, `IN_PROGRESS`, `DISPUTED` | `FIXED`, `WONTFIX`, sau khi đã hoàn tất xử lý |
| `CHANGELOG.md` | Giai đoạn hiện tại | Theo tháng hoặc giai đoạn dự án |

Quy tắc bắt buộc:
- **Không xóa dữ liệu chỉ vì đã cũ.** Quyết định, thông tin kỹ thuật và phát hiện còn giá trị tham khảo phải được bảo toàn và tra cứu lại được. Quyết định còn hiệu lực phải có trong `SUMMARIES/DECISIONS.md` trước khi lưu trữ thảo luận gốc.
- Tuân thủ append-only và bảo toàn lịch sử (mục 7); không viết lại nội dung cũ. Nội dung lưu trữ được **sao chép nguyên văn** vào `ARCHIVE/`. Ngoại lệ duy nhất đối với nguyên tắc này trong mục này là việc thay nội dung đã archive bằng con trỏ ở bước 4 của quy trình dưới đây.
- **Chỉ lưu trữ khi người dùng cho phép.** Không tự di chuyển, xóa hay chỉnh sửa lịch sử. Không archive chỉ vì tài liệu dài hoặc vượt ngưỡng dòng (mục 15.4).
- Trước khi di chuyển, kiểm tra các mã T-xxx, D-xxx, R-xxx, các ghi chú đính chính liên quan (mục 11) và mọi chỗ tham chiếu tới nội dung đó (trong 5 tệp Tầng 1, `SUMMARIES/`) để không thất lạc.
- **Quy trình archive (phương án A)**, thực hiện đúng thứ tự và chỉ khi đã có sự cho phép của người dùng:
  1. **Sao chép** nguyên văn nội dung cần lưu trữ sang `ARCHIVE/` (không sửa nội dung nguồn).
  2. **Kiểm tra bản sao** đầy đủ và chính xác so với nội dung nguồn: đối chiếu nguyên văn từng mục, đủ các mã T-xxx / D-xxx / R-xxx, và đường dẫn của con trỏ trỏ đúng đến vị trí lưu trữ đã tồn tại.
  3. **Cập nhật** `SUMMARIES/ARCHIVE_INDEX.md`.
  4. Sau khi xác minh thành công, **thay phần nội dung đã archive** tại tài liệu đang hoạt động bằng **con trỏ** dẫn đến vị trí lưu trữ, dạng `[Đã lưu trữ] T-xxx → ARCHIVE/TASKS/2026-12.md`, để các tham chiếu vẫn truy cập được bằng đường dẫn chính xác.
  5. **Ghi nhận** thao tác trong `CHANGELOG.md` (thời điểm, AI thực hiện, nội dung đã archive, cách kiểm tra).
- **Nếu bất kỳ bước xác minh nào thất bại**, dừng quy trình, **không thay đổi nội dung nguồn** và báo cáo người dùng. Bản sao chưa xác minh không được coi là bản lưu trữ chính thức (không ghi vào `ARCHIVE_INDEX.md`).
- **Hàng khóa tệp trong `TASKS.md`:** hàng `RELEASED` được giữ lại cùng lịch sử nhiệm vụ liên quan và **không được archive riêng từng hàng** (mục 12.3). Khi archive một nhiệm vụ (đủ điều kiện và được người dùng cho phép), phải lưu nguyên văn **toàn bộ lịch sử nhiệm vụ, gồm cả mọi hàng khóa có mã nhiệm vụ đó**, để không mất thông tin lịch sử khóa. Nhiệm vụ còn hàng `ACTIVE` chưa đủ điều kiện archive. Ở bước 2, kiểm tra cả các hàng khóa trong bản sao; ở bước 4, các hàng khóa đó trong bảng khóa được thay bằng con trỏ (ví dụ `[Đã lưu trữ] Khóa tệp của T-xxx → ARCHIVE/TASKS/2026-12.md`).

### 15.3 Đọc tài liệu theo nhu cầu

Không yêu cầu AI đọc toàn bộ tài liệu hay lịch sử dự án trong mọi nhiệm vụ. Các bước ở mục 6 vẫn áp dụng; mục này làm rõ phạm vi đọc thêm:

- **Bắt đầu nhiệm vụ:** đọc `AGENTS.md`, `README.md` và phần nhiệm vụ liên quan trong `TASKS.md`.
- **Phân tích vấn đề:** chỉ đọc `DISCUSSION.md` hoặc `CODE_REVIEW.md` khi có liên quan.
- **Phát triển:** đọc thêm các tài liệu kỹ thuật cần thiết.
- **Kiểm tra:** tập trung vào `git diff`, kết quả kiểm thử và phiếu bàn giao.
- **Tra cứu lịch sử:** dùng `SUMMARIES/DECISIONS.md` hoặc `SUMMARIES/ARCHIVE_INDEX.md` để tìm đúng tài liệu, rồi đọc nội dung gốc.
- Không đọc toàn bộ `ARCHIVE/` nếu không có yêu cầu cụ thể.

Tối ưu đọc **không phải lý do để bỏ qua thông tin quan trọng**. Khi nhiệm vụ yêu cầu kiểm tra đầy đủ một tài liệu hoặc một phạm vi mã nguồn, AI phải đọc đầy đủ.

### 15.4 Theo dõi dung lượng và đề xuất lưu trữ

| Tệp | Ngưỡng kiểm tra đề xuất |
|---|---:|
| `TASKS.md` | 300 dòng |
| `DISCUSSION.md` | 300 dòng |
| `CODE_REVIEW.md` | 300 dòng |
| `CHANGELOG.md` | 500 dòng |

Đây chỉ là ngưỡng đề xuất để kiểm tra, không phải giới hạn bắt buộc. Claude kiểm tra khi thực hiện giai đoạn Tổng hợp hoặc khi người dùng yêu cầu. Nếu không đếm được số dòng bằng công cụ sẵn có thì ghi "chưa kiểm tra được", không ước đoán. Khi vượt ngưỡng, Claude đánh giá nội dung, đề xuất lưu trữ và **báo cáo người dùng**; không tự động di chuyển, xóa hay chỉnh sửa lịch sử khi chưa được cho phép.

### 15.5 Trách nhiệm cập nhật tài liệu tổng hợp

- **Claude** chịu trách nhiệm chính cập nhật `PROJECT_STATE.md`, `DECISIONS.md` và `ARCHIVE_INDEX.md`.
- Các AI khác cung cấp thông tin và đường dẫn cần thiết khi hoàn thành nhiệm vụ hoặc phát hiện nội dung cần cập nhật, ghi trong phiếu bàn giao.
- Thông tin tổng hợp phải phản ánh đúng thực tế: không suy diễn; không đánh dấu một quyết định là hết hiệu lực nếu chưa có căn cứ (quyết định mới của người dùng được ghi trong tài liệu gốc). Điều chưa xác minh được ghi rõ là chưa xác minh.

### 15.6 Quality-First Token Optimization

**Nguyên tắc bắt buộc cho cả 4 AI.** Bổ sung cho mục 9 và được ưu tiên áp dụng nếu có khác biệt. Mục tiêu là tối ưu lượng token, hạn chế thông tin dư thừa và dùng Context Window hiệu quả, nhưng **không đánh đổi chất lượng suy luận, độ chính xác và độ tin cậy**.

1. **Chất lượng hơn tiết kiệm token.** Chất lượng, chính xác và tin cậy luôn được ưu tiên; không đặt mục tiêu giảm token cao hơn mục tiêu hoàn thành đúng nhiệm vụ.
2. **Đọc có chọn lọc nhưng đầy đủ khi cần.** Chỉ đọc tài liệu liên quan trực tiếp; nhưng khi thông tin trong một tài liệu cần cho nhiệm vụ, phải đọc đầy đủ phạm vi liên quan, không chỉ dựa vào vài đoạn trích hoặc bản tóm tắt thiếu thông tin.
3. **Không bỏ thông tin quan trọng để giảm token.** Không bỏ qua yêu cầu, quy định, mã nguồn, kết quả kiểm thử hay thông tin kỹ thuật quan trọng, đặc biệt các điều kiện biên, trường hợp ngoại lệ, ràng buộc kỹ thuật có thể ảnh hưởng tính đúng đắn.
4. **Được mở rộng phạm vi tra cứu.** Khi ngữ cảnh chưa đủ để kết luận đáng tin cậy, AI được đọc thêm tài liệu, mã nguồn, lịch sử; không giới hạn phạm vi một cách máy móc để tiết kiệm token.
5. **Không giới hạn tùy tiện suy luận và kiểm tra.** Với nhiệm vụ phức tạp, rủi ro cao (kiến trúc, bảo mật, dữ liệu, tính toàn vẹn hệ thống, thay đổi lớn), mức phân tích và xác minh phải tương xứng rủi ro.
6. **Bản tóm tắt không thay thế tài liệu gốc.** Tóm tắt, tài liệu tổng hợp và ghi chú chỉ hỗ trợ tra cứu. Khi cần xác minh quyết định, yêu cầu kỹ thuật, nguyên nhân lỗi hay thông tin lịch sử mà tóm tắt chưa đủ căn cứ, phải đọc tài liệu gốc.
7. **Độ chính xác khi có xung đột.** Phải chọn giữa tiết kiệm token và độ chính xác thì chọn độ chính xác; không rút ngắn phân tích hay bỏ bước xác minh quan trọng chỉ để nhanh hơn.
8. **Báo cáo khi thiếu dữ liệu.** Thiếu dữ liệu, quyền truy cập, kết quả kiểm thử hoặc thông tin để kết luận thì báo cáo rõ, yêu cầu bổ sung hoặc đề xuất cách xác minh; không suy diễn, giả định hay tạo thông tin không có căn cứ.

**Nguyên tắc tổng quát:** tối ưu token là tối ưu cách dùng tài nguyên, không phải giảm chất lượng công việc. Mọi AI chủ động loại nội dung dư thừa, tránh lặp lại, trình bày kết quả có cấu trúc, ngắn gọn, rõ ràng, nhưng không cắt thông tin có giá trị cho việc suy luận, thực hiện, kiểm tra và xác minh. Phạm vi được phép tối ưu: thông tin lặp lại, giải thích dư thừa, nội dung trao đổi không còn giá trị, việc đọc lại toàn bộ tài liệu không liên quan. Không được cắt yêu cầu kỹ thuật, quy định dự án, mã nguồn, kết quả kiểm thử, dữ liệu cần thiết để suy luận và các chi tiết ảnh hưởng đến quyết định kỹ thuật.

## 16. Phân biệt các loại quyền

Các quyền dưới đây **không mặc định giống nhau**. Có quyền này không có nghĩa là có quyền kia. Thiếu căn cứ cho một quyền thì coi là **không có quyền** và hỏi người dùng, không tự diễn giải.

### 16.1 Bảng tóm tắt

| Quyền | Ai được thực hiện | Điều kiện | Không bao gồm |
|---|---|---|---|
| 1. Đọc và kiểm tra repository | Cả 4 AI | Chỉ đọc, không thay đổi trạng thái repository; đọc có chọn lọc nhưng đầy đủ khi cần (mục 15.3, 15.6) | Mọi thao tác ghi, kể cả thao tác Git đổi trạng thái |
| 2. Chỉnh sửa tài liệu `AI_TEAM/` | AI có phần việc thuộc nhiệm vụ của mình (mục 10); Claude cho phần tổng hợp và `SUMMARIES/` | Trong lúc D-004 còn `OPEN` hoặc working tree ở `custom`: chỉ khi người dùng yêu cầu rõ trong lượt làm việc (mục 13.7); append-only (mục 7, 11); khóa tệp khi nhiều AI hoạt động cùng lúc (mục 12) | Mã nguồn; `AGENTS.md`; thao tác Git |
| 3. Chỉnh sửa mã nguồn | AI được giao nhiệm vụ | Đủ 4 yếu tố ở mục 16.3, đúng nhánh (mục 13.7) và đã đăng ký khóa tệp (mục 12) | `main` và `custom` (việc tích hợp vào `custom` thuộc quyền 4 và mục 13.6); tệp ngoài phạm vi; `AGENTS.md`; thao tác Git |
| 4. Thao tác Git làm thay đổi repository | Không AI nào mặc định | Người dùng cho phép rõ ràng từng thao tác, từng lần (mục 16.4) | `main`: cấm tuyệt đối (mục 13.4) |

**Cập nhật 14/12/2026 cho dòng 2 (bổ sung; dòng bảng được giữ nguyên làm lịch sử):** chỉnh sửa tài liệu `AI_TEAM/` thực hiện trên `feature/ai-team-docs` theo mục 13.9: cả bốn AI khi được giao nhiệm vụ có phạm vi tệp và người dùng đã xác nhận phân công; một AI ghi tại một thời điểm; đăng ký khóa tệp cho mỗi lượt chỉnh sửa (không chỉ khi nhiều AI hoạt động cùng lúc); thao tác Git (kể cả stage và commit) do người dùng thực hiện (quyền 4).

### 16.2 Đọc và kiểm tra repository

- Gồm: đọc tệp; lệnh Git chỉ đọc (`git status`, `git diff`, `git log`, `git branch --show-current`); đọc tệp trong `.git` (ví dụ `.git/HEAD`) ở chế độ chỉ đọc.
- Không gồm lệnh làm đổi trạng thái (ví dụ `checkout`, `pull`, `stash`).
- Quyền đọc **không phải** quyền sửa: đọc hoặc kiểm tra mà phát hiện vấn đề thì báo cáo, không tự sửa, hoàn nguyên hay dọn dẹp.

### 16.3 Chỉnh sửa mã nguồn

AI chỉ được sửa một tệp mã nguồn khi **đồng thời** có đủ bốn yếu tố:

1. **Mã nhiệm vụ** (T-xxx) trong `TASKS.md`, đang `IN_PROGRESS` do AI được giao chuyển khi bắt đầu.
2. **Nhánh được phê duyệt**: trường "Nhánh" của nhiệm vụ ở trạng thái "Đã phê duyệt", và nhánh hiện tại của working tree trùng nhánh đó.
3. **AI được giao**: là AI chính hoặc AI phối hợp ghi trong nhiệm vụ đó.
4. **Phạm vi chỉnh sửa cụ thể**: tệp, thư mục hoặc phần được ghi trong trường "Phạm vi chỉnh sửa" của nhiệm vụ.

Nguyên tắc:

- Phê duyệt một nhánh **không** đồng nghĩa AI được tự do chỉnh sửa toàn bộ mã nguồn trên nhánh đó. Quyền sửa chỉ áp dụng cho phạm vi của đúng nhiệm vụ đó.
- Thiếu một trong bốn yếu tố thì không có quyền; trạng thái "Đề xuất" chưa cho phép sửa.
- Cần sửa tệp ngoài phạm vi: dừng, ghi vào `DISCUSSION.md` và chờ. Claude đề xuất điều chỉnh phạm vi; AI không tự mở rộng phạm vi.
- Claude ghi đề xuất phạm vi khi phân công; phạm vi có hiệu lực khi người dùng phê duyệt (cách phê duyệt phạm vi đang chờ người dùng xác nhận ở D-004).
- Mọi thay đổi vẫn tuân thủ khóa tệp (mục 12) và bảo vệ `main`, `custom` (mục 13.4, 13.6).
- `AGENTS.md` không thuộc phạm vi mặc định của bất kỳ nhiệm vụ nào: không chỉnh sửa khi chưa có sự cho phép rõ ràng của người dùng.

### 16.4 Thao tác Git làm thay đổi repository

- Mặc định **không AI nào** có quyền này, kể cả khi đã có quyền sửa mã nguồn hoặc sửa tài liệu.
- Gồm ví dụ: `commit`, `push`, `pull`, `merge`, `rebase`, `cherry-pick`, `checkout`/chuyển nhánh, tạo, đổi tên hoặc xóa nhánh, `stash`, `reset`, `restore`, `clean`.
- Chỉ thực hiện khi người dùng cho phép rõ ràng, **từng thao tác và từng lần**. Không suy ra từ quyền khác; cho phép thao tác này không kéo theo thao tác khác (ví dụ được `commit` không có nghĩa được `push`).
- `main`: cấm tuyệt đối (mục 13.4). `custom`: theo mục 13.6.

### 16.5 Khi không chắc về quyền

Không rõ mình có quyền hay không thì **dừng, báo cáo và chờ người dùng quyết định**; không tự diễn giải hay giả định (mục 2, 15.6).
