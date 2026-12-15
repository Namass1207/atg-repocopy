# Hướng dẫn chung dành cho AI Agent

Repo này được sử dụng chung bởi bốn công cụ AI: **Codex**, **Antigravity**, **Grok Build** và **Claude Code**. Tất cả hiện đang được sử dụng ở **bản Free**. Các Agent cùng làm việc trên một thư mục dự án cục bộ; không mặc định rằng chúng có thể tự gọi API của nhau hoặc tự động trao đổi theo thời gian thực.

Trước khi sửa bất kỳ file nào, mỗi Agent phải:

1. Đọc file `AGENTS.md` này. Nếu ứng dụng không tự động nạp file, người dùng phải yêu cầu Agent đọc file trước khi làm việc.
2. Chạy `git status` và `git log --oneline -10` để kiểm tra thay đổi mới, bao gồm cả thay đổi chưa commit.
3. Đọc mục "Nhật ký thay đổi" bên dưới và các ghi chú liên quan trong `AI_TEAM/` nếu thư mục này đã được tạo.
4. Không hoàn tác hoặc ghi đè thay đổi của Agent khác nếu người dùng chưa yêu cầu.
5. Sau khi hoàn thành, cập nhật nhật ký theo đúng quy định bên dưới.

## Vai trò tham khảo của các Agent

Các vai trò sau chỉ là cách phân công công việc mặc định; người dùng có thể thay đổi tùy nhiệm vụ:

- **Antigravity:** triển khai tính năng, chỉnh sửa nhiều file và xử lý công việc phát triển chính.
- **Codex:** phân tích yêu cầu, kiểm tra logic, tìm lỗi, review và đề xuất cải thiện code.
- **Grok Build:** đánh giá độc lập, phản biện giải pháp và đề xuất hướng xử lý khác.
- **Claude Code:** hỗ trợ lập trình, phân tích và review khi được giao nhiệm vụ.

Không bắt buộc phải gọi cả bốn Agent cho mọi công việc. Ưu tiên dùng Agent phù hợp nhất để tiết kiệm quota miễn phí.

## Quy tắc chung

- Menu trên cùng (`.atg-nav`) dùng chung cho mọi trang: chỉ sửa ở `nav.css` và `nav.js`, không sửa riêng trong từng file HTML.
- Trang mới phải chép nguyên khối `<nav class="atg-nav">` của trang có sẵn và nạp `nav.css` + `nav.js`.
- Chỉ chỉnh sửa những file cần thiết cho nhiệm vụ được giao; không định dạng lại hoặc viết lại file không liên quan.
- Trước khi sửa, kiểm tra thay đổi hiện có trong Git. Không giả định rằng file đang ở trạng thái sạch.
- Không để hai Agent cùng chỉnh sửa một file trong cùng thời điểm. Nếu phát hiện file có thay đổi mới từ Agent khác, phải đọc và hiểu thay đổi đó trước khi tiếp tục.
- Không tự ý chạy lệnh có thể xóa dữ liệu, ghi đè hàng loạt, reset hoặc checkout làm mất thay đổi chưa commit.
- Không tự ý commit, push, deploy hoặc thay đổi cấu hình dịch vụ bên ngoài nếu người dùng chưa yêu cầu.
- Sau khi sửa, kiểm tra phần code liên quan và chạy các bước kiểm thử phù hợp với dự án. Nêu rõ nếu chưa thể kiểm thử.
- Không tự tạo API key, không yêu cầu người dùng cung cấp mật khẩu/token, và không tìm cách dùng chung phiên đăng nhập hoặc hạn mức tài khoản giữa các ứng dụng.

## Quy tắc phối hợp trên gói Free

