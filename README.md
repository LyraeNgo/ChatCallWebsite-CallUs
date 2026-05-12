# Fullstack Final - Realtime Chat Platform

Ứng dụng chat fullstack gồm frontend React, backend Express, realtime Socket.IO và tính năng gọi thoại/video kiểu FaceTime bằng WebRTC.

## Link video demo

https://drive.google.com/file/d/1wHheMBJ_BHPnYSpHKes3pg9FDcw_cXT5/view

## Tính năng chính

- Đăng ký, đăng nhập, refresh token và đăng xuất.
- Quản lý hồ sơ người dùng, avatar, thông tin cá nhân và quyền riêng tư.
- Kết bạn, gợi ý bạn bè, lời mời kết bạn, chặn/bỏ chặn người dùng.
- Chat 1-1 và chat nhóm.
- Gửi tin nhắn văn bản, emoji, file đính kèm.
- Sửa, thu hồi, xem chi tiết và reaction tin nhắn.
- Trạng thái online/offline qua Socket.IO.
- Gọi thoại và gọi video realtime bằng WebRTC.
- Hỗ trợ scale nhiều backend instance bằng Redis adapter cho Socket.IO.
- Reverse proxy bằng Nginx cho frontend, API và WebSocket.

## Công nghệ sử dụng

### Frontend

- React
- Vite
- Tailwind CSS
- Socket.IO Client
- WebRTC browser APIs
- Lucide React

### Backend

- Node.js
- Express
- PostgreSQL
- MongoDB
- Redis
- Socket.IO
- Socket.IO Redis Adapter
- JWT authentication
- Multer upload

### Infrastructure

- Docker Compose
- Nginx
- Redis
- PostgreSQL
- MongoDB

## Cấu trúc thư mục

```text
.
├── be-fullstack/          # Backend Express + Socket.IO
│   ├── config/            # PostgreSQL, MongoDB, socket config cũ
│   ├── database/          # SQL backup/data
│   ├── src/
│   │   ├── middleware/    # Auth, upload
│   │   ├── modules/       # auth, users, friends, messages, groups...
│   │   ├── socketio/      # Socket.IO handlers
│   │   └── utils/         # JWT utilities
│   └── uploads/           # File upload runtime
├── fe-fullstack/          # Frontend React/Vite
│   ├── public/
│   └── src/
│       ├── api/           # HTTP clients
│       ├── components/    # UI/chat/call/profile components
│       ├── context/       # Auth, settings, notification, call providers
│       ├── hooks/
│       ├── pages/
│       ├── socket/        # Socket.IO client
│       └── webRTC/        # RTCPeerConnection setup
├── ngix/                  # Reverse proxy Nginx config
└── docker-compose.yml
```

## Yêu cầu môi trường

- Node.js 20+
- npm.
- Docker và Docker Compose nếu chạy bằng container.
- PostgreSQL, MongoDB và Redis nếu chạy local không dùng Docker.

## Cấu hình

truy cập vào folder `be-fullstack` chạy

```
npm i
```

Tương tự cho folder `fe-fullstack`

Tạo file .env ở 2 folder `be-fullstack` và `fe-fullstack`

### Backend: `be-fullstack/.env`

```env
PORT=8000
URL=http://localhost:8000
REDIS_URL=redis://redis:6379
JWT_ACCESS_SECRET=super_secret_key
JWT_REFRESH_SECRET=secret_key
JWT_EXPIRES_IN=15m
JWT_REFRESH_LONG_EXPIRES_IN=604800000   # 7 days
JWT_REFRESH_SHORT_EXPIRES_IN=86400000   # 1 day

# ----
DATABASE_URL=postgresql://postgres.iwfvukzrrlthosbipqlt:Minhtam26112005%21@aws-1-ap-northeast-1.pooler.supabase.com:6543/postgres
MONGO_URI = mongodb+srv://tapudo32362_db_user:Mbrco9mfdd8SAz2G@chattingflatform.14xkrvs.mongodb.net/?appName=ChattingFlatform

# database cloud
SUPABASE_DB_HOST=aws-0-ap-southeast-1.pooler.supabase.com
SUPABASE_DB_PORT=6543
SUPABASE_DB_USER=postgres
SUPABASE_DB_PASSWORD=your_password
SUPABASE_DB_NAME=postgres

#REDIS
REDIS_URL=redis://redis:6379
REDIS_LOCAL=redis://localhost:6379
```

### Frontend: `fe-fullstack/.env`

```env
VITE_API_URL=/api
VITE_CLOUDINARY_CLOUD_NAME=dqdmgz59k
VITE_CLOUDINARY_UPLOAD_PRESET=ml_default
VITE_SOCKET_URL=https://callen-patchy-acceleratedly.ngrok-free.dev/
```

## Chạy bằng Docker Compose

Chạy toàn bộ hệ thống:

```bash
docker compose up -d
ngrok http 80
```

Sau khi chạy thành công:

- Cần đảm bảo đã tải docker và ngrok ở máy.
- Frontend/Nginx: `http://localhost`
- API health check: `http://localhost/api/instance`
- Backend nội bộ container: port `8000`

Trong docker-compose đã tự scale thành 3 replica cho backend, chạy

Hệ thống đã cấu hình:

