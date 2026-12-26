# 04 - TRUY CẬP TỪ XA (REMOTE ACCESS)

## 1. Giới thiệu

Thư mục này tập hợp các bài thực hành về triển khai và cấu hình giải pháp truy cập từ xa (Remote Access) trên nền tảng Windows Server, sử dụng dịch vụ Routing and Remote Access Service (RRAS).

Trong môi trường doanh nghiệp, nhân viên có thể cần truy cập tài nguyên nội bộ từ bên ngoài mạng công ty. Bên cạnh đó, các chi nhánh ở nhiều địa điểm khác nhau cũng cần kết nối với nhau để trao đổi dữ liệu và sử dụng các dịch vụ tập trung.

VPN (Virtual Private Network) là một giải pháp cho phép thiết lập kết nối mạng riêng thông qua hạ tầng mạng trung gian. Thông qua các bài thực hành, dự án tập trung tìm hiểu hai mô hình triển khai phổ biến:

- **Client-to-Site VPN:** Cho phép máy khách từ xa thiết lập kết nối VPN đến mạng nội bộ của tổ chức.
- **Site-to-Site VPN:** Kết nối hai mạng nội bộ tại các địa điểm khác nhau thông qua các máy chủ VPN đóng vai trò thiết lập và định tuyến kết nối giữa hai mạng.

Các bài thực hành sử dụng RRAS để triển khai chức năng VPN và định tuyến, đồng thời kiểm thử khả năng truy cập tài nguyên giữa các mạng sau khi kết nối được thiết lập.

## 2. Danh sách bài thực hành

| STT | Bài thực hành | Nội dung chính |
|---|---|---|
| 01 | [Client-to-Site VPN using RRAS](./Client-to-Site-VPN-RRAS-PPTP/) | Triển khai VPN Client-to-Site bằng RRAS, cấu hình tài khoản VPN, thiết lập kết nối từ máy khách và kiểm thử truy cập tài nguyên nội bộ. |
| 02 | [Site-to-Site VPN using RRAS](./Site-to-Site-VPN-RRAS/) | Kết nối hai mạng nội bộ tại hai địa điểm khác nhau bằng RRAS, cấu hình Demand-dial Interface và Static Route để kiểm thử giao tiếp liên mạng. |

## 3. Công nghệ và dịch vụ sử dụng

| Công nghệ / Dịch vụ | Vai trò |
|---|---|
| Routing and Remote Access Service (RRAS) | Cung cấp chức năng VPN và định tuyến giữa các mạng. |
| Virtual Private Network (VPN) | Thiết lập kết nối mạng riêng thông qua hạ tầng mạng trung gian. |
| Client-to-Site VPN | Cho phép máy khách từ xa kết nối đến mạng nội bộ thông qua VPN Server. |
| Site-to-Site VPN | Kết nối các mạng nội bộ tại những địa điểm khác nhau. |
| Demand-dial Interface | Thiết lập kết nối VPN theo yêu cầu giữa hai VPN Server. |
| Static Routing | Xác định đường đi đến các mạng đích thông qua VPN. |
| Active Directory Domain Services (AD DS) | Cung cấp môi trường quản lý tài khoản và tài nguyên miền được sử dụng trong quá trình kiểm thử. |
| SMB File Sharing | Kiểm thử khả năng truy cập tài nguyên chia sẻ qua kết nối VPN. |
| Windows Server / Windows 10 | Nền tảng triển khai VPN Server và máy khách. |

## 4. Phân biệt hai mô hình VPN

| Tiêu chí | Client-to-Site VPN | Site-to-Site VPN |
|---|---|---|
| Mục đích | Kết nối một thiết bị từ xa vào mạng nội bộ. | Kết nối hai mạng nội bộ tại các địa điểm khác nhau. |
| Thiết bị thiết lập kết nối | Máy khách và VPN Server. | Hai VPN Server tại hai địa điểm. |
| Phạm vi kết nối | Một máy khách truy cập tài nguyên mạng nội bộ. | Các thiết bị trong hai mạng có thể giao tiếp thông qua tuyến VPN và chính sách định tuyến phù hợp. |
| Cơ chế cấu hình trong Lab | VPN Client kết nối đến RRAS Server. | Demand-dial Interface kết hợp Static Route. |
| Kết quả kiểm thử | Máy khách kết nối VPN và truy cập thư mục chia sẻ trên mạng nội bộ. | Máy khách tại chi nhánh truy cập được máy chủ và tài nguyên tại mạng ở địa điểm còn lại. |

## 5. Kiến thức và kỹ năng đạt được

Thông qua các bài thực hành trong nhóm này, các nội dung kiến thức và kỹ năng được tập trung phát triển gồm:

