# CLAUDE.md — Lịch học & Deadline cho sinh viên (Study Planner)

File này là luật làm việc cho Claude Code trong repo. Đọc kỹ trước khi viết bất kỳ dòng code nào.

## 1. Tổng quan dự án

Ứng dụng web giúp sinh viên quản lý môn học, thời khóa biểu hằng tuần và các deadline bài tập, kèm chatbot AI trả lời về lịch học và giúp lên kế hoạch làm bài.

Nhóm 3 người, nên ưu tiên **đơn giản, chạy được, có test** hơn là nhiều tính năng.

### Tính năng (MVP)
1. Đăng ký / đăng nhập (email + mật khẩu)
2. Quản lý môn học: tên môn, mã môn, giảng viên, màu hiển thị
3. Thời khóa biểu: buổi học hằng tuần (môn, thứ, giờ bắt đầu, giờ kết thúc, phòng); không cho hai buổi học trùng giờ
4. Deadline: tiêu đề, môn, mô tả, hạn nộp, độ ưu tiên (thấp / trung bình / cao), trạng thái (chưa làm / đang làm / đã xong)
5. Dashboard: lớp học hôm nay, deadline trong 7 ngày tới, deadline quá hạn
6. Xem lịch theo tuần: buổi học và deadline trên cùng một lưới thứ 2 → chủ nhật
7. Chatbot AI: trả lời câu hỏi về lịch và deadline của người dùng ("Tuần này tôi có deadline gì?", "Thứ 4 tôi học gì?"), gợi ý chia nhỏ bài lớn và sắp xếp thứ tự làm bài

Ngoài phạm vi (không làm nếu chưa được yêu cầu): gửi email/thông báo, đồng bộ Google Calendar, chia sẻ lịch giữa các người dùng, ứng dụng mobile.

## 2. Tech stack

| Phần | Công nghệ |
|---|---|
| Framework | Next.js 14 (App Router) + TypeScript |
| UI | Tailwind CSS, theo design system trong `DESIGN.md` |
| Database | SQLite + Prisma ORM |
| Auth | NextAuth (Credentials provider), mật khẩu hash bằng bcrypt |
| Validation | Zod |
| Xử lý ngày giờ | date-fns + date-fns-tz |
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
    dashboard/                 # trang chủ sau khi đăng nhập
    courses/                   # danh sách, tạo, sửa môn học
    schedule/                  # lịch theo tuần
    tasks/                     # danh sách, tạo, sửa deadline
    api/
      courses/route.ts         # GET, POST
      courses/[id]/route.ts    # GET, PUT, DELETE
      sessions/route.ts        # GET, POST buổi học
      sessions/[id]/route.ts   # PUT, DELETE
      tasks/route.ts           # GET (lọc theo trạng thái, môn, khoảng ngày), POST
      tasks/[id]/route.ts      # GET, PUT, DELETE
      chat/route.ts            # chatbot
  components/
    ui/                        # Button, Input, Card, Chip, Badge... theo DESIGN.md
    course/                    # CourseCard, CourseForm
    schedule/                  # WeekGrid, SessionForm
    task/                      # TaskItem, TaskForm, TaskFilters
    chat/                      # ChatWidget
  lib/
    db.ts                      # Prisma client
    auth.ts
    validators.ts              # Zod schemas
    date.ts                    # hàm ngày giờ: quá hạn, sắp tới hạn, đầu/cuối tuần
    schedule.ts                # kiểm tra trùng giờ buổi học
    chat.ts                    # logic gọi Gemini API
prisma/
  schema.prisma
  seed.ts                      # dữ liệu mẫu: 4 môn, ~10 buổi học, ~8 deadline
tests/
  unit/
  api/
  e2e/