- Nginx reverse proxy cho `/`, `/api/` và `/socket.io/`.
- WebSocket upgrade headers.
- Redis adapter cho Socket.IO.
- `ip_hash` trong Nginx để giảm việc Socket.IO handshake bị chuyển backend instance.

Dừng container:

```bash
docker compose down
```

Dừng và xóa volume dữ liệu:

```bash
docker compose down -v
```

## Chạy local (nếu cần)

### 1. Cài backend

```bash
cd be-fullstack
npm install
```

Chuẩn bị PostgreSQL, MongoDB và Redis local, sau đó cập nhật `be-fullstack/.env`.

Chạy migration nếu cần:

```bash
npm run migrate
```

Chạy seed nếu cần dữ liệu mẫu:

```bash
npm run seed
```

Start backend:

```bash
npm run dev
```

Backend mặc định chạy ở:

```text
http://localhost:8000
```

### 2. Cài frontend

Mở terminal khác:

```bash
cd fe-fullstack
npm install
npm run dev
```

Frontend mặc định chạy ở:

```text
http://localhost:5173
```

Vite dev server đã proxy:

- `/api` sang `http://localhost:8000`
- `/socket.io` sang `http://localhost:8000`

## Scripts hữu ích

### Backend

```bash
npm run dev          # Chạy backend bằng nodemon
npm start            # Chạy backend bằng node
npm run migrate      # Chạy PostgreSQL migrations
npm run migrate:down # Rollback migration
npm run seed         # Seed dữ liệu
```

### Frontend

```bash
npm run dev      # Chạy Vite dev server
npm run build    # Build production
npm run preview  # Preview build
npm run lint     # Kiểm tra ESLint
```

## API chính

Backend mount các route dưới prefix `/api`.

### Auth

- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`
- `GET /api/auth/me`

### Users

- `POST /api/users/register`
- `GET /api/users`
- `GET /api/users/search`
- `GET /api/users/:id`
- `PATCH /api/users/profile`
- `DELETE /api/users/:id`

### Friends

- `POST /api/friends/request`
- `PUT /api/friends/accept`
- `GET /api/friends`
- `GET /api/friends/suggestions`
- `GET /api/friends/pending`
- `GET /api/friends/relationships`
- `GET /api/friends/blocked`
- `POST /api/friends/block/:id`
- `DELETE /api/friends/block/:id`
- `DELETE /api/friends/remove/:id`

### Conversations

- `POST /api/conversations/direct`
- `POST /api/conversations/group`
- `GET /api/conversations`

### Messages

- `POST /api/messages/direct`
- `POST /api/messages/group`
- `POST /api/messages/direct/file`
- `POST /api/messages/group/file`
- `GET /api/messages/:conversationId`
- `GET /api/messages/item/:messageId`
- `PATCH /api/messages/:messageId`
- `POST /api/messages/:messageId/recall`
- `POST /api/messages/:messageId/reactions`

### Groups

- `GET /api/groups`
- `POST /api/groups`
- `GET /api/groups/:id`
- `PATCH /api/groups/:id`
- `DELETE /api/groups/:id`
- `POST /api/groups/:id/leave`
- `POST /api/groups/:id/members`

## Socket.IO events

Socket client kết nối tới `/socket.io` và gửi JWT qua `auth.token`.

### Presence

- Client emit `register`
- Client emit `set_online_visibility`
- Server emit `getOnlineUsers`

### Chat

- Client emit `join_conversation`
- Client emit `send_message`
- Client emit `typing`
- Server emit `receive_message`
- Server emit `typing`

### Call/WebRTC

- Client emit `call_user`
- Server emit `incoming_call`
- Client emit `answer_call`
- Server emit `call_accepted`
- Client/server relay `ice_candidate`
- Client/server relay `call_media_toggle`
- Client emit `end_call`
- Server emit `call_ended`
- Server emit `call_unavailable`

## gọi video/thoại

Tính năng gọi dùng WebRTC, vì vậy cần lưu ý:

- Camera/microphone chỉ hoạt động trên secure origin: `https://`, `localhost`, hoặc môi trường được browser cho phép.
- Hai client phải kết nối được Socket.IO để trao đổi offer/answer/ICE candidate.
- Mặc định đang dùng Google STUN servers trong `fe-fullstack/src/webRTC/peer.js`.

## Kiểm tra nhanh sau khi setup

1. Chạy docker
2. Đăng ký 2 tài khoản.
3. Kết bạn hoặc tạo direct conversation.
4. Gửi tin nhắn.
5. Thử gọi thoại/video giữa 2 browser hoặc 2 thiết bị.

## Troubleshooting

### Không kết nối được Socket.IO

- Kiểm tra backend có chạy ở port `8000`.
- Kiểm tra proxy `/socket.io` trong `fe-fullstack/vite.config.js` hoặc `ngix/nginx.conf`.
- Kiểm tra token đăng nhập còn hợp lệ.
- Nếu scale backend, đảm bảo Redis hoạt động và `REDIS_URL` đúng.

### Không thấy camera hoặc không nghe mic

- Kiểm tra quyền camera/microphone trong browser.
- Đảm bảo trang chạy trên `localhost` hoặc `https`.
- Xem DevTools Console để tìm log `[webrtc]`, `Failed to get local media`, `Failed to add ICE candidate`.
