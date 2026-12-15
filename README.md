
# 🚚 LOGSHIP – NỀN TẢNG GIAO NHẬN VÀ ĐIỀU PHỐI VẬN TẢI ĐA PHƯƠNG THỨC

<p align="center">
  <b>Giải pháp giao nhận thông minh – Kết nối người gửi, tài xế và đối tác vận hành</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react" />
  <img src="https://img.shields.io/badge/TypeScript-5-blue?logo=typescript" />
  <img src="https://img.shields.io/badge/Vite-Build-646CFF?logo=vite" />
  <img src="https://img.shields.io/badge/Firebase-Authentication%20%26%20Firestore-FFCA28?logo=firebase" />
</p>

---

## 📌 1. Giới thiệu dự án

**LOGSHIP** là nền tảng giao nhận và điều phối vận tải đa phương thức, hỗ trợ kết nối người gửi hàng, tài xế đối tác và các đơn vị vận hành trạm trên cùng một hệ thống.

Website cung cấp các chức năng hỗ trợ đặt giao hàng, tính toán cước phí, theo dõi đơn hàng, quản lý tài xế, vận hành trạm và quản trị hoạt động kinh doanh B2B.

### 🎯 Mục tiêu dự án

- Số hóa quy trình đặt và quản lý đơn giao hàng.
- Hỗ trợ kết nối người gửi với tài xế đối tác.
- Tối ưu hoạt động điều phối vận tải.
- Hỗ trợ quản lý và phát triển mạng lưới trạm.
- Cung cấp công cụ quản trị, CRM và chăm sóc khách hàng.

## ✨ 2. Các chức năng chính

| Phân hệ | Chức năng |
|---|---|
| 📦 Đặt giao hàng | Chọn dịch vụ, nhập thông tin giao nhận, tính cước, tạo đơn |
| 🛵 Tài xế đối tác | Xem đơn chờ, nhận đơn, cập nhật trạng thái giao hàng |
| 🏢 Vận hành trạm | Đánh giá địa điểm, dự toán chi phí, gửi hồ sơ đề xuất trạm |
| 📊 Quản trị & B2B | Theo dõi vận hành, quản lý công nợ, CRM và chăm sóc khách hàng |
| 📍 Theo dõi đơn hàng | Tra cứu mã đơn, theo dõi tiến trình giao nhận |
| ⭐ Đánh giá & Khiếu nại | Gửi đánh giá và ghi nhận vấn đề phát sinh |

### 🚛 Các dịch vụ vận chuyển

- **Logbike:** Giao hàng bằng xe máy.
- **LogTruck & Van:** Vận chuyển hàng hóa bằng xe tải và xe van.
- **LogExpress:** Dịch vụ giao nhận theo tuyến.
- **Chuẩn tiết kiệm 4H:** Gói dịch vụ theo định hướng chuẩn hóa tuyến vận chuyển.

## 🛠️ 3. Công nghệ sử dụng

| Công nghệ | Vai trò |
|---|---|
| React 19 | Xây dựng giao diện người dùng |
| TypeScript | Kiểm soát kiểu dữ liệu |
| Vite | Công cụ phát triển và đóng gói ứng dụng |
| Tailwind CSS | Thiết kế và định dạng giao diện |
| Firebase Authentication | Xác thực tài khoản Google |
| Cloud Firestore | Lưu trữ và quản lý dữ liệu |

## 🚀 4. Cài đặt và khởi chạy dự án

### 4.1. Yêu cầu hệ thống

Cài đặt các công cụ sau trước khi chạy dự án:

- [Node.js](https://nodejs.org/)
- npm (được cài đặt kèm Node.js)
- [Visual Studio Code](https://code.visualstudio.com/)
- Tài khoản Firebase và cấu hình dự án tương ứng.

Kiểm tra phiên bản:

```bash
node -v
npm -v
```

### 4.2. Clone dự án

```bash
git clone <REPOSITORY_URL>
```

Di chuyển vào thư mục dự án:

```bash
cd <PROJECT_FOLDER>
```

### 4.3. Cài đặt thư viện

```bash
npm install
```

### 4.4. Cấu hình môi trường

Tạo file `.env.local` từ file `.env.example` (nếu có).

Cấu hình các biến môi trường cần thiết theo thông tin Firebase của dự án.

**Lưu ý:** Không chia sẻ khóa bí mật hoặc thông tin xác thực trong repository công khai.

### 4.5. Khởi chạy website

```bash
npm run dev
```

Sau khi khởi chạy thành công, mở địa chỉ được hiển thị trong Terminal (mặc định):

```text
http://localhost:3000
```

## 📖 5. Hướng dẫn sử dụng website

### 5.1. Đăng nhập hệ thống

1. Truy cập website LOGSHIP.
2. Chọn **Đăng nhập Google**.
3. Chọn tài khoản Google hợp lệ.
4. Hoàn tất xác thực để sử dụng các chức năng yêu cầu đăng nhập.

### 5.2. Đối với người gửi hàng

1. Truy cập chức năng **Đặt giao hàng**.
2. Lựa chọn dịch vụ vận chuyển phù hợp.
3. Nhập địa chỉ lấy hàng và giao hàng.
4. Nhập thông tin người gửi và người nhận.
5. Khai báo loại hàng, khối lượng và kích thước.
6. Bổ sung ghi chú giao nhận và tùy chọn bảo hiểm nếu cần.
7. Kiểm tra cước phí, quãng đường và thời gian giao hàng dự kiến (ETA).
8. Nhập thông tin COD và chọn phương thức thanh toán nếu có.
9. Xác nhận tạo đơn hàng.
10. Theo dõi trạng thái đơn hàng trên website.

### 5.3. Đối với tài xế đối tác

1. Đăng nhập bằng tài khoản Google.
2. Truy cập **Tài xế đối tác**.
3. Cập nhật thông tin tài xế và biển số xe.
4. Xem danh sách đơn hàng đang chờ.
5. Lựa chọn đơn hàng phù hợp với phương tiện.
6. Nhấn **Nhận đơn**.
7. Cập nhật trạng thái giao hàng theo tiến trình.
8. Xác nhận giao hàng thành công và thực hiện quyết toán.

**Quy trình trạng thái đơn hàng:**

```text
Tìm tài xế
    ↓
Đã nhận đơn
    ↓
Đến điểm lấy
    ↓
Đã lấy hàng
    ↓
Đang giao
    ↓
Hoàn tất
```

### 5.4. Đối với đối tác vận hành trạm

1. Đăng nhập hệ thống.
2. Truy cập **Vận hành trạm**.
3. Tìm hiểu các mô hình trạm.
4. Sử dụng công cụ đánh giá địa điểm.
5. Tham khảo công cụ dự toán doanh thu và chi phí.
6. Nhập thông tin đề xuất trạm.
7. Kiểm tra và gửi hồ sơ.

### 5.5. Đối với quản trị viên và bộ phận B2B

Truy cập khu vực **Quản trị & B2B** bằng tài khoản được cấp quyền.

Các chức năng chính:

- **Vận hành & Công nợ:** Theo dõi đơn hàng, cước phí, COD và công nợ.
- **CRM & Kịch bản Sales:** Quản lý khách hàng tiềm năng và tiến trình tiếp cận.
- **Khiếu nại & Chăm sóc:** Theo dõi và xử lý các vấn đề phát sinh.
- **So sánh Đối thủ:** Tham khảo và đối chuẩn các tiêu chí dịch vụ vận chuyển.

## ⚙️ 6. Kiểm tra và xây dựng dự án

Kiểm tra mã nguồn:

```bash
npm run lint
```

Build ứng dụng:

```bash
npm run build
```

Chạy thử phiên bản production:

```bash
npm run preview
```

## 🔐 7. Lưu ý bảo mật

- Không chia sẻ tài khoản đăng nhập.
- Không công khai thông tin xác thực Firebase.
- Kiểm tra quyền truy cập Firestore.
- Bảo vệ thông tin cá nhân của người gửi và người nhận.
- Chỉ cấp quyền quản trị cho tài khoản được ủy quyền.
- Kiểm tra dữ liệu trước khi thực hiện các thao tác tạo, cập nhật hoặc xử lý đơn hàng.

## 📌 8. Định hướng phát triển

Một số hướng phát triển có thể mở rộng:

- Tối ưu thuật toán điều phối và phân công tài xế.
- Tích hợp bản đồ và theo dõi vị trí giao hàng.
- Mở rộng hệ thống thanh toán trực tuyến.
- Phát triển thông báo trạng thái đơn hàng theo thời gian thực.
- Hoàn thiện báo cáo phân tích hoạt động kinh doanh.
- Mở rộng hệ thống quản lý đối tác và mạng lưới trạm.

## 👥 9. Thông tin dự án

| Thuộc tính | Nội dung |
|---|---|
| Tên dự án | LOGSHIP |
| Lĩnh vực | Giao nhận và vận tải đa phương thức |
| Loại dự án | Website |
| Giao diện | React, TypeScript, Tailwind CSS |
| Backend / Dữ liệu | Firebase |
| Mục đích | Học tập và phát triển hệ thống quản lý giao nhận |

---

<p align="center">
  <b>LOGSHIP – Kết nối vận tải, tối ưu hành trình, nâng cao trải nghiệm giao nhận.</b>
</p>

