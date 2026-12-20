# CODEBASE_OVERVIEW

Tài liệu này mô tả trạng thái repository tại thời điểm khảo sát, dựa trên các file hiện có. Đường dẫn trong tài liệu tính từ thư mục gốc. Không ghi giá trị của biến môi trường, thông tin đăng nhập, khóa hay chuỗi kết nối.

## 1. Tổng quan

### Cấu trúc và công nghệ

Đây là **một repository**, gồm hai gói npm riêng (`backend/` và `frontend/`), không thấy cấu hình npm workspaces hay package.json ở thư mục gốc. Đây không phải hai repository độc lập. API serverless được đặt ở `api/index.ts`, bên cạnh backend.

| Thư mục/file cấp cao | Vai trò quan sát được |
|---|---|
| `backend/` | API Express, MongoDB/Mongoose, seed, dữ liệu nguồn và máy chủ giả lập. |
| `frontend/` | Một ứng dụng Angular: các trang khách và khu vực quản trị dùng chung app/router. |
| `api/` | Entry point serverless Vercel, gọi lại Express app của backend. |
| `bat/` | Các script Windows cài đặt/chạy ứng dụng và giả lập. |
| `README.md`, `HUONG-DAN-CHAY.md`, `TRIEN-KHAI-VERCEL.md`, `CHANGELOG.md` | Tổng quan, hướng dẫn chạy, hướng dẫn triển khai và lịch sử thay đổi. |
| `vercel.json` | Build/output, function và rewrite của Vercel. |

Ngôn ngữ chính là TypeScript (backend và frontend), HTML, CSS, JSON; có bốn script `.bat`. Khai báo phiên bản/giới hạn trong manifest:

| Thành phần | Phiên bản/khai báo |
|---|---|
| Node.js backend | `>=20` trong `backend/package.json`. |
| Angular | 18.2.x; Angular CLI/build 18.2.x trong `frontend/package.json`. |
| TypeScript | Backend `^6.0.3`; frontend `~5.5.2`. |
| Backend framework/thư viện chính | Express `^5.3.0`, Mongoose `^9.11.4`, Zod `^4.6.7`, Socket.IO `^4.8.4`, JWT `^9.0.3`, bcryptjs `^3.0.3`, express-rate-limit `^8.7.1`. |
| Frontend | Angular standalone, Angular Router, RxJS `~7.8.0`, socket.io-client `^4.8.1`; cấu hình có `zone.js`. |

TypeScript strict được bật ở cả hai gói. Angular bật kiểm tra template strict. Backend biên dịch ES2022/NodeNext, frontend ES2022/bundler.

### Script npm

`backend/package.json`:

| Script | Mục đích theo lệnh được khai báo |
|---|---|
| `dev` | Chạy `tsx watch src/server.ts` để chạy server và theo dõi thay đổi. |
| `build` | Biên dịch bằng `tsc`. |
| `start` | Chạy file build `dist/server.js`. |
| `seed` | Chạy `src/kich-ban/seed.ts`, nạp/cập nhật dữ liệu danh mục và admin. |
| `seed:demo` | Chạy `src/kich-ban/seedDemo.ts`; script yêu cầu cờ xác nhận trước khi xóa dữ liệu giao dịch mẫu. |
| `admin:reset` | Chạy `src/kich-ban/resetAdminPassword.ts`. |
| `evaluate` | Chạy đánh giá ngoại tuyến Scent Match. Đây là script đo metric, không phải test runner. |
| `lint` | ESLint trên backend. |
| `format` | Prettier ghi định dạng trên `.` trong gói backend. |
| `gia-lap` | Chạy máy chủ giả lập `gia-lap/mayChuGiaLap.ts`. |

`frontend/package.json`:

| Script | Mục đích |
|---|---|
| `ng` | Chuyển tiếp lệnh Angular CLI. |
| `start` | `ng serve`; cấu hình dev server dùng proxy API. |
| `build` | `ng build`; mặc định cấu hình production theo `angular.json`. |
| `watch` | Build liên tục với cấu hình development. |

Không có script `test` trong hai manifest này.

## 2. Cây thư mục

Cây dưới đây sâu tối đa bốn cấp; bỏ qua `node_modules`, `dist`, `.git`, `.angular`, `coverage`. Các file cùng vai trò được gom bằng `{...}`.

