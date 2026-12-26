# Triển khai VPN Client-to-Site bằng Windows Server RRAS

## 1. Tổng quan

Lab này tập trung triển khai và cấu hình giải pháp mạng riêng ảo từ xa (Client-to-Site VPN) sử dụng dịch vụ **Routing and Remote Access Service (RRAS)** trên Windows Server.

Mục tiêu là cho phép máy trạm bên ngoài mạng nội bộ (WAN) thiết lập kết nối VPN đến máy chủ VPN, qua đó truy cập các tài nguyên nằm trong mạng LAN nội bộ.

Mô hình được xây dựng trên nền tảng giả lập mạng PNetLab, bao gồm Domain Controller, VPN Server và VPN Client.

### Mục tiêu triển khai

- Cấu hình hai giao diện mạng LAN và WAN trên VPN Server.
- Cài đặt và kích hoạt dịch vụ Routing and Remote Access (RRAS).
- Tạo tài khoản người dùng phục vụ xác thực VPN.
- Cấu hình quyền truy cập từ xa (Dial-in Permission).
- Thiết lập kết nối VPN Client-to-Site sử dụng giao thức PPTP.
- Kiểm tra trạng thái phiên kết nối VPN trên Server.
- Kiểm thử khả năng truy cập tài nguyên chia sẻ SMB trong mạng nội bộ.

## 2. Môi trường triển khai

### 2.1. Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Nền tảng giả lập mạng | PNetLab |
| Hệ điều hành máy chủ | Windows Server |
| Hệ điều hành máy trạm | Windows |
| Dịch vụ VPN | Routing and Remote Access (RRAS) |
| Giao thức VPN | PPTP |
| Giao thức chia sẻ tập tin | SMB |
| Dịch vụ quản lý miền | Active Directory Domain Services |
| Dịch vụ phân giải tên miền | DNS |

### 2.2. Sơ đồ mô hình mạng

Mô hình triển khai gồm ba thiết bị chính:

- **Domain Controller (DC):** Máy chủ quản lý Active Directory, DNS và lưu trữ thư mục chia sẻ nội bộ.
- **VPN Server:** Máy chủ có hai giao diện mạng LAN và WAN, đảm nhiệm chức năng định tuyến và cung cấp dịch vụ VPN thông qua RRAS.
- **VPN Client:** Máy trạm nằm trong phân đoạn mạng bên ngoài, thực hiện kết nối VPN để truy cập tài nguyên nội bộ.

![Sơ đồ mô hình mạng](images/01-network-topology.png)

### 2.3. Quy hoạch địa chỉ IP

| Thiết bị | Giao diện | Địa chỉ IP | Default Gateway | Vai trò |
|---|---|---|---|---|
| Domain Controller | LAN (e0) | 192.168.1.2/24 | 192.168.1.1 | AD DS, DNS, File Sharing |
| VPN Server | LAN (e0) | 192.168.1.1/24 | - | Kết nối mạng nội bộ |
| VPN Server | WAN (e1) | 123.1.1.1/24 | - | Kết nối mạng bên ngoài, RRAS |
| VPN Client | WAN (e0) | 123.1.1.10/24 | 123.1.1.1 | Máy trạm truy cập VPN |

## 3. Quá trình triển khai

### 3.1. Kiểm tra kết nối mạng

Trước khi kích hoạt dịch vụ RRAS, tiến hành kiểm tra khả năng giao tiếp giữa VPN Server với các thiết bị thuộc hai phân đoạn mạng.

Các địa chỉ được kiểm tra:

- Domain Controller: `192.168.1.2`
- VPN Client: `123.1.1.10`

Kết quả kiểm tra ping cho thấy VPN Server có thể giao tiếp với cả hai thiết bị, xác nhận cấu hình kết nối mạng ban đầu hoạt động bình thường.

![Kiểm tra kết nối mạng](images/02-network-connectivity-test.png)

### 3.2. Tạo tài khoản người dùng VPN

Trên VPN Server, sử dụng công cụ Computer Management để tạo tài khoản cục bộ phục vụ quá trình xác thực kết nối VPN.

Thông tin tài khoản:

| Thuộc tính | Giá trị |
|---|---|
| Tên tài khoản | vpn-at20n0130 |
| Loại tài khoản | Local User |
| Máy chủ xác thực | VPN Server |
| Quyền Dial-in | Allow access |

Sau khi tạo tài khoản, truy cập thuộc tính người dùng và thiết lập quyền **Allow access** tại tab Dial-in.

Thao tác này cho phép tài khoản được sử dụng để xác thực khi thiết lập kết nối truy cập từ xa.

![Tạo tài khoản VPN](images/03-vpn-user-account.png)

### 3.3. Cài đặt và kích hoạt dịch vụ RRAS

Tiến hành cài đặt Role Remote Access thông qua Server Manager.

Sau khi cài đặt hoàn tất, mở công cụ Routing and Remote Access để thực hiện cấu hình và kích hoạt dịch vụ trên máy chủ VPN.

RRAS đảm nhiệm chức năng cung cấp dịch vụ truy cập từ xa và định tuyến giữa các giao diện mạng được cấu hình trên VPN Server.