- Các Agent phối hợp thông qua thư mục dự án, Git và tài liệu Markdown dùng chung; không mặc định có kết nối giao tiếp trực tiếp giữa các ứng dụng.
- Không thiết kế quy trình phụ thuộc vào API trả phí hoặc dịch vụ cần gói Pro.
- Không chạy vòng lặp Agent tự động liên tục. Mỗi lượt phối hợp phải có nhiệm vụ, đầu vào và điều kiện kết thúc rõ ràng để tránh tiêu hao quota.
- Khi bàn giao công việc, Agent hoàn thành phải ghi rõ file đã đọc/sửa, thay đổi đã thực hiện, kiểm thử đã chạy, vấn đề còn tồn tại và việc cần Agent tiếp theo xử lý.
- Agent tiếp nhận phải đọc các ghi chú bàn giao và kiểm tra trạng thái file/Git trước khi sửa.
- Nếu quota miễn phí hết hoặc công cụ không còn cho phép thực hiện tác vụ, Agent phải dừng và báo người dùng; không tự chuyển sang dịch vụ trả phí.

## Tài liệu phối hợp trong thư mục AI_TEAM

Khi thư mục `AI_TEAM/` được tạo, sử dụng các file sau làm nơi trao đổi chung:

- `AI_TEAM/TASKS.md`: nhiệm vụ, trạng thái, Agent phụ trách và người/Agent tiếp nhận.
- `AI_TEAM/DISCUSSION.md`: câu hỏi, nhận xét, phản biện và phản hồi giữa các Agent.
- `AI_TEAM/CODE_REVIEW.md`: phát hiện review, mức độ nghiêm trọng, file/dòng liên quan và đề xuất sửa.
- `AI_TEAM/CHANGELOG.md`: bản ghi thay đổi theo từng lượt phối hợp.

Mỗi ghi chú phải có ngày, tên Agent và nội dung cụ thể. Không xóa ghi chú cũ nếu chưa được người dùng yêu cầu. Khi một nhiệm vụ hoàn tất, cập nhật trạng thái trong `TASKS.md` và ghi kết quả vào `CHANGELOG.md`.

## Nhật ký thay đổi

Mỗi thay đổi code phải được ghi thành một mục ngắn, gồm ngày, Agent, file được chỉnh sửa và nội dung thay đổi. Giữ nguyên các mục lịch sử đã có; chỉ bổ sung mục mới, không viết lại hoặc rút gọn lịch sử.

