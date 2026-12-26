# Triển khai VPN Site-to-Site bằng Windows Server RRAS

## 1. Tổng quan

Lab này tập trung triển khai giải pháp mạng riêng ảo kết nối liên chi nhánh (Site-to-Site VPN) sử dụng dịch vụ **Routing and Remote Access (RRAS)** trên Windows Server.

Mô hình mô phỏng hệ thống mạng doanh nghiệp gồm hai chi nhánh:

- **Chi nhánh Hà Nội (HN):** Sử dụng mạng LAN `192.168.1.0/24`, trong đó Domain Controller đảm nhiệm các dịch vụ Active Directory, DNS và chia sẻ dữ liệu nội bộ.
- **Chi nhánh Hồ Chí Minh (HCM):** Sử dụng mạng LAN `172.16.1.0/24`, nơi đặt máy trạm Client cần truy cập tài nguyên tại chi nhánh Hà Nội.

Hai chi nhánh được kết nối thông qua mạng WAN giả lập. Tại mỗi chi nhánh triển khai một Windows Server làm VPN Gateway, sử dụng RRAS để thiết lập kết nối Demand-dial VPN và định tuyến lưu lượng giữa hai mạng LAN.

### Mục tiêu triển khai

- Tìm hiểu nguyên lý hoạt động của mô hình VPN Site-to-Site.
- Cấu hình giao diện mạng LAN và WAN trên hai VPN Server.
- Cài đặt và kích hoạt dịch vụ Routing and Remote Access (RRAS).
- Tạo tài khoản xác thực giữa hai VPN Server.
- Thiết lập Demand-dial Interface để kết nối hai chi nhánh.
- Cấu hình định tuyến tĩnh (Static Routes) cho các mạng LAN ở hai đầu.
- Kiểm tra trạng thái đường hầm VPN.
- Kiểm thử kết nối ICMP và truy cập tài nguyên SMB giữa hai chi nhánh.

## 2. Môi trường triển khai

### 2.1. Công nghệ và thành phần sử dụng

| Thành phần | Công nghệ |
|---|---|
| Nền tảng giả lập mạng | PNetLab |
| Hệ điều hành máy chủ | Windows Server |
| Hệ điều hành máy trạm | Windows |
| Dịch vụ VPN | Routing and Remote Access (RRAS) |
| Mô hình VPN | Site-to-Site VPN |
| Cơ chế kết nối | Demand-dial Interface |
| Định tuyến | Static Routes |
| Chia sẻ tập tin | SMB |
| Dịch vụ quản lý miền | Active Directory Domain Services |

### 2.2. Sơ đồ kiến trúc mạng

Mô hình triển khai gồm hai chi nhánh kết nối với nhau qua mạng WAN giả lập.

**Chi nhánh Hà Nội:**

- VPN Server HN đóng vai trò VPN Gateway.
- Domain Controller có địa chỉ IP `192.168.1.2`.
- Mạng LAN sử dụng dải địa chỉ `192.168.1.0/24`.

**Chi nhánh Hồ Chí Minh:**

- VPN Server HCM đóng vai trò VPN Gateway.
- Máy trạm Client có địa chỉ IP `172.16.1.30`.
- Mạng LAN sử dụng dải địa chỉ `172.16.1.0/24`.

Hai VPN Server thiết lập kết nối Demand-dial thông qua các địa chỉ WAN, cho phép định tuyến lưu lượng giữa hai mạng nội bộ.

![Sơ đồ kiến trúc mạng VPN Site-to-Site](images/01-network-topology.png)

### 2.3. Quy hoạch địa chỉ IP

| Thiết bị | Giao diện | Địa chỉ IP | Default Gateway | Vai trò |
|---|---|---|---|---|
| DC Hà Nội | LAN (e0) | 192.168.1.2/24 | 192.168.1.1 | AD DS, DNS, File Sharing |
| VPN Server HN | LAN (e0) | 192.168.1.1/24 | - | Gateway mạng LAN Hà Nội |
| VPN Server HN | WAN (e1) | 123.1.1.1/24 | - | Kết nối WAN |
| VPN Server HCM | WAN (e0) | 123.1.1.101/24 | - | Kết nối WAN |
| VPN Server HCM | LAN (e1) | 172.16.1.1/24 | - | Gateway mạng LAN Hồ Chí Minh |
| Client HCM | LAN (e0) | 172.16.1.30/24 | 172.16.1.1 | Máy trạm chi nhánh HCM |

## 3. Quá trình triển khai

### 3.1. Chuẩn bị hạ tầng mạng

Tiến hành cấu hình địa chỉ IP tĩnh cho các giao diện mạng trên Domain Controller, hai VPN Server và máy trạm Client theo bảng quy hoạch.

Sau khi hoàn tất cấu hình, kiểm tra khả năng giao tiếp giữa hai địa chỉ WAN:

- VPN Server HN: `123.1.1.1`
- VPN Server HCM: `123.1.1.101`

Việc kiểm tra kết nối WAN giúp xác nhận hai VPN Gateway có thể liên lạc với nhau trước khi thiết lập đường hầm VPN.

### 3.2. Cài đặt và kích hoạt RRAS trên hai VPN Server

Trên cả hai máy chủ VPN Server, tiến hành cài đặt Role Remote Access thông qua Server Manager.

Các dịch vụ thành phần được lựa chọn:

- DirectAccess and VPN (RAS).
- Routing.

Sau khi cài đặt, mở công cụ Routing and Remote Access để cấu hình dịch vụ.

Sử dụng chế độ Custom Configuration và lựa chọn các chức năng phù hợp với mô hình:

- VPN access.
- LAN routing.

Thực hiện kích hoạt RRAS trên cả VPN Server Hà Nội và VPN Server Hồ Chí Minh.

### 3.3. Tạo tài khoản xác thực giữa hai VPN Server

Trên mỗi VPN Server, tạo tài khoản người dùng cục bộ để phục vụ quá trình xác thực kết nối từ xa giữa hai đầu.

Sau khi tạo tài khoản, cấu hình quyền truy cập từ xa tại tab Dial-in bằng cách lựa chọn:

`Allow access`

Tài khoản được sử dụng trong quá trình thiết lập Demand-dial Connection, thay vì sử dụng tài khoản của người dùng máy trạm.

### 3.4. Cấu hình Demand-dial Interface

Demand-dial Interface được sử dụng để thiết lập kết nối VPN giữa hai VPN Gateway.

**Tại VPN Server Hồ Chí Minh:**

Tạo một Demand-dial Interface với thông tin:

| Thuộc tính | Giá trị |
|---|---|
| Tên giao diện | VPN HANOI |
| Địa chỉ máy chủ đối diện | 123.1.1.1 |
| Chi nhánh đích | Hà Nội |
| Mạng LAN đích | 192.168.1.0/24 |

**Tại VPN Server Hà Nội:**

Tạo một Demand-dial Interface với thông tin:

| Thuộc tính | Giá trị |
|---|---|
| Tên giao diện | VPN HCM |
| Địa chỉ máy chủ đối diện | 123.1.1.101 |
| Chi nhánh đích | Hồ Chí Minh |
| Mạng LAN đích | 172.16.1.0/24 |

Các thông tin xác thực được cấu hình tương ứng với tài khoản đã tạo trên máy chủ VPN ở đầu đối diện.

![Demand-dial Interface tại Hà Nội](images/06-demand-dial-interface-hanoi-hcm.png)

### 3.5. Cấu hình định tuyến tĩnh (Static Routes)

Sau khi tạo các Demand-dial Interface, tiến hành cấu hình tuyến đường tĩnh để lưu lượng từ mỗi mạng LAN được chuyển tiếp đến mạng LAN tại chi nhánh đối diện thông qua giao diện VPN tương ứng.

**Tại VPN Server Hồ Chí Minh:**

| Thuộc tính | Giá trị |
|---|---|
| Destination | 192.168.1.0 |
| Network Mask | 255.255.255.0 |
| Interface | VPN HANOI |

Tuyến đường này cho phép mạng LAN Hồ Chí Minh định tuyến lưu lượng đến mạng LAN Hà Nội thông qua Demand-dial Interface VPN HANOI.

**Tại VPN Server Hà Nội:**

| Thuộc tính | Giá trị |
|---|---|
| Destination | 172.16.1.0 |
| Network Mask | 255.255.255.0 |
| Interface | VPN HCM |

Tuyến đường này cho phép mạng LAN Hà Nội định tuyến lưu lượng đến mạng LAN Hồ Chí Minh thông qua Demand-dial Interface VPN HCM.

### 3.6. Kích hoạt kết nối VPN

Sau khi hoàn tất cấu hình Demand-dial Interface và Static Routes, tiến hành kích hoạt kết nối giữa hai VPN Server.

Kiểm tra trạng thái giao diện Demand-dial để xác nhận kết nối đã được thiết lập.

## 4. Kiểm thử và xác minh kết quả

### 4.1. Kiểm tra phiên kết nối trên VPN Server

Sau khi kích hoạt đường hầm VPN Site-to-Site, tiến hành kiểm tra trạng thái kết nối trên bảng điều khiển Routing and Remote Access.

Hệ thống ghi nhận thông tin phiên kết nối gắn với tài khoản xác thực của chi nhánh đối diện, ví dụ:

`WIN-3310ULIVEUD\hanoi-at20n0130`

Kết quả này được sử dụng để đối chiếu thông tin xác thực và trạng thái phiên kết nối trên VPN Server.

![Kiểm tra phiên kết nối VPN](images/10-remote-access-session.png)

### 4.2. Kiểm tra cấu hình IP trên Client HCM