```text
.
├── api/                         Entry point serverless
├── backend/
│   ├── du-lieu/san-pham/        JSON nguồn cho danh mục sản phẩm/nhóm hương
│   ├── gia-lap/                 Server giả lập chạy không cần MongoDB
│   └── src/
│       ├── cau-hinh/            Biến môi trường, quy tắc, lỗi, Scent Match, thời tiết
│       ├── csdl/                Kết nối MongoDB
│       ├── dich-vu/             Nghiệp vụ, DTO, thanh toán, thời tiết, đánh giá
│       ├── dinh-tuyen/          Router Express cho API
│       ├── kich-ban/            Seed, đánh giá ngoại tuyến, reset admin
│       ├── mo-hinh/             Mongoose models
│       ├── thoi-gian-thuc/      Socket.IO
│       ├── tien-ich/            Phản hồi, async handler, OTP/mật khẩu
│       └── trung-gian/          Auth, lỗi, upload
├── bat/                         Script Windows cài đặt/chạy
├── frontend/
│   └── src/
│       ├── app/
│       │   ├── html/{bo-cuc,dung-chung,trang-khach,trang-quan-tri}/
│       │   └── ts/{bo-cuc,dich-vu,dung-chung,trang-khach,trang-quan-tri}/
│       ├── css/{khach-hang,quan-tri}/
│       ├── font-chu/            Font Plus Jakarta Sans WOFF2
│       └── hinh-anh/{banner,icon,logo,nhom-huong,san-pham,thuong-hieu,trang-tri}/
├── CHANGELOG.md                 Nhật ký phiên bản
├── HUONG-DAN-CHAY.md            Hướng dẫn chạy local
├── README.md                    Tổng quan dự án
├── TRIEN-KHAI-VERCEL.md         Hướng dẫn triển khai
└── vercel.json                  Cấu hình build/function/rewrite Vercel
```

`frontend/src/app/html/` và `frontend/src/app/ts/` tách theo loại file; bên trong lại chia theo bố cục, dùng chung, khách hàng và quản trị. Không có thư mục thư viện Angular `shared/` hay `core/`; các phần dùng chung nằm trong `dung-chung/` và `dich-vu/`.

## 3. Backend

### Entry point và chạy

- Local: `backend/src/server.ts` gọi `connectDB`, tạo HTTP server từ Express app, gắn Socket.IO rồi listen theo `PORT`. `npm run dev` dùng file này.
- Ứng dụng Express: `backend/src/app.ts` gắn middleware, mount router dưới `/api/v1`, và phục vụ Angular build từ `frontend/dist/scentory/browser` nếu thư mục build tồn tại.
- Vercel: `api/index.ts` kết nối DB rồi chuyển request đến app được export từ `backend/src/app.ts`; `vercel.json` đặt function này với thời lượng tối đa 15 giây, build Angular và rewrite `/api/*` sang function. Comment trong `api/index.ts` nêu Socket.IO không chạy trên serverless; REST vẫn dùng được.
- Không có controller directory/file riêng. Router được mount trực tiếp từ `backend/src/dinh-tuyen/`.

### Bảng route

Các đường dẫn dưới đây đã bao gồm prefix `/api/v1`. “Public” nghĩa là không gắn middleware xác thực trong router; `optionalAuth` chấp nhận khách vãng lai. Các endpoint quản trị áp dụng `adminOnly`.

| Phương thức và đường dẫn | File xử lý | Đăng nhập/phân quyền |
|---|---|---|
| `GET /health` | `backend/src/app.ts` | Public |
| `POST /auth/register`, `POST /auth/login`, `POST /auth/admin/sessions`, `POST /auth/logout`, `POST /auth/password-resets`, `POST /auth/password-resets/verify`, `POST /auth/password-resets/confirm` | `backend/src/dinh-tuyen/auth.ts` | Public; đăng nhập admin kiểm tra role trong handler |
| `GET /auth/me`, `PATCH /auth/me` | `backend/src/dinh-tuyen/auth.ts` | Đăng nhập |
| `GET /products`, `GET /products/:idOrSku`, `GET /brands`, `GET /brands/:slug`, `GET /scent-families` | `backend/src/dinh-tuyen/catalog.ts` | Public |
| `POST /quiz/submissions` | `backend/src/dinh-tuyen/personalization.ts` | `optionalAuth`; khách chưa đăng nhập được nhận hồ sơ tạm |
| `GET /quiz/profile` | `backend/src/dinh-tuyen/personalization.ts` | Đăng nhập |
| `GET /match/products`, `GET /match/products/:id` | `backend/src/dinh-tuyen/personalization.ts` | Đăng nhập |
| `POST /match/preview` | `backend/src/dinh-tuyen/personalization.ts` | Public; câu trả lời gửi trong request |
| `GET /weather` | `backend/src/dinh-tuyen/personalization.ts` | Public |
| `POST /interactions` | `backend/src/dinh-tuyen/personalization.ts` | Đăng nhập |
| `GET /wishlist`, `PUT /wishlist/items/:productId`, `DELETE /wishlist/items/:productId` | `backend/src/dinh-tuyen/account.ts` | Đăng nhập |
| `GET /addresses`, `POST /addresses`, `PATCH /addresses/:id`, `DELETE /addresses/:id` | `backend/src/dinh-tuyen/account.ts` | Đăng nhập |
| `GET /cart`, `POST /cart/items`, `PATCH /cart/items/:itemId`, `DELETE /cart/items/:itemId`, `POST /cart/merge` | `backend/src/dinh-tuyen/cart.ts` | Đăng nhập |
| `POST /orders`, `GET /orders`, `GET /orders/:id`, `POST /orders/:id/cancellation`, `POST /orders/:id/payments/qr/confirm` | `backend/src/dinh-tuyen/orders.ts` | Đăng nhập |
| `GET /vouchers`, `POST /vouchers/validate` | `backend/src/dinh-tuyen/orders.ts` | Public |
| `POST /uploads`, `GET /uploads/:id` | `backend/src/dinh-tuyen/aftersales.ts` | Đăng nhập; tải file chỉ chủ sở hữu hoặc admin |
| `POST /returns`, `GET /returns` | `backend/src/dinh-tuyen/aftersales.ts` | Đăng nhập |
| `GET /reviews`, `POST /reviews` | `backend/src/dinh-tuyen/aftersales.ts` | GET public; POST đăng nhập |
| `POST /chatbot/messages` | `backend/src/dinh-tuyen/messages.ts` | Public |
| `GET /messages`, `POST /messages` | `backend/src/dinh-tuyen/messages.ts` | Đăng nhập |
| `GET /admin/conversations` | `backend/src/dinh-tuyen/messages.ts` | Admin |
| `GET /admin/dashboard`, `GET /admin/badges`, `GET/POST /admin/products`, `PATCH/DELETE /admin/products/:id`, `GET /admin/orders`, `GET /admin/orders/:id`, `PATCH /admin/orders/:id/status`, `GET /admin/returns`, `PATCH /admin/returns/:id`, `GET /admin/users`, `GET /admin/users/:id`, `PATCH /admin/users/:id/status`, `GET /admin/recommendation-metrics` | `backend/src/dinh-tuyen/admin.ts` | Admin (`adminRouter.use(...adminOnly)`) |

