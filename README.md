# TopCV Job Market Analytics & Automated ETL Pipeline 

Dự án này là một hệ thống Data Pipeline hoàn chỉnh (End-to-End) chuyên thu thập, làm sạch và phân tích dữ liệu tuyển dụng từ nền tảng TopCV. Hệ thống tích hợp xử lý đa luồng (multithreading), cơ chế lưu trữ an toàn vào PostgreSQL (Upsert) và tự động tạo các báo cáo trực quan hóa dữ liệu.

## 🌟 Các Tính Năng Nổi Bật

* Thu thập dữ liệu đa luồng (Multithreaded Scraping): - Ứng dụng concurrent.futures để mở rộng số luồng (threads) khi bóc tách dữ liệu chi tiết, giảm thiểu thời gian chờ (I/O bound).

* Tự động nhận diện trang trùng lặp, xử lý retry khi bị chặn, và chuẩn hóa ngày tháng tương đối (vd: "3 ngày trước").

* Xử lý & Làm sạch dữ liệu (Data Transformation): - Sử dụng Regex để bóc tách và chuẩn hóa các dải lương phức tạp (VND, USD, "Thoả thuận", "Tới X triệu") về định dạng số (Numeric).

* Phân rã địa chỉ và tự động phân loại các chức danh công việc (Job Title) vào các nhóm chuẩn (Job Groups).

* Tải dữ liệu an toàn (Robust Database Load): - Kết nối PostgreSQL qua SQLAlchemy.

* Áp dụng cơ chế UPSERT thông qua bảng tạm (Temp Table) để đảm bảo tính toàn vẹn dữ liệu (không trùng lặp ID, cập nhật bản ghi cũ). Có cơ chế tự động ROLLBACK khi giao dịch thất bại.

* Tự động hóa Báo cáo (Automated Reporting): - Tự động truy xuất Database và vẽ các biểu đồ phân tích (Phân bố lương, Bản đồ nhiệt việc làm, Xu hướng công nghệ) bằng Matplotlib và Seaborn.

* Kiểm thử tự động (Unit Testing): - Tích hợp unittest và pandas.testing để đảm bảo độ chính xác của các logic Transform và kiểm thử an toàn các thao tác Load/Rollback trên Database.

```
Mini Project/
├── data/
│   ├── data.csv                # File dữ liệu CSV 
│   └── dataTopCV.csv           # File dữ liệu CSV thô sau khi cào từ Web của TopCV 
├── source/
│   ├── __init__.py
│   ├── data_scrapping_TopCV.py  # Crawler cào dữ liệu từ TopCV
│   ├── ETL.py                   # Luồng điều phối Extract - Transform - Load
│   ├── load.py                  # Tạo bảng động và UPSERT dữ liệu vào PostgreSQL
│   ├── main.py                  # Script chính chạy pipeline và xuất báo cáo
│   ├── report.py                # Truy xuất DB và vẽ biểu đồ trực quan hóa
│   └── transform.py             # Logic làm sạch, chuẩn hóa lương, địa chỉ, job title
├── test/
│   ├── __init__.py
│   ├── test_transform.py     # Unit test hàm trong transform.py
│   └── test_load.py          # Unit test hàm trong load.py
├── .env                      # Các biến môi trường (không đẩy lên git)
├── .gitignore                # File loại trừ khi đẩy lên git
├── requirements.txt          # Các thư viện cần cài
└── runETL.sh                 # File bash để sử dụng cron tạo lịch tự động chạy pipeline
```

## ⚙️ Cài đặt & Cấu hình

1. Yêu cầu hệ thống: Python 3.8+ và PostgreSQL.

2. Cấu hình biến môi trường:
Tạo file .env tại thư mục gốc của dự án với nội dung như sau:
```
# PostgreSQL Database Configuration
DB_HOST=localhost
DB_PORT=5432
DB_NAME=your_database_name
DB_USER=your_username
DB_PASS=your_password
DATA_PATH=./data
REPORT_PATH=./reports

# Data path
DATA_PATH = "/your_folder/data"
REPORT_PATH = "/your_folder/reports"
```

## 🚀 Hướng dẫn sử dụng

Dự án cung cấp một Bash script để tự động hóa hoàn toàn quá trình thiết lập (tạo virtual environment, cài thư viện) và khởi chạy chương trình.

Chỉ cần chạy lệnh sau trên Terminal (Linux/macOS hoặc Git Bash trên Windows):
```
bash runETL.sh
```

Thao tác thủ công (Nếu không dùng Bash script):

```
# Tạo và kích hoạt môi trường ảo
python -m venv .venv
source .venv/bin/activate  # Trên Windows: .venv\Scripts\activate

# Cài đặt thư viện
pip install -r requirements.txt

# (Tùy chọn) Chạy script cào dữ liệu để lấy data mới
python source/data_scrapping_TopCV.py

# Chạy ETL Pipeline và Xuất báo cáo
python source/main.py
```

## 🧪 Chạy Kiểm thử (Testing)

Dự án được bảo vệ bởi bộ Unit Tests. Để chạy kiểm thử, thực thi các lệnh sau tại thư mục gốc của dự án:
```
# Test các hàm làm sạch dữ liệu
python -m unittest test/test_transform.py

# Test tính toàn vẹn khi load dữ liệu vào Database và logic Rollback
python -m unittest test/test_load.py
```

## 📊 Kết quả Phân tích (Reports)

Sau khi chạy thành công main.py, hệ thống sẽ tự động xuất 3 biểu đồ phân tích vào thư mục được cấu hình trong REPORT_PATH (thư mục reports/):

1. salary_distribution.png: Biểu đồ hộp (Boxplot) phân bố mức lương theo từng nhóm nghề.

2. job_heatmap.png: Bản đồ nhiệt (Heatmap) thể hiện sự tập trung việc làm tại các tỉnh thành.

3. techtrend.png: Biểu đồ cột (Barplot) đếm số lượng tin tuyển dụng dựa trên các từ khóa công n3. ghệ thịnh hành (Python, React, AWS, v.v.).

## 📝 Định dạng Dữ liệu Đầu ra (Output Format)

Dữ liệu sau khi làm sạch sẽ được lưu trữ trong PostgreSQL với cấu trúc tối ưu cho phân tích:

*   **job_title:** (String) Tên vị trí tuyển dụng nguyên bản.
*   **job_group:** (String) Nhóm ngành nghề đã được phân loại chuẩn hóa (VD: Backend Developer, Data, Intern).
*   **min_salary / max_salary:** (Numeric) Mức lương thấp nhất và cao nhất đã được quy đổi thống nhất về VND.
*   **city / district:** (String) Vị trí địa lý đã được phân tách rõ ràng...
