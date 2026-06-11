# BÁO CÁO BÀI TẬP 5: HỆ THỐNG GIÁM SÁT VÀ CẢNH BÁO THỜI TIẾT THỜI GIAN THỰC
**Môn học / Đề tài**: Hệ thống Giám sát & Cảnh báo sử dụng Docker Compose, Node-RED, Databases, Flask, Nginx, Grafana và Telegram Bot.

---

## PHẦN 1: LÝ THUYẾT VỀ DOCKER & DOCKER COMPOSE

### 1. Docker là gì?
**Docker** là một nền tảng mã nguồn mở cho phép đóng gói, phân phối và chạy các ứng dụng bên trong các môi trường cô lập được gọi là **Container** (thùng chứa). 
- **Docker Image**: Là một khuôn mẫu chỉ đọc (read-only template) chứa mã nguồn ứng dụng, thư viện, biến môi trường và cấu hình cần thiết để chạy ứng dụng.
- **Docker Container**: Là một thực thể hoạt động (runtime instance) được tạo ra từ Docker Image. Nó chạy độc lập và cô lập với hệ điều hành máy chủ cũng như các container khác trên cùng một máy.
- **Docker Engine**: Bộ máy cốt lõi giúp khởi tạo, quản lý và chạy các container.

### 2. Các từ khóa chính trong `docker-compose.yml`
Tệp `docker-compose.yml` định nghĩa cách các container (services), mạng lưới (networks), và ổ đĩa (volumes) liên kết với nhau. Dưới đây là các từ khóa phổ biến:

*   **`version`**: Định nghĩa phiên bản cấu hình của Docker Compose sử dụng (ví dụ: `'3.8'`).
*   **`services`**: Khai báo danh sách các dịch vụ/container sẽ được khởi tạo.
*   **`image`**: Chỉ định Docker Image được tải về từ Docker Hub để chạy container.
    *   *Ví dụ*: `image: mariadb:10.6`
*   **`build`**: Dùng để xây dựng một Docker Image từ mã nguồn nội bộ (thông qua Dockerfile) thay vì tải image có sẵn.
    *   *Ví dụ*: `build: ./flask-api`
*   **`container_name`**: Đặt tên thủ công cho container để dễ quản lý thay vì dùng tên ngẫu nhiên do Docker sinh ra.
    *   *Ví dụ*: `container_name: monitor_mariadb`
*   **`ports`**: Ánh xạ cổng giữa máy chủ vật lý (host) và container theo định dạng `cổng_máy_chủ:cổng_container`.
    *   *Ví dụ*: `ports: - "8080:80"` (Truy cập cổng 80 của container thông qua cổng 8080 của máy chủ).
*   **`environment`**: Khai báo các biến môi trường được truyền vào trong container lúc khởi chạy.
    *   *Ví dụ*:
        ```yaml
        environment:
          MARIADB_USER: monitor_user
          MARIADB_PASSWORD: monitor_password
        ```
*   **`volumes`**: Gắn kết thư mục/ổ đĩa giữa máy chủ vật lý và container nhằm lưu trữ dữ liệu bền vững (persistence) hoặc chia sẻ tệp tin cấu hình.
    *   *Ví dụ*: `- ./nginx/html:/usr/share/nginx/html:ro` (Ánh xạ thư mục giao diện ở chế độ chỉ đọc `ro`).
*   **`networks`**: Khai báo mạng ảo để liên kết các container lại với nhau, giúp chúng giao tiếp nội bộ qua tên dịch vụ một cách an toàn.
*   **`depends_on`**: Định nghĩa thứ tự khởi chạy của các container (ví dụ: API chỉ chạy sau khi Database đã sẵn sàng).
    *   *Ví dụ*:
        ```yaml
        depends_on:
          - mariadb
          - influxdb
        ```
*   **`restart`**: Định nghĩa chính sách tự động khởi động lại container khi xảy ra sự cố (ví dụ: `unless-stopped`, `always`).

---

### 3. Ưu điểm khi triển khai ứng dụng bằng Docker
1. **Nhất quán môi trường**: Giải quyết triệt để lỗi kinh điển *"Chạy ngon trên máy tôi nhưng lỗi trên máy chủ"*. Ứng dụng chạy trên container sẽ hoạt động giống hệt nhau ở mọi môi trường (Dev, Staging, Production).
2. **Cô lập tài nguyên**: Các container chạy hoàn toàn độc lập, lỗi phát sinh từ một container không ảnh hưởng đến hệ điều hành máy chủ hay các container khác.
3. **Triển khai nhanh chóng**: Rút ngắn thời gian cài đặt thư viện và cấu hình hệ thống nhờ cơ chế tái sử dụng Image và khởi động Container chỉ trong vài giây.
4. **Tiết kiệm tài nguyên**: Container chia sẻ chung nhân hệ điều hành của máy chủ nên nhẹ hơn rất nhiều so với máy ảo (VM) truyền thống.
5. **Dễ dàng quản trị và mở rộng**: Dễ dàng cập nhật, phân phối mã nguồn thông qua Docker Image và Docker Compose.

