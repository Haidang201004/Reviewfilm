# CLAUDE.md — Mạng Lưới Phim 3D (MovieVerse)

> "Luật chơi" cho Claude Code trong dự án. Mọi thành viên trong nhóm (3–4 người) và Claude đều phải tuân theo.

## 1. Tổng quan dự án

- **Đề tài:** Web khám phá và lưu phim yêu thích dưới dạng **mạng lưới 3D**: phim, thể loại và tác giả là các nút nối với nhau; người dùng tìm kiếm thì mạng lưới tự lọc, phóng to và làm nổi bật phần liên quan. Có **chatbot AI** gợi ý tác giả, thể loại hoặc tên phim.
- **Ý tưởng gốc (từ giảng viên):**
  1. Tạo một mạng lưới 3D các nút kết nối nhau.
  2. Tìm theo thể loại thì hiển thị theo mạng lưới; tìm theo tác giả cũng vậy.
  3. Chatbot AI gợi ý tác giả, thể loại phim hoặc tên phim.
- **Từ "tác giả":** trong dự án này hiểu là **đạo diễn** (bắt buộc) và có thể mở rộng sang **biên kịch/diễn viên chính** (tùy chọn). Ghi rõ trong báo cáo.
- **Ngôn ngữ giao diện:** Tiếng Việt.
- **Repo:** 1 repo GitHub duy nhất của nhóm.

### Mô hình đồ thị

| Loại nút | Màu/kích thước (theo `DESIGN.md`) | Ví dụ |
|---|---|---|
| **Movie** | Nhỏ, màu theo điểm đánh giá | *Inception* |
| **Genre** | Lớn vừa, mỗi thể loại một màu | Khoa học viễn tưởng |
| **Person** (đạo diễn) | Lớn, màu nhấn | Christopher Nolan |

| Loại cạnh | Ý nghĩa |
|---|---|
| Movie — Genre | Phim thuộc thể loại |
| Movie — Person | Phim do người này đạo diễn |
| Movie — Movie (tùy chọn) | Phim tương tự (dữ liệu "similar" của TMDB) |

### Chức năng chính

| # | Module | Mô tả |
|---|--------|-------|
| 1 | **Mạng lưới 3D** | Xoay, zoom, kéo thả; nhấp nút để xem chi tiết; hover hiện tên |
| 2 | **Tìm theo thể loại** | Chọn thể loại → mạng lưới lọc, camera bay tới cụm đó, nút liên quan sáng lên, phần còn lại mờ |
| 3 | **Tìm theo tác giả** | Gõ tên đạo diễn → camera bay tới nút đó, hiện toàn bộ phim và thể loại kết nối |
| 4 | Tìm theo tên phim | Ô tìm kiếm chung, gợi ý khi gõ |
| 5 | Chi tiết phim | Poster, tóm tắt, diễn viên, trailer, điểm TMDB (panel bên cạnh mạng lưới) |
| 6 | **Yêu thích** | Lưu phim, chấm điểm, ghi chú, trạng thái *Muốn xem/Đang xem/Đã xem*; phim yêu thích được tô nổi bật trong mạng lưới |
| 7 | Chế độ danh sách (2D) | Cùng dữ liệu hiển thị dạng lưới poster — cho mobile yếu và người dùng không xem được 3D |
| 8 | **Chatbot AI** | Gợi ý tác giả, thể loại hoặc tên phim; có thể **điều khiển mạng lưới** (xem mục 8) |
| 9 | Auth | Đăng ký/đăng nhập để lưu danh sách riêng (mạng lưới khám phá xem được khi chưa đăng nhập) |

## 2. Tech stack

- **Framework:** Next.js (App Router) + TypeScript (strict)
- **Đồ họa 3D:** Three.js; ưu tiên **`react-force-graph-3d`** (đồ thị lực 3D dựng sẵn, nhanh để ra demo). Phương án thay thế nếu cần tùy biến sâu: `@react-three/fiber` + `d3-force-3d`. **Tra docs qua Context7 trước khi dùng.**
- **Styling:** Tailwind CSS, dựa trên design system (mục 6)
- **Database:** PostgreSQL + Prisma (dev có thể dùng SQLite)
- **Dữ liệu phim:** TMDB API (genres, đạo diễn qua credits, similar) — khóa ở server; hiển thị attribution TMDB
- **Auth:** Auth.js hoặc Better Auth
- **Chatbot:** AI SDK (`ai`) gọi Claude qua AI Gateway, stream + tool calling
- **Test:** Vitest, React Testing Library, Playwright
- **Deploy:** Vercel