### Models/collections

Có 17 Mongoose model/collection theo `backend/src/mo-hinh/index.ts`. Schema dùng `ref` cho các quan hệ ObjectId bên dưới; một số quan hệ sản phẩm/danh mục chỉ lưu tên dạng chuỗi thay vì reference.

| Model / collection | Trường chính và quan hệ |
|---|---|
| `User` / `Users` | Tên, email, số điện thoại, `PasswordHash`, role/status, số lần đăng nhập sai, thời điểm khóa, phiên bản token. |
| `ScentProfile` / `ScentProfiles` | `UserID` duy nhất; câu trả lời quiz, nhóm hương ưa thích/điểm nhóm, dịp, projection, dung tích, ngân sách, điểm và điều chỉnh từ hành vi. |
| `Product` / `Products` | SKU, tên, `BrandName`, giá/tồn kho, nồng độ/dung tích, nhóm hương, note, projection/longevity, dịp, ảnh, rating, trạng thái. `BrandName` và `ScentFamily` là chuỗi, không có `ref` đến Brand/ScentFamily. |
| `Brand` / `Brands` | Tên, slug, mô tả, xuất xứ, phong cách, ảnh, trạng thái. |
| `ScentFamily` / `ScentFamilies` | Tên/nhãn tiếng Việt, mô tả, key notes, vibe, danh sách `CorrelatedFamilies`, ảnh/thứ tự/trạng thái. |
| `Cart` / `Carts` | `UserID` duy nhất, thời điểm cập nhật. |
| `CartItem` / `CartItems` | `CartID`, `ProductID`, số lượng, thời điểm thêm; unique theo cart và product. |
| `Order` / `Orders` | `UserID`, mã đơn, người nhận/địa chỉ, tiền, giao hàng/thanh toán, trạng thái, timeline và thông tin hủy/giao. |
| `OrderItem` / `OrderItems` | `OrderID`, `ProductID`, tên sản phẩm và giá/số lượng được chốt lúc mua. |
| `ReturnRequest` / `ReturnRequests` | `OrderID` duy nhất, `UserID`, loại, các sản phẩm, lý do, URL minh chứng, trạng thái/phản hồi/hoàn tiền. |
| `Review` / `Reviews` | `UserID`, `ProductID`, `OrderID`, điểm, nội dung, nhận xét projection, điểm match, ảnh; unique theo đơn và sản phẩm. |
| `UserInteraction` / `UserInteractions` | `UserID`, `ProductID`, loại hành động và thời điểm. |
| `Message` / `Messages` | Người gửi/nhận, nội dung, đã đọc, đơn hàng tùy chọn và thời điểm. |
| `Voucher` / `Vouchers` | Mã, loại/giá trị giảm, ngưỡng đơn, giới hạn sử dụng, khoảng hiệu lực và trạng thái. |
| `PasswordResetOtp` / `PasswordResetOtps` | Email, `UserID`, hash OTP/hash reset token, thời hạn, trạng thái dùng và số lần sai. |
| `Address` / `Addresses` | `UserID`, nhãn/người nhận/điện thoại/địa chỉ, cờ mặc định. |
| `Wishlist` / `Wishlists` | `UserID`, `ProductID`, ngày tạo; unique theo cặp. |