- Tìm hiểu nguyên lý hoạt động và vai trò của VPN trong hệ thống mạng doanh nghiệp.
- Phân biệt mô hình VPN Client-to-Site và Site-to-Site.
- Cài đặt và cấu hình dịch vụ Remote Access trên Windows Server.
- Triển khai RRAS với các chức năng VPN và Routing.
- Tạo và quản lý tài khoản phục vụ xác thực kết nối VPN.
- Cấu hình quyền truy cập Dial-in cho tài khoản VPN.
- Thiết lập kết nối VPN từ máy khách đến VPN Server.
- Cấu hình Demand-dial Interface để kết nối hai VPN Server.
- Cấu hình Static Route nhằm định tuyến lưu lượng giữa hai mạng nội bộ.
- Kiểm tra trạng thái kết nối VPN và khả năng giao tiếp giữa các mạng.
- Kiểm thử truy cập tài nguyên chia sẻ SMB qua kết nối VPN.
- Phân tích vai trò của định tuyến hai chiều trong việc đảm bảo giao tiếp giữa các mạng từ xa.

## 6. Kết quả triển khai

### 6.1. Client-to-Site VPN

- Cài đặt và cấu hình thành công dịch vụ RRAS trên Windows Server.
- Tạo tài khoản VPN và cấp quyền truy cập Dial-in.
- Thiết lập kết nối VPN từ máy khách Windows 10 đến VPN Server.
- Kiểm tra trạng thái kết nối trên máy khách và RRAS Server.
- Truy cập thành công tài nguyên chia sẻ trên mạng nội bộ thông qua kết nối VPN.

### 6.2. Site-to-Site VPN

- Triển khai hai VPN Server đại diện cho hai địa điểm Hà Nội và Hồ Chí Minh.
- Cấu hình RRAS trên cả hai máy chủ.
- Tạo Demand-dial Interface để thiết lập kết nối giữa hai địa điểm.
- Cấu hình Static Route cho các mạng LAN ở hai phía.
- Kiểm thử kết nối giữa máy khách tại mạng Hồ Chí Minh và máy chủ tại mạng Hà Nội.
- Ping thành công đến máy chủ đích và truy cập được tài nguyên chia sẻ SMB qua kết nối liên mạng.

## 7. Cấu trúc thư mục

```text
04-Remote-Access/
│
├── README.md
│
├── Client-to-Site-VPN-RRAS-PPTP/
│   ├── README.md
│   └── images/
│       ├── 01-network-topology.png
│       ├── 02-vpn-server-network-config.png
│       ├── 03-network-connectivity-test.png
│       ├── 04-vpn-user-account.png
│       ├── 05-vpn-user-dial-in-permission.png
│       ├── 06-rras-service-running.png
│       ├── 07-client-vpn-configuration.png
│       ├── 08-client-vpn-connected.png
│       ├── 09-rras-remote-access-clients.png
│       └── 10-internal-smb-share-access.png
│
└── Site-to-Site-VPN-RRAS/
    ├── README.md
    └── images/
        ├── 01-network-topology.png
        ├── 02-ip-addressing-configuration.png
        ├── 03-wan-connectivity-test.png
        ├── 04-rras-configuration-hanoi.png
        ├── 05-rras-configuration-hcm.png
        ├── 06-demand-dial-interface-hanoi.png
        ├── 07-demand-dial-interface-hcm.png
        ├── 08-static-routes-configuration.png
        ├── 09-vpn-tunnel-connected.png
        ├── 10-remote-access-session.png
        ├── 11-client-ip-configuration.png
        ├── 12-cross-site-ping-test.png
        └── 13-cross-site-smb-access.png
```

## 8. Định hướng mở rộng

Một số nội dung có thể được nghiên cứu và triển khai bổ sung nhằm nâng cao tính bảo mật và khả năng quản lý hệ thống VPN:

- Nghiên cứu triển khai các giao thức VPN hiện đại hơn như IKEv2 hoặc SSTP.
- Tìm hiểu cơ chế xác thực dựa trên chứng chỉ số thông qua AD CS.
- Tích hợp Network Policy Server (NPS) để quản lý và kiểm soát chính sách truy cập VPN.
- Xây dựng các chính sách giới hạn quyền truy cập tài nguyên theo nhóm người dùng hoặc phạm vi mạng.
- Bổ sung các quy tắc Firewall nhằm kiểm soát lưu lượng truy cập qua VPN.
- Triển khai ghi nhật ký và giám sát hoạt động kết nối VPN.
- Kiểm thử khả năng duy trì kết nối khi đường truyền hoặc một VPN Server gặp sự cố.

---

**Lưu ý về bảo mật:** Bài thực hành Client-to-Site sử dụng PPTP để tìm hiểu cách triển khai VPN bằng RRAS. PPTP là giao thức đã lỗi thời và không được khuyến nghị sử dụng trong môi trường doanh nghiệp thực tế. Các bài Lab được triển khai nhằm mục đích học tập, nghiên cứu và làm quen với cơ chế hoạt động của dịch vụ VPN trên Windows Server.
