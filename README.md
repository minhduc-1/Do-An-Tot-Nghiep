<div align="center">
  <h1>💸 SmartExpense: Hệ Thống Quản Lý Tài Chính & Tích Hợp Lõi Trí Tuệ AI</h1>
  <p>Đồ án Ứng dụng Quản lý Tài chính nâng cao tích hợp Thuật toán AI Tâm lý học, OCR và Cấu trúc Bảo mật Doanh nghiệp.</p>
</div>
## 🌟 Các Khối Chức Năng Cốt Lõi (Core Epics)
- **Kiến trúc Security (RBAC) & Encryption**: Xây dựng khoang Phân quyền Giám Đốc (Admin Dashboard) kiểm soát lịch sử thao tác toàn hệ thống (100% Audit Logs). Dữ liệu mã hoá toàn phần trên bộ nhớ chuẩn AES. Tích hợp Đăng nhập bảo mật đa tầng (2FA).
- **Công Nghệ Trí Tuệ (AI OCR)**: Tích hợp thư viện Neural Network của `tesseract.js` quét ảnh Hoá Đơn/Biên Lai, ứng dụng phân tích ký tự tìm kiếm số tiền lớn nhất và điền tự động (Auto-Suggest).
- **Hệ Sinh Thái Phân Tích Tâm Lý (Emotional Tracking)**: Theo dõi hành vi tâm lý người tiêu dùng thời gian thực (Mua đồ lúc buồn/giận sẽ cảnh báo giảm độ Tín nhiệm Tài chính). Giải phóng cơ chế Gamification: Thử thách Không-Tiêu-Tiền (No-Spend Challenge).
- **Giao Thức Tiền Tệ Nhóm (Split Bill Social)**: Công thức chia tiền tự động và xuất báo cáo đòi nợ giữa nhiều thành viên. Modun So sánh thuật toán Xếp hạng Chi tiêu trên toàn cầu (VD: Top 15% hiệu quả nhất hệ thống).
- **Dashboard Phân Tích Tổng Lực**: Bức tranh dòng tiền 7 ngày với Sóng LineCharts, Cơ chế xuất/nhập toàn bộ SQL sang File dạng khối `.csv` và `.json`.
## 🛠️ Trải Nghiệm Ứng Dụng (Demo Flow)
Dự án khóa bảo vệ với Cổng đăng nhập kép:
- Đăng nhập Root Quản lý (Full Audit Log): `admin@gmail.com` | Pass: `admin`
- Đăng nhập Cá Nhân (Xác thực 2 lớp OTP): `email-bất-kỳ@gmail.com` | Pass: `123456` | OTP: `888888`
## 🚀 Công Nghệ Triển Khai Thực Tế (Tech Stack)
- **Lớp Giao Diện**: ReactJS kết hợp Vite, Vanilla CSS độc quyền (Giao diện chuẩn Ngân hàng số Fintech đa cấu trúc Light/Dark Mode theo Thời gian).
- **Lõi Đồ Họa Chart**: Thư viện Recharts xử lý Dữ liệu vĩ mô (LineChart, PieChart, BarChart).
- **Thư Viện Học Hình Ảnh**: Lõi Tesseract.js.
- **Tiêu Chuẩn Lõi Mã Hoá**: Thư viện CryptoJS chuẩn AES bảo mật thông tin dòng tiền tuyệt đối.
