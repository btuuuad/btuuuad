![Chu Anh Tú — Automotive Software, AUTOSAR, Embedded AI](assets/profile-banner.svg)

# Chu Anh Tú

**Sinh viên Công nghệ ô tô · Electric Power University (Đại học Điện lực)**
**Định hướng: phần mềm ô tô — AUTOSAR · AI nhúng trên chip · cảm biến thông minh**

[![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/chu.anh.tu.496416)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/_chuanhtu/)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/users/693362176009830481)

Mình học Công nghệ ô tô với chương trình thiên về cơ khí, và đang tự bắc cầu sang
phần mềm: lập trình C nhúng, vi điều khiển, mạng CAN/LIN, kiến trúc ECU và AUTOSAR.
Mục tiêu dài hạn là **AI chạy ngay trên chip trong xe** — hệ thống cảm biến đủ thông
minh để bảo vệ con người, đủ tiết kiệm điện để sống trên ắc quy 12 V, và đủ tin cậy
để không báo động giả. Lợi thế của mình là hiểu cái xe thật vận hành ra sao, từ động
cơ, hệ thống điện tới chẩn đoán, rồi viết phần mềm cho chính phần cứng đó.

---

## Dự án nổi bật: ANGEL-EYE VMAX

### [Angel Eye — phát hiện và bảo vệ trẻ em, thú cưng bị bỏ quên trong ô tô](https://github.com/btuuuad/angel-eye)

