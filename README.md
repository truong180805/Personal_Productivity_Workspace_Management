# OmniDash — Personal Productivity & Workspace Management

> Ứng dụng quản lý công việc, dự án, ghi chú và không gian làm việc, kết hợp **Next.js Web App**, **Node.js REST API** và **Chrome Extension (Manifest V3)**.
>
> **Trạng thái:** Dự án học tập/portfolio, đang tiếp tục hoàn thiện. Chạy và kiểm thử trong môi trường phát triển trước khi triển khai công khai.

## 1. Tổng quan

OmniDash giúp người dùng tổ chức hoạt động theo **Workspace** (tập hợp các tab/đường dẫn web), quản lý **Project**, **Task**, **Note** và **Reminder**. Tiện ích Chrome cung cấp side panel để truy cập nhanh dữ liệu theo tab đang mở và mở các URL đã lưu trong workspace.

### Chức năng có trong mã nguồn

- **Tài khoản:** Đăng ký, đăng nhập với JWT và mật khẩu băm bằng bcrypt; quên/đặt lại mật khẩu qua email.
- **Workspace:** Tạo, xem, sửa, xóa không gian làm việc; lưu các URL/tab liên quan.
- **Project & Task:** Quản lý dự án, tác vụ, công việc con, mức ưu tiên, tiến độ và thời hạn.
- **Notes & Reminders:** Ghi chú liên kết với ngữ cảnh làm việc, nhắc nhở định kỳ; Chrome Extension sử dụng `chrome.alarms` và `chrome.notifications`.
- **Dashboard & Calendar:** Tổng hợp thông tin và hiển thị công việc theo lịch trên giao diện web.
- **Admin:** Một số API quản trị (thống kê, người dùng, tình trạng hệ thống, xuất dữ liệu) được bảo vệ bằng middleware kiểm tra quyền `ADMIN`.
- **Chrome Extension:** Side panel, nhận diện URL tab đang xem, thao tác với workspace và mở các tab đã lưu.

