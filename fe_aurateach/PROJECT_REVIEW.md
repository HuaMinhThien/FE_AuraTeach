# Đánh Giá Tổng Quan Dự Án `fe_aurateach` (AuraTeach Frontend & Mock API)

> Tài liệu này tổng hợp kết quả đọc toàn bộ mã nguồn trong `d:\project\FE_AuraTeach\fe_aurateach\src` kết hợp góc nhìn `/ponytail-review` (tối giản hóa, loại bỏ code thừa/over-engineering và đảm bảo an toàn hệ thống).

---

## 1. Tổng Quan Dự Án

**AuraTeach (`fe_aurateach`)** là nền tảng kết nối gia sư – học viên (1-1 và nhóm nhỏ) xây dựng trên **Next.js 16 (App Router)** + **React 19**, sử dụng `json-server` (`src/app/api/data.json`, port `3007`) làm backend giả lập và **PeerJS** cho phòng học video trực tuyến.

### Tech Stack chính
- **Framework:** `next@^16.3.0`, `react@19.2.4`, `babel-plugin-react-compiler` (`reactCompiler: true` trong `next.config.mjs`)
- **Auth & Tiện ích:** `next-auth@^4.24.15`, `js-cookie`, `axios`, `nodemailer`, `node-cron`
- **UI & Biểu đồ:** `tailwindcss@^4`, CSS Modules + CSS thuần, `react-icons`, `recharts`
- **Video Call:** `peerjs@^1.5.5`
- **Mock DB:** `json-server` chạy trên `src/app/api/data.json` (port `3007`)

### Cấu trúc phân hệ trong `src/app/`
1. **`(public)` & `(student-private)`:** Trang chủ, tìm gia sư (`tutorList`), tìm lớp (`classList`), tạo yêu cầu lớp (`createSchedule`), đăng nhập/đăng ký/quên mật khẩu (`(auth)`), hồ sơ (`profile`), lớp của tôi (`my-classes`), lịch sử đặt lớp (`lich-su-book`), nhắn tin (`messenger`), báo cáo gia sư (`report-tutor`).
2. **`(tutor)`:** Dashboard (`tutor-dashboard`), quản lý lớp (`classroom-management`), lớp được đề xuất (`proposed-class`), lịch dạy (`schedule`), bảng công & dạy bù (`timesheet`), xác nhận buổi học (`tutor-confirm-session`), thu nhập & rút tiền (`income`), hồ sơ gia sư (`profile-tutor`), nhắn tin (`tutor-messenger`).
3. **`(admin)`:** Dashboard (`admin-dashboard`), duyệt gia sư & yêu cầu cập nhật (`admin-tutor-approval`), quản lý tài khoản (`admin-account-management`), quản lý & tạo lớp (`admin-classes-management`, `admin-create-class`), duyệt rút tiền (`admin-tutor-payout-requests`), xử lý báo cáo (`admin-tutor-reports`), quản lý nội dung (`admin-content-management`), thông báo (`admin-notifications`), chat hỗ trợ (`admin-chat`).
4. **`room/[roomId]`:** Phòng học video trực tuyến dùng WebRTC/PeerJS (`VideoCallRoom`, `useVideoCall`).
5. **`api/`:** 39 route handlers phục vụ auth, booking, lớp học, gợi ý lớp, thanh toán/hoàn tiền, thông báo, cron, quản trị.

---

## 2. Ưu Điểm

1. **Nghiệp vụ đầy đủ, rõ luồng cho cả 3 vai trò (Student – Tutor – Admin):**
   - Bao phủ trọn vẹn vòng đời sử dụng: đăng ký/duyệt gia sư, tạo lớp/yêu cầu mở lớp, gợi ý lớp cho gia sư, đặt lớp & kiểm tra trùng lịch, thanh toán/chia doanh thu (65% gia sư / 35% nền tảng), xác nhận buổi học, dạy bù, rút tiền, báo cáo vi phạm, chat và video call.
2. **Tổ chức thư mục theo Route Groups khá trực quan:**
   - Tách rõ `(public)`, `(student-private)`, `(tutor)`, `(admin)` và `api/` giúp dễ định vị màn hình theo từng vai trò.
3. **Có tách lớp `services/` và `lib/email.js` cho một số nghiệp vụ phức tạp:**
   - Ví dụ: `src/lib/email.js` tập trung hóa gửi mail và mẫu thông báo; `src/services/classSuggestionService.js` gom logic gợi ý/nhận/hủy lớp; `src/app/api/classes/check-conflict/route.js` xử lý kiểm tra trùng lịch.
