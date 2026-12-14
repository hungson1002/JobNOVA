<div align="center">

<img src="docs/images/banner.webp" alt="JobNOVA" width="100%" />

<br/>

**Nền tảng freelance kết nối người thuê và người làm dịch vụ: đăng gig, đặt hàng, chat real-time, thanh toán VNPay.**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express_5-000000?style=for-the-badge&logo=express&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white) ![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?style=for-the-badge&logo=sequelize&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![Clerk](https://img.shields.io/badge/Clerk-6C47FF?style=for-the-badge&logo=clerk&logoColor=white) ![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white) ![VNPay](https://img.shields.io/badge/VNPay-005BAA?style=for-the-badge)

<a href="#tính-năng">Tính năng</a> · <a href="#giao-diện">Giao diện</a> · <a href="#kiến-trúc">Kiến trúc</a> · <a href="#cài-đặt--chạy">Cài đặt</a>

<br/>

<img src="docs/images/demo.webp" alt="Demo JobNOVA" width="100%" />

</div>

## Tính năng

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Tìm & lọc dịch vụ</h3>
      Gợi ý và lịch sử tìm kiếm, lọc theo danh mục, ngân sách, thời gian giao. Lưu gig yêu thích.
    </td>
    <td width="33%" valign="top">
      <h3>Đăng gig</h3>
      Wizard tạo gig từng bước, FAQ, mẫu yêu cầu, portfolio. Thống kê lượt xem cho seller.
    </td>
    <td width="33%" valign="top">
      <h3>Thanh toán VNPay</h3>
      Tạo đơn, chuyển tới cổng VNPay, xác minh chữ ký khi quay về và lưu giao dịch.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>Chat real-time</h3>
      Chat theo đơn hàng và chat trực tiếp qua Socket.IO, trạng thái online, đã đọc, ticket hỗ trợ.
    </td>
    <td width="33%" valign="top">
      <h3>Đơn hàng & đánh giá</h3>
      Theo dõi đơn từ lúc đặt tới bàn giao, đánh giá sau khi hoàn thành, vote đánh giá hữu ích.
    </td>
    <td width="33%" valign="top">
      <h3>Trang quản trị</h3>
      Dashboard thống kê, quản lý user, gig, đơn hàng, danh mục, banner, xử lý báo cáo vi phạm.
    </td>
  </tr>
</table>

## Giao diện

<table>
  <tr>
    <td width="50%"><img src="docs/images/categories.webp" alt="Trang chủ" /><p align="center"><b>Trang chủ</b> · danh mục và gig nổi bật</p></td>
    <td width="50%"><img src="docs/images/search.webp" alt="Tìm kiếm" /><p align="center"><b>Tìm kiếm</b> · bộ lọc danh mục, giá, thời gian giao</p></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/gig-detail.webp" alt="Chi tiết gig" /><p align="center"><b>Chi tiết gig</b> · ảnh, seller, gói dịch vụ</p></td>
    <td width="50%"><img src="docs/images/become-seller.webp" alt="Trở thành seller" /><p align="center"><b>Trở thành seller</b> · quy trình đăng ký</p></td>
  </tr>
</table>

<sub>Ảnh chụp từ môi trường chạy thử với dữ liệu demo.</sub>

## Kiến trúc

<img src="docs/images/architecture.webp" alt="Kiến trúc hệ thống" width="100%" />

- **Client** Next.js (App Router) gọi REST API kèm JWT của Clerk, và giữ một kết nối Socket.IO cho chat và thông báo.
- **API** Express 5 xác thực token bằng Clerk, kiểm tra quyền (buyer / seller / admin), truy cập MySQL qua Sequelize. Server tự tạo bảng khi khởi động.
- **Dịch vụ ngoài:** Clerk (đăng nhập + webhook đồng bộ user), Cloudinary (ảnh), VNPay (thanh toán).

<details>
<summary><b>Luồng đặt dịch vụ & thanh toán</b></summary>
<br/>

```mermaid
sequenceDiagram
    autonumber
    actor B as Người thuê
    participant C as Client
    participant A as API
    participant V as VNPay
    actor S as Seller

    B->>C: Chọn gig + gói, điền yêu cầu
    C->>A: POST /api/orders/payment-intent
    A-->>C: Tạo đơn hàng (pending)
    C->>A: POST /api/payments/create-qr
    A->>V: buildPaymentUrl (số tiền, mã đơn)
    A-->>C: URL thanh toán
    C->>V: Chuyển hướng tới cổng VNPay
    V->>A: GET /api/payments/check-payment-vnpay
    A->>A: verifyReturnUrl, lưu Payment
    A-->>B: Redirect /checkout/success hoặc /failure
    S->>A: PUT /api/orders/:id/status (in_progress → delivered)
    B->>A: PUT /api/orders/:id/status (completed)
    B->>A: POST /api/reviews
    A-->>S: new_notification (có đánh giá mới)
```

```mermaid
stateDiagram-v2
    direction LR
    [*] --> pending
    pending --> in_progress: seller nhận đơn
    in_progress --> delivered: seller bàn giao
    delivered --> completed: người thuê xác nhận
    pending --> cancelled
    in_progress --> cancelled
    completed --> [*]
```

</details>

<details>
<summary><b>Luồng chat real-time</b></summary>
<br/>

```mermaid
sequenceDiagram
    autonumber
    actor B as Người thuê
    participant S as Socket.IO server
    participant D as MySQL
    actor E as Seller

    B->>S: joinUser / joinOrder {orderId}
    E->>S: joinUser / joinOrder {orderId}
    S-->>B: userOnline
    B->>S: sendMessage {orderId, content}
    S->>D: Lưu Message
    S-->>E: newMessage
    E->>S: viewChat
    S->>D: Đánh dấu đã đọc
    S-->>B: messagesRead
    Note over S,E: Thông báo hệ thống (gig, đánh giá…)<br/>được đẩy qua sự kiện new_notification
```

</details>

<details>
<summary><b>Cơ sở dữ liệu (29 bảng, sơ đồ các bảng chính)</b></summary>
<br/>

```mermaid
erDiagram
    USER ||--o{ GIG : "bán"
    USER ||--o{ ORDER : "mua"
    USER ||--o{ MESSAGE : "gửi / nhận"
    USER ||--o{ SAVED_GIG : "lưu"
    USER ||--o{ NOTIFICATION : "nhận"
    USER ||--o{ PORTFOLIO : "có"
    CATEGORY ||--o{ GIG : "phân loại"
    JOB_TYPE ||--o{ GIG : "loại công việc"
    GIG ||--o{ ORDER : "được đặt"
    GIG ||--o{ REVIEW : "được đánh giá"
    GIG ||--o{ GIG_FAQ : "có"
    GIG }o--o{ SKILLS : "yêu cầu"
    GIG ||--|| GIG_VIEW_COUNT : "đếm lượt xem"
    ORDER ||--|| PAYMENT : "thanh toán"
    ORDER ||--o| REVIEW : "đánh giá"
    ORDER ||--o{ MESSAGE : "trao đổi"
    ORDER ||--o{ GIG_REQUIREMENT : "yêu cầu"

    USER {
        int id PK
        string clerk_id UK
        json user_roles "seeker / employer / admin"
        boolean is_banned
        string country
    }
    GIG {
        int id PK
        string seller_clerk_id FK
        int category_id FK
        string title
        decimal starting_price
        int delivery_time
        string status
    }
    ORDER {
        int id PK
        int gig_id FK
        string buyer_clerk_id FK
        string seller_clerk_id FK
        enum order_status
        decimal total_price
    }
    PAYMENT {
        int id PK
        int order_id FK
        decimal amount
        string payment_method
        enum payment_status
        string transaction_id
    }
    REVIEW {
        int id PK
        int order_id FK
        int gig_id FK
        int rating
        string comment
    }
    MESSAGE {
        int id PK
        int order_id FK
        string sender_clerk_id FK
        string receiver_clerk_id FK
        string message_content
        boolean is_read
    }
```

</details>

<details>
<summary><b>Cấu trúc thư mục</b></summary>
<br/>

```text
JobNOVA/
├── api/                      # Node.js + Express 5 (ES modules)
│   ├── server.js             # Khởi tạo Express, Socket.IO, đăng ký route
│   ├── models/               # 29 model Sequelize + quan hệ (Sequelize-mysql.js)
│   ├── controllers/          # Xử lý nghiệp vụ theo tài nguyên
│   ├── routes/               # Định nghĩa REST API
│   ├── socket/               # Chat và thông báo real-time
│   └── middleware/           # Xác thực Clerk, phân quyền, upload
├── client/                   # Next.js + React + TypeScript
│   ├── app/                  # Trang: home, search, gigs, orders, messages, admin…
│   ├── components/           # Navbar, service card, gig wizard, review…
│   ├── hooks/ · context/     # Hook dùng chung, state
│   └── public/               # Logo, banner, icon danh mục
└── docs/images/              # Ảnh dùng trong README
```

</details>

## Cài đặt & chạy

**Yêu cầu:** Node.js 18+, MySQL 8, tài khoản [Clerk](https://clerk.com), [Cloudinary](https://cloudinary.com) và tài khoản [VNPay Sandbox](https://sandbox.vnpayment.vn).

### 1. API

```bash
cd api
npm install
```

Tạo database rỗng trong MySQL, ví dụ `jobnova`, rồi tạo `api/.env`:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=jobnova
CLERK_SECRET_KEY=sk_test_xxx
CLERK_WEBHOOK_SIGNING_SECRET=whsec_xxx
CLOUDINARY_CLOUD_NAME=xxx
CLOUDINARY_API_KEY=xxx
CLOUDINARY_API_SECRET=xxx
```

```bash
npm start          # http://localhost:8800, tự tạo bảng khi khởi động
```

### 2. Client

```bash
cd client
npm install
```

Tạo `client/.env.local`:

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxx
CLERK_SECRET_KEY=sk_test_xxx
```

```bash
npm run dev        # http://localhost:3000
```

> Để đồng bộ user, trỏ webhook trong Clerk Dashboard về `https://<api>/api/users` (khi chạy local có thể dùng ngrok).

## Thành viên

<table>
  <tr>
    <td align="center"><a href="https://github.com/hungson1002"><img src="https://github.com/hungson1002.png" width="72" /><br/><b>Nguyễn Hùng Sơn</b></a></td>
    <td align="center"><a href="https://github.com/runeeyes584"><img src="https://github.com/runeeyes584.png" width="72" /><br/><b>Lê Anh Tiến</b></a></td>
    <td align="center"><a href="https://github.com/Flower-unfurl"><img src="https://github.com/Flower-unfurl.png" width="72" /><br/><b>Dương Phúc Khang</b></a></td>
  </tr>
</table>

<p align="center"><sub>Đồ án cơ sở ngành Công nghệ Phần mềm · 05/2025 – 06/2025</sub></p>