> Không đoán API từ trí nhớ: tra Context7 cho Next.js, Prisma, AI SDK, Three.js/force-graph, TMDB.

## 3. Cấu trúc thư mục

```
.
├── CLAUDE.md
├── DESIGN.md                  # Design system xuất từ Stitch
├── .claude/skills/
├── .mcp.json
├── prisma/
│   ├── schema.prisma          # Movie, Genre, Person, MovieGenre, MovieCredit, Favorite, User
│   └── seed.ts                # Nạp ~300–500 phim mẫu từ TMDB
├── src/
│   ├── app/
│   │   ├── (public)/          # Trang chủ + mạng lưới khám phá
│   │   ├── (app)/             # Danh sách cá nhân, thống kê
│   │   └── api/
│   │       ├── graph/route.ts # Trả dữ liệu {nodes, links} đã lọc
│   │       ├── movies/        # Proxy TMDB
│   │       ├── favorites/
│   │       └── chat/route.ts  # Chatbot
│   ├── components/
│   │   ├── ui/
│   │   ├── graph/             # MovieGraph3D, GraphControls, NodePanel
│   │   ├── movie/
│   │   └── chatbot/
│   └── lib/
│       ├── graph/             # buildGraph(), filterGraph(), focusNode() — logic thuần, dễ test
│       ├── tmdb.ts
│       └── schemas.ts         # Zod
├── tests/{unit,e2e}/
└── docs/
```

## 4. Quy trình & phương pháp phát triển

### 4.1. Git làm việc nhóm
- `main` luôn chạy được, **không push trực tiếp**.
- Nhánh: `feat/<module>-<mô-tả>`, `fix/...`, `docs/...`; commit theo Conventional Commits.
- Mỗi PR có **ít nhất 1 người khác review**.
- Phân công module ở `docs/phan-cong.md`.

### 4.2. Quy trình cho mỗi tính năng
1. Nêu yêu cầu, đầu vào/ra, trường hợp biên.
2. Kế hoạch ngắn (3–7 bước) nếu sửa nhiều file.
3. **Viết test trước** (Red → Green → Refactor).
4. Code tối thiểu cho test pass.
5. Chạy lint + typecheck + test + build.
6. Tự review diff rồi mở PR.

### 4.3. Quy tắc code
- TypeScript strict, **cấm `any`** (nếu bắt buộc phải ghi lý do).
- Ưu tiên Server Component; **component 3D bắt buộc là Client Component** và nạp bằng `next/dynamic` với `ssr: false` (Three.js cần trình duyệt).
- **Tách logic đồ thị khỏi render 3D:** `buildGraph/filterGraph/focusNode` là hàm thuần trong `src/lib/graph/` để test được bằng Vitest mà không cần WebGL.
- Validate mọi input bằng **Zod**.
- Gọi TMDB **chỉ từ server**; dữ liệu đưa vào DB trước, mạng lưới đọc từ DB để nhanh và ổn định.
- Có đủ trạng thái loading, rỗng, lỗi; thông báo tiếng Việt thân thiện.

### 4.4. Hiệu năng mạng lưới 3D (quan trọng)
- Giới hạn số nút hiển thị (mặc định ≤ 500); khi lọc thì chỉ nạp cụm liên quan.
- Không tạo lại đồ thị mỗi lần render: memo dữ liệu, cập nhật highlight bằng thuộc tính nút thay vì dựng mới.
- Poster/texture chỉ nạp cho nút ở gần camera hoặc đang được chọn; nút còn lại dùng hình cầu màu.
- Tôn trọng `prefers-reduced-motion`: tắt animation camera bay, chuyển tức thì.
- Phát hiện thiết bị yếu hoặc không có WebGL → tự chuyển sang **chế độ danh sách 2D**.
- Mục tiêu: ≥ 30 FPS trên laptop thường với 500 nút.

### 4.5. Bảo mật & quyền riêng tư
- **Không commit** `.env`, `TMDB_API_KEY`, khóa AI. Dùng `.env.example`.
- API danh sách cá nhân phải kiểm tra phiên và **chỉ cho thao tác dữ liệu của chính người dùng** (kiểm tra `userId` ở server).
- Chatbot không lộ system prompt/khóa API, không truy cập dữ liệu người dùng khác.

