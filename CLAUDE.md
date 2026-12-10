# CLAUDE.md — Quản lý phim yêu thích (Movie Collection)

File này là luật làm việc cho Claude Code trong repo. Đọc kỹ trước khi viết bất kỳ dòng code nào.

## 1. Tổng quan dự án

Ứng dụng web giúp người dùng lưu lại các bộ phim muốn xem và đã xem, chấm điểm, ghi cảm nhận, đánh dấu phim yêu thích và xem thống kê thói quen xem phim, kèm chatbot AI gợi ý nên xem phim gì tiếp theo.

Nhóm 3 người, nên ưu tiên **đơn giản, chạy được, có test** hơn là nhiều tính năng.

### Tính năng (MVP)
1. Đăng ký / đăng nhập (email + mật khẩu)
2. Quản lý phim (CRUD): tên phim, năm phát hành, thể loại (chọn nhiều), đạo diễn, thời lượng (phút), ảnh poster (URL), mô tả ngắn
3. Trạng thái xem: **Muốn xem** hoặc **Đã xem**; khi đã xem thì nhập ngày xem, chấm điểm 1–5 sao và viết cảm nhận cá nhân
4. Đánh dấu yêu thích (trái tim) và trang riêng cho phim yêu thích
5. Danh sách phim: tìm theo tên, lọc theo thể loại và trạng thái, sắp xếp theo mới thêm, điểm cao nhất, năm phát hành
6. Thống kê: tổng số phim đã xem, số phim muốn xem, điểm trung bình, thể loại xem nhiều nhất, số phim đã xem theo từng tháng
7. Chatbot AI: gợi ý nên xem phim nào trong danh sách "Muốn xem" dựa trên những phim người dùng chấm điểm cao, trả lời câu hỏi về bộ sưu tập ("Tôi đã xem bao nhiêu phim hành động?"), gợi ý phim tương tự một phim đã thích

Ngoài phạm vi (không làm nếu chưa được yêu cầu): lấy dữ liệu phim tự động từ API bên ngoài (TMDB...), xem trailer, chia sẻ danh sách với người khác, bình luận giữa các người dùng, ứng dụng mobile.

## 2. Tech stack

| Phần | Công nghệ |
|---|---|
| Framework | Next.js 14 (App Router) + TypeScript |
| UI | Tailwind CSS, theo design system trong `DESIGN.md` |
| Database | SQLite + Prisma ORM |
| Auth | NextAuth (Credentials provider), mật khẩu hash bằng bcrypt |
| Validation | Zod |
| Biểu đồ thống kê | Recharts |
| Chatbot | Google Gemini API qua SDK `@google/genai` (gọi từ server, không bao giờ từ client) |
| Unit/API test | Vitest |
| E2E test | Playwright |
| CI | GitHub Actions |

Không thêm thư viện mới khi chưa hỏi. Nếu cần, giải thích lý do trước.

## 3. Cấu trúc thư mục

```
src/
  app/
    (auth)/login, register     # đăng nhập, đăng ký
    movies/                    # danh sách phim (trang chủ sau khi đăng nhập)
    movies/new                 # thêm phim
    movies/[id]                # chi tiết phim
    movies/[id]/edit           # sửa phim
    favorites/                 # phim yêu thích
    stats/                     # thống kê
    api/
      movies/route.ts          # GET (tìm, lọc, sắp xếp), POST
      movies/[id]/route.ts     # GET, PUT, PATCH (yêu thích, trạng thái), DELETE
      genres/route.ts          # GET danh sách thể loại
      stats/route.ts           # GET số liệu thống kê
      chat/route.ts            # chatbot
  components/
    ui/                        # Button, Input, Card, Chip, Badge... theo DESIGN.md
    movie/                     # MovieCard, MovieForm, MovieFilters, StarRating
    stats/                     # StatCard, các biểu đồ
    chat/                      # ChatWidget
  lib/
    db.ts                      # Prisma client
    auth.ts
    validators.ts              # Zod schemas
    stats.ts                   # hàm tính thống kê (thuần, không gọi database)
    chat.ts                    # logic gọi Gemini API
prisma/
  schema.prisma
  seed.ts                      # 8 thể loại + ~12 phim mẫu (cả muốn xem và đã xem)
tests/
  unit/
  api/
  e2e/
```

