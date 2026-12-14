<p align="right">
  <a href="./README.md" title="Read in English"><img alt="English" src="https://img.shields.io/badge/EN-English-D97757?style=flat-square&amp;labelColor=262624" /></a>
</p>

<h1 align="center">Nguyễn Gia Huy</h1>

<p align="center">
  <strong>Lập trình viên di động</strong> &nbsp;·&nbsp; Flutter &amp; Dart &nbsp;·&nbsp; TP. Hồ Chí Minh, Việt Nam
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/nggiahuy09/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-D97757?style=flat-square&amp;logo=linkedin&amp;logoColor=white" /></a>
  <a href="mailto:nggiahuy09@gmail.com"><img alt="nggiahuy09@gmail.com" src="https://img.shields.io/badge/nggiahuy09%40gmail.com-54534F?style=flat-square&amp;logo=gmail&amp;logoColor=white" /></a>
  <a href="https://github.com/nggiahuy09"><img alt="GitHub @nggiahuy09" src="https://img.shields.io/badge/%40nggiahuy09-262624?style=flat-square&amp;logo=github&amp;logoColor=white" /></a>
</p>

## Kinh nghiệm làm việc

### UTS · Universal Travel Solutions Network

**Lập trình viên di động** &nbsp;·&nbsp; 03/2025 – nay

- Phụ trách các tính năng Flutter của Xperise và XPay từ khâu thiết kế sản phẩm đến phát hành.
- Xây dựng dịch vụ ghi log mạng cho cả hai ứng dụng và tự triển khai **Grafana** để phân tích lỗi API, lỗi nghiệp vụ và sự cố thiết bị.

#### Xperise · Quản lý công tác và chi phí

- Tích hợp thanh toán P2C2P và xác thực OTP. Cơ chế thử lại an toàn và đối soát giao dịch giúp **giảm khoảng 20% số giao dịch thất bại**.
- Phát triển tính năng lập kế hoạch công tác nhiều điểm đến, đặt khách sạn và thuê xe. Hỗ trợ kiểm tra chính sách và phân bổ chi phí theo trung tâm chi phí.
- Xây dựng quy trình phê duyệt yêu cầu đặt dịch vụ, thanh toán công tác phí theo số km và xét duyệt chi phí bằng nhiều loại tiền tệ.
- Ngăn đặt phòng trùng lịch và cảnh báo thay đổi giá phòng trước bước phê duyệt cuối.
- Bổ sung tính năng tìm địa điểm, xem giá cước và đặt xe trước.

#### XPay · Thanh toán tại điểm bán và điều phối xe

- Tích hợp thanh toán bằng cách chạm thẻ NFC, quét mã QR hoặc nhập số thẻ. Hỗ trợ hoàn tiền và xử lý giới hạn tần suất gọi API.
- Xây dựng luồng thanh toán bằng ví doanh nghiệp qua mã QR giữa XPay và Xperise.
- Tự động làm mới token truy cập khi ứng dụng đang mở trên màn hình.
- Cho phép tài xế bật/tắt nhận cuốc, xem quãng đường và thời gian dự kiến, mở Google Maps từ bản đồ điều phối.
- Bổ sung thông báo cuốc xe và ghi lại trạng thái GPS, quyền thông báo để tìm nguyên nhân tài xế bỏ lỡ cuốc.

#### [XPay Payment SDK](https://github.com/nggiahuy09/xpay-payment-sdk) · Tích hợp thanh toán cho đối tác

- Phát triển SDK Flutter hỗ trợ 5 phương thức thanh toán bằng thẻ, xác thực OTP hoặc PIN và ngăn thu tiền trùng khi thử lại.
- Kiểm tra trạng thái cuốc xe để bỏ qua bước thu tiền với cuốc đã thanh toán, đã đóng hoặc đã hủy.
- Tự động gia hạn phiên và xử lý giao dịch thất bại, bao gồm chuyển yêu cầu đến bộ phận hỗ trợ XPay.
- Đóng gói SDK thành **AAR cho Android** và **Swift package cho iOS**.

#### XPAY Card Kit · NFC trên Android