Kết quả sau khi kích hoạt, dịch vụ RRAS hiển thị trạng thái đang hoạt động trên máy chủ `WIN-3310ULIVEUD`.

![RRAS đang hoạt động](images/04-rras-service-running.png)

### 3.4. Cấu hình kết nối VPN trên Client

Trên máy Windows Client, tạo một kết nối VPN mới với các thông tin:

| Thuộc tính | Giá trị |
|---|---|
| Địa chỉ VPN Server | 123.1.1.1 |
| Tài khoản đăng nhập | vpn-at20n0130 |
| Giao thức VPN | PPTP |
| Địa chỉ IP Client | 123.1.1.10 |

Sau khi hoàn tất cấu hình, sử dụng tài khoản VPN đã tạo để xác thực và thiết lập kết nối đến VPN Server.

Giao diện Network Connections hiển thị trạng thái Connected, xác nhận Client đã thiết lập thành công phiên kết nối VPN bằng giao thức PPTP.

![Trạng thái kết nối VPN thành công](images/05-client-vpn-connected.png)

## 4. Kiểm thử và nghiệm thu

### 4.1. Kiểm tra phiên kết nối VPN trên Server

Sau khi Client kết nối thành công, truy cập bảng điều khiển Routing and Remote Access trên VPN Server.

Tại mục Remote Access Clients, hệ thống ghi nhận một phiên kết nối đang hoạt động với thông tin tài khoản:

`WIN-3310ULIVEUD\vpn-at20n0130`

Kết quả này xác nhận VPN Server đã tiếp nhận và ghi nhận phiên truy cập từ xa của Client.

![Phiên VPN đang hoạt động trên Server](images/06-rras-remote-access-clients.png)

### 4.2. Kiểm tra truy cập tài nguyên chia sẻ nội bộ

Sau khi thiết lập kết nối VPN, từ máy Windows Client tiến hành truy cập Domain Controller thông qua giao thức SMB.

Đường dẫn UNC được sử dụng:

`\\192.168.1.2`

Client thực hiện xác thực bằng tài khoản có quyền truy cập trên Domain Controller.

Kết quả cho thấy máy trạm có thể truy cập các tài nguyên chia sẻ được công bố trên DC, bao gồm thư mục `Data` cùng một số thư mục chia sẻ hệ thống như `SYSVOL`, `NETLOGON`, `CertEnroll` và `Users`.

Điều này chứng minh máy Client có thể truy cập tài nguyên chia sẻ trong mạng LAN thông qua kết nối VPN đã thiết lập.

![Truy cập tài nguyên SMB nội bộ](images/07-internal-smb-share-access.png)

## 5. Kết quả đạt được

Sau quá trình triển khai và kiểm thử, hệ thống đạt được các kết quả:

- Cấu hình thành công hai giao diện mạng LAN và WAN trên VPN Server.
- Cài đặt và kích hoạt dịch vụ Routing and Remote Access (RRAS).
- Tạo tài khoản cục bộ phục vụ xác thực kết nối VPN.
- Thiết lập thành công kết nối Client-to-Site VPN sử dụng PPTP.
- Kiểm tra và xác nhận phiên kết nối VPN trên RRAS Server.
- Truy cập thành công tài nguyên chia sẻ SMB trên Domain Controller từ máy Client bên ngoài mạng nội bộ.

## 6. Kiến thức và kỹ năng thực hành

Thông qua bài thực hành, đã triển khai và củng cố các kiến thức:

- Quản trị hệ điều hành Windows Server.
- Cấu hình giao diện mạng và địa chỉ IP.
- Cài đặt và cấu hình Routing and Remote Access Service.
- Triển khai mô hình Client-to-Site VPN.
- Quản lý tài khoản và quyền truy cập từ xa.
- Kiểm tra kết nối và xử lý sự cố mạng.
- Truy cập tài nguyên chia sẻ SMB qua kết nối VPN.
- Phân biệt và làm việc với các phân đoạn mạng LAN/WAN.

## 7. Đánh giá bảo mật và hướng phát triển

Trong bài thực hành này, giao thức PPTP được sử dụng nhằm tìm hiểu quy trình triển khai và hoạt động của dịch vụ VPN Client-to-Site trên Windows Server RRAS.

Tuy nhiên, PPTP là giao thức VPN đã lỗi thời và tồn tại nhiều hạn chế về bảo mật. Vì vậy, không nên sử dụng giao thức này để bảo vệ dữ liệu nhạy cảm trong môi trường doanh nghiệp thực tế.

Các hướng nâng cấp có thể triển khai:

- Thay thế PPTP bằng các giao thức VPN hiện đại hơn như IKEv2 hoặc SSTP.
- Nghiên cứu xác thực người dùng bằng chứng chỉ số.
- Triển khai Network Policy Server (NPS) để quản lý chính sách truy cập từ xa tập trung.
- Xây dựng các quy tắc Firewall nhằm giới hạn quyền truy cập của VPN Client đến từng tài nguyên nội bộ.
- Kiểm thử quyền truy cập giữa VPN Client và các phân đoạn mạng khác nhau.

*Lưu ý: Các nội dung trong phần hướng phát triển là đề xuất nâng cấp, chưa được triển khai trong phạm vi bài thực hành này.*
