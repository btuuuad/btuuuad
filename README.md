![Chu Anh Tú — Automotive Software, AUTOSAR, Embedded AI](assets/profile-banner.svg)

# Chu Anh Tú

**Sinh viên Công nghệ ô tô · Electric Power University (Đại học Điện lực)**
**Định hướng: phần mềm ô tô — AUTOSAR · AI nhúng trên chip · cảm biến thông minh**

[![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/chu.anh.tu.496416)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/_chuanhtu/)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/users/693362176009830481)

---

## 🚨 Dự án nổi bật: ANGEL-EYE VMAX

### [ANGEL-EYE — Con mắt canh sự sống trong cabin xe đỗ](https://github.com/btuuuad/angel-eye)

[![Angel Eye animation](https://raw.githubusercontent.com/btuuuad/angel-eye/main/assets/angel-eye-animation.svg)](https://github.com/btuuuad/angel-eye)

> **Một đứa trẻ ngủ quên dưới chăn. Một người lớn ngất trong xe đóng kín. Không tiếng khóc, không cử động — ai sẽ biết?**
> ANGEL-EYE được thiết kế để biết.

Mỗi năm vẫn có trẻ em và thú cưng tử vong vì bị bỏ quên trong ô tô đỗ nóng.
Bên cạnh đó là người lớn ngủ/ngất trong xe đóng kín — tài xế nghỉ trong cabin,
người say ngủ gục, nạn nhân **sốc nhiệt** hoặc **ngộ độc CO** khi nổ máy chạy
điều hòa rồi ngủ — và người già, người bệnh ở lại trong xe chờ người nhà.
Điểm chung: nạn nhân không tự thoát ra, không tự kêu cứu được. Camera không
nhìn xuyên chăn, cảm biến chuyển động bỏ sót cơ thể bất động, nhắc nhở theo
lịch sử mở cửa chỉ là suy đoán. Từ 2023, Euro NCAP đã chấm điểm tính năng
phát hiện trẻ trong xe (Child Presence Detection) và ưu tiên cảm biến đo trực
tiếp sự sống — nhưng phần lớn xe đang lưu hành tại Việt Nam không có tính năng
này. **ANGEL-EYE là thiết bị gắn thêm lấp đúng khoảng trống đó**: xe cũ, xe
dịch vụ, xe đưa đón học sinh, đội xe.

📄 **[Tài liệu dự án chi tiết — 13 mục, cập nhật 30/12/2026](https://github.com/btuuuad/angel-eye/blob/main/docs/du-an-chi-tiet.md)**
💻 **[Firmware M1 — code thật, chạy giả lập không cần phần cứng](https://github.com/btuuuad/angel-eye/tree/main/firmware)**

### Nguyên lý: không tin một cảm biến duy nhất

Ba nguồn bằng chứng độc lập, mỗi nguồn đo một dấu hiệu sống khác nhau,
hợp nhất thành **điểm tin cậy** rồi mới quyết định:

| Nguồn bằng chứng | Nguyên lý | Vì sao cần |
|---|---|---|
| **Radar mmWave 60 GHz** | Sóng radar phản xạ từ lồng ngực; chuyển động vài milimét khi thở tạo dịch pha đo được, **xuyên qua chăn áo** | Bắt được nạn nhân ngủ im lặng, không cần ánh sáng, không ghi hình nên riêng tư |
| **AI âm thanh tại chỗ (TinyML)** | Micro thu âm, mô hình học máy chạy ngay trên chip phân loại tiếng khóc, tiếng sủa, tiếng kêu cứu | Nhận diện nhanh khi nạn nhân thức và kêu; xử lý tại chỗ, không gửi bản ghi lên đám mây |
| **CO2 + nhiệt độ cabin** | Hơi thở làm CO2 trong cabin kín tăng dần; nhiệt độ leo thang cho biết mức nguy hiểm | Xác nhận chéo độc lập, chống báo giả do túi xách hay thú nhồi bông |

```mermaid
flowchart LR
    R[Radar mmWave 60GHz<br/>nhịp thở xuyên chăn] --> F[Hợp nhất bằng chứng<br/>điểm tin cậy]
    A[Micro + TinyML<br/>khóc / sủa / kêu cứu] --> F
    C[CO2 + nhiệt độ<br/>xác nhận chéo] --> F
    F --> S[Máy trạng thái<br/>thang leo thang]
    S --> N1[Nấc 1: nhắc chủ xe<br/>thông báo điện thoại]
    S --> N2[Nấc 2: cảnh báo tại xe<br/>còi, đèn, kính, quạt]
    S --> N3[Nấc 3: giải cứu chủ động<br/>chỉ khi đủ điều kiện an toàn]
    S --> L[Log chuỗi băm SHA-256<br/>không thể sửa]
```

### Ba nguyên tắc kỹ thuật

- **Thà báo giả còn hơn bỏ sót.** Bỏ sót một đứa trẻ là thảm họa; báo giả vài
  lần là phiền. Ngưỡng phát hiện đặt theo đúng thứ tự ưu tiên đó, mục tiêu
  thiết kế báo giả dưới 1 lần/tháng.
- **Nguồn điện độc lập — không dùng ắc quy xe.** Xe đỗ tắt máy là lúc hệ thống
  phải sống: tấm pin mặt trời nhỏ nạp pin lưu trữ **LiFePO4** riêng, radar
  quét theo chu kỳ rồi ngủ sâu, pin yếu thì báo trước thay vì im lặng chết.
  Không gây hết bình, không can thiệp hệ điện của xe.
- **Mọi sự kiện đều có bằng chứng.** Log chuỗi băm SHA-256 ghi toàn bộ quá
  trình phát hiện và leo thang; sửa một dòng là đứt chuỗi, không ai xóa được
  dấu vết sau sự cố.

### Trạng thái prototype — trung thực, đo thật từng mốc

| Mốc | Nội dung | Trạng thái |
|---|---|---|
| **M1** | Radar đo nhịp thở qua chăn; firmware modular ESP32-S3 + chế độ giả lập | 💻 Code đã có, chờ đo phần cứng thật |
| **M2** | Hợp nhất 3 nguồn, SCD40 + TinyML, phân biệt vật vô tri | ⏳ |
| **M3** | Thang leo thang, thông báo điện thoại, log chuỗi băm lưu trữ | ⏳ |
| **M4** | Đo công suất quét/ngủ, pin mặt trời + LiFePO4 trên xe thật | ⏳ |

Kinh phí linh kiện prototype khoảng 1,81 triệu đồng, nền tảng ESP32-S3,
firmware C++ với PlatformIO. **Mọi con số trong tài liệu là mục tiêu thiết kế,
chưa phải số đo** — mỗi mốc sẽ thay bằng dữ liệu đo thật trong
[repo angel-eye](https://github.com/btuuuad/angel-eye).

---

## Lĩnh vực đang theo đuổi

| Mảng | Nội dung |
|---|---|
| **AUTOSAR** | Kiến trúc Classic Platform: Application Layer (SWC), RTE, Basic Software (MCAL, ECU Abstraction, Services) |
| **AI nhúng trên chip** | TinyML, xử lý tín hiệu cảm biến, suy luận tại biên trên vi điều khiển và SoC ô tô |
| **Mạng trong xe** | CAN bus, LIN, giao thức chẩn đoán UDS |
| **Hệ thống nhúng** | ESP32-S3, PlatformIO, firmware C/C++, quản lý điện năng, máy trạng thái |
| **Cảm biến** | Radar mmWave 60 GHz, hợp nhất cảm biến, CO2/nhiệt độ |
| **An toàn chức năng** | Tư duy ISO 26262, thang leo thang cảnh báo, ghi log không thể sửa |
| **Nền tảng ô tô** | Kết cấu và tính toán ô tô, trang bị điện, cơ điện tử ô tô, chẩn đoán và bảo dưỡng |

## Kỹ năng và công cụ

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=for-the-badge&logo=platformio&logoColor=white)
![AUTOSAR](https://img.shields.io/badge/AUTOSAR-0A2E3F?style=for-the-badge)
![CAN Bus](https://img.shields.io/badge/CAN%20Bus-2563EB?style=for-the-badge)
![TinyML](https://img.shields.io/badge/TinyML-059669?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

## Thống kê GitHub

![GitHub stats](https://github-readme-stats.vercel.app/api?username=btuuuad&show_icons=true&theme=tokyonight&hide_border=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=btuuuad&layout=compact&theme=tokyonight&hide_border=true)

---

*Automotive Software · AUTOSAR · Embedded AI — Hà Nội, Việt Nam*