Trên máy trạm thuộc chi nhánh Hồ Chí Minh, sử dụng lệnh `ipconfig` để kiểm tra thông tin cấu hình mạng.

Thông tin cần xác nhận:

| Thuộc tính | Giá trị |
|---|---|
| IPv4 Address | 172.16.1.30 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 172.16.1.1 |

### 4.3. Kiểm tra kết nối ICMP giữa hai chi nhánh

Từ máy Client tại chi nhánh Hồ Chí Minh, thực hiện lệnh:

`ping 192.168.1.2`

Địa chỉ đích là Domain Controller tại chi nhánh Hà Nội.

Kết quả kiểm thử ghi nhận 4/4 gói tin phản hồi thành công, với thời gian phản hồi được hiển thị khoảng 2 ms.

Điều này chứng minh lưu lượng mạng từ Client HCM có thể được định tuyến qua hai VPN Gateway để đến được Domain Controller tại Hà Nội.

![Kiểm tra Ping liên chi nhánh](images/12-cross-site-ping-test.png)

### 4.4. Kiểm tra truy cập tài nguyên SMB liên chi nhánh

Để kiểm tra khả năng sử dụng tài nguyên thực tế, từ máy Client tại Hồ Chí Minh tiến hành truy cập Domain Controller tại Hà Nội thông qua File Explorer.

Đường dẫn UNC được sử dụng:

`\\192.168.1.2`

Sau khi xác thực bằng tài khoản có quyền truy cập, Client hiển thị các thư mục chia sẻ trên Domain Controller, bao gồm:

- CertEnroll
- Data
- NETLOGON
- SYSVOL
- Users

Kết quả xác nhận máy trạm tại chi nhánh Hồ Chí Minh có thể truy cập tài nguyên chia sẻ trên máy chủ tại Hà Nội thông qua kết nối liên chi nhánh.

![Truy cập SMB liên chi nhánh](images/13-cross-site-smb-access.png)

## 5. Kết quả đạt được

Sau quá trình triển khai và kiểm thử, hệ thống đạt được các kết quả:

- Xây dựng thành công mô hình mạng gồm hai chi nhánh Hà Nội và Hồ Chí Minh.
- Cấu hình hai Windows Server làm VPN Gateway với các giao diện LAN và WAN riêng biệt.
- Cài đặt và kích hoạt dịch vụ Routing and Remote Access trên cả hai máy chủ.
- Tạo Demand-dial Interface để thiết lập kết nối giữa hai VPN Gateway.
- Cấu hình Static Routes cho phép định tuyến giữa hai mạng LAN.
- Thiết lập thành công kết nối VPN Site-to-Site.
- Kiểm tra kết nối ICMP từ Client HCM đến Domain Controller tại Hà Nội thành công.
- Truy cập thành công tài nguyên chia sẻ SMB giữa hai chi nhánh.

## 6. Kiến thức và kỹ năng thực hành

Thông qua bài thực hành, đã triển khai và củng cố các kiến thức:

- Quản trị Windows Server và dịch vụ RRAS.
- Thiết kế mô hình kết nối mạng liên chi nhánh.
- Phân biệt mô hình VPN Client-to-Site và Site-to-Site.
- Cấu hình Demand-dial Interface.
- Quản lý tài khoản xác thực kết nối VPN.
- Cấu hình định tuyến tĩnh giữa các mạng LAN.
- Kiểm tra kết nối và xử lý sự cố định tuyến.
- Truy cập tài nguyên SMB qua kết nối VPN liên chi nhánh.

## 7. Đánh giá bảo mật và hướng phát triển

Bài thực hành tập trung vào việc triển khai kết nối VPN Site-to-Site bằng RRAS, thiết lập định tuyến giữa hai chi nhánh và xác minh khả năng truy cập tài nguyên nội bộ.

Tuy nhiên, để triển khai trong môi trường doanh nghiệp thực tế, cần quan tâm thêm đến các yếu tố bảo mật và quản trị:

- Sử dụng giao thức VPN có cơ chế mã hóa và xác thực mạnh, phù hợp với yêu cầu bảo mật hiện đại.
- Nghiên cứu triển khai IKEv2/IPsec thay cho các giao thức VPN cũ.
- Tăng cường xác thực giữa hai VPN Gateway bằng chứng chỉ số khi phù hợp.
- Cấu hình Firewall để chỉ cho phép lưu lượng cần thiết đi qua đường hầm VPN.
- Giới hạn quyền truy cập giữa các mạng LAN theo nguyên tắc đặc quyền tối thiểu.
- Bổ sung giám sát trạng thái đường hầm VPN và ghi nhận sự kiện kết nối.
- Kiểm thử khả năng khôi phục kết nối khi đường hầm VPN bị gián đoạn.

*Lưu ý: Các nội dung trên là định hướng nâng cấp. Không xem chúng là những cấu hình đã được triển khai trong phạm vi bài thực hành hiện tại.*
