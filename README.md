# DaLat-Hallym

Ứng dụng hỗ trợ phân loại rác và tái chế, tập trung vào trải nghiệm học tập xanh cho cộng đồng.

## Demo và thiết kế

- Website (AWS EC2): http://13.250.137.25:5000/
- Prototype (Figma): https://www.figma.com/make/pKNhnnHiiBFu3kXOC7cvG9/Main-Dashboard-UI-Design?t=Hh4wXIBqf9ZgBezD-1

---

## 🌱 Tổng quan chức năng

- Nhận diện vật phẩm từ ảnh bằng Gemini API.
- Gợi ý phân loại rác: recycle, organic, hazardous, other.
- Theo dõi điểm thưởng và bảng xếp hạng.
- Hiển thị bản đồ, bách khoa tái chế và trợ lý AI.
- Lưu lịch sử tìm kiếm và cache kết quả trên trình duyệt.

---

## 🧰 Công nghệ sử dụng

### Frontend

- React 18
- TypeScript
- Vite 6

### UI và trải nghiệm người dùng

- Radix UI (nhiều primitive components)
- Lucide React (icon)
- Recharts (chart)
- React Hook Form
- Motion

### Dịch vụ AI và dữ liệu

- Google Gemini API (model gemini-2.5-flash)
- localStorage cho cache dữ liệu AI và lịch sử tìm kiếm

### Hạ tầng triển khai

- AWS EC2 (demo public)

---

## 🇻🇳 Hướng dẫn cài đặt chi tiết

### 1) Yêu cầu hệ thống

- Node.js 18 trở lên (khuyến nghị Node 20+)
- npm (đi kèm Node.js)
- Git

### 2) Clone dự án

```bash
git clone https://github.com/CVinh214/EcoApp.git
cd EcoApp
```

### 3) Cài thư viện

```bash
npm install
```

### 4) Tạo file môi trường

macOS/Linux:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

### 5) Cấu hình biến môi trường

Mở file .env và điền API key:

```env
VITE_GEMINI_API_KEY=your_gemini_api_key_here
```

Lấy API key tại: https://aistudio.google.com/apikey

### 6) Chạy ứng dụng ở môi trường development

```bash
npm run dev
```

Sau khi chạy thành công, truy cập:

http://localhost:5173

---

## 🚀 Cách sử dụng

### Luồng sử dụng cơ bản

1. Mở ứng dụng trên trình duyệt.
2. Truy cập màn hình camera hoặc chức năng AI.
3. Chụp ảnh hoặc tải ảnh vật phẩm cần phân loại.
4. Xem kết quả phân loại, lý do và các bước xử lý.
5. Theo dõi điểm thưởng, bảng xếp hạng và các mục nội dung khác.

### Lệnh hữu ích

| Lệnh          | Mô tả                      |
| ------------- | -------------------------- |
| npm run dev   | Chạy development server    |
| npm run build | Build production bằng Vite |

### Build production

```bash
npm run build
```

Kết quả build được tạo trong thư mục build.

---

## 🔄 API Flow (Gemini)

### Mô tả luồng xử lý

1. Người dùng chụp ảnh hoặc tải ảnh từ giao diện.
2. Ảnh được chuyển sang base64 ở phía client.
3. Ứng dụng gọi Gemini API qua endpoint generateContent với model gemini-2.5-flash.
4. Prompt yêu cầu AI trả JSON thuần để phân loại vật phẩm.
5. Client parse JSON và hiển thị kết quả phân loại, hướng dẫn xử lý, điểm thưởng.
6. Kết quả được cache vào localStorage để giảm số lần gọi API lặp lại.

### Sơ đồ API flow

```mermaid
flowchart LR
	A[Nguoi dung tai/chup anh] --> B[Client React xu ly anh base64]
	B --> C[aiService.ts: recognizeRecyclingItem]
	C --> D[Gemini API generateContent]
	D --> E[Tra ve noi dung JSON]
	E --> F[Parse va validate JSON]
	F --> G[Hien thi ket qua tren UI]
	F --> H[Luu cache localStorage]
```

### Ví dụ payload môi trường

```env
VITE_GEMINI_API_KEY=your_gemini_api_key_here
```

---

## ⚙️ Biến môi trường

| Biến                | Bắt buộc | Mô tả                          |
| ------------------- | -------- | ------------------------------ |
| VITE_GEMINI_API_KEY | Có       | API key dùng để gọi Gemini API |

Lưu ý:

- Không commit file .env lên GitHub.
- Nếu thiếu API key, các tính năng AI sẽ không hoạt động đúng.

---

## 📁 Cấu trúc dự án

```text
src/
├── components/   # React components
├── contexts/     # Context API cho state toàn cục
├── services/     # AI service, user data service
├── styles/       # Global styles
└── guidelines/   # Tài liệu hướng dẫn trong app
```

---

## 🛠️ Khắc phục lỗi thường gặp

### 1) Lỗi khi chạy npm run dev

- Kiểm tra đã cài đủ dependencies: npm install
- Kiểm tra phiên bản Node: node -v
- Đảm bảo file .env đã tồn tại và có VITE_GEMINI_API_KEY

### 2) AI không trả kết quả

- Kiểm tra API key hợp lệ.
- Kiểm tra quota/rate limit của Gemini API.
- Mở DevTools để xem lỗi mạng hoặc phản hồi API.

### 3) Build cảnh báo chunk size lớn

Đây là cảnh báo tối ưu bundle của Vite, không phải lỗi build. Có thể tối ưu sau bằng code splitting.

---

## 👥 Team

- Cần API key vui lòng liên hệ trưởng nhóm.