### Kiểm tra đầu vào và phân lớp

- Zod được dùng trực tiếp trong router cho body/query/params (ví dụ `auth.ts`, `cart.ts`, `orders.ts`, `admin.ts`, `aftersales.ts`). Schema quiz dùng chung là `QuizAnswersSchema` trong `backend/src/dich-vu/quizMapping.ts`; biến môi trường được kiểm tra bởi Zod trong `backend/src/cau-hinh/env.ts`; các model Mongoose cũng có field validation.
- Không thấy lớp controller tách biệt. Cấu trúc thực tế chủ yếu là **router → model/service**; một số nghiệp vụ được trích vào `dich-vu/`.
- Các file route có truy vấn DB và/hoặc nghiệp vụ đáng kể ngay trong handler: `backend/src/dinh-tuyen/admin.ts` (dashboard aggregation, sửa sản phẩm/đơn/đổi trả/khách hàng, tính metric), `auth.ts` (đăng nhập, khóa, OTP và reset), `orders.ts` (checkout, quyền sở hữu/hủy/xác nhận thanh toán), `aftersales.ts` (điều kiện đổi trả, review, upload), `personalization.ts` (resolve profile, ghép dữ liệu và chấm gợi ý), `messages.ts` (kiểm tra người nhận/đơn và lưu tin), `account.ts` (địa chỉ và default). Đây là mô tả tổ chức hiện tại, không đánh giá chất lượng nghiệp vụ.

### Thuật toán và thời tiết

| Chức năng | File/hàm | Vị trí và độ tách khỏi HTTP |
|---|---|---|
| Scent Quiz → profile | `backend/src/dich-vu/quizMapping.ts`, `deriveProfile` | Hàm bắt đầu khoảng dòng 62, phần thân khoảng 20 dòng; Zod schema ở cùng file. Hàm thuần, tách khỏi HTTP. File 82 dòng. |
| Tính điểm Scent Match | `backend/src/dich-vu/scentMatch.ts`: `scoreScentFamily` (dòng 147), `scoreOccasion` (188), `scoreProjection` (224), `scoreBudget` (254), `scoreWeather` (292), `calculateScentMatch` (317) | Các hàm tiêu chí có độ dài khoảng 22–39 dòng; hàm tổng hợp khoảng 41 dòng. Hàm tính điểm thuần, không truy cập DB/HTTP; file 371 dòng. Trọng số được đặt trong `backend/src/cau-hinh/scentMatch.ts`. |
| Lấy và phân loại thời tiết | `backend/src/dich-vu/weatherService.ts`: `classifyWeather` (dòng 61), `fetchWeather` (126) | Phân loại và lấy dữ liệu/cache ở service; `fetchWeather` gọi Open-Meteo. File 173 dòng. `backend/src/dinh-tuyen/personalization.ts` có `weatherFor` (83) và endpoint `GET /weather`, đồng thời quyết định fallback khi lấy thời tiết lỗi. |
| Tinh chỉnh profile theo hành vi | `backend/src/dich-vu/behavior.ts`: `computeAdjustments` (18), `effectiveRatings` (43), `refreshProfileFromBehavior` (62), `trackInteraction` (90) | `computeAdjustments` thuần (khoảng 23 dòng); `refreshProfileFromBehavior` đọc interactions/reviews/orders và ghi profile (khoảng 27 dòng). Tách phần tính toán khỏi HTTP; trigger được gọi từ nhiều router. File 98 dòng. |
| Chọn/tính điểm sản phẩm | `backend/src/dinh-tuyen/personalization.ts`, `scoreProducts` (124) | Trộn truy vấn Product/ScentFamily và điều phối scoring; vì vậy service chấm điểm tách được, nhưng orchestration dữ liệu còn nằm trong router. File 209 dòng. |

### Socket.IO và fallback định kỳ

- Backend Socket.IO: `backend/src/thoi-gian-thuc/socket.ts`; khởi tạo ở `backend/src/server.ts`. Message được lưu trước rồi phát; có phòng người dùng/admin và giới hạn tin nhắn trong bộ nhớ.
- REST message nằm ở `backend/src/dinh-tuyen/messages.ts`. `api/index.ts` và `README.md` ghi nhận serverless Vercel không chạy Socket.IO.
- Frontend kết nối qua `frontend/src/app/ts/dich-vu/thoi-gian-thuc.service.ts`. Hộp thư khách (`trang-khach/hop-thu.ts`) và quản trị (`trang-quan-tri/hop-thu.ts`) tải lại mỗi 10 giây khi Socket.IO không kết nối. Huy hiệu quản trị được làm mới định kỳ 30 giây trong `bo-cuc/khung-quan-tri.ts`. Bộ đếm 1 giây ở một số trang đơn hàng/checkout là đếm ngược thanh toán, không phải polling API.