4. **Đã cấu hình sẵn nền tảng Next.js hiện đại:**
   - Bật `reactCompiler: true` và cấu hình `images.remotePatterns` trong `next.config.mjs`.

---

## 3. Nhược Điểm & Các Vấn Đề Nghiêm Trọng

### A. Bảo mật & Phân quyền (Mức độ: Nghiêm trọng)
1. **Không xác thực/phân quyền trên hầu hết API routes (37/39 route):**
   - `src/middleware.jsx` chỉ kiểm tra một số prefix trang web, **không bảo vệ `/api/*`**.
   - Các API nhạy cảm như duyệt/xóa gia sư (`api/admin-tutor-approval/*`), giải ngân ví (`api/admin/payouts/release`), duyệt rút tiền (`api/admin-tutor-payout-requests`), hoàn tiền (`api/refund/[courseId]`), sửa user (`api/users/[id]`), tạo/sửa booking (`api/bookings/*`) đều không kiểm tra session, role hay quyền sở hữu dữ liệu.
2. **Mật khẩu lưu và so sánh dạng plaintext:**
   - `src/app/api/auth/login/route.js`, `register/route.js`, `reset-password/route.js` lưu và so sánh mật khẩu thô không hash (`bcrypt`/`argon2`).
   - Một số API quản trị (`student-management`, `tutor-management`, `admin-classes-management`, `admin-tutor-approval/pending`) trả về toàn bộ object `user` bao gồm cả trường `password`.
   - `src/services/authService.js` (`loginWithJson`) gọi thẳng JSON Server từ trình duyệt để kiểm tra password; `src/app/(public)/(auth)/login/page.jsx` còn lưu `remembered_password` dạng plaintext vào `localStorage`.
3. **Cookie giả mạo được & lỗ hổng leo thang đặc quyền:**
   - `src/middleware.jsx` và `api/me/route.js` tin cậy hoàn toàn cookie `user_info` và `role` ghi từ client JS (không `HttpOnly`, không ký/JWT).
   - `src/middleware.jsx:105-107` có đoạn `if (token && !role) return NextResponse.next();` cho phép vượt qua kiểm tra role nếu thiếu cookie `role`.
   - `src/app/api/auth/register/route.js:57,132` lấy thẳng `role` từ request body mà không giới hạn `['student', 'tutor']` — người gọi có thể tự đăng ký `role: "admin"`.
4. **Thiếu validate đầu vào & nguy cơ lỗ hổng logic:**
   - `api/admin/payouts/release/route.js` không chặn `amount <= 0` (số âm làm tăng `pending_balance`).
   - `api/bookings/route.js` tin `paymentMethod` từ client (gửi `"wallet"` tự đánh dấu `"paid"` và cộng tiền cho gia sư mà không trừ tiền học viên).
   - `api/classes/[id]/route.js` và `api/admin-tutor-update-requests/[id]/route.js` merge/spread dữ liệu đầu vào thẳng vào bản ghi DB không qua allowlist.
   - `src/lib/email.js` chèn biến người dùng trực tiếp vào HTML template không escape (HTML/XSS injection trong email).

### B. Kiến trúc dữ liệu & Xung đột đồng bộ
1. **Xung đột cơ chế đọc/ghi dữ liệu (Split-brain với `data.json`):**
   - 37/39 API route gọi HTTP tới `http://localhost:3007` (`json-server`), nhưng `api/me/route.js` và `api/users/[id]/route.js` lại đọc/ghi trực tiếp file `src/app/api/data.json` bằng `fs.readFileSync` / `fs.writeFileSync`. Ghi trực tiếp file sẽ xung đột với cache/ghi của `json-server` và dễ mất dữ liệu khi có request đồng thời.
2. **Client gọi thẳng `http://localhost:3007` thay vì đi qua `/api/*`:**
   - Hàng chục component/page ở cả 3 phân hệ gọi thẳng `http://localhost:3007` từ trình duyệt (thậm chí tải toàn bộ `/users`, `/tutors`, `/courses`, `/bookings` về client rồi mới lọc). Điều này vừa lộ toàn bộ dữ liệu nhạy cảm, vừa khiến các API route Next.js bị bỏ qua hoặc trùng lặp logic.
