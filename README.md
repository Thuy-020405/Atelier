# 🌐 Website UI React (Atelier Project)

## 1. Giới thiệu

Đây là dự án website được xây dựng nhằm mục đích học tập và thực hành phát triển giao diện web hiện đại. Dự án tập trung vào việc xây dựng UI bằng React, kết hợp với backend đơn giản để xử lý dữ liệu.

Website hướng đến việc tạo ra trải nghiệm người dùng trực quan, hiện đại, dễ sử dụng, đồng thời giúp người học làm quen với quy trình phát triển fullstack cơ bản.

---

## 2. Công nghệ sử dụng

### Frontend

* ReactJS (v19)
* Vite
* React Router DOM
* Tailwind CSS
* Lucide React (icon)
* React Toastify (hiển thị thông báo)
* Recharts (biểu đồ)
* Motion (animation)

### Backend

* Node.js
* Express
* TypeScript (server.ts)

### Khác

* dotenv (quản lý biến môi trường)

---

## 3. Chức năng chính

* Xây dựng giao diện web hiện đại bằng React
* Điều hướng giữa các trang bằng React Router
* Hiển thị dữ liệu động từ backend
* Thông báo người dùng (toast)
* Animation giao diện giúp tăng trải nghiệm người dùng
* Hiển thị biểu đồ thống kê (Recharts)
* Quản lý dữ liệu thông qua server Express

---

## 4. Cấu trúc thư mục

```
Trieu-main/
│
├── src/                # Chứa toàn bộ code frontend React
├── public/             # Chứa tài nguyên tĩnh (images, icons,...)
├── server.ts           # Backend Express server
├── db.json             # Dữ liệu mẫu (nếu sử dụng)
├── package.json        # Thông tin và dependencies của project
├── vite.config.ts      # Cấu hình Vite
└── tsconfig.json       # Cấu hình TypeScript
```

---

## 5. Cài đặt và chạy project

### Bước 1: Cài đặt thư viện

```bash
npm install
```

### Bước 2: Chạy project

```bash
npm run dev
```

👉 Lệnh này sẽ chạy server bằng `tsx server.ts`

---

## 6. Backend và dữ liệu

* Project sử dụng Express server (`server.ts`) để xử lý dữ liệu
* Có thể sử dụng `db.json` làm dữ liệu giả lập
* Backend và frontend được tích hợp trong cùng một project

---

## 7. Mục đích sử dụng

Dự án được xây dựng phục vụ cho mục đích học tập, thực hành và làm bài tập môn học liên quan đến phát triển web.

---

## 8. Ghi chú phát triển

* Giao diện ban đầu được hỗ trợ bởi công cụ AI nhằm tăng tốc quá trình thiết kế.
* Sau đó, dự án đã được chỉnh sửa, hoàn thiện và tích hợp thêm các chức năng để phù hợp với yêu cầu thực tế.
* Các thành phần như routing, xử lý dữ liệu và UI đã được xây dựng và tối ưu lại trong quá trình phát triển.

---

## 9. Hướng phát triển

* Tích hợp hệ thống đăng nhập / đăng xuất (authentication)
* Kết nối với database thực (MongoDB, MySQL,…)
* Hoàn thiện chức năng CRUD đầy đủ
* Tối ưu responsive cho mobile
* Triển khai lên hosting (Vercel, Render,…)

---

## 10. Điểm nổi bật

* Sử dụng Vite giúp tăng tốc độ build và chạy project
* Kết hợp frontend và backend trong cùng một hệ thống
* Giao diện hiện đại với animation và biểu đồ trực quan
* Code có cấu trúc rõ ràng, dễ mở rộng

---