### Xác thực và bảo mật

- JWT được ký trong `backend/src/dinh-tuyen/auth.ts`, đặt trong cookie `httpOnly`, `sameSite: lax`, `secure` khi production; thời hạn phiên lấy từ cấu hình nghiệp vụ. Middleware `backend/src/trung-gian/auth.ts` đọc cookie, verify JWT, kiểm tra trạng thái User và `TokenVersion`, sau đó gắn role từ DB.
- Mật khẩu băm bằng bcryptjs. `auth.ts` theo dõi đăng nhập sai và đặt khóa tài khoản; các ngưỡng được khai báo trong `backend/src/cau-hinh/nghiepVu.ts`. Admin khóa/mở tài khoản tăng `TokenVersion` để phiên cũ mất hiệu lực.
- OTP reset lưu hash trong `PasswordResetOtp`; gửi email qua `backend/src/dich-vu/mailService.ts`, cấu hình SMTP tùy chọn. Khi thiếu SMTP, luồng có chế độ demo/log được mô tả trong service và hướng dẫn chạy.
- `backend/src/app.ts` dùng Helmet, CORS, giới hạn JSON/urlencoded body 100 KB, cookie-parser và express-rate-limit cho một số đường dẫn auth. Middleware rate limit được tắt khi `NODE_ENV=test`.
- Upload có middleware riêng `backend/src/trung-gian/upload.ts`; lưu file được gọi qua `backend/src/dich-vu/storage.ts` (GridFS theo mô tả của code/docs).
- `CORS_ORIGIN` rỗng dẫn đến cấu hình `origin: true` trong `app.ts`; cấu hình triển khai thực tế phụ thuộc biến môi trường runtime.

## 4. Frontend (Angular)

### Ứng dụng và tổ chức

Có **một ứng dụng Angular** tên `scentory` trong `frontend/angular.json`, không phải hai gói Angular độc lập. Khu vực khách và quản trị là các nhánh route/layout trong cùng ứng dụng:

- `src/app/ts/trang-khach/`: 23 file TypeScript trang khách; `src/app/html/trang-khach/`: 23 template.
- `src/app/ts/trang-quan-tri/`: 10 file TypeScript (gồm trang đăng nhập quản trị, các trang và `dung-chung-qt.ts`); `src/app/html/trang-quan-tri/`: 9 template.
- `src/app/ts/bo-cuc/` và `src/app/html/bo-cuc/`: hai layout khách/admin.
- `src/app/ts/dung-chung/` và `src/app/html/dung-chung/`: component dùng chung (dialog/tài khoản/thẻ sản phẩm).
- `src/app/ts/dich-vu/`: 14 file service, guard, kiểu dữ liệu và pipe.

Tổ chức theo **phân hệ/tính năng ở trang**, đồng thời tách TypeScript và HTML sang cây thư mục tương ứng; không phải một thư mục duy nhất gom toàn bộ component. Không có core/shared library/package dùng chung giữa hai ứng dụng vì thực tế chỉ có một app. Các trang tương tự (hộp thư khách/admin, đơn hàng, đổi trả) là hai màn hình riêng; chúng dùng lại `ApiService`, kiểu dữ liệu/realtime và một số component chung, không có bằng chứng về hai bản sao cùng component giữa hai package.

### Routes và guard

Các page route dùng `loadComponent`/dynamic import trong `src/app/ts/tuyen-duong.ts`, tức lazy-load theo component. Có một route wildcard 404. Một số đường dẫn cùng tái sử dụng một component:

| Nhóm | Đường dẫn |
|---|---|
| Admin | `/admin/dang-nhap`, `/admin` → redirect `/admin/tong-quan`, `/admin/tong-quan`, `/admin/san-pham`, `/admin/don-hang`, `/admin/don-hang/:id`, `/admin/doi-tra`, `/admin/khach-hang`, `/admin/hop-thu`, `/admin/danh-gia-goi-y` |
| Khám phá | `/`, `/nuoc-hoa`, `/uu-dai`, `/nuoc-hoa/:sku`, `/nhom-huong`, `/thuong-hieu`, `/thuong-hieu/:slug`, `/ve-scentory` |
| Quiz/gợi ý | `/scent-quiz` → redirect bước 1; `/scent-quiz/buoc/:buoc`, `/scent-quiz/phan-tich`, `/scent-quiz/ho-so`, `/scent-quiz/goi-y` |
| Tài khoản/mua hàng | `/gio-hang`, `/thanh-toan`, `/dang-nhap`, `/dang-ky`, `/quen-mat-khau`, `/tai-khoan/don-hang`, `/tai-khoan/don-hang/:id`, `/tai-khoan/doi-tra/:id`, `/tai-khoan/so-dia-chi`, `/yeu-thich`, `/hop-thu` |
| Dự phòng | `/**` → trang không tìm thấy |