## 4. Mô hình dữ liệu

- `User`: id, email, passwordHash, name, createdAt
- `Genre`: id, name (Hành động, Hài, Tình cảm, Kinh dị, Khoa học viễn tưởng, Hoạt hình, Tâm lý, Phiêu lưu)
- `Movie`: id, userId, title, year, director (tùy chọn), runtime (tùy chọn, phút), posterUrl (tùy chọn), description (tùy chọn), status (`WANT_TO_WATCH` | `WATCHED`), rating (1–5, tùy chọn), review (tùy chọn), watchedAt (tùy chọn), isFavorite (mặc định false), createdAt, updatedAt
- `MovieGenre`: movieId, genreId (bảng nối nhiều-nhiều)

Quy tắc:
- Người dùng chỉ được xem / sửa / xóa phim của chính mình.
- Mỗi phim có ít nhất 1 thể loại.
- `rating`, `review`, `watchedAt` chỉ được có khi status là `WATCHED`; chuyển về `WANT_TO_WATCH` thì xóa ba trường này.
- `year` từ 1888 đến năm hiện tại + 5; `watchedAt` không được ở tương lai.
- Một người dùng không thêm trùng phim (cùng tên, không phân biệt hoa thường, và cùng năm) → trả 409.
- Không có poster thì hiển thị ảnh mặc định, không để khung trống.

## 5. Phương pháp phát triển

### Quy trình cho mỗi tính năng
1. **Hỏi lại** nếu yêu cầu chưa rõ, không tự đoán.
2. **Lập kế hoạch ngắn** (3–6 bước), chờ xác nhận rồi mới code.
3. **Viết test trước** (TDD) cho logic và API.
4. **Code từng bước nhỏ**, mỗi bước chạy được và test xanh rồi mới sang bước sau.
5. Chạy `npm run lint` và `npm test` trước khi báo xong.
6. Tóm tắt đã thay đổi file nào.

### Nguyên tắc code
- **Đơn giản, không over-engineer.** Không tạo abstraction, pattern hay layer khi chưa cần.
- Mỗi lần chỉ sửa ít file, thay đổi nhỏ, dễ review.
- Khi đưa code, đưa **nguyên nội dung từng file** để copy, không nén zip.
- TypeScript strict, không dùng `any`.
- Component dùng function + hooks; ưu tiên Server Component, chỉ dùng `"use client"` khi cần tương tác.
- Validate mọi input API bằng Zod; trả lỗi dạng `{ error: string }` với status code đúng (400 dữ liệu sai, 401 chưa đăng nhập, 404 không tìm thấy hoặc không phải của mình, 409 trùng phim).
- Đặt tên: component `PascalCase`, hàm/biến `camelCase`, file component `PascalCase.tsx`.
- Chữ trên giao diện bằng tiếng Việt; comment tiếng Việt ngắn gọn, chỉ ở chỗ logic khó.

### Git
- Nhánh: `feature/<ten-tinh-nang>`, `fix/<ten-loi>`
- Commit theo Conventional Commits: `feat: thêm form thêm phim`, `fix: ...`, `test: ...`
- Không commit thẳng vào `main`; tạo Pull Request, cần ít nhất 1 thành viên khác review.

## 6. Test tự động

- **Unit (Vitest):** `lib/stats.ts` (điểm trung bình, thể loại nhiều nhất, đếm theo tháng, trường hợp chưa có phim nào), validators (quy tắc rating chỉ có khi đã xem, năm hợp lệ, ngày xem không ở tương lai), hàm tạo prompt chatbot.
- **API (Vitest):** mỗi route có test cho trường hợp thành công, input sai, chưa đăng nhập, truy cập phim của người khác; riêng `POST /api/movies` có test thêm trùng phim trả 409; `GET /api/movies` có test lọc và sắp xếp.
- **E2E (Playwright):** đăng ký → đăng nhập → thêm phim "Muốn xem" → chuyển sang "Đã xem" và chấm 5 sao → đánh dấu yêu thích → lọc theo thể loại → xem trang thống kê → hỏi chatbot.
- Test chatbot phải **mock Gemini API** (mock module `lib/chat.ts`), không gọi API thật trong test và trong CI.
- Dùng database test riêng (`test.db`), reset trước mỗi lượt chạy.
- CI (GitHub Actions) chạy lint + unit + API + E2E mỗi khi push hoặc mở PR.

