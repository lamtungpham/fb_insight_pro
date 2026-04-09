# FB Insight Pro - Công Cụ Phân Tích Lịch Đăng Bài Facebook

**FB Insight Pro** là một ứng dụng full-stack giúp bạn phân tích thói quen đăng bài của bất kỳ Trang (Page) hoặc Trang cá nhân (Profile) nào trên Facebook. Công cụ này sử dụng AI (Google Gemini) để trích xuất dữ liệu thời gian và đưa ra các nhận xét chuyên sâu về lịch trình đăng bài tối ưu.

## 🚀 Tính Năng Chính

- **Trích xuất dữ liệu thông minh**: Sử dụng "Magic Script" để lấy hàng loạt mốc thời gian đăng bài từ Facebook mà không cần API phức tạp.
- **Phân tích bằng AI**: Tích hợp Google Gemini để phân tích thói quen, mức độ đều đặn và đề xuất khung giờ "vàng" dựa trên dữ liệu thực tế.
- **Trực quan hóa dữ liệu**: Biểu đồ tương tác hiển thị mật độ đăng bài theo các thứ trong tuần và các khung giờ trong ngày.
- **Báo cáo chuyên nghiệp**: Xuất báo cáo phân tích chi tiết dưới dạng văn bản để lưu trữ hoặc gửi cho khách hàng.
- **Giao diện hiện đại**: Thiết kế theo phong cách tối giản, mạnh mẽ (Brutalist UI) và hoàn toàn bằng tiếng Việt.

## 🛠 Công Nghệ Sử Dụng

- **Frontend**: React, Vite, Tailwind CSS, Lucide React.
- **Backend**: Node.js, Express.
- **AI**: Google Gemini API (@google/genai).
- **Charts**: Recharts.
- **Data Handling**: date-fns.

## 📦 Cài Đặt

1. **Clone repository**:
   ```bash
   git clone https://github.com/your-username/fb-insight-pro.git
   cd fb-insight-pro
   ```

2. **Cài đặt dependencies**:
   ```bash
   npm install
   ```

3. **Cấu hình môi trường**:
   Tạo file `.env` ở thư mục gốc và thêm API Key của Gemini:
   ```env
   GEMINI_API_KEY=your_api_key_here
   ```

4. **Chạy ứng dụng**:
   ```bash
   npm run dev
   ```
   Ứng dụng sẽ chạy tại `http://localhost:3000`.

## 📖 Hướng Dẫn Sử Dụng

Vì chính sách bảo mật của Facebook, việc quét tự động thường bị hạn chế. FB Insight Pro sử dụng phương pháp **Manual Paste** với sự hỗ trợ của script:

1. Truy cập vào trang Facebook bạn muốn phân tích.
2. Cuộn xuống để tải thêm các bài viết (càng nhiều dữ liệu, phân tích càng chính xác).
3. Nhấn `F12` (hoặc chuột phải > Inspect) và chọn tab **Console**.
4. Copy **Magic Script** từ ứng dụng FB Insight Pro và dán vào Console, sau đó nhấn Enter.
5. Copy kết quả JSON trả về từ Console và dán vào ô "Dán dữ liệu thô" trong ứng dụng.
6. Nhấn **Chạy phân tích** và chờ AI xử lý.

## 📄 Giấy Phép

Dự án này được phát hành dưới giấy phép MIT. Xem file `LICENSE` để biết thêm chi tiết.

---
Được tạo bởi [lamtung.ctxh@gmail.com](mailto:lamtung.ctxh@gmail.com)