```

## 4. Mô hình dữ liệu

- `User`: id, email, passwordHash, name, createdAt
- `Course`: id, userId, name, code (ví dụ "WEB101"), lecturer (tùy chọn), color (mã màu từ bảng màu môn học trong DESIGN.md)
- `ClassSession`: id, courseId, dayOfWeek (1 = thứ 2 … 7 = chủ nhật), startTime, endTime (chuỗi "HH:mm"), room (tùy chọn)
- `Task`: id, userId, courseId (tùy chọn), title, description, dueAt (DateTime), priority (`LOW` | `MEDIUM` | `HIGH`), status (`TODO` | `IN_PROGRESS` | `DONE`), createdAt, updatedAt

Quy tắc:
- Người dùng chỉ được xem / sửa / xóa dữ liệu của chính mình.
- Xóa môn học thì xóa luôn các buổi học của môn đó; deadline của môn đó giữ lại nhưng `courseId` thành null.
- `endTime` phải sau `startTime`; hai buổi học cùng thứ không được chồng giờ.

### Ngày giờ
- Lưu `dueAt` trong database theo UTC; hiển thị và tính toán theo múi giờ `Asia/Ho_Chi_Minh`.
- "Quá hạn" = `dueAt` < hiện tại và status khác `DONE`.
- "Sắp tới hạn" = trong 7 ngày tới và status khác `DONE`.
- Tuần bắt đầu từ thứ 2.
- Mọi logic ngày giờ nằm trong `lib/date.ts`, nhận "thời điểm hiện tại" làm tham số để test được (không gọi `new Date()` rải rác trong code).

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
- Validate mọi input API bằng Zod; trả lỗi dạng `{ error: string }` với status code đúng (400 dữ liệu sai, 401 chưa đăng nhập, 404 không tìm thấy hoặc không phải của mình, 409 trùng giờ).
- Đặt tên: component `PascalCase`, hàm/biến `camelCase`, file component `PascalCase.tsx`.
- Chữ trên giao diện bằng tiếng Việt; comment tiếng Việt ngắn gọn, chỉ ở chỗ logic khó.

### Git
- Nhánh: `feature/<ten-tinh-nang>`, `fix/<ten-loi>`
- Commit theo Conventional Commits: `feat: thêm form tạo deadline`, `fix: ...`, `test: ...`
- Không commit thẳng vào `main`; tạo Pull Request, cần ít nhất 1 thành viên khác review.

## 6. Test tự động

- **Unit (Vitest):** `lib/date.ts` (quá hạn, sắp tới hạn, đầu/cuối tuần, đổi múi giờ), `lib/schedule.ts` (trùng giờ, giờ kết thúc trước giờ bắt đầu), validators, hàm tạo prompt chatbot.
- **API (Vitest):** mỗi route có test cho trường hợp thành công, input sai, chưa đăng nhập, truy cập dữ liệu của người khác; riêng `sessions` có test trùng giờ trả 409.
- **E2E (Playwright):** đăng ký → đăng nhập → thêm môn → thêm buổi học → thêm deadline → thấy deadline trên dashboard → đánh dấu đã xong → hỏi chatbot.
- Test có ngày giờ phải cố định "thời điểm hiện tại" (truyền tham số hoặc fake timers), không phụ thuộc ngày chạy test.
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
- Server đưa vào system prompt: ngày giờ hiện tại (giờ Việt Nam), danh sách môn học, thời khóa biểu, deadline chưa xong trong 14 ngày tới và deadline quá hạn của người dùng. Chỉ gửi dữ liệu cần thiết, không gửi email hay thông tin tài khoản.
- Bot chỉ đọc dữ liệu, **không tự tạo/sửa/xóa** môn học hay deadline trong MVP.
- Bot giúp lên kế hoạch, nhắc lịch, chia nhỏ bài tập; **không làm hộ nội dung bài tập**. Câu hỏi ngoài chủ đề học tập thì lịch sự từ chối.
- Trả lời bằng tiếng Việt, ngắn gọn; khi nhắc deadline thì ghi rõ thứ, ngày và giờ.
- Giới hạn lịch sử hội thoại 10 tin gần nhất để tiết kiệm token.
- Xử lý lỗi API: hiện thông báo thân thiện, không lộ lỗi kỹ thuật.
- Gói miễn phí có giới hạn số request: khi Gemini trả lỗi 429 (quá giới hạn), báo người dùng "Chatbot đang bận, vui lòng thử lại sau ít phút" thay vì báo lỗi chung.

## 8. Design system

- Thiết kế màn hình trên **Google Stitch**, xuất token (màu, font, spacing, bo góc) vào `DESIGN.md`.
- Mọi component UI phải dùng token trong `DESIGN.md` và cấu hình trong `tailwind.config.ts`; không hard-code mã màu (riêng màu của từng môn học lấy từ bảng màu môn học trong `DESIGN.md`).
- Trước khi tạo component mới, kiểm tra `components/ui/` xem đã có chưa.
- Giao diện responsive (mobile trước); lưới lịch tuần trên mobile hiển thị dạng danh sách theo ngày.
- Deadline quá hạn và ưu tiên cao phải phân biệt được bằng cả màu lẫn chữ/icon, không chỉ dựa vào màu.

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

## 11. Không được làm

- Không xóa hay sửa test để test "xanh".
- Không tự ý đổi cấu trúc thư mục hoặc schema database khi chưa hỏi.
- Không chạy lệnh xóa dữ liệu (`prisma migrate reset`, `rm -rf`) khi chưa được đồng ý.
- Không thêm tính năng ngoài phạm vi MVP.
