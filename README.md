# SOACuoiKi — Hệ thống quản lý nhân sự với chấm công khuôn mặt và tính lương tự động

Hệ thống HRM theo kiến trúc **SOA (Service-Oriented Architecture)**, chạy hoàn toàn cục bộ trên **CPU**, không dùng dịch vụ nhận diện trả phí hay gửi ảnh khuôn mặt ra bên ngoài. Ứng dụng kết hợp quản lý nhân sự, chấm công bằng khuôn mặt (1:1 trong HRM và 1:N tại kiosk cửa), tính lương theo chính sách cấu hình, tự động hóa cuối tháng và trợ lý HR tra cứu có kiểm soát quyền.

## 1. Kiến trúc các dịch vụ

Gateway (`3000`) là cổng duy nhất tiếp nhận từ trình duyệt: kiểm tra JWT với Identity Service, áp tường lửa/WAF và rate-limit, sau đó gắn `X-Internal-Service-Token` để chuyển tiếp tới Core. Các service giao tiếp qua HTTP nội bộ trên `127.0.0.1`, mỗi service sở hữu cơ sở dữ liệu SQLite riêng.

| Dịch vụ | Cổng | Vai trò chính |
| --- | --- | --- |
| API Gateway | `3000` | Điểm vào web, JWT introspection, firewall/WAF, giới hạn tần suất, phục vụ giao diện tĩnh |
| Core API | `3100` | Điều phối nghiệp vụ, kiểm tra mạng văn phòng, audit, lịch tự động tính/chốt lương |
| Identity Service | `3001` | Tài khoản, mật khẩu, JWT, 2FA, đặt lại mật khẩu |
| Employee Service | `3002` | Hồ sơ nhân viên, phòng ban, chức danh, lịch sử |
| Attendance Service | `3003` | Ca làm việc, vết quét, bảng công, giờ tăng ca thực tế |
| Leave Service | `3004` | Loại phép, đơn nghỉ phép, đề nghị tăng ca |
| Payroll Service | `3005` | Bảng lương, kỳ lương, phiếu lương, thưởng/phạt, tạm ứng, chốt kỳ |
| Face Service | `3006` | Python/FastAPI: phát hiện mặt SCRFD, trích vector ArcFace 512 chiều, chống ảnh giả MiniFASNet, mã hóa mẫu |
| Config Service | `3300` | Thông số hệ thống, ngày lễ, mạng văn phòng |
| Email/Notification | `3200` | Thông báo trong ứng dụng, email quy trình, audit log |

```text
Trình duyệt / Kiosk ──> Gateway :3000 ──> Core :3100 ──> Identity / Employee / Config / Leave
                                             │                └──> Attendance :3003 ──> Payroll :3005
                                             └──> Face Service :3006 (Python, ONNX CPU, AES-256-GCM)
```

Chi tiết hợp đồng API và kiến trúc xem tại [`hrm-system/README.md`](./hrm-system/README.md), [`face-service/README.md`](./face-service/README.md) và thư mục [`hrm-system/contracts/`](./hrm-system/contracts/).

## 2. Chức năng nổi bật

### Chấm công khuôn mặt
- **Tab Quét khuôn mặt trong HRM (1:1):** xác minh danh tính tài khoản đã đăng nhập, không khóa tài khoản khi quét trượt; hỗ trợ tự cập nhật mẫu (self-service) với mẫu cũ vẫn dùng được trong lúc chờ HR duyệt mẫu mới.
- **Kiosk công khai (1:N):** nhận diện không cần đăng nhập, đối chiếu toàn bộ mẫu đã duyệt, phù hợp đặt tại cửa ra vào.
- **Tự động hóa:** tích đồng ý trước khi quét → camera hỏi hiện diện mỗi 350 ms → tự chụp 3 ảnh → xác minh song song trên CPU → tự ghi công. Báo đỏ do chưa khớp sẽ **tự quét lại ngay** dù người dùng đứng yên; chỉ sau khi chấm công thành công mới yêu cầu rời khung để tránh chấm lặp.
- **Độ chuẩn và tốc độ:** trích embedding song song 3 khung, so khớp bằng vector trung bình (centroid), bỏ qua ảnh mờ/lệch nhưng vẫn từ chối nếu có khung lỗi chống ảnh giả; kích thước đầu vào detector và ảnh gửi được tối ưu cho CPU.

### Bảo mật dữ liệu sinh trắc học
- Bắt buộc **tích ô đồng ý** trước khi quét; lưu `consented_at` và nội dung đồng ý.
- **Không lưu ảnh thô chấm công** (xử lý trong RAM, không ghi DB/log). Thứ được lưu lâu dài chỉ là vector 512 chiều mã hóa **AES-256-GCM** với nonce ngẫu nhiên và AAD gắn `employee_id + purpose` để chống tráo mẫu.
- Ảnh tạm phục vụ HR duyệt được mã hóa riêng và bị xóa ngay khi có quyết định hoặc sau 7 ngày.
- Chống ảnh in/màn hình (MiniFASNet + chất lượng + tư thế), chống trùng mẫu giữa các tài khoản, chống dò mặt (phanh tạm thởi 429).
- Thông báo trùng mẫu **không lộ mã NV, họ tên, email** của người đang giữ mẫu; Core tự dọn mẫu "mồ côi" hoặc của nhân viên đã nghỉ việc.