---

### 4. Quy trình triển khai ứng dụng Offline (Không có Internet) trên máy chủ vật lý
Khi đã phát triển và kiểm thử ứng dụng thành công trên laptop cá nhân, để cài đặt lên một máy chủ thực tế **không có kết nối internet**, ta thực hiện các bước sau:

#### Bước 1: Đóng gói các Docker Image trên máy Dev (Có Internet)
Trên laptop cá nhân, sau khi chạy thử hệ thống ổn định, xuất các Docker Image thành tệp nén `.tar`:
```bash
# Export các image cần thiết
docker save -o mariadb.tar mariadb:10.6
docker save -o influxdb.tar influxdb:2.7-alpine
docker save -o grafana.tar grafana/grafana:latest
docker save -o nginx.tar nginx:alpine
docker save -o flask-api.tar battap5-flask-api:latest
docker save -o nodered.tar battap5-nodered:latest
```

#### Bước 2: Chuẩn bị mã nguồn và cấu hình
Nén toàn bộ thư mục dự án (bao gồm file `docker-compose.yml`, thư mục cấu hình `nginx`, `grafana`, `nodered/data`, file cấu hình môi trường `.env`) thành một tệp `.zip` hoặc `.tar.gz`.

#### Bước 3: Sao chép dữ liệu sang máy chủ Offline
Sử dụng các thiết bị lưu trữ ngoại vi (USB, ổ cứng di động) hoặc mạng nội bộ (LAN) để chuyển:
- Các tệp `.tar` chứa Docker Image.
- Tệp nén mã nguồn dự án.
- Bộ cài đặt Docker Offline cho hệ điều hành máy chủ (ví dụ: các gói RPM cho CentOS/RedHat hoặc DEB cho Ubuntu).

#### Bước 4: Cài đặt Docker Offline trên máy chủ
Tiến hành giải nén và cài đặt các gói Docker Engine offline đã chuẩn bị trên máy chủ.

#### Bước 5: Nạp (Load) các Docker Image vào Docker trên máy chủ
```bash
docker load -i mariadb.tar
docker load -i influxdb.tar
docker load -i grafana.tar
docker load -i nginx.tar
docker load -i flask-api.tar
docker load -i nodered.tar
```

#### Bước 6: Giải nén mã nguồn và khởi chạy
Giải nén mã nguồn dự án vào thư mục làm việc trên máy chủ, kiểm tra cấu hình tệp `.env`, sau đó khởi chạy bình thường bằng lệnh:
```bash
docker compose up -d
```

---

## PHẦN 2: THỰC HÀNH ÁP DỤNG - HỆ THỐNG GIÁM SÁT & CẢNH BÁO THỜI TIẾT REALTIME

### 1. Kiến trúc hệ thống và Luồng dữ liệu (Dataflow)

Hệ thống được thiết kế dạng Microservices phân rã nhiệm vụ rõ ràng:

```mermaid
graph TD
    API_Weather[Open-Meteo API] -->|Nhiệt độ Hà Nội| NodeRED[Node-RED Service]
    NodeRED -->|Ghi giá trị tức thời| MariaDB[(MariaDB)]
    NodeRED -->|Ghi dữ liệu lịch sử| InfluxDB[(InfluxDB v2)]
    NodeRED -->|Nhiệt độ ngoài ngưỡng => Gửi Alert| Telegram[Bot Telegram]
    
    FlaskAPI[Flask API] -->|Đọc giá trị tức thời| MariaDB
    
    Nginx[Nginx Webserver] -->|Chạy Frontend HTML/JS/CSS| WebUI[Trình duyệt Người dùng]
    WebUI -->|1. Gọi AJAX lấy giá trị tức thời| FlaskAPI
    WebUI -->|2. Gọi IFrame nhúng biểu đồ| Grafana
    Grafana -->|Đọc dữ liệu lịch sử| InfluxDB
```

---

### 2. Mô tả vai trò các Service cấu hình trong `docker-compose.yml`