[![Angel Eye animation](https://raw.githubusercontent.com/btuuuad/angel-eye/main/assets/angel-eye-animation.svg)](https://github.com/btuuuad/angel-eye)

Mỗi năm vẫn có trẻ em và thú cưng tử vong vì bị bỏ quên trong ô tô đỗ nóng. Trường
hợp nguy hiểm nhất cũng là trường hợp khó phát hiện nhất: **đứa trẻ đang ngủ yên,
phủ chăn, không khóc, không cử động**. Camera không nhìn xuyên chăn được, cảm biến
chuyển động bỏ sót cơ thể bất động, và nhắc nhở theo lịch sử mở cửa thì chỉ là suy
đoán. Từ 2023, Euro NCAP đã chấm điểm tính năng phát hiện trẻ trong xe (Child
Presence Detection) và ưu tiên cảm biến trực tiếp đo được sự sống. ANGEL-EYE được
thiết kế đúng cho khoảng trống đó.

### Nguyên lý hoạt động

Hệ thống không tin vào một cảm biến duy nhất. Nó hợp nhất **ba nguồn bằng chứng độc
lập**, mỗi nguồn đo một dấu hiệu sống khác nhau, rồi mới ra quyết định:

| Nguồn bằng chứng | Nguyên lý | Vì sao cần |
|---|---|---|
| **Radar mmWave 60 GHz** | Sóng radar phản xạ từ lồng ngực; chuyển động lên xuống vài milimét khi thở tạo ra dịch pha đo được, xuyên qua chăn áo | Xác nhận sự sống ngay cả khi nạn nhân ngủ im lặng, không cần ánh sáng, không ghi hình nên riêng tư |
| **AI âm thanh tại chỗ (TinyML)** | Micro thu âm, mô hình học máy chạy ngay trên chip phân loại tiếng khóc, tiếng sủa với tiếng ồn môi trường | Nhận diện nhanh khi nạn nhân thức và kêu; âm thanh xử lý tại chỗ, không gửi bản ghi lên đám mây |
| **CO2 và nhiệt độ cabin** | Cơ thể sống thở ra CO2 làm nồng độ trong cabin kín tăng dần; nhiệt độ leo thang cho biết mức nguy hiểm | Xác nhận chéo độc lập, chống báo động giả do túi xách hay thú nhồi bông bị radar nhìn nhầm |

Ba nguồn được hợp nhất thành **điểm tin cậy**. Chỉ khi bằng chứng đủ mạnh và kéo dài,
hệ thống mới leo thang cảnh báo theo từng nấc, không nhảy thẳng tới hành động nguy hiểm:

```mermaid
flowchart LR
    R[Radar mmWave 60GHz<br/>nhịp thở xuyên chăn] --> F[Hợp nhất bằng chứng<br/>điểm tin cậy]
    A[Micro + TinyML<br/>khóc / sủa / ồn] --> F
    C[CO2 + nhiệt độ<br/>xác nhận chéo] --> F
    F --> S[Máy trạng thái<br/>thang leo thang]
    S --> N1[Nấc 1: nhắc chủ xe<br/>thông báo điện thoại]
    S --> N2[Nấc 2: cảnh báo tại xe<br/>còi, đèn, kính, quạt qua CAN]
    S --> N3[Nấc 3: giải cứu chủ động<br/>chỉ khi đủ điều kiện an toàn]
    S --> L[Log chuỗi băm<br/>không thể sửa]
```

Ba nguyên tắc kỹ thuật xuyên suốt dự án:

- **Thà báo giả còn hơn bỏ sót.** Bỏ sót một đứa trẻ là thảm họa; báo giả vài lần là
  phiền. Ngưỡng phát hiện được đặt theo đúng thứ tự ưu tiên đó, và mục tiêu thiết kế
  là báo giả dưới 1 lần/tháng.
- **Sống được trên ắc quy.** Xe đỗ tắt máy là lúc hệ thống phải hoạt động, nên điện
  năng là ràng buộc số một: dòng chờ mục tiêu vài mA tới vài chục mA, radar chạy theo
  chu kỳ duty cycle thay vì quét liên tục.
- **Mọi sự kiện đều có bằng chứng.** Log chuỗi băm (hash-chain) ghi lại toàn bộ quá
  trình phát hiện và leo thang, sửa một dòng là đứt chuỗi, nên không ai xóa được dấu
  vết sau sự cố.

### Trạng thái và lộ trình

Dự án ở giai đoạn prototype, lộ trình bốn mốc đo thật chứ không dừng ở ý tưởng:
**M1** đo nhịp thở qua chăn bằng radar và báo cáo độ trễ, khoảng cách tin cậy;
**M2** hợp nhất ba nguồn, phân biệt vật vô tri; **M3** thang leo thang cảnh báo,
thông báo điện thoại và log chuỗi băm; **M4** đo dòng chờ và tối ưu điện năng.
Kinh phí linh kiện prototype khoảng 1,81 triệu đồng, nền tảng ESP32-S3, firmware
C/C++ với PlatformIO. Toàn bộ đề xuất, kiến trúc, BOM, kế hoạch kiểm thử và phân
tích an toàn, đạo đức nằm trong [repo angel-eye](https://github.com/btuuuad/angel-eye).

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

## Lộ trình học tập

- [x] Nền tảng ô tô: kết cấu, động cơ, trang bị điện, chẩn đoán
- [ ] C/C++ nhúng vững: con trỏ, toán tử bit, struct, OOP
- [ ] Vi điều khiển và CAN/LIN thực hành: phân tích khung, ghi log bus
- [ ] AUTOSAR Classic: BSW, RTE, SWC và quy trình cấu hình
- [ ] Chẩn đoán UDS và nền tảng ISO 26262
- [ ] AI nhúng: xử lý tín hiệu, TinyML, tối ưu mô hình cho chip
- [ ] Hoàn thành prototype Angel Eye M1–M4 với số liệu đo thật
- [ ] IELTS 6.0–6.5

## Thống kê GitHub

![GitHub stats](https://github-readme-stats.vercel.app/api?username=btuuuad&show_icons=true&theme=tokyonight&hide_border=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=btuuuad&layout=compact&theme=tokyonight&hide_border=true)

---

*Automotive Software · AUTOSAR · Embedded AI — Hà Nội, Việt Nam*
