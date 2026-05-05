# 🌾 AI_Agri - Hệ Thống Phát Hiện Bệnh Lá Lúa Bằng AI

**Hệ thống thông minh do AI hỗ trợ để phát hiện và quản lý bệnh lá lúa bằng công nghệ thị giác máy tính**

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-Mới%20nhất-red)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Phát%20hiện%20vật%20thể-green)
![Giấy%20phép](https://img.shields.io/badge/Giấy%20phép-CC%20BY%204.0-lightgrey)

---

## 📋 Tổng Quan Dự Án

**AI_Agri** là một hệ thống nông nghiệp thông minh được thiết kế để giúp nông dân phát hiện và quản lý bệnh lá lúa bằng trí tuệ nhân tạo. Hệ thống kết hợp:

- **YOLOv8 Phát Hiện Vật Thể**: Nhận dạng bệnh chính xác và theo thời gian thực
- **Groq LLM AI**: Đưa ra tư vấn điều trị thông minh và phân tích bệnh
- **Giao Diện Web Streamlit**: Ứng dụng web dễ sử dụng cho nông dân
- **Tích Hợp Gmail**: Cảnh báo và thông báo bệnh tự động
- **Lưu Trữ Máy Chủ Cục Bộ**: Theo dõi lịch sử hoàn chỉnh của các lần phát hiện và tư vấn

### Các Loại Bệnh Lá Lúa Được Hỗ Trợ

Hệ thống có thể phát hiện **5 loại bệnh lá lúa**:

| Tên Bệnh (Tiếng Anh) | Tên Tiếng Việt | Mô Tả |
|---|---|---|
| **Bacterial Leaf Blight** | Bệnh Bạc Lá (Vi Khuẩn) | Do vi khuẩn Xanthomonas gây ra, làm lá bạc/trắng |
| **Brown Spot** | Bệnh Đốm Nâu | Bệnh nấm làm xuất hiện các đốm nâu trên lá |
| **Healthy Leaf** | Lá Khỏe Mạnh | Lá lúa bình thường không có bệnh |
| **Leaf Blast Disease** | Bệnh Đạo Ôn (Cháy Lá) | Bệnh nấm Pyricularia gây hư hại lá |
| **Sheath Blight** | Bệnh Khô Vằn | Nhiễm Rhizoctonia trên vỏ lá |

---

## 🎯 Các Tính Năng Chính

✅ **Phát Hiện Bệnh Theo Thời Gian Thực** - Upload hoặc chụp ảnh lá lúa để phân tích ngay lập tức
✅ **Tư Vấn Do AI Hỗ Trợ** - Nhận lời khuyên điều trị tùy chỉnh từ Groq LLM
✅ **Hỗ Trợ Đa Ngôn Ngữ** - Giao diện tiếng Việt cho nông dân địa phương
✅ **Cảnh Báo Qua Email** - Thông báo tự động khi phát hiện bệnh
✅ **Theo Dõi Lịch Sử** - Hồ sơ hoàn chỉnh về tất cả các lần phân tích với dấu thời gian và ảnh
✅ **Lưu Trữ Dữ Liệu Cục Bộ** - Bảo vệ quyền riêng tư với lưu trữ máy chủ cục bộ
✅ **Giao Diện Thân Thiện** - Ứng dụng web dựa trên Streamlit (không cần lập trình)

---

## 📁 Cấu Trúc Thư Mục Dự Án

```
AI_Agri/
├── app.py                          # Ứng dụng Streamlit chính
├── README.md                        # Tài liệu dự án (file này)
│
├── models/
│   └── best.pt                     # Mô hình YOLOv8 được huấn luyện (phát hiện bệnh lá lúa)
│
├── dataset/
│   ├── data.yaml                   # Cấu hình bộ dữ liệu YOLO
│   ├── README.dataset.txt          # Thông tin bộ dữ liệu từ Roboflow
│   ├── README.roboflow.txt         # Giấy phép và quy nhân Roboflow
│   ├── train/                      # Hình ảnh và nhãn huấn luyện
│   │   ├── images/                 # Tệp hình ảnh huấn luyện
│   │   └── labels/                 # Chú thích định dạng YOLO
│   ├── valid/                      # Hình ảnh và nhãn xác thực
│   │   ├── images/
│   │   └── labels/
│   └── test/                       # Hình ảnh và nhãn kiểm tra
│       ├── images/
│       └── labels/
│
├── history/                        # Lịch sử ứng dụng và kết quả
│   ├── data.json                   # Hồ sơ phát hiện lưu trữ và tư vấn
│   └── images/                     # Hình ảnh bệnh được phát hiện
│
└── README/
    └── logoDaiNam.png              # Logo/thương hiệu dự án
```

---

## 🛠️ Cài Đặt & Thiết Lập

### Yêu Cầu Trước Tiên

- **Python 3.8+** đã cài đặt
- **pip** (Trình quản lý gói Python)
- **Khóa API Groq** (để nhận tư vấn AI)
- **Tài Khoản Gmail** (để thông báo qua email) - tùy chọn

### Bước 1: Tải Xuống Dự Án

```bash
cd c:\Users\Admin\Desktop\AI_Agri
```

### Bước 2: Cài Đặt Các Thư Viện Cần Thiết

```bash
pip install -r requirements.txt
```

**Các gói Python cần thiết:**
- `streamlit` - Khuôn khổ giao diện web
- `ultralytics` - Triển khai YOLOv8
- `pillow` - Xử lý hình ảnh
- `groq` - Máy khách API LLM
- `opencv-python` - Xử lý thị giác máy tính

### Bước 3: Cấu Hình Khóa API

Chỉnh sửa `app.py` và cập nhật các thông tin đăng nhập này:

```python
# Dòng 15: Thêm Khóa API Groq của bạn
client_groq = Groq(api_key="KHÓA_API_GROQ_CỦA_BẠN")

# Dòng 65-67: Cấu hình Gmail (tùy chọn)
sender_email = "email_của_bạn@gmail.com"
receiver_email = "email_người_nhận@gmail.com"
app_password = "mật_khẩu_ứng_dụng_gmail"
```

**Cách lấy Khóa API Groq:**
1. Truy cập https://console.groq.com/
2. Đăng ký hoặc đăng nhập
3. Tạo khóa API từ bảng điều khiển

**Cách lấy Mật Khẩu Ứng Dụng Gmail:**
1. Bật xác thực hai yếu tố trên tài khoản Google của bạn
2. Vào https://myaccount.google.com/apppasswords
3. Tạo mật khẩu ứng dụng mới cho "Mail" và "Windows"

### Bước 4: Chạy Ứng Dụng

```bash
streamlit run app.py
```

Ứng dụng sẽ mở tại `http://localhost:8501`

---

## 📊 Thông Tin Về Bộ Dữ Liệu

Dự án sử dụng **Bộ Dữ Liệu Bệnh Lá Lúa** từ Roboflow:

- **Tên Bộ Dữ Liệu**: Rice Leaf Disease (Bệnh Lá Lúa)
- **Phiên Bản**: 1
- **Nguồn**: https://universe.roboflow.com/minhs-workspace-pd929/rice-leaf-disease-vzawu-g3vlf
- **Giấy Phép**: CC BY 4.0
- **Các Lớp**: 5 loại bệnh + lá khỏe mạnh
- **Định Dạng**: YOLO v8 (chú thích txt)
- **Phân Chia**: Huấn luyện (70%), Xác thực (15%), Kiểm tra (15%)

**Thống Kê Bộ Dữ Liệu:**
- Hình ảnh huấn luyện: Nhiều mẫu được gắn nhãn
- Hình ảnh xác thực: Nhiều mẫu được gắn nhãn
- Hình ảnh kiểm tra: Nhiều mẫu được gắn nhãn

---

## 🚀 Cách Sử Dụng

### 1. **Khởi Động Ứng Dụng**
```bash
streamlit run app.py
```

### 2. **Upload Hình Ảnh Lá Lúa**
- Nhấp vào nút "Upload Image"
- Chọn hình ảnh JPG/PNG của lá lúa từ thiết bị của bạn
- Hoặc sử dụng camera để chụp hình trực tiếp (nếu được hỗ trợ)

### 3. **Xem Kết Quả Phát Hiện Bệnh**
- Mô hình YOLOv8 phân tích hình ảnh
- Loại bệnh được xác định với điểm tin cậy
- Tên bệnh tiếng Việt được hiển thị

### 4. **Nhận Tư Vấn Điều Trị**
- AI tạo ra những khuyến cáo điều trị được cá nhân hóa
- Đề xuất thuốc cụ thể (ví dụ: Azoxystrobin, Tebuconazole)
- Các cách thực hành tốt nhất để quản lý bệnh

### 5. **Nhận Thông Báo Qua Email** (Tùy chọn)
- Nếu phát hiện bệnh, hệ thống gửi cảnh báo qua email
- Email bao gồm loại bệnh và tư vấn điều trị
- Thông báo được gửi đến tài khoản Gmail đã cấu hình

### 6. **Kiểm Tra Lịch Sử Phát Hiện**
- Truy cập `history/data.json` để xem tất cả các lần phát hiện trước đó
- Xem lại hình ảnh lưu trữ trong thư mục `history/images/`
- Theo dõi xu hướng phát hiện theo thời gian

---

## 📝 Ví Dụ Kết Quả

Khi bạn phân tích một hình ảnh lá lúa, hệ thống cung cấp:

```json
{
    "id": "20260505_225120",
    "time": "05/05/2026 22:51:20",
    "diseases": ["Bệnh Đốm Nâu"],
    "image_path": "history/images/rice_20260505_225120.jpg",
    "advice": "Bệnh Đốm Nâu: Sử dụng thuốc đặc trị như Azoxystrobin, Tebuconazole hoặc Pyraclostrobin. 
    Phun vào buổi sáng hoặc chiều tối. Đảm bảo tuân thủ hướng dẫn an toàn..."
}
```

---

## 🔧 Chi Tiết Kỹ Thuật

### Kiến Trúc Mô Hình
- **Khuôn Khổ**: YOLO v8 (Ultralytics)
- **Đầu Vào**: Hình ảnh lá lúa (JPG/PNG)
- **Đầu Ra**: Phân loại bệnh + điểm tin cậy
- **Tệp Mô Hình**: `models/best.pt` (~150MB)

### Trợ Lý AI
- **Mô Hình LLM**: Groq Llama 3.3 70B
- **Mục Đích**: Tạo ra lời khuyên điều trị
- **Ngôn Ngữ**: Hỗ trợ tiếng Việt và tiếng Anh

### Quy Trình Xử Lý Dữ Liệu
1. Hình ảnh upload → Giao diện Streamlit
2. Hình ảnh được truyền đến mô hình YOLO v8
3. Bệnh được phát hiện với điểm tin cậy
4. Tên bệnh được dịch sang tiếng Việt
5. Groq LLM tạo ra lời khuyên điều trị
6. Kết quả lưu trữ trong `history/data.json`
7. Hình ảnh được lưu vào `history/images/`
8. (Tùy chọn) Thông báo email được gửi

---

## 🐛 Khắc Phục Sự Cố

### Vấn Đề: Lỗi Tải Mô Hình
**Giải Pháp**: Đảm bảo `models/best.pt` tồn tại và có quyền truy cập thích hợp
```bash
ls -la models/best.pt
```

### Vấn Đề: Kết Nối API Groq Thất Bại
**Giải Pháp**: 
- Xác minh khóa API đúng và hoạt động
- Kiểm tra kết nối internet
- Đảm bảo hạn ngạch API không vượt quá

### Vấn Đề: Gmail Không Gửi Thông Báo
**Giải Pháp**:
- Xác minh thông tin đăng nhập email trong `app.py`
- Kiểm tra xem xác thực hai yếu tố có bật không
- Sử dụng Mật Khẩu Ứng Dụng Gmail, không phải mật khẩu thông thường

### Vấn Đề: Cổng Streamlit Đã Được Sử Dụng
**Giải Pháp**:
```bash
streamlit run app.py --server.port 8502
```

---

## 📈 Các Chỉ Số Hiệu Suất

- **Tốc Độ Phát Hiện**: ~50-200ms trên mỗi hình ảnh (phụ thuộc GPU)
- **Độ Chính Xác Mô Hình**: Được huấn luyện trên bộ dữ liệu Bệnh Lá Lúa Roboflow
- **Kích Thước Hình Ảnh Được Hỗ Trợ**: Lên đến 5MB
- **Thời Gian Phản Hồi API**: ~1-3 giây để nhận tư vấn AI

---

## 🔐 Bảo Mật & Quyền Riêng Tư

✅ **Lưu Trữ Dữ Liệu Cục Bộ** - Tất cả hồ sơ phát hiện được lưu trữ cục bộ trên máy chủ của bạn
✅ **Bảo Vệ Khóa API** - Lưu trữ thông tin đăng nhập trong biến môi trường
✅ **Quyền Riêng Tư Hình Ảnh** - Hình ảnh chỉ được lưu trữ trong thư mục `history/` cục bộ
✅ **Không Upload Lên Cloud** - Mô hình chạy hoàn toàn trên máy của bạn

**Khuyến Nghị:**
- Lưu trữ `app.py` ở một vị trí an toàn
- Sử dụng biến môi trường cho khóa API (không mã hóa cứng)
- Sao lưu thư mục `history/` định kỳ
- Hạn chế truy cập vào cổng Streamlit (8501)

---

## 📚 Tài Liệu Tham Khảo & Tài Nguyên

### Tài Liệu YOLO v8
- Tài Liệu Chính Thức: https://docs.ultralytics.com/
- GitHub: https://github.com/ultralytics/ultralytics

### Tài Liệu Streamlit
- Tài Liệu Chính Thức: https://docs.streamlit.io/
- Thư Viện: https://streamlit.io/gallery

### Tài Liệu API Groq
- Tài Liệu API: https://console.groq.com/docs/speech-text
- Các Mô Hình: https://console.groq.com/docs/models

### Thông Tin Bệnh Lá Lúa
- Phần Mở Rộng Nông Nghiệp Việt Nam: https://www.vnua.edu.vn/
- IRRI Rice Knowledge Bank: https://www.knowledgebank.irri.org/

### Quy Nhân Bộ Dữ Liệu
```
Bộ Dữ Liệu: Bệnh Lá Lúa
Nguồn: Roboflow (https://universe.roboflow.com/minhs-workspace-pd929/rice-leaf-disease-vzawu-g3vlf)
Giấy Phép: CC BY 4.0
Phiên Bản: 1
```

---

## 📞 Hỗ Trợ & Liên Hệ

Để biết thêm câu hỏi hoặc vấn đề với dự án này:
- Xem lại phần Khắc Phục Sự Cố ở trên
- Kiểm tra tài liệu Streamlit
- Xác minh thông tin đăng nhập API và kết nối internet
- Xem lại nhật ký ứng dụng trong terminal

---

## 📄 Giấy Phép

Dự án này sử dụng:
- **Bộ Dữ Liệu Bệnh Lá Lúa**: Giấy Phép CC BY 4.0 (từ Roboflow)
- **YOLOv8**: Giấy Phép AGPL v3 (hoặc Thương Mại)
- **Streamlit**: Giấy Phép Apache 2.0

---

## 🎓 Tài Liệu Học Tập

Dự án này thể hiện:
- Phát hiện vật thể bằng thị giác máy tính (YOLO v8)
- Phát triển ứng dụng web (Streamlit)
- Tích hợp với API LLM (Groq)
- Xử lý hình ảnh và quản lý tệp
- Tự động hóa email
- Lưu trữ dữ liệu và theo dõi lịch sử

---

## ⭐ Lộ Trình Tính Năng

Các cải tiến trong tương lai có thể bao gồm:
- 📱 Phiên bản ứng dụng di động
- 🎥 Phân tích video theo thời gian thực
- 📊 Phân tích xu hướng bệnh tật
- 🌱 Giám sát sức khỏe cây trồng
- 🗺️ Tích hợp lập bản đồ ruộng
- 📱 Thông báo SMS
- 🗄️ Backend cơ sở dữ liệu (thay vì JSON)
- 🔄 Xử lý hàng loạt hình ảnh

---

## 🙏 Lời Cảm Ơn

- **Roboflow** - Bộ Dữ Liệu Bệnh Lá Lúa
- **Ultralytics** - Khuôn Khổ Phát Hiện Vật Thể YOLOv8
- **Streamlit** - Khuôn khổ ứng dụng web
- **Groq** - Dịch vụ API LLM
- **Đội Nông Nghiệp DNU** - Hỗ trợ và kiểm tra dự án

---

**Phiên Bản**: 1.0  
**Cập Nhật Cuối Cùng**: 05 Tháng 5, 2026  
**Trạng Thái**: ✅ Đang Hoạt Động & Bảo Trì

---

**Chúc mừng nông dân! 🌾 Mong ruộng lúa của bạn bội thu!**
