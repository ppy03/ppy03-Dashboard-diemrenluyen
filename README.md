# 📊 Dashboard Điểm Rèn Luyện - Khoa Công Nghệ Số

## 📌 Giới thiệu
Dự án này xây dựng một **Dashboard Power BI** để phân tích và trực quan hóa điểm rèn luyện của sinh viên khoa Công Nghệ Số theo từng lớp, giảng viên chủ nhiệm (GVCN) và học kỳ.  

Mục tiêu chính:
- Hỗ trợ khoa/giảng viên trong việc theo dõi kết quả rèn luyện của sinh viên.
- Giúp sinh viên có cái nhìn tổng quan về kết quả học tập và rèn luyện.
- Thực hành các bước **ETL, Data Modeling, Business Intelligence và Visualization** trong Power BI.

---

## 🚀 Chức năng chính
- **Tổng hợp dữ liệu** từ nhiều học kỳ, lớp, GVCN.
- **Bộ lọc (Slicer)** theo:
  - Khoa
  - GVCN
  - Lớp
  - Học kỳ
- **Biểu đồ trực quan**:
  - Biểu đồ cột: Phân bố điểm rèn luyện
  - Biểu đồ tròn: Tỷ lệ xếp loại (Tốt, Khá, TB, Yếu)
  - Card KPI: Tổng số sinh viên
  - Bảng chi tiết điểm rèn luyện từng sinh viên
- **Data Modeling**: Thiết lập quan hệ giữa các bảng (Khoa, GVCN, Điểm thành phần, Kết quả rèn luyện).

---

## 🛠️ Công nghệ sử dụng
- **Power BI Desktop**
- **Power Query**: ETL (lọc dữ liệu, đổi tên, merge, append, transform)
- **Data Modeling**: Quan hệ nhiều bảng dữ liệu
- **DAX** (Calculated Columns & Measures)
- **Visualization**: Dashboard, Charts, KPI cards

---

## 📂 Cấu trúc thư mục
- `Dashboard.pbix` : File Power BI chính.
- `Data/` : (Tùy chọn) Chứa dữ liệu gốc (Excel/CSV).
- `Screenshots/` : Ảnh chụp màn hình minh họa.

---

## 📸 Hình ảnh minh họa
### Giao diện Dashboard
![Relationships](screenshots/TranVanLuong_330_GiaoDien.png)

---

## 👨‍💻 Tác giả
- **Trần Văn Lượng**  
- Sinh viên CNTT - Đại học Sư phạm Kỹ thuật, Đà Nẵng  

---

📌 Repo này phục vụ mục đích học tập và thực hành **Data Engineering & Business Intelligence**.