*   **`monitor_nodered` (Node-RED)**: Trái tim xử lý logic của hệ thống.
    - Cứ mỗi 10 giây (inject node) tự động gọi API Open-Meteo lấy nhiệt độ thời gian thực của Hà Nội.
    - Định dạng lại dữ liệu và đồng thời ghi vào 2 database: **MariaDB** và **InfluxDB**.
    - Kiểm tra ngưỡng nhiệt độ an toàn nhận từ file `.env` (`ALERT_THRESHOLD_LOW` & `ALERT_THRESHOLD_HIGH`). Nếu phát hiện vượt ngưỡng an toàn sẽ gửi tin nhắn cảnh báo tiếng Việt về nhóm Telegram.
*   **`monitor_mariadb` (MariaDB)**: Cơ sở dữ liệu quan hệ dùng để lưu trữ giá trị tức thời mới nhất phục vụ hiển thị nhanh trên Dashboard.
*   **`monitor_influxdb` (InfluxDB v2)**: Cơ sở dữ liệu chuỗi thời gian chuyên dụng, tối ưu hóa cho việc ghi dữ liệu lịch sử liên tục nhằm phục vụ vẽ biểu đồ xu hướng.
*   **`monitor_flask_api` (Flask API)**: Cung cấp API endpoint `/api/latest` và `/api/history` viết bằng Python để truy xuất dữ liệu đo đạc trực tiếp từ MariaDB.
*   **`monitor_grafana` (Grafana)**: Kết nối với InfluxDB để trực quan hóa dữ liệu lịch sử dưới dạng biểu đồ đường sinh động, hỗ trợ tự động làm mới sau mỗi 5 giây.
*   **`monitor_nginx` (Nginx Webserver)**: Đóng vai trò làm máy chủ web tĩnh phục vụ Frontend (HTML, JS, CSS). Nó cũng nhúng biểu đồ Grafana thông qua thẻ `<iframe>` để hiển thị trên Dashboard chính.

---

### 3. Chi tiết Cấu hình & Mã nguồn

#### A. Cấu hình Biến môi trường (`.env`)
Tệp chứa các thông tin kết nối cơ sở dữ liệu, mã thông báo Telegram Bot và Chat ID nhóm cần gửi cảnh báo cùng ngưỡng giám sát:
```env
# MariaDB Configuration
MARIADB_ROOT_PASSWORD=monitor_root_password
MARIADB_DATABASE=monitor_db
MARIADB_USER=monitor_user
MARIADB_PASSWORD=monitor_password

# InfluxDB Configuration
INFLUXDB_ORG=myorg
INFLUXDB_BUCKET=mybucket
INFLUXDB_TOKEN=my-super-secret-token

# Telegram Configuration
TELEGRAM_BOT_TOKEN=8918964808:AAEwJd-g5L67SVqjIiEjmNHQmaa8kx6Bia4
TELEGRAM_CHAT_ID=-1003936862091

# Monitoring thresholds
ALERT_THRESHOLD_LOW=15.0
ALERT_THRESHOLD_HIGH=32.0
```

#### B. API Backend (Flask - `flask-api/app.py`)
Mã nguồn API Flask thực hiện kết nối MariaDB và trả về dữ liệu thời tiết tức thời dạng JSON:
```python
import os
import pymysql
from flask import Flask, jsonify, request
from flask_cors import CORS

app = Flask(__name__)
CORS(app)

DB_HOST = os.environ.get("DB_HOST", "mariadb")
DB_USER = os.environ.get("DB_USER", "monitor_user")
DB_PASSWORD = os.environ.get("DB_PASSWORD", "monitor_password")
DB_NAME = os.environ.get("DB_NAME", "monitor_db")

def get_db_connection():
    return pymysql.connect(
        host=DB_HOST,
        user=DB_USER,
        password=DB_PASSWORD,
        database=DB_NAME,
        cursorclass=pymysql.cursors.DictCursor
    )

@app.route('/api/latest', methods=['GET'])
def get_latest():
    try:
        connection = get_db_connection()
        with connection.cursor() as cursor:
            sql = "SELECT value, DATE_FORMAT(timestamp, '%Y-%m-%d %H:%i:%s') as timestamp FROM realtime_data ORDER BY id DESC LIMIT 1"
            cursor.execute(sql)
            result = cursor.fetchone()
            
        low_limit = os.environ.get("ALERT_THRESHOLD_LOW", "15.0")
        high_limit = os.environ.get("ALERT_THRESHOLD_HIGH", "32.0")
        
        if result:
            return jsonify({
                "status": "success",
                "data": result,
                "thresholds": {
                    "low": float(low_limit),
                    "high": float(high_limit)
                }
            })
        else:
            return jsonify({"status": "error", "message": "No data found"}), 404
    except Exception as e:
        return jsonify({"status": "error", "message": str(e)}), 500
    finally:
        if 'connection' in locals():
            connection.close()

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

#### C. Logic kiểm tra Cảnh báo & Gửi Telegram trong Node-RED (`flows.json`)
Hàm JavaScript kiểm tra ngưỡng nhiệt độ và thiết lập cuộc gọi HTTP POST gửi tin nhắn tiếng Việt về Telegram:
```javascript
const val = msg.payload.current.temperature_2m;
const botToken = env.get("TELEGRAM_BOT_TOKEN");
const chatId = env.get("TELEGRAM_CHAT_ID");
const low = parseFloat(env.get("ALERT_THRESHOLD_LOW") || "15.0");
const high = parseFloat(env.get("ALERT_THRESHOLD_HIGH") || "32.0");