### Chấm công & chính sách lương
- Tự gán ca mặc định và tự áp thang lương theo chức vụ khi tạo hồ sơ nhân viên (`auto_salary`, có thể tắt để nhập tay).
- Tính công theo ca làm việc (bao gồm ca đêm qua đêm); giờ vào = lần quét sớm nhất, giờ ra = lần quét muộn nhất; giờ OT làm tròn 30 phút theo ngưỡng cấu hình; quét ngoài ca chỉ lưu vết, không tính lương.
- Chế độ OT cấu hình được: `require_approval` (trả `MIN(đơn duyệt, giờ quét thực tế)`) hoặc `auto_from_scan` (trả thẳng giờ quét sau ca). Hệ số 1.5 / 2 / 3 cho ngày thường / cuối tuần / lễ.
- Tính lương theo tỷ lệ ngày công, thưởng chuyên cần, thưởng hiệu suất A/B/C, tăng lương thâm niên, BHXH 8% + BHYT 1.5% + BHTN 1% (theo trần cấu hình) và thuế TNCN lũy tiến.
- **Tự động tính lương nháp hằng ngày** (mặc định 00:30, tự tạo kỳ tháng hiện tại nếu chưa có, không đụng kỳ đã chốt).
- **Tự động chốt kỳ tháng trước** (mặc định 08:00 ngày mùng 3): tự tính lại lương mới nhất, kiểm tra cảnh báo critical; chỉ chốt khi sạch lỗi rồi gửi thông báo/email phiếu lương; nếu còn lỗi thì giữ *Nháp*, báo HR/Admin và tự thử lại ngày kế tiếp. Có nút chạy ngay trên giao diện để kiểm thử/demo.

### Trợ lý HR
- Ollama chạy cục bộ dùng để **phân loại ý định**; toàn bộ số liệu công/phép/lương được điền từ DB theo mẫu xác định (`local-data`), không để mô hình tự sinh con số.
- Phân quyền áp dụng ở tầng công cụ phía máy chủ dựa trên JWT: nhân viên chỉ xem được dữ liệu của chính mình; mọi truy vấn liên nhân viên trả 403 nếu không có vai trò `admin`/`hr`/`manager`; bỏ qua lịch sử do trình duyệt gửi để chống tiêm lệnh.

## 3. Cài đặt và chạy thử

**Yêu cầu:** Node.js `>= 22.13` (có `node:sqlite`), Python 3.11, npm.

```bash
cd hrm-system
npm install
cp .env.example .env
```

Tạo các khóa bí mật trong `.env` (không commit giá trị thật):

```bash
node -e "console.log('JWT_SECRET=' + require('crypto').randomBytes(32).toString('hex'))"
node -e "console.log('FACE_SERVICE_ENCRYPTION_KEY=' + require('crypto').randomBytes(32).toString('hex'))"
node -e "console.log('INTERNAL_SERVICE_TOKEN=' + require('crypto').randomBytes(32).toString('hex'))"
```

Chuẩn bị Face Service (chạy cục bộ, không tải mô hình tự động):

```bash
py -3.11 -m venv face-service/.venv
face-service/.venv/Scripts/python.exe -m pip install -r face-service/requirements.txt
```

Đặt gói mô hình InsightFace ONNX (`det_10g.onnx` + `w600k_r50.onnx`) vào `face-service/models/buffalo_l/` và bộ chống ảnh giả `minifasnet_v2.onnx` theo hướng dẫn trong [`face-service/README.md`](./face-service/README.md).

Khởi chạy toàn bộ hệ thống:

```bash
npm start
```

- Giao diện HRM: `http://localhost:3000`
- Kiosk công khai: `http://localhost:3000/kiosk.html`
- Kiểm tra sức khỏe Face Service: `http://127.0.0.1:3006/health`
- Lần chạy đầu tiên, màn hình đăng nhập cho phép tạo **tài khoản Admin đầu tiên**; đăng ký tự do sau đó bị đóng.

Tùy chọn: để bật trợ lý HR dùng Ollama cục bộ, cài Ollama + mô hình `qwen2.5:3b` và đặt `ASSISTANT_PROVIDER=ollama` trong `.env`; nếu để `rules` thì hệ thống vẫn trả lời xác định không cần Ollama.

## 4. Kiểm thử

```bash
cd hrm-system
npm test
```

Bộ kiểm thử bao gồm: API tích hợp (`test.js`), tường lửa, hệ số tăng ca, ca kíp/chấm công, chính sách lương, tự động hóa tính/chốt lương, giao diện kiosk công khai và tab quét trong HRM. Python Face Service có bộ kiểm thử riêng:

```bash
cd hrm-system/face-service
.venv/Scripts/python.exe -m unittest test_app -q
```

## 5. Lưu ý bảo mật & bản quyền

- `.env`, `data/`, `*.db`, `face-service/.venv/`, `face-service/models/`, `dist/` và `output/` nằm trong `.gitignore`; **không commit** khóa mã hóa, JWT secret, token nội bộ, cơ sở dữ liệu hay ảnh mẫu.
- Mô hình `buffalo_l` của InsightFace được phát hành cho mục đích nghiên cứu phi thương mại; khi triển khai thương mại cần cấu hình `FACE_SERVICE_MODEL_NAME` sang bộ mô hình có giấy phép phù hợp (xem chi tiết trong [`face-service/README.md`](./face-service/README.md)).
- Các thông số luật (trần BHXH, biểu thuế, ngày phép năm, hệ số OT) được để trong tab **Cấu hình** để kế toán rà soát và cập nhật theo quy định hiện hành.