3. **Hardcode URL khắp nơi:**
   - `http://localhost:3007` bị hardcode trong >30 API routes và nhiều service/component; `authService.js` mặc định `localhost:5000/api` trong khi các service khác mặc định `localhost:8000/api`.
4. **Race condition (TOCTOU) & OTP lưu RAM:**
   - Cộng/trừ ví gia sư, kiểm tra sĩ số lớp khi booking (`api/bookings/route.js`), nhận slot dạy (`classSuggestionService.js`), và `autoCreateMonthlyPayouts` trong `GET /api/admin-tutor-payout-requests` đều là đọc-rồi-ghi không khóa.
   - `src/lib/otpStore.js` lưu OTP trong object RAM (`{}`), mất sạch khi restart/HMR và không giới hạn số lần thử.

### C. Lỗi Logic & Kỹ Thuật Đã Phát Hiện
- **Next.js 16 `params` chưa `await`:** `api/admin-tutor-reports/[reportId]/route.js` và `api/payments/manual-pay/[id]/route.js` destructure `params` đồng bộ thay vì `await params`.
- **Hiển thị 2 `<Header />`:** `(public)/layout.jsx` đã render `<Header />`, nhưng `login/page.jsx`, `profile/page.jsx`, `my-classes/page.jsx`, `my-classes/[id]/page.jsx`, `lich-su-book/page.jsx`, `messenger/page.jsx`, `report-tutor/[tutorId]/page.jsx` tự render thêm `<Header />` một lần nữa.
- **Lỗi điều hướng & Middleware:**
  - `src/middleware.jsx:33-35` return sớm cho `/login` làm logic redirect "đã đăng nhập" ở dòng 88–101 bị vô hiệu; dòng 132 redirect admin về `/admin` (không tồn tại, đúng là `/admin-dashboard`); các route `/my-classes`, `/messenger`, `/report-tutor`, `/profile-tutor`, `/room/*` không được bảo vệ; thiếu kiểm tra `__Secure-next-auth.session-token` ở production.
  - `(public)/page.jsx:24` có link lỗi `/tutorListor`; `components/tutors/Sidebar.jsx:132` thiếu dấu `/` ở `"tutor-messenger"`; `Footer.jsx` gắn 4 link đều trỏ về `/register`.
- **Lỗi logic ở các màn hình/service:**
  - `api/auth/register/route.js`: kiểm tra thiếu `expertise` của gia sư sau khi đã tạo user, và rollback gọi `DELETE /users/${newUser.user_id}` sai khóa `id` của `json-server`.
  - `classSuggestionService.js:611`: `PATCH /tutors?tutor_id=...` sai chuẩn `json-server` (phải là `/tutors/:id`).
  - `lich-su-book/page.jsx:59,71`: query `bookings?studentId=...` trong khi DB dùng `student_id`, và đọc `bookingsData.data` trong khi `json-server` trả mảng.
  - `BookingModal.jsx:62-66`: kiểm tra `!showPaymentModal` ngay sau `setShowPaymentModal(false)` trong cùng closure nên `cancelBooking` không bao giờ chạy.
  - `messenger/page.jsx:107-114`: `useEffect` phụ thuộc `conversations` gọi `handleSelectConversation` (lại `setConversations`), gây lặp chọn hội thoại khi URL có `?conversationId=`.
  - `my-classes/[id]/page.jsx:80`: gọi `fetchCourseDetail` đọc `user?.user_id` ngay sau `setUser(currentUser)` khi `user` trong closure vẫn là `null`.
  - `adminChatService.js`: dùng chung 1 biến `unread_count` trên conversation cho cả 2 phía nên đếm sai số tin chưa đọc.
  - `paymentService.js`: `manualPay` nuốt lỗi và trả về `{ success: true, status: 'paid' }` giả; `checkStatusWithJson` dùng timer trong RAM.
  - `VideoCallRoom.jsx` & `useVideoCall.js`: `autoJoin` chạy trước khi load xong `currentUser` (`uid = 'unknown'`); không cleanup camera/mic/PeerJS khi unmount; `PeerJSProvider.js` không hủy track cũ khi tắt share screen và tạo `DataConnection` trùng lặp mỗi 5 giây khi reconnect.
  - `roomUtils.js`: cắt ID phòng còn 6 ký tự (`cleaned.slice(0, 6)`), dễ gây trùng phòng giữa các khóa học có tiền tố giống nhau.