- Xây dựng ứng dụng cá thể hóa thẻ MIFARE Classic 1K bằng Flutter, Kotlin và platform channels.
- Giảm số lần chạm NFC **từ 2 xuống 1** bằng cách quét mã QR trước. Kiểm tra mã chip và xác minh dữ liệu sau khi ghi.
- Viết các bài kiểm thử hồi quy cho trường hợp đổi nhầm thẻ, ghi dữ liệu không đầy đủ hoặc dữ liệu đọc lại không khớp.
- Dùng GitHub Actions để tự động phân tích mã Flutter, chạy kiểm thử và tạo bản APK đã ký cho môi trường staging và production.

### Vi Dieu Technology

**Thực tập sinh lập trình di động** &nbsp;·&nbsp; 06/2024 – 02/2025

- Tích hợp Google Maps và giảm số lần dựng lại widget Flutter trên thiết bị cấu hình thấp.
- Bổ sung sự kiện phân tích hành vi, hỗ trợ kiểm thử và phát hành ứng dụng trên App Store và Google Play.

## Cách tôi dùng AI

- **Claude Design** — Xây dựng và duy trì hệ thống thiết kế, mô tả luồng nghiệp vụ và thiết kế giao diện.
- **Claude Artifacts** — Tạo mẫu tương tác và cải thiện trải nghiệm người dùng trước khi lập trình với Flutter.
- **Claude Code** — Dùng các skill riêng của dự án để rà soát pull request, phát hiện lỗi hồi quy và soạn ghi chú phát hành.
- **Quản lý công việc** — Kết nối Claude Code với máy chủ MCP cục bộ và tiếp tục công việc trên nhiều thiết bị.
- **Tài liệu** — Dùng Claude để cập nhật tài liệu nghiệp vụ và các quyết định thiết kế khi mã nguồn thay đổi.

## Công nghệ

| Lĩnh vực      | Công nghệ                                                             |
| ------------- | --------------------------------------------------------------------- |
| **Di động**   | Flutter, Dart, BLoC, GoRouter, Clean Architecture                     |
| **Dữ liệu**   | GraphQL, REST, Dio, SQLite, Drift, Firebase                           |
| **Nền tảng**  | Kotlin, Swift, SwiftUI, NFC, Flutter platform channels                |
| **Giám sát**  | Grafana tự triển khai, log API, sự kiện nghiệp vụ, chẩn đoán thiết bị |
| **Phát hành** | GitHub Actions, Fastlane, App Store Connect, Google Play Console      |

## Dự án cá nhân

| Dự án                                                        | Tính năng chính                                                           | Công nghệ       |
| ------------------------------------------------------------ | ------------------------------------------------------------------------- | --------------- |
| [**ngh09_ui_kit**][kit]                                      | Thư viện thành phần Material 3 và bộ design token dùng chung · MIT        | Flutter · Dart  |
| [**popomomo**][pomodoro]                                     | Đồng hồ Pomodoro, thống kê thời gian tập trung và biểu đồ nhiệt theo năm  | Flutter · BLoC  |
| [**keyboard_shop**][store] · [Quản trị][admin]               | Cửa hàng bàn phím và ứng dụng quản lý danh mục sản phẩm                   | Dart · Firebase |
| [**IncomeApp**][income] · [**currency_convertor**][currency] | Lưu trữ cục bộ và chuyển đổi tiền tệ với `async/await` · [Ghi chú][swift] | Swift · SwiftUI |

## Học vấn

**Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM** &nbsp;·&nbsp; 2021–2025<br />
Cử nhân Kỹ thuật phần mềm &nbsp;·&nbsp; GPA **3.56 / 4.00**

[kit]: https://github.com/nggiahuy09/ngh09_ui_kit
[pomodoro]: https://github.com/nggiahuy09/popomomo
[store]: https://github.com/nggiahuy09/keyboard_shop
[admin]: https://github.com/nggiahuy09/keyboard_shop_admin
[income]: https://github.com/nggiahuy09/IncomeApp
[currency]: https://github.com/nggiahuy09/currency_convertor
[swift]: https://github.com/nggiahuy09/swift_learning_journey
