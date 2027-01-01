PCA – Phân tích các yếu tố ảnh hưởng đến kết quả học tập của sinh viên

1. Giới thiệu

Dự án ứng dụng thuật toán Principal Component Analysis (PCA) để phân tích dữ liệu khảo sát về các yếu tố có thể liên quan đến kết quả học tập của sinh viên.

Mục tiêu của dự án là tìm ra các thành phần chính (Principal Components) đại diện cho sự biến thiên của dữ liệu, từ đó phân tích mức độ đóng góp của từng biến và mức độ giải thích phương sai của các thành phần chính.

Đây là dự án thực hành về tiền xử lý dữ liệu, chuẩn hóa dữ liệu và giảm chiều dữ liệu trong Machine Learning.

2. Dataset

Dữ liệu được lấy từ file khảo sát các yếu tố ảnh hưởng đến kết quả học tập của sinh viên.

- Số lượng quan sát: 412.
- Số biến ban đầu: 7.
- Số biến được sử dụng trong PCA: 6.

Các đặc trưng đầu vào:

Đặc trưng| Mô tả
Gio_hoc| Số giờ học trung bình mỗi tuần
Diem_giua_ky| Điểm kiểm tra giữa kỳ
Chuyen_can| Tỷ lệ tham gia các buổi học
Gio_ngu| Thời gian ngủ trung bình mỗi ngày
Mang_xa_hoi| Thời gian sử dụng mạng xã hội
Stress| Mức độ căng thẳng trong học kỳ

Các biến dạng phân loại được mã hóa thành giá trị số trước khi đưa vào PCA.

3. Công nghệ và thư viện

- Python
- Pandas: Đọc và xử lý dữ liệu.
- NumPy: Tính toán số học.
- Scikit-learn: Chuẩn hóa dữ liệu và triển khai PCA.
- Matplotlib: Trực quan hóa dữ liệu.
- Seaborn: Xây dựng biểu đồ thống kê.

4. Quy trình thực hiện

Bước 1: Thu thập và đọc dữ liệu

Đọc dữ liệu khảo sát từ file Excel bằng Pandas.

Bước 2: Tiền xử lý dữ liệu

- Làm sạch dữ liệu văn bản.
- Loại bỏ các giá trị thiếu.
- Mã hóa dữ liệu phân loại thành dữ liệu số.
- Lựa chọn 6 đặc trưng đầu vào phục vụ PCA.

Bước 3: Chuẩn hóa dữ liệu

Sử dụng "StandardScaler" để đưa các đặc trưng về cùng thang đo, giúp tránh tình trạng các biến có độ lớn khác nhau ảnh hưởng không đồng đều đến PCA.

Bước 4: Áp dụng thuật toán PCA

Sử dụng "PCA" trong Scikit-learn để chuyển đổi dữ liệu sang không gian các thành phần chính.

Bước 5: Phân tích kết quả

- Tính tỷ lệ phương sai giải thích của từng thành phần chính.
- Phân tích trọng số (Loadings) của các biến.
- Trực quan hóa tỷ lệ phương sai bằng biểu đồ.

5. Kết quả

Tỷ lệ phương sai giải thích thu được:

Thành phần chính| Tỷ lệ phương sai
PC1| 23.41%
PC2| 22.06%
PC3| 17.21%
PC4| 14.34%
PC5| 12.12%
PC6| 10.86%

Ba thành phần chính đầu tiên giải thích khoảng 62.68% tổng phương sai của dữ liệu.

Kết quả Loadings giúp quan sát mức độ và chiều đóng góp của các đặc trưng vào từng thành phần chính.

6. Cấu trúc dự án

PCA/
│
├── code.ipynb
├── Khảo sát các yếu tố ảnh hưởng đến kết quả học tập của sinh viên(1-412).xlsx
└── Lý thuyết kết nối DSTT - PCA trong học máy.pdf

7. Hướng dẫn chạy dự án

Yêu cầu: Python và Jupyter Notebook.

Cài đặt các thư viện cần thiết:

pip install numpy pandas scikit-learn matplotlib seaborn openpyxl jupyter

Clone repository:

git clone https://github.com/Chung142005/PCA.git

Truy cập thư mục:

cd PCA

Khởi chạy Jupyter Notebook:

jupyter notebook

Mở file "code.ipynb" và chạy lần lượt các cell.

Lưu ý: File Excel cần được đặt cùng thư mục với notebook để chương trình đọc dữ liệu bằng đường dẫn tương đối.

8. Hướng phát triển

- Lựa chọn số lượng thành phần chính phù hợp dựa trên tỷ lệ phương sai tích lũy.
- Trực quan hóa dữ liệu trong không gian hai hoặc ba chiều.
- So sánh dữ liệu trước và sau khi giảm chiều.
- Kết hợp PCA với các thuật toán Machine Learning để xây dựng mô hình dự đoán kết quả học tập.