`canAdmin` bảo vệ nhánh layout admin; `canDangNhap` chuyển người chưa đăng nhập đến đăng nhập với URL đích; `canDangNhapHopThoai` dùng cho quiz/giỏ để hiển thị dialog theo luồng ứng dụng. Các trang thanh toán, đơn hàng, đổi trả, địa chỉ, yêu thích và hộp thư dùng guard đăng nhập tương ứng. Trang quiz và giỏ dùng guard dialog.

### API và trạng thái

- `ApiService` (`dich-vu/api.service.ts`) gọi `/api/v1`, gửi cookie credentials, bóc envelope phản hồi và chuyển lỗi thành `LoiUngDung`.
- `XacThucService` giữ người dùng/phiên bằng Angular signals; token không lưu trong state client theo comment của service.
- `GioHangService` quản lý state giỏ bằng signals, gọi `/cart`; còn hỗ trợ localStorage/sessionStorage cho giỏ tạm và đồng bộ sau đăng nhập.
- `YeuThichService` giữ ID yêu thích bằng signal, gọi `/wishlist`.
- `QuizService` giữ dữ liệu quiz/profile bằng signals, sessionStorage/localStorage và gọi `/quiz`/`/match`.
- Các trang khác gọi `ApiService` trực tiếp cho danh mục, đơn, review, admin, v.v. Không thấy một store tập trung riêng như NgRx; state cục bộ/dùng chung dùng Angular `signal`/`computed`, còn luồng realtime dùng RxJS `Subject`/`Subscription`/`interval`.
- `thoi-gian-thuc.service.ts` là client Socket.IO. `proxy.conf.json` chuyển `/api` và `/socket.io` đến backend local.

### Thành phần dùng chung và assets

- Không có 2 package frontend để so sánh trùng lặp. Khu vực khách/admin có layout, template, stylesheet riêng; các service dùng chung được đặt dưới `app/ts/dich-vu/`, component chia sẻ dưới `dung-chung/`.
- Assets nằm trong `frontend/src/hinh-anh/` (banner, icon, logo, nhóm hương, sản phẩm, thương hiệu, trang trí); font WOFF2 Plus Jakarta Sans nằm trong `frontend/src/font-chu/`, được đăng ký qua `src/css/font-chu.css`.
- `angular.json` copy `hinh-anh/` và `font-chu/` vào build; styles được khai báo thành các bundle khách hàng/quản trị.
- Không thấy file cấu hình Angular `environment.*` trong cây. Backend `.env` được kiểm tra ở `backend/src/cau-hinh/env.ts`; proxy dev được cấu hình riêng.

## 5. Kiểm thử

- Không tìm thấy file test/spec hoặc cấu hình Jest/Vitest/Mocha/Playwright/Cypress trong repository được khảo sát. Số file test unit/API/e2e tìm thấy: **0**; số test case: **0**.
- Hai package không có script npm `test`. `backend/tsconfig.json` có exclude tên thư mục `tests`, nhưng cây hiện tại không có thư mục đó.
- `backend/src/kich-ban/evaluate.ts` và `dich-vu/evaluation.ts` chạy đánh giá ngoại tuyến Scent Match (README gọi metric Precision@3, HitRate@3, NDCG@3, coverage/độ ổn định); đây không phải bộ test unit/API/e2e.
- Vì không có test tự động trong repo, không thể xác nhận độ bao phủ theo module. Các luồng chạy được mô tả trong README/hướng dẫn, nhưng không thấy test harness tương ứng.

## 6. Dữ liệu và cấu hình

### Seed và dữ liệu nguồn

- `backend/src/kich-ban/duLieuDanhMuc.ts` đọc `backend/du-lieu/san-pham/`. Sáu file thương hiệu là `Byredo.json`, `Creed.json`, `Diptyque.json`, `Le Labo.json`, `Maison Margiela.json`, `dior-privee.json`; `tong-hop-sp.json` có 37 sản phẩm; `nhom-huong.json` là dữ liệu nhóm hương.
- `backend/src/kich-ban/seed.ts` upsert 8 nhóm hương, 6 thương hiệu, 37 sản phẩm, 3 voucher; có chuyển đổi hồ sơ đã lưu và tạo admin nếu chưa tồn tại. Theo code, không xóa đơn hàng/tài khoản ở seed này.
- `backend/src/kich-ban/seedDemo.ts` yêu cầu cờ xác nhận, xóa dữ liệu giao dịch liên quan rồi tạo dữ liệu demo cho 3 khách, 7 đơn hàng, 5 đánh giá, 1 yêu cầu đổi trả và 3 tin nhắn (theo các mảng/đoạn tạo dữ liệu trong file).
- `backend/src/kich-ban/resetAdminPassword.ts` là script riêng để đặt lại tài khoản admin.