### D. Code Thừa, Trùng Lặp & Over-engineering (`/ponytail-review`)
1. **Xác thực bị phân mảnh thành 3 hệ thống song song:**
   - `AuthContext.jsx` (`localStorage`, hoàn toàn không được import ở đâu) + `authService.js` (cookie viết tay) + `next-auth` (`SessionProvider` chỉ bọc trong `(public)/layout.jsx`, bỏ rơi `(tutor)` và `(admin)`).
2. **Over-engineering ở tầng Video & Service:**
   - `src/services/video/` tạo `VideoProvider` (158 dòng), `video.config.js`, `providerMap` chỉ để bọc đúng 1 provider là `PeerJSProvider` (thậm chí không dùng config từ `video.config.js`).
   - `notificationService.js` import `nodemailer` ở top-level nhưng lại chứa các hàm giống phía client (`getNotifications`, `markAsRead`...) và phần lớn method đều là dead code.
3. **File rỗng (0 bytes) & dead code:**
   - File 0 bytes: `admin-dashboard/_components/RecentActivities.jsx`, `(auth)/reset-password/page.jsx`, `components/users/EditProfileForm.jsx`, `css/tutor-style/footer.css`.
   - Dead code/chưa dùng: `src/lib/cron.js`, `src/utils/dateUtils.js`, `Avatar.module.css`, `HonoredSection.jsx`, một số export trong `roomUtils.js`, `SearchInput.jsx` (chỉ `alert`), `admin-dashboard` `handleExportReport` (chỉ `alert`), `tutor-dashboard` `mockChart` (dữ liệu giả), 6 API routes không có nơi gọi (`admin/classes/cancel`, `admin/payouts/release`, `admin-tutor-approval/delete`, `me`, `refund/[courseId]`, `cron/check-classes`).
4. **Trùng lặp nặng:**
   - Helper `getCookie` / `getUserInfoFromCookie` bị copy-paste ở >18 file.
   - `tutor-messenger/page.jsx` (~360 dòng) copy gần nguyên si từ `messenger/page.jsx` (~390 dòng).
   - Logic gợi ý lớp, tính lương tháng, tính trùng lịch, cộng 65% ví gia sư và gửi thông báo bị viết lặp giữa `services/` và các API routes.
   - `src/css/student-style/main.css` import trùng lặp nhiều file CSS đã được import sẵn trong `home.css` và chính nó.
5. **Hiệu năng, React/Next.js & A11y:**
   - 70/79 file `.jsx` trong `src/app` và `src/components` gắn `'use client'`, bỏ lỡ lợi thế Server Components.
   - `users/Header.jsx` và `tutors/Header.jsx` dùng `setInterval` mỗi 1 giây để poll `document.cookie`.
   - `package.json`: xung đột peer dependency giữa `next-auth@4.24.15` (`peerOptional nodemailer@"^7.0.7"`) và `nodemailer@^9.0.3` khi chạy `npm install` thường.
   - Thiếu `role="dialog"`, `aria-modal="true"`, xử lý phím `Escape` ở các modal; nhiều card/row dùng `<div>` có `onClick` nhưng không hỗ trợ bàn phím; `tutorList/page.jsx` lồng `<button>` trong `<Link>`.

---

## 4. Đề Xuất Cải Thiện (Theo Thứ Tự Ưu Tiên)

### P0 — Sửa Ngay (Bảo mật & Bug chặn luồng chính)
1. **Gom & chuẩn hóa Auth/RBAC:**
   - Chọn **1 cơ chế duy nhất** (dùng `next-auth` session JWT hoặc cookie `HttpOnly` được ký từ server), **xóa `AuthContext.jsx`**.
   - Bọc `SessionProvider` ở `src/app/layout.jsx` (root) để `(tutor)` và `(admin)` dùng chung.
   - Bổ sung middleware/helper kiểm tra session + role cho **tất cả `/api/*`** và các route đang hở (`/my-classes`, `/messenger`, `/report-tutor`, `/profile-tutor`, `/room/*`); xóa nhánh bypass `if (token && !role)`.
   - Hash mật khẩu khi đăng ký/đăng nhập/đổi mật khẩu; không trả `password` trong API response; chặn `role: "admin"` ở `/api/auth/register`; xóa lưu `remembered_password` ở `localStorage`.