let alertMsg = "";
if (val < low) {
    alertMsg = `⚠️ CẢNH BÁO THẤP: Nhiệt độ đo được là ${val}°C, thấp hơn ngưỡng giới hạn ${low}°C!`;
} else if (val > high) {
    alertMsg = `⚠️ CẢNH BÁO CAO: Nhiệt độ đo được là ${val}°C, cao hơn ngưỡng giới hạn ${high}°C!`;
}

if (alertMsg && botToken && botToken !== "your_bot_token_here") {
    const now = Date.now();
    const lastAlert = context.get('lastAlert') || 0;
    if (now - lastAlert > 60000) { // Giới hạn gửi tin nhắn giãn cách 1 phút tránh spam
        context.set('lastAlert', now);
        
        msg.url = `https://api.telegram.org/bot${botToken}/sendMessage`;
        msg.method = "POST";
        msg.headers = {
            "Content-Type": "application/json"
        };
        msg.payload = {
            chat_id: chatId,
            text: alertMsg
        };
        return msg;
    }
}
return null;
```

---

### 4. Kết Quả Chạy Thử Nghiệm Thực Tế

#### A. Trực quan hóa giao diện Dashboard Việt Hóa
Hệ thống hiển thị trực quan thông số nhiệt độ hiện tại (tải tự động bằng AJAX mỗi 2 giây qua Flask API) cùng biểu đồ lịch sử Grafana (nhúng iframe):

*   **Giá trị nhiệt độ tức thời**: `29.2°C`
*   **Trạng thái hệ thống**: `HỆ THỐNG OK` (nằm trong dải an toàn `15.0°C` - `32.0°C`).

#### B. Kiểm thử gửi tin nhắn cảnh báo Telegram (Bất thường)
Để giả lập trạng thái bất thường gửi tin nhắn cảnh báo đến Telegram:
1. Đổi ngưỡng `ALERT_THRESHOLD_HIGH` trong cấu hình `.env` xuống mức `28.0°C`.
2. Khởi động lại Node-RED: `docker compose up -d nodered`.
3. Node-RED đọc nhiệt độ đo được `29.2°C` lớn hơn ngưỡng cảnh báo `28.0°C`.
4. Bot Telegram gửi ngay tin nhắn cảnh báo định dạng tường minh tới nhóm chat gồm 3 thành viên:
   > **Bài5_bot**:
   > `⚠️ CẢNH BÁO CAO: Nhiệt độ đo được là 29.2°C, cao hơn ngưỡng giới hạn 28°C!`
5. Tất cả 3 thành viên trong nhóm đều lập tức nhận được thông báo cảnh báo rõ ràng kèm theo giá trị thực tế gây lỗi.

---
**Người báo cáo**: [Họ tên học viên / Mã sinh viên]
**Ngày hoàn thành**: 11-06-2026
<img width="1706" height="947" alt="image" src="https://github.com/user-attachments/assets/66afe149-7f43-46af-b6fb-e1824ff88611" />
<img width="1715" height="950" alt="image" src="https://github.com/user-attachments/assets/3b469d08-cd2c-48be-9dab-6a989aa46cda" />
<img width="493" height="462" alt="image" src="https://github.com/user-attachments/assets/b02c38d6-8a8d-4de6-8db4-bc9b841f6f5d" />

<img width="578" height="274" alt="image" src="https://github.com/user-attachments/assets/3163a562-fb78-41cb-8766-6eaf41fc8c78" />
<img width="1198" height="801" alt="image" src="https://github.com/user-attachments/assets/439ef6e4-16f6-436d-b21b-e35ee92be664" />