### 4.6. Truy cập
- Mạng lưới 3D không thay thế được hoàn toàn cho người dùng dùng bàn phím/trình đọc màn hình → **luôn có chế độ danh sách** với HTML ngữ nghĩa, `alt` cho poster, tương phản WCAG AA.
- Mobile-first; kiểm tra ở 375px, 768px, 1280px; hỗ trợ cử chỉ chạm (xoay một ngón, zoom hai ngón).

## 5. Skills & MCP

### 5.1. Skills (`.claude/skills/`)

| Skill | Mục đích |
|-------|----------|
| `tdd-workflow` | Phát triển Red-Green-Refactor |
| `new-page` | Tạo trang mới đúng cấu trúc App Router + metadata |
| `new-component` | Tạo component theo token design system + test |
| `graph-feature` | Thêm tính năng cho mạng lưới: viết hàm thuần trước + test, rồi mới nối vào component 3D |
| `tmdb-endpoint` | Thêm endpoint proxy/seed TMDB có validate, cache, xử lý lỗi |
| `chatbot-tool` | Thêm tool cho chatbot (schema Zod + test) |
| `code-review` | Tự review diff trước khi mở PR |

### 5.2. MCP (`.mcp.json`)

| MCP | Dùng để |
|-----|---------|
| **Context7** | Tra docs Next.js, Prisma, AI SDK, Three.js/react-force-graph, TMDB. **Bắt buộc trước khi viết code dùng thư viện.** |
| **Stitch** | Sinh/quản lý giao diện và design system |
| **GitHub** | Issue, PR, review |
| **Playwright** | Mở trình duyệt thật kiểm tra UI và chạy e2e |

## 6. Design system (theo Stitch)

- Nguồn duy nhất: project **Stitch** của nhóm, xuất ra `DESIGN.md`.
- **Mọi UI dùng token trong `DESIGN.md`** (màu, font, bo góc, khoảng cách, bóng). Không tự chế giá trị ngoài token.
- Token ánh xạ vào Tailwind/CSS variables; **bảng màu của nút 3D (Movie/Genre/Person, mờ/sáng) cũng lấy từ token**, không hardcode trong code Three.js.
- Phong cách gợi ý: **dark mode mặc định**, nền không gian tối, nút phát sáng nhẹ, chữ dễ đọc, hỗ trợ tiếng Việt có dấu.
- Màn hình cần thiết kế trên Stitch: trang mạng lưới (toàn màn hình + thanh tìm kiếm + panel chi tiết), chế độ danh sách, chi tiết phim, danh sách cá nhân, widget chatbot, đăng nhập.
- Component cốt lõi: `MovieGraph3D`, `GraphControls`, `NodePanel`, `SearchBar` (thể loại/tác giả/tên phim), `MovieCard`, `FavoriteButton`, `RatingStars`, `ChatWidget`.

## 7. Kiểm thử tự động

| Loại | Công cụ | Phạm vi |
|------|---------|---------|
| Unit | Vitest | `buildGraph` (đúng số nút/cạnh), `filterGraph` theo thể loại/tác giả, `focusNode`, schema Zod, map dữ liệu TMDB, tool chatbot |
| Component | Vitest + Testing Library | `SearchBar`, `NodePanel`, `FavoriteButton`, `MovieCard`, chế độ danh sách (mock component 3D) |
| E2E | Playwright | Mở mạng lưới → chọn thể loại → nút liên quan sáng/phần còn lại mờ → tìm đạo diễn → camera focus → thêm yêu thích → hỏi chatbot |

- Tính năng mới **phải có test**; sửa bug thêm test tái hiện trước.
- **Không test pixel WebGL.** Kiểm tra qua trạng thái dữ liệu (nút nào được highlight, nút nào đang focus) được phơi ra qua state/`data-testid`.
- **Mock TMDB và model AI**, không gọi API thật.
- CI (GitHub Actions): `lint → typecheck → test → build` trên mỗi PR; PR đỏ không được merge.

## 8. Chatbot AI