2. **Chặn gian lận & thiếu validate ở API:**
   - Không tin `paymentMethod` / `studentId` / `status: "confirmed"` từ client để cộng tiền ví hoặc đánh dấu đã thanh toán.
   - Thêm allowlist cho `PATCH /api/classes/[id]` và `PATCH /api/admin-tutor-update-requests/[id]`; kiểm tra `amount > 0` khi release payout; escape HTML trong `src/lib/email.js`.
3. **Sửa các bug chạy ngay:**
   - `await params` trong `admin-tutor-reports/[reportId]/route.js` và `payments/manual-pay/[id]/route.js`.
   - Bỏ `<Header />` thừa trong 7 trang `(student-private)` và `login/page.jsx`.
   - Sửa link `/tutorListor` -> `/tutorList`, `"tutor-messenger"` -> `"/tutor-messenger"`, query `student_id` ở `lich-su-book`, và lỗi closure ở `BookingModal.jsx` / `my-classes/[id]/page.jsx` / `messenger/page.jsx`.

### P1 — Kiến Trúc & Dữ Liệu (Ổn định để phát triển tiếp)
1. **Thống nhất 1 nguồn dữ liệu:**
   - Đưa toàn bộ truy cập dữ liệu đi qua Next.js `/api/*` (hoặc backend thật), bỏ các lệnh `fetch("http://localhost:3007/...")` trực tiếp từ client component.
   - Thay `fs.readFileSync`/`writeFileSync` trong `api/me` và `api/users/[id]` bằng HTTP qua `API_BASE` (đọc từ `process.env.BACKEND_API_URL || "http://localhost:3007"`) để không đụng độ `json-server`, hoặc thay `json-server` bằng DB thật (SQLite/PostgreSQL + Prisma) khi lên production để xử lý transaction/race condition.
2. **Chuyển `otpStore` ra DB/Redis** và giới hạn số lần nhập sai OTP.

### P2 — Dọn Dẹp Bloat & Trùng Lặp (Theo `/ponytail-review`)
**Nên xóa / gộp ngay để giảm độ phức tạp:**
- **Xóa các file rỗng & dead code:** `AuthContext.jsx`, `lib/cron.js`, `utils/dateUtils.js` (hoặc chuyển sang dùng thật thay cho code copy-paste), `Avatar.module.css`, `RecentActivities.jsx`, `EditProfileForm.jsx`, `reset-password/page.jsx`, `tutor-style/footer.css`, `HonoredSection.jsx`, và 6 API routes không có nơi gọi (nếu không có kế hoạch dùng).
- **Gộp Video Service:** Bỏ `VideoProvider.js` + `video.config.js` + `providerMap`, dùng trực tiếp `PeerJSProvider` (hoặc 1 module `peerCall.js`) kèm cleanup đầy đủ khi unmount/stop share screen.
- **Gộp trùng lặp:**
  - Tạo 1 helper đọc user/cookie dùng chung thay cho 18 bản copy `getCookie`.
  - Gộp `messenger/page.jsx` và `tutor-messenger/page.jsx` thành 1 shared component.
  - Gộp logic gợi ý lớp, tính lương, kiểm tra trùng lịch về 1 nơi (`services/`) thay vì viết lại trong route handlers.
  - Dọn import CSS trùng trong `src/css/student-style/main.css`.
- **Xử lý `npm install`:** Hạ `nodemailer` về `^7.0.7` (hoặc gỡ `next-auth` nếu không dùng OAuth) để hết xung đột `ERESOLVE` với `next-auth@4.24.15`.

### P3 — Hiệu Năng, UX & A11y
- Chuyển các trang/layout không cần state sang Server Components; bỏ `setInterval` poll cookie 1s ở `Header.jsx`.
- Thay dữ liệu giả (`mockChart`, `StatsSection`, nút `SearchInput` / `Export` chỉ `alert`) bằng dữ liệu/tính năng thật hoặc ẩn bớt nếu chưa làm.
- Bổ sung `role="dialog"`, `aria-modal="true"`, phím `Escape` cho modal và sửa `<Link><button>` lồng nhau.

---

## Tóm Tắt Rủi Ro Cốt Lõi
- **Không thể đưa lên production với trạng thái hiện tại:** mật khẩu plaintext, cookie giả mạo được, API tài chính/admin không kiểm tra quyền, dữ liệu ghi trực tiếp file `data.json` không đồng bộ và không an toàn khi có nhiều người dùng cùng lúc.