### Biến môi trường

Chỉ liệt kê tên; không ghi giá trị. Nguồn chính là schema trong `backend/src/cau-hinh/env.ts`; `.env.example` là mẫu cho các biến môi trường thường dùng.

| Tên | Nơi dùng / ghi chú |
|---|---|
| `MONGODB_URI` | Bắt buộc; `env.ts`, `csdl/connect.ts`, server, serverless và scripts seed. |
| `PORT` | Cổng local của `src/server.ts`; máy giả lập đọc trực tiếp `process.env.PORT` và có mặc định riêng. |
| `NODE_ENV` | Cookie secure, bật/tắt rate limit theo test, lựa chọn gửi email. |
| `JWT_SECRET` | Ký/xác minh JWT trong auth, middleware và Socket.IO. |
| `CORS_ORIGIN` | Danh sách origin trong `src/app.ts`. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | `src/dich-vu/mailService.ts`; gửi OTP nếu cấu hình. |
| `WEATHER_API_KEY` | Có trong EnvSchema nhưng không thấy nơi sử dụng khác; Open-Meteo URL trong `cau-hinh/weather.ts` không dùng API key. Không có trong `backend/.env.example`. |
| `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD` | Đọc trực tiếp trong `seed.ts` và `resetAdminPassword.ts`, không nằm trong EnvSchema. |
| `VERCEL` | Biến môi trường nền tảng được kiểm tra trong xử lý lỗi kết nối DB và lỗi thiếu env. |

Trong seed script có fallback đăng nhập admin được viết trực tiếp; tài liệu này không chép giá trị đó.

### Triển khai

- `vercel.json`: cài dependency tuần tự từ backend/frontend, build Angular, output `frontend/dist/scentory/browser`, function `api/index.ts`, rewrite API và SPA.
- `TRIEN-KHAI-VERCEL.md` hướng dẫn tạo env trên Vercel và cho biết realtime chuyển sang polling; nội dung này phù hợp với comment trong `api/index.ts` và polling ở frontend.
- Có `.gitignore` loại `.env`, dependency, build output và `.vercel/`.
- Không tìm thấy thư mục `.github/` hoặc workflow CI trong cây hiện tại.

## 7. Số liệu thống kê

Đếm trên snapshot **trước khi tạo file này**; vì vậy `CODEBASE_OVERVIEW.md` không được tính. Loại `node_modules`, `dist`, `.git`, `.angular`, `coverage`. “Số dòng” là số dòng vật lý trong các file văn bản (bao gồm JSON/lockfile/Markdown/CSS/TS); file binary được tính vào số file nhưng không cộng dòng.

| Thư mục/file cấp cao | Số file | Số dòng văn bản |
|---|---:|---:|
| `backend/` | 75 | 11,454 |
| `frontend/` | 240 | 31,385 |
| `api/` | 1 | 13 |
| `bat/` | 4 | 86 |
| File gốc `.gitattributes` | 1 | 2 |
| File gốc `.gitignore` | 1 | 19 |
| `CHANGELOG.md` | 1 | 62 |
| `HUONG-DAN-CHAY.md` | 1 | 67 |
| `README.md` | 1 | 66 |
| `TRIEN-KHAI-VERCEL.md` | 1 | 79 |
| `vercel.json` | 1 | 11 |
| **Tổng** | **327** | **43,244** |

15 file văn bản dài nhất theo số dòng:

| # | File | Dòng |
|---:|---|---:|
| 1 | `frontend/package-lock.json` | 14,438 |
| 2 | `frontend/src/css/khach-hang/trang.css` | 7,101 |
| 3 | `backend/package-lock.json` | 3,639 |
| 4 | `frontend/src/css/khach-hang/khung.css` | 1,280 |
| 5 | `frontend/src/css/khach-hang/ho-so-quiz.css` | 570 |
| 6 | `backend/gia-lap/mayChuGiaLap.ts` | 449 |
| 7 | `backend/du-lieu/san-pham/tong-hop-sp.json` | 409 |
| 8 | `backend/src/dich-vu/scentMatch.ts` | 371 |
| 9 | `backend/du-lieu/san-pham/nhom-huong.json` | 362 |
| 10 | `backend/src/cau-hinh/scentMatch.ts` | 351 |
| 11 | `frontend/src/css/khach-hang/thanh-toan.css` | 346 |
| 12 | `backend/src/dinh-tuyen/admin.ts` | 342 |
| 13 | `backend/src/dinh-tuyen/auth.ts` | 282 |
| 14 | `frontend/src/css/khach-hang/chi-tiet-san-pham.css` | 280 |
| 15 | `frontend/src/css/khach-hang/danh-muc.css` | 260 |