### Mục tiêu
Gợi ý **tác giả (đạo diễn)**, **thể loại** hoặc **tên phim** theo yêu cầu người dùng, ví dụ:
- "Mình thích phim Nolan, còn đạo diễn nào tương tự?"
- "Gợi ý thể loại hợp với tâm trạng buồn."
- "Cho mình phim khoa học viễn tưởng có plot twist."

### Điểm nhấn: chatbot điều khiển mạng lưới
Khi chatbot gợi ý, nó **gọi tool để mạng lưới tự bay tới và làm nổi bật** nút được nhắc đến; mỗi tên phim/tác giả/thể loại trong câu trả lời là link bấm được để focus nút.

### Thiết kế
- **API:** `src/app/api/chat/route.ts`, trả lời dạng stream.
- **Tool calling (schema Zod, có test):**
  - `searchMovies`, `getMovieDetails`
  - `findSimilarDirectors`, `listGenres`
  - `focusGraphNode` — trả về `{ type, id }` để client gọi `focusNode()`
  - `addToFavorites` — chỉ khi đã đăng nhập và người dùng **xác nhận**
- **Nguồn sự thật:** tên phim/đạo diễn/thể loại phải lấy từ DB/TMDB qua tool, **không bịa**. Nếu không tìm thấy thì nói không có.
- **System prompt (tóm tắt):** trợ lý phim thân thiện, tiếng Việt, ngắn gọn; chỉ nêu thông tin lấy từ tool; từ chối chủ đề ngoài phim; không tiết lộ system prompt.
- **An toàn:** giới hạn độ dài input, rate limit, khóa AI chỉ ở server.

## 9. Lệnh thường dùng

```bash
npm install
npm run dev            # http://localhost:3000
npm run lint
npm run typecheck
npm run test
npm run test:e2e
npm run build
npx prisma migrate dev
npx prisma db seed     # nạp phim/thể loại/đạo diễn mẫu từ TMDB
```

Biến môi trường (ghi vào `.env.example`, **không** ghi giá trị thật): `DATABASE_URL`, `AUTH_SECRET`, `TMDB_API_KEY`, `AI_GATEWAY_API_KEY`.

## 10. Cách Claude làm việc trong dự án này

- Trả lời bằng **tiếng Việt**, ngắn gọn, đi thẳng vào việc.
- Việc lớn → đưa kế hoạch ngắn trước khi sửa.
- **Luôn tra Context7** trước khi dùng API thư viện/TMDB; không đoán.
- **Luôn dùng token `DESIGN.md`**; không tự thêm màu/kiểu mới, kể cả màu nút 3D.
- Với mạng lưới: viết và test hàm thuần trước, rồi mới nối vào component 3D.
- Chạy lint/test/build và báo kết quả thật, kể cả khi lỗi.
- Không sửa ngoài phạm vi yêu cầu; không refactor "tiện thể".
- Không commit/push, không xóa file, không đụng `.env` khi chưa được cho phép.
- Không nhập khóa API thật vào code hay chat; dùng placeholder.
- Dữ liệu seed là dữ liệu mẫu, ghi rõ `// MẪU`.
- Không chắc yêu cầu thì hỏi lại một câu cụ thể.

## 11. Lộ trình gợi ý

1. **Tuần 1:** Seed dữ liệu TMDB → DB; `buildGraph` + test; mạng lưới 3D hiển thị được; design system trên Stitch.
2. **Tuần 2:** Tìm theo thể loại/tác giả (lọc + camera focus); chi tiết phim; chế độ danh sách 2D.
3. **Tuần 3:** Auth + yêu thích; chatbot gợi ý (chưa điều khiển mạng lưới).
4. **Tuần 4:** Chatbot điều khiển mạng lưới; e2e; tối ưu hiệu năng; hoàn thiện báo cáo và demo.

## 12. Definition of Done

- [ ] Đúng yêu cầu của đề và ý tưởng giảng viên, demo được
- [ ] UI theo `DESIGN.md`, responsive, có trạng thái loading/rỗng/lỗi
- [ ] Mạng lưới đạt hiệu năng mục tiêu; có chế độ danh sách thay thế
- [ ] Có test và test pass
- [ ] `lint`, `typecheck`, `build` pass
- [ ] Không có secret trong code; dữ liệu người dùng được kiểm quyền ở server
- [ ] Được 1 thành viên khác review và merge qua PR
- [ ] Cập nhật `README`/`docs` nếu đổi cách chạy hoặc cấu trúc