## Nhật ký thay đổi
- 07/12/2026 · Codex · `styles.css`, `tierlist.html`: giảm logo ATG trong `header.top` từ 72px xuống 64px trên desktop và thu nhỏ tương ứng trên màn hình hẹp.
- 04/12/2026 · Claude · `nav.css`, `nav.js`: menu trên điện thoại (≤820px) thành 1 hàng gồm logo + tên trang hiện tại + nút VI/EN + nút ☰. Bấm ☰ mở bảng menu trượt xuống, nhóm Game Mechanic luôn mở sẵn. Menu đóng khi chọn link, bấm ra ngoài hoặc nhấn Esc. Nút ☰ và tên trang được `nav.js` tự chèn vào, HTML các trang giữ nguyên. Bản máy tính không đổi.
- 04/12/2026 · Claude · `nav.css`, `nav.js`, `tierlist.html`: trên điện thoại (≤640px), `header.top` của mọi trang chỉ còn tiêu đề h1 cỡ 22px. Logo, slogan và nút Facebook/TikTok ẩn đi; hai nút này được `nav.js` chép vào cuối menu ☰ (`.atg-nav__social`). Trang Tier List: thanh công cụ xếp 3 hàng gọn (Tướng/Trang bị + Hiện tên, Theo hàng/Chia theo đường, 4 nút công cụ), kho tướng thấp xuống còn 36vh, lưới ảnh chia đều chiều ngang. CSS nằm trong khối "Mobile toolbar + kho tuong gon" ở cuối `<style>` của tierlist.html.
- 05/12/2026 · Claude · `patch-note.html`: chỉ sửa phần hiển thị, dữ liệu `PATCH_ENTRIES` giữ nguyên. Ẩn nhóm "Ghi chú đối chiếu" khỏi web (`HIDDEN_GROUPS`, dữ liệu vẫn còn) và bỏ dòng nguồn dưới thẻ. Thống kê chuyển vào banner. Bộ lọc gồm 1 hàng tab có số lượng, ô chọn loại và ô tìm kiếm, dính trên đầu khi cuộn. Thẻ hiện thay đổi dạng "nhãn · cũ → mới ▲/▼" màu trung tính: không tô đỏ/xanh vì tăng giá là nerf. "Thêm/Xóa" hiện thành +/−, công thức ghép nằm cuối thẻ.
- 05/12/2026 · Claude · `interactive-map.html` (`renderMode`): ẩn `drawCanvas` khi sang tab Đường/Nhịp điệu. Hình vẽ vẫn giữ trong `state.strokes` và hiện lại khi về tab Bản đồ.
- 05/12/2026 · Claude · `nav.css`, `nav.js`, `footer.html`: menu máy tính đổi sang kiểu gạch chân (Mẫu A). Link không nền, mục đang mở chữ vàng và gạch chân 2px. `nav.js` tự bỏ emoji đầu nhãn và thêm mũi tên SVG. Dropdown Game Mechanic có ô icon, tên và dòng mô tả (khóa i18n `bpD/goldD/mlsD/imapD`). Logo tròn ATG giữ nguyên. Footer chung viết lại thành 4 cột: logo + giới thiệu, Công cụ, Game Mechanic, Theo dõi, kèm dòng bản quyền. `syncFooterLang` giờ bật/tắt mọi `[data-lang]` trong footer. CSS footer nằm trong `nav.css` vì tierlist.html không nạp `styles.css`.
- 05/12/2026 · Claude · `patch-note.html`: "Xóa nội tại X" hiện thành "Nội tại: X | Xóa bỏ" (đỏ). "Xóa 10 công vật lý" hiện thành "Công vật lý | 10 → Xóa bỏ". "Thêm 450 máu" hiện thành "Máu | +450" (xanh).
- 05/12/2026 · Claude · `patch-note.html`: thêm tab "💰 Hiệu quả vàng". Trang tự tính hiệu quả vàng cũ → mới cho đồ có đổi chỉ số hoặc giá (`parsePatchStats`, `buildGoldRows`, `renderGold`), dùng cùng bảng giá chỉ số với gold-efficiency.html. Chỉ số cũ lấy từ `data/equipments.json`, số "cũ" ghi trong patch được ưu tiên. Nội tại không tính; đồ có nội tại đổi có dòng chú thích cam. Nhóm "Dấu ấn Thánh quang" chuyển vào tab Trang bị (bỏ tab riêng).
- 05/12/2026 · Claude · `nav.js`, `nav.css`, `img/mechanic/`: icon Game Mechanic đổi từ emoji sang ảnh Liên Quân. Tốc đánh dùng Gươm Sấm Sét, Hiệu quả vàng dùng Huân Chương Troy, Hút máu phép dùng Huyết Trượng, Interactive Map dùng ảnh cắt từ bản đồ. Ảnh hiện ở dropdown menu và ở các nút tab con `a.btn` của 4 trang (nav.js tự thay, HTML giữ nguyên).
- 05/12/2026 · Claude · `img/mechanic/gold.webp`, `nav.css`: icon Hiệu quả vàng đổi sang đồng vàng Liên Quân (ảnh Tiến Anh gửi), đã tách nền và làm nét (Real-ESRGAN x4 + rembg), nền trong suốt nên hiện `object-fit: contain`, không viền.
- 05/12/2026 · Claude · `img/mechanic/attack-speed.svg`, `nav.js`, `nav.css`: icon Breakpoint tốc đánh đổi sang SVG kiếm + 3 vạch tốc độ (vẽ lại theo mẫu Tiến Anh gửi), màu kem sáng #FFE9A8; trên nút vàng `.btn.primary` tự chuyển đen. Bỏ attack-speed.webp.
- 05/12/2026 · Claude · `interactive-map.html`: 3 tab thanh bên (Bản đồ & Chiến thuật, Đường, Nhịp điệu) đổi emoji sang icon SVG nét mảnh dùng `currentColor` (vàng khi chọn, xám khi không).
- 05/12/2026 · Claude · `img/mechanic/magic-lifesteal.webp`: icon Hút máu phép đổi sang răng nanh đỏ (cắt từ ảnh Tiến Anh gửi, Real-ESRGAN x4, cắt tròn), hiện tròn.
- 05/12/2026 · Claude · `nav.css`, `nav.js`: dọn code thừa. Gộp CSS menu kiểu cũ (nút nền vàng) và khối ghi đè Mẫu A thành một bộ duy nhất (690 → ~545 dòng), gộp các luật icon Game Mechanic. nav.js bỏ emoji trong `NAV_I18N`, bỏ nhánh emoji dự phòng và khóa `cmp` không dùng; tên trang trên thanh điện thoại bỏ emoji.
- 05/12/2026 · Claude · `patch-note.html`: tab lọc bỏ emoji, dùng icon SVG nét mảnh (`CATS[].ico`). Thẻ nhóm "Hệ thống / trải nghiệm" và "Sửa lỗi" hiện dạng gạch đầu dòng chữ thường (`NOTE_GROUPS`, `formatNotes`, `.pn-notes`), thẻ không kéo giãn cao bằng nhau. Tab Hiệu quả vàng thêm bảng "Giá trị quy đổi trên mỗi 1 đơn vị chỉ số" (`GE_TABLE`, `.ge-rates`).
- 05/12/2026 · Claude · `patch-note.html` (tab Hiệu quả vàng): giá 1 đơn vị chỉ số sau patch giờ tự tính từ đồ cấp 1 (`computeNewRates`): giá mới ÷ chỉ số của đồ cấp 1 chỉ có 1 chỉ số (vd Dao găm 300/10% = 30). Chỉ số không đổi lấy từ equipments.json, đổi thì lấy từ patch (`applyPatch`); đồ cấp 1 bị xóa hoặc lên cấp 2 bị loại. Chỉ số không còn đồ cấp 1 (hồi chiêu, tốc chạy flat, hồi năng lượng, hồi máu) giữ số cũ. Hiệu quả cũ dùng bảng giá cũ `GE_RATE_OLD`, hiệu quả mới dùng bảng giá mới. Bảng quy đổi hiện số cũ gạch ngang → số mới và đồ nguồn.
- 05/12/2026 · Claude · `interactive-map.html`: thanh công cụ bản đồ sắp lại theo nhóm dạng segmented (`.im-seg`): công cụ vẽ | màu + hoàn tác/xóa | lớp Mục tiêu/Quái | thu phóng | nút PNG. Thanh giờ: nút Chạy/Tạm dừng, đồng hồ, nhóm tua, reset, nhóm tốc độ. Emoji thay bằng icon SVG `currentColor`; nút đang chọn tô vàng nhạt thay vì nền vàng đặc; Hạ quái chọn thì đỏ. `updateSimButtons` giờ ghi icon + chữ bằng innerHTML.
- 05/12/2026 · Claude · Deploy thêm lên Vercel: https://atg-tools.vercel.app (project `atg-tools`, đẩy thẳng từ máy bằng `vercel deploy --prod --yes`, không nối GitHub). `vercel.json` khai báo web tĩnh (không framework, không build) vì Vercel nhận nhầm Python do có requirements.txt. `.vercelignore` loại .git, .venv, scripts, AGENTS.md, .env*, .vercel… khỏi bản web. `.vercel/` và `.env.local` (token) đã vào .gitignore, không commit. GitHub Pages vẫn chạy song song.
- 05/12/2026 · Claude · `motion.css` (mới, nạp cuối `<head>` của 10 trang), `nav.js`: hiệu ứng chung. Chuyển trang mượt bằng View Transitions (menu đứng yên, nội dung mờ dần/trượt lên). Menu: gạch chân chạy khi hover, dropdown trượt xuống, mục menu dịch phải. Nút nảy khi hover, lún khi bấm, gợn sóng tại chỗ bấm (`.atg-ripple`, do nav.js chèn). Thẻ/ô nổi lên khi hover. Kéo thả: ô được chọn phóng to + viền vàng, chỗ trống nét đứt, ô đích nhấp nháy viền vàng (`.drop-hover`, `.swap-target`), nảy nhẹ khi thả (`.atg-pop`, dùng thuộc tính `scale` để không đè transform định vị). Tắt hết khi hệ điều hành bật giảm chuyển động.
- 05/12/2026 · Claude · `patch-note.html`: bỏ số đếm trên các tab lọc (theo yêu cầu Tiến Anh), bỏ luôn CSS `.pn-pill i` và lời gọi `renderFilters()` chỉ dùng để cập nhật số.
- 05/12/2026 (Claude): vercel.json thêm header Cache-Control (HTML revalidate, JS/CSS/JSON 10 phút, img/fonts 7 ngày) để Vercel không bắt tải lại mọi file mỗi lần mở trang.
- 05/12/2026 (Claude): nén ảnh nặng: bản đồ dùng img/map/aov-map.webp (900→431KB; aov-map.jpg giữ cho og:image, 605KB), gcs_logo.png 534→38KB, teams/bac.png 514→19KB (thu về 512px, giữ nền trong).
- 05/12/2026 (Claude): Vercel đã nối Git (tienanhkz/ATG-Repository): push lên main là Vercel tự deploy, không cần chạy vercel deploy bằng tay. GitHub Pages sẽ tắt, chỉ dùng https://atg-tools.vercel.app.
- 05/12/2026 (Claude): sửa scripts/sync_esports_liquipedia.py: biến ROOT chưa khai báo (từ 50a66da) làm workflow sync-esports chết từ 01/12 → đổi thành ROOT_DIR; gặp 403/429 thì dừng ngay không thử lại, batch lỗi thì bỏ cả lần sync để không ghi dữ liệu thiếu, nghỉ 10s giữa các batch.
- 06/12/2026 (Claude): mechanic.html cập nhật Model theo bảng đối chiếu skill (sheet "Mốc breakpoint"): Kil'Groth, Zill, Ryoma, Ngộ Không, Zuka, Wiro C→H; Preyta E→C; Bolt Baron H→C; thêm Evita vào Chưa xác minh; viết lại EXCEPTIONS (Moren, Wiro, Liliana cáo, Elsu, Eland'orr, Bright, nhóm nhanh hơn 1 khung theo mốc AS ~2% / 35,5% / 87% / 146–199%, Azzen'Ka).
- 06/12/2026 (Claude): esports.html Lịch sử Draft: căn thẳng hàng (lưới cố định: đội trái | tỉ số | đội phải | Elo), trận không có ngày xếp sau ngày muộn nhất của giải, hiện giờ thi đấu nếu có. sync_esports_liquipedia.py: parse_date_time đọc cả tháng viết tắt (Dec 3, 2026 - 13:00 {{Abbr/ICT}}) và lưu thêm "time" (giờ VN, đổi múi theo Abbr) cho từng trận.
- 06/12/2026 (Claude): sync-esports.yml thêm trigger push (khi sửa scripts/sync_esports_liquipedia.py hoặc chính workflow) để tự lấy dữ liệu ngay, ngoài lịch hằng ngày.
- 06/12/2026 (Claude): esports.html Lịch sử Draft bỏ nhãn ⚡ Shockwave / 🌍 RDP (chỉ giữ số Elo +/-), cách tính Elo không đổi.
- 06/12/2026 (Claude): Lịch sử Draft chỉ hiện ngày (bỏ giờ); giờ vẫn lưu trong data để xếp thứ tự trận cùng ngày.
- 06/12/2026 (Claude): thay logo eArena img/teams/ea.png (ảnh Tiến Anh gửi, 512px); esports.html thêm LOGO_V (?v=) cho logo đội: đổi số này mỗi khi thay file logo để trình duyệt không dùng ảnh cache 7 ngày.
- 06/12/2026 (Claude): thêm logo BOOM Esports img/teams/boom.png (ảnh Tiến Anh gửi, tách nền trắng, 512px) và gắn vào đội BOOM trong data/esports.json (sync sau tự giữ vì đặt tên theo mã đội).
- 06/12/2026 (Claude): mechanic.html thay toàn bộ breakpoint theo Google Sheet 'Trang tính41' (bản 1.64.1, nguồn attack_interval_AoV.pdf 03/12): Model C/G/H/F/I (bỏ E, H-1f; F mở rộng 24→9 khung, thêm Model I), mốc lấy 2 số lẻ; nhóm tướng + 'Chuỗi đòn / dạng đặc biệt' + ghi chú ngoại lệ theo sheet (dấu * = tạm thời).
- 06/12/2026 (Claude): breakpoint tách khỏi mechanic.html sang data/breakpoints.json; nguồn là Google Sheet 'Trang tính41' (gid 1541098650). Chỉ quét KHI TIẾN ANH YÊU CẦU (không có lịch): chạy `python scripts/sync_breakpoints_sheet.py` rồi commit + push. Giữ nguyên bố cục sheet (mục 01 bảng mốc / 02 nhóm tướng / 03 ngoại lệ).
- 06/12/2026 (Claude): thêm .github/triggers/sync-esports.txt: sửa file này rồi push là workflow sync-esports chạy ngay (dùng khi Tiến Anh bảo "cập nhật esport").
- 06/12/2026 (Claude): thêm logo giải AIC img/leagues/aic_logo.png (ảnh Tiến Anh gửi), gắn vào AIC 2026 trong esports.json; sync_esports_liquipedia.py tự gắn logo cho giải bắt đầu bằng AIC.
- 06/12/2026 (Claude): thêm logo giải APL img/leagues/apl_logo.png (tách phần trắng khỏi nền đỏ, nền trong), gắn vào APL 2026; sync tự gắn cho giải bắt đầu bằng APL.
- 2026-12-06 (Claude): banpick.html — điểm "Kết hợp tốt với" theo góp ý của Tùng: trung bình độ phổ biến cặp (số ván chung / cặp nhiều nhất ×10) và WR làm mượt (w+3)/(p+6) quy 30%→0, 70%→10; cộng điểm khi ≥5 (cấm: ≥5.5). Đối đầu (pick + cấm) dùng WR làm mượt thay WR thô. Hàm mới: smoothPairWr, synergyScore.
- 06/12/2026 · Antigravity (Gemini) · `nav.js`, `nav.css`, `motion.css`, `footer.html`, `app.js`, `banpick.html`, `gold-efficiency.html`, `hero-games.html`, `esports.html`, `esports-stats.js`: xóa hoàn toàn ngôn ngữ Tiếng Anh và nút chuyển đổi VI/EN trên thanh điều hướng, chỉ giữ lại Tiếng Việt cho toàn bộ website; trên mobile (≤820px) thêm `margin-left: auto` cho `.atg-nav__burger` để giữ nút menu sát phải sau khi bỏ `.atg-nav__lang`.
- 06/12/2026 · Antigravity (Gemini) · `footer.html`, `nav.css`, `nav.js`, 9 file HTML có `header.top`: xóa khối liên kết Facebook/TikTok ở `header.top` và phần chèn `.atg-nav__social` trên mobile; xóa cột `Theo dõi` (Facebook, TikTok, GitHub) ở `footer.html` và chỉnh `.atg-foot__grid` thành 3 cột (`minmax(0, 1.8fr) repeat(2, minmax(0, 1fr))`).
- 06/12/2026 · Antigravity (Gemini) · `data.js`, `data/arcanas.json`, `data/enchantments.json`, `data/equipments.json`, `data/esports.json`, `data/heroes.json`, `data/talents.json`: định dạng lại các file JSON/JS từ 1 dòng dài sang nhiều dòng dễ đọc (giữ nguyên toàn bộ dữ liệu).
- 07/12/2026 · Antigravity (Gemini) · `nav.js`, `nav.css`, `footer.html`, `wiki.html` (mới): thêm dropdown `Wiki` bên phải nút `So sánh (Soon)` trong menu chung (cơ chế và giao diện giống Game Mechanic) với 5 mục `Tướng`, `Trang bị`, `Phù hiệu`, `Ngọc`, `Phụ trợ`; tạo trang `wiki.html` hiển thị đầy đủ dữ liệu từ 5 file JSON tương ứng.
- 07/12/2026 · Cursor (Grok) · `wiki.html`: lưới phù hiệu (`.wk-ench-grid`) dùng `auto-fit` thay `auto-fill`. Các thẻ cùng một cấp chia đều hết chiều ngang hàng; khi hẹp hơn ~270px/thẻ thì tự xuống dòng và vẫn giữ cùng độ rộng.