> **Lưu ý:** Sự hiện diện của chức năng trong mã nguồn không đồng nghĩa mọi luồng đã được kiểm thử tích hợp. Việc đồng bộ danh tính từ Web sang Extension hiện còn thiếu xử lý message, xem mục [Giới hạn hiện tại](#8-giới-hạn-hiện-tại).

## 2. Công nghệ

| Thành phần | Công nghệ trong dự án |
| --- | --- |
| Web | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Zustand |
| API | Node.js, Express 5, JWT, bcrypt, Nodemailer |
| Database | PostgreSQL, Prisma ORM/Client 7, `@prisma/adapter-pg` |
| Extension | Chrome Extension Manifest V3, Chrome Tabs / Storage / Side Panel / Alarms API |
| Công cụ | npm, Git |

## 3. Kiến trúc

```mermaid
flowchart LR
    U[Người dùng] --> W[Next.js Web App]
    U --> E[Chrome Extension MV3]
    W --> A[Express API]
    E --> A
    A --> C[Routes & Controllers]
    C --> P[Prisma Client / PostgreSQL Adapter]
    P --> D[(PostgreSQL)]
```

Backend hiện tổ chức theo **Routes → Controllers → Prisma Client → PostgreSQL**. Dự án có định hướng kiến trúc phân lớp, nhưng **chưa có Service/Repository tách riêng cho hầu hết nghiệp vụ**; không nên mô tả là đã triển khai đầy đủ Controller–Service–Repository.

## 4. Cấu trúc thư mục

```text
.
├── Backend/
│   ├── prisma/
│   │   ├── migrations/
│   │   ├── schema.prisma
│   │   └── seed.js
│   ├── prisma.config.ts
│   ├── src/
│   │   ├── config/            # Prisma + PostgreSQL adapter
│   │   ├── controllers/       # Xử lý các API nghiệp vụ
│   │   ├── middlewares/       # Middleware quản trị
│   │   ├── routes/            # Khai báo API endpoints
│   │   ├── utils/             # Gửi email
│   │   └── server.js
│   └── package.json
├── frontend/
│   ├── app/                   # Next.js App Router, trang và components
│   ├── public/
│   └── package.json
├── extension/
│   ├── manifest.json
│   ├── background.js
│   ├── content.js
│   ├── sidepanel.html
│   └── sidepanel.js
└── README.md
```

> **Chú ý phân biệt chữ hoa/chữ thường:** Thư mục Backend trong repository là **`Backend/`**, không phải `backend/`.

## 5. Cài đặt và chạy local

### Yêu cầu

- **Node.js 22 LTS** (khuyến nghị cho bộ công nghệ trong repository) và npm.
- **PostgreSQL** đang hoạt động; có quyền tạo database.
- **Google Chrome** nếu muốn chạy extension.
- Ba terminal riêng cho database (nếu cần), Backend và Frontend.

### Bước 1 — Lấy mã nguồn

```bash
git clone <URL_REPOSITORY_CUA_BAN>
cd Personal_Productivity_Workspace_Management-main
```

Nếu tải ZIP từ GitHub, giải nén và mở terminal trong **thư mục gốc** chứa `Backend/`, `frontend/` và `extension/`. Thay dòng `cd` bằng tên thư mục thực tế nếu khác.

### Bước 2 — Tạo PostgreSQL database

Tạo database tên `omnidash` bằng pgAdmin hoặc `psql`:

```sql
CREATE DATABASE omnidash;
```

### Bước 3 — Cấu hình và chạy Backend

```bash
cd Backend
npm ci
```

Tạo **`Backend/.env`** với nội dung mẫu (thay toàn bộ giá trị theo máy của bạn):

```dotenv
PORT=5000
DATABASE_URL="postgresql://postgres:YOUR_DB_PASSWORD@localhost:5432/omnidash?schema=public"
JWT_SECRET="CHANGE_TO_A_LONG_RANDOM_SECRET"
EMAIL_USER="your-email@gmail.com"
EMAIL_PASS="YOUR_EMAIL_APP_PASSWORD"
```

- `DATABASE_URL`, `JWT_SECRET`: cần cho truy cập dữ liệu và đăng nhập.
- `EMAIL_USER`, `EMAIL_PASS`: dùng cho chức năng gửi email đặt lại mật khẩu; cấu hình theo Gmail App Password/tài khoản SMTP phù hợp.
- **Không commit `.env` hoặc thông tin đăng nhập thật lên GitHub.** File `.env` hiện được bỏ qua trong `.gitignore`.

Chạy migrations đã có, tạo Prisma Client, sau đó khởi động API:

```bash
npx prisma migrate deploy
npx prisma generate
npm run dev
```

Kiểm tra API tại **http://localhost:5000/api/health**. Dự án hiện không có script `test` trong `Backend/package.json`.

**Dữ liệu mẫu (tùy chọn, chỉ dùng trong database local):**

```bash
npx prisma db seed
```

Script `prisma/seed.js` tạo người dùng và dữ liệu giả lập với mật khẩu thử nghiệm cố định. **Không chạy seed trên cơ sở dữ liệu thật hoặc hệ thống công khai.**

### Bước 4 — Chạy Frontend

Mở terminal mới tại thư mục gốc dự án:

```bash
cd frontend
npm ci
npm run dev
```

Truy cập **http://localhost:3000**.

Frontend hiện gọi API tại **`http://localhost:5000`** trực tiếp trong nhiều file. Nếu đổi cổng hoặc triển khai ở domain khác, cần điều chỉnh các URL này trong mã nguồn; chỉ thêm biến `.env` frontend sẽ **chưa** tự thay đổi URL.

### Bước 5 — Nạp Chrome Extension (tùy chọn)

1. Mở `chrome://extensions`.
2. Bật **Developer mode**.
3. Chọn **Load unpacked** rồi chọn thư mục `extension/`.
4. Mở OmniDash ở `http://localhost:3000`, đăng nhập, sau đó mở side panel của extension.

`manifest.json` hiện chỉ inject content script cho `http://localhost:3000/*`. Extension gọi API ở `http://localhost:5000/api`. **Liên kết user giữa Web và Extension hiện chưa đồng bộ đầy đủ**; nếu side panel hiển thị "Chưa liên kết tài khoản", cần hoàn thiện listener cho message `SAVE_USER_ID` ở background script trước khi coi đây là luồng hoàn chỉnh.

## 6. Các nhóm API chính

| Base path | Chức năng |
| --- | --- |
| `GET /api/health` | Kiểm tra API đang chạy |
| `/api/auth` | Đăng ký, đăng nhập, quên/đặt lại mật khẩu |
| `/api/users` | Hồ sơ người dùng, đổi mật khẩu |
| `/api/workspaces` | Workspace và danh sách tab đã lưu |
| `/api/projects` | Quản lý dự án |
| `/api/tasks` | Quản lý công việc |
| `/api/notes` | Quản lý ghi chú |
| `/api/reminders` | Quản lý nhắc nhở |
| `/api/dashboard` | Thống kê tổng quan |
| `/api/admin` | API quản trị (có middleware `isAdmin`) |

Chi tiết HTTP method và request body nằm trong `Backend/src/routes/` và `Backend/src/controllers/`. Chưa có tài liệu OpenAPI/Swagger trong repository.

## 7. Hướng phát triển

- Bổ sung middleware xác thực JWT và kiểm tra quyền sở hữu vào toàn bộ API cần bảo vệ.
- Hoàn thiện đồng bộ tài khoản Web ↔ Extension và kiểm thử chức năng mở/lưu tab.
- Tách dần xử lý nghiệp vụ thành **Service** và truy cập dữ liệu thành **Repository** khi refactor.
- Gom API URL và frontend URL vào cấu hình môi trường.
- Bổ sung validation, error handling và automated tests.
- Hoàn thiện hướng dẫn deploy và ảnh/video demo thực tế.

## 8. Giới hạn hiện tại

- API quản lý Task/Project/Workspace/Note/Reminder hiện chưa áp dụng kiểm tra xác thực và quyền sở hữu nhất quán. **Không nên public API này trước khi sửa.**
- Giao tiếp Web → Extension gửi `SAVE_USER_ID` nhưng background script chưa xử lý message tương ứng.
- Backend hiện gọi Prisma trực tiếp trong controller ở nhiều module; kiến trúc phân lớp đầy đủ là **mục tiêu refactor**, chưa phải hiện trạng.
- Chưa có bộ kiểm thử tự động/CI được cấu hình đầy đủ; chưa xác minh một bản triển khai production.
- Đường dẫn localhost và reset-password URL đang được hardcode ở nhiều vị trí.

## 9. Ghi chú portfolio

Đây là dự án dùng để học tập và xây dựng hồ sơ thực tập Backend. README mô tả **chức năng thể hiện trong phiên bản mã nguồn hiện có**; những nội dung ở phần hướng phát triển **không được coi là đã hoàn thành**.

---

**Người thực hiện:** Nguyễn Văn Trường  
**GitHub:** https://github.com/truong180805