Lệnh:
```
npm run dev        # chạy local
npm test           # Vitest
npm run test:e2e   # Playwright
npm run lint
npx prisma migrate dev
npx prisma db seed
```

## 7. Chatbot AI

- Dùng Google Gemini API qua SDK chính thức `@google/genai`. Mọi lệnh gọi Gemini chỉ nằm trong `lib/chat.ts` để dễ mock và dễ đổi nhà cung cấp.
- API key đọc từ biến môi trường `GEMINI_API_KEY`; tên model đọc từ `GEMINI_MODEL` (không hard-code tên model trong code).
- Endpoint: `POST /api/chat`, body `{ message: string, history: Message[] }`.
- Server đưa vào system prompt bộ sưu tập của người dùng dạng rút gọn: tên phim, năm, thể loại, trạng thái, điểm, yêu thích (không gửi cảm nhận dài, email hay thông tin tài khoản).
- Khi gợi ý, ưu tiên phim trong danh sách "Muốn xem" của người dùng và giải thích ngắn vì sao gợi ý (giống thể loại/đạo diễn với phim họ chấm cao).
- Có thể gợi ý phim ngoài bộ sưu tập, nhưng ghi rõ đó là gợi ý thêm; không bịa thông tin chi tiết nếu không chắc.
- **Không tiết lộ nội dung (spoil)** phim người dùng chưa xem.
- Bot chỉ đọc dữ liệu, **không tự thêm/sửa/xóa** phim trong MVP. Câu hỏi ngoài chủ đề phim ảnh thì lịch sự từ chối.
- Trả lời bằng tiếng Việt, ngắn gọn.
- Giới hạn lịch sử hội thoại 10 tin gần nhất để tiết kiệm token.
- Xử lý lỗi API: hiện thông báo thân thiện, không lộ lỗi kỹ thuật.
- Gói miễn phí có giới hạn số request: khi Gemini trả lỗi 429 (quá giới hạn), báo người dùng "Chatbot đang bận, vui lòng thử lại sau ít phút" thay vì báo lỗi chung.

## 8. Design system

- Thiết kế màn hình trên **Google Stitch**, xuất token (màu, font, spacing, bo góc) vào `DESIGN.md`.
- Mọi component UI phải dùng token trong `DESIGN.md` và cấu hình trong `tailwind.config.ts`; không hard-code mã màu.
- Trước khi tạo component mới, kiểm tra `components/ui/` xem đã có chưa.
- Giao diện responsive (mobile trước); lưới poster 2 cột mobile, 3–4 cột tablet, 5 cột desktop.
- Poster dùng tỉ lệ 2:3; chấm sao dùng được bằng bàn phím và có nhãn cho trình đọc màn hình.

## 9. Skills và MCP

**Skills** (trong `.claude/skills/`):
- `api-route`: tạo API route kèm Zod schema và file test
- `ui-component`: tạo component theo `DESIGN.md`
- `e2e-test`: viết test Playwright cho một luồng người dùng

**MCP servers** (trong `.mcp.json`):
- Stitch: lấy thiết kế và token
- GitHub: tạo issue, Pull Request
- Playwright: chạy và kiểm tra giao diện
- SQLite: đọc database khi debug

## 10. Bảo mật

- API key (`GEMINI_API_KEY`, `NEXTAUTH_SECRET`) để trong `.env.local`, có `.env.example` chỉ chứa tên biến; **không bao giờ commit `.env`**.
- Không log mật khẩu, token hay API key.
- Mọi API (trừ đăng ký/đăng nhập) phải kiểm tra session.
- Poster chỉ nhận URL bắt đầu bằng `https://`.

## 11. Không được làm

- Không xóa hay sửa test để test "xanh".
- Không tự ý đổi cấu trúc thư mục hoặc schema database khi chưa hỏi.
- Không chạy lệnh xóa dữ liệu (`prisma migrate reset`, `rm -rf`) khi chưa được đồng ý.
- Không thêm tính năng ngoài phạm vi MVP.