## 8. Vấn đề quan sát được

Các điểm dưới đây là dấu hiệu cấu trúc có thể cần reviewer chú ý; không khẳng định đây là lỗi runtime nếu chưa có test/chạy đối chứng.

1. **Nhiều handler route gánh cả truy vấn và nghiệp vụ.** `backend/src/dinh-tuyen/admin.ts` (342 dòng) có nhiều aggregation cho dashboard, xử lý trạng thái đơn/đổi trả/khách hàng và metric; `auth.ts` (282 dòng) giữ logic đăng nhập/khóa/OTP; `orders.ts`, `aftersales.ts`, `personalization.ts` cũng thực hiện validation, query và orchestration trực tiếp. Không có controller layer tương ứng trong cây.
2. **File CSS lớn.** `frontend/src/css/khach-hang/trang.css` có 7,101 dòng, `khung.css` 1,280 dòng; đây là hai file CSS dài nhất sau lockfile. Điều này làm stylesheet tập trung vào file lớn thay vì nhiều file nhỏ hơn.
3. **Máy giả lập tập trung nhiều trách nhiệm.** `backend/gia-lap/mayChuGiaLap.ts` dài 449 dòng, dựng server và các route/state trong một file. File này có import các hàm domain/DTO dùng chung từ `backend/src`, nhưng luồng API giả lập vẫn là một bề mặt triển khai riêng.
4. **Có phụ thuộc vòng trực tiếp giữa Socket.IO và router message.** `backend/src/thoi-gian-thuc/socket.ts` import `postMessage` từ `backend/src/dinh-tuyen/messages.ts`; `messages.ts` lại import `allowMessage`/`emitMessage` từ `socket.ts`. Comment trong socket gọi đây là vòng phụ thuộc an toàn vì `postMessage` được gọi lúc chạy; quan hệ vòng vẫn hiện diện.
5. **Tên cấu hình chưa khớp phần sử dụng.** `WEATHER_API_KEY` được khai báo trong `backend/src/cau-hinh/env.ts`, nhưng không thấy được đọc ngoài schema; service dùng Open-Meteo không yêu cầu khóa, và `.env.example` không liệt kê biến này.
6. **Ngôn ngữ đặt tên pha trộn.** Thư mục backend dùng tên tiếng Việt không dấu (`dinh-tuyen`, `dich-vu`, `mo-hinh`, `kich-ban`), còn tên model/service và phần lớn module bên trong dùng tiếng Anh (`Product.ts`, `scentMatch.ts`, `weatherService.ts`). Đây là sự pha trộn có thể thấy trực tiếp, không phải lỗi đường dẫn đã xác nhận.
7. **Dữ liệu minh họa đổi trả khác đường lưu minh chứng thật.** API `POST /returns` yêu cầu `evidenceUrl` dạng `/api/v1/uploads/<id>` và kiểm tra file đã upload; `seedDemo.ts` tạo một return request mẫu với đường dẫn ảnh tĩnh dưới `/hinh-anh/san-pham/`. Mẫu demo vì vậy không minh họa cùng luồng upload GridFS mà endpoint tạo mới dùng.
8. **README và cấu hình chính nhìn chung khớp các con số có thể đối chiếu.** README nêu Angular 18, Node 20, Express 5, Mongoose 9, 17 model, 37 sản phẩm/6 thương hiệu/8 nhóm hương; manifest và model/seed xác nhận các điểm này. README mô tả `Scentory_BaoCao` là gói riêng, nhưng gói đó không nằm trong repository hiện tại; các tài liệu `docs/...` được tham chiếu trong comment/changelog cũng không có trong cây hiện tại.
9. **Không đủ bằng chứng để kết luận file/module/package chết hoặc dependency npm không dùng.** Không có test/spec tự động trong repo; việc không được import tĩnh không đủ để kết luận một file không dùng vì có script npm, dynamic import, cấu hình build và entrypoint riêng. Không ghi nhận package nào là không dùng nếu chưa đối chiếu toàn bộ transitive/CLI usage.

## Không xác định được

- Không có `.env` runtime trong repository; chỉ xác định được tên biến qua schema/mẫu và vị trí tham chiếu, không xác minh giá trị hay cấu hình đang dùng trên máy/Vercel.
- Không đọc được dữ liệu MongoDB đang chạy, số lượng record thực tế, trạng thái triển khai Vercel hay cấu hình Atlas.
- Không có test suite trong repo để xác minh hành vi/coverage; các metric trong CHANGELOG là thông tin ghi trong tài liệu, không được tái chạy trong khảo sát này.
- Không xác định được các file nào được import từ báo cáo/gói ngoài repo `Scentory_BaoCao`, vì gói đó không hiện diện ở đây.
- Thống kê file/dòng là ảnh chụp trước khi tạo overview này; file mới không tính vào tổng và danh sách 15 file dài nhất.
