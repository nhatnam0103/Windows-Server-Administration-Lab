# Windows Server Administration Lab

## 1. Giới thiệu dự án

**Windows Server Administration Lab** là dự án thực hành triển khai, cấu hình và quản trị các dịch vụ hạ tầng mạng trên nền tảng Windows Server.

Dự án được xây dựng trong môi trường ảo hóa và giả lập mạng, tập trung mô phỏng một số tình huống thường gặp trong hệ thống mạng doanh nghiệp như quản lý người dùng, bảo vệ dữ liệu, giám sát hoạt động truy cập, đảm bảo tính sẵn sàng của dịch vụ và kết nối mạng từ xa.

Thông qua các bài thực hành, dự án hướng đến việc củng cố kiến thức quản trị Windows Server, dịch vụ mạng, bảo mật hệ thống và khả năng triển khai, kiểm thử các giải pháp hạ tầng CNTT.

### Mục tiêu dự án

- Thực hành cài đặt, cấu hình và quản trị các dịch vụ trên Windows Server.
- Triển khai các giải pháp bảo vệ dữ liệu và kiểm soát quyền truy cập.
- Cấu hình cơ chế giám sát và ghi nhận hoạt động của người dùng trên hệ thống.
- Tìm hiểu và triển khai các giải pháp đảm bảo tính sẵn sàng của dịch vụ.
- Xây dựng mô hình kết nối VPN phục vụ truy cập từ xa và liên kết mạng giữa các chi nhánh.
- Rèn luyện kỹ năng kiểm thử, phân tích kết quả và xử lý sự cố trong môi trường mạng.

## 2. Môi trường và công nghệ sử dụng

### Nền tảng triển khai

| Thành phần | Công nghệ |
|---|---|
| Hệ điều hành máy chủ | Windows Server 2012 / Windows Server 2012 R2 |
| Hệ điều hành máy trạm | Windows 10 |
| Giả lập và mô phỏng mạng | PNetLab |
| Ảo hóa | VMware |
| Quản lý mã nguồn và tài liệu | Git, GitHub |

### Các dịch vụ và công nghệ

| Nhóm công nghệ | Thành phần |
|---|---|
| Quản lý hệ thống và miền | Active Directory Domain Services (AD DS), DNS |
| Quản lý chứng chỉ và bảo vệ dữ liệu | Active Directory Certificate Services (AD CS), Encrypting File System (EFS) |
| Chia sẻ và kiểm soát truy cập | SMB, NTFS Permissions, Share Permissions |
| Giám sát và kiểm toán | Windows Security Auditing, Group Policy, SACL |
| Web và tính sẵn sàng cao | Internet Information Services (IIS), Network Load Balancing (NLB) |
| Truy cập từ xa | Routing and Remote Access (RRAS), Client-to-Site VPN, Site-to-Site VPN |
| Định tuyến mạng | Static Routes, Demand-dial Interface |

## 3. Danh sách các nhóm thực hành

Dự án được tổ chức thành các nhóm chức năng. Mỗi nhóm bao gồm các bài Lab độc lập, đi kèm tài liệu triển khai, kết quả kiểm thử và hình ảnh minh chứng.

### 3.1. Data Security – Bảo vệ dữ liệu

Tập trung vào việc triển khai các giải pháp bảo vệ dữ liệu và quản lý chứng chỉ số trên Windows Server.

| Bài thực hành | Nội dung | Công nghệ |
|---|---|---|
| [EFS File Encryption & AD CS](01-Data-Security/EFS-File-Encryption-ADCS/) | Triển khai mã hóa tập tin bằng EFS, sử dụng chứng chỉ số và kiểm tra quyền truy cập của người dùng đối với dữ liệu được mã hóa. | EFS, AD CS, AD DS, GPO, SMB |

### 3.2. Security Auditing – Giám sát và kiểm toán bảo mật

Tập trung vào việc kiểm soát và ghi nhận hoạt động truy cập tài nguyên chia sẻ trong môi trường Windows Server.

| Bài thực hành | Nội dung | Công nghệ |
|---|---|---|
| [SMB File Share Auditing](02-Security-Auditing/SMB-File-Share-Auditing/) | Cấu hình quyền NTFS, SACL và chính sách kiểm toán để ghi nhận hoạt động truy cập thư mục chia sẻ thông qua SMB. | Windows Security Auditing, GPO, SACL, NTFS, SMB |

### 3.3. High Availability – Đảm bảo tính sẵn sàng cao

Tập trung vào việc triển khai cơ chế phân phối lưu lượng và duy trì khả năng cung cấp dịch vụ khi một nút trong hệ thống gặp sự cố.

| Bài thực hành | Nội dung | Công nghệ |
|---|---|---|
| [NLB for IIS](03-High-Availability/NLB-IIS-High-Availability/) | Triển khai cụm Network Load Balancing gồm hai máy chủ IIS, cấu hình địa chỉ truy cập chung và kiểm thử khả năng duy trì dịch vụ khi một nút gặp sự cố. | Windows Server, NLB, IIS, DNS |

### 3.4. Remote Access & VPN – Truy cập từ xa và mạng riêng ảo

Tập trung vào việc triển khai các mô hình VPN trên Windows Server, cho phép người dùng từ xa hoặc các mạng nội bộ tại nhiều chi nhánh kết nối và truy cập tài nguyên.

| Bài thực hành | Nội dung | Công nghệ |
|---|---|---|
| [Client-to-Site VPN](04-Remote-Access/Client-to-Site-VPN-RRAS-PPTP/) | Triển khai kết nối VPN từ máy trạm bên ngoài vào mạng nội bộ, xác thực người dùng và truy cập tài nguyên chia sẻ trên Domain Controller. | RRAS, PPTP, SMB |
| [Site-to-Site VPN](04-Remote-Access/Site-to-Site-VPN-RRAS/) | Kết nối hai mạng LAN tại Hà Nội và Hồ Chí Minh thông qua Demand-dial Interface và Static Routes, kiểm thử kết nối liên chi nhánh. | RRAS, Demand-dial, Static Routes, SMB |

## 4. Kiến thức và kỹ năng đạt được

Thông qua quá trình triển khai các bài thực hành, dự án tập trung vào những nhóm kỹ năng sau:

### Quản trị Windows Server
- Cài đặt và cấu hình các dịch vụ trên Windows Server.
- Quản lý tài khoản người dùng, nhóm và đơn vị tổ chức (OU) bằng Active Directory.
- Quản lý chính sách hệ thống thông qua Group Policy.
- Cấu hình và quản trị các dịch vụ mạng cơ bản.

### Bảo mật và kiểm soát truy cập
- Triển khai mã hóa dữ liệu bằng EFS.
- Quản lý chứng chỉ số thông qua AD CS.
- Cấu hình quyền truy cập Share Permissions và NTFS Permissions.
- Thiết lập SACL và chính sách Security Auditing.
- Kiểm tra và phân tích các sự kiện truy cập tài nguyên trên Windows Server.

### Quản trị mạng và dịch vụ
- Cấu hình địa chỉ IP và các giao diện mạng.
- Triển khai dịch vụ RRAS và các mô hình VPN.
- Cấu hình định tuyến tĩnh giữa các mạng.
- Triển khai Network Load Balancing cho dịch vụ IIS.
- Kiểm thử khả năng truy cập và duy trì hoạt động của dịch vụ.

### Kiểm thử và xử lý sự cố
- Sử dụng các công cụ hệ thống để kiểm tra trạng thái dịch vụ.
- Kiểm tra kết nối mạng bằng các công cụ như `ping` và `ipconfig`.
- Kiểm tra quyền truy cập tài nguyên chia sẻ.
- Đối chiếu kết quả thực tế với cấu hình đã triển khai.
- Ghi nhận và trình bày kết quả thông qua hình ảnh minh chứng.

## 5. Cấu trúc Repository

```text
Windows-Server-Administration-Lab/
│
├── README.md
│
├── 01-Data-Security/
│   ├── README.md
│   └── EFS-File-Encryption-ADCS/
│       ├── README.md
│       └── images/
│
├── 02-Security-Auditing/
│   ├── README.md
│   └── SMB-File-Share-Auditing/
│       ├── README.md
│       └── images/
│
├── 03-High-Availability/
│   ├── README.md
│   └── NLB-IIS-High-Availability/
│       ├── README.md
│       └── images/
│
└── 04-Remote-Access/
    ├── README.md
    ├── Client-to-Site-VPN-RRAS-PPTP/
    │   ├── README.md
    │   └── images/
    │
    └── Site-to-Site-VPN-RRAS/
        ├── README.md
        └── images/
```

## 6. Hình ảnh và tài liệu minh chứng

Mỗi bài thực hành được tổ chức thành một thư mục riêng, bao gồm:

- **README.md:** Trình bày mục tiêu, môi trường, mô hình triển khai, các bước cấu hình, quá trình kiểm thử và kết quả đạt được.
- **screenshots/:** Lưu trữ hình ảnh minh chứng cho quá trình cấu hình và kết quả thực nghiệm.

Các hình ảnh được sắp xếp theo trình tự thực hiện để giúp người xem dễ dàng theo dõi và đối chiếu với nội dung tài liệu.

## 7. Định hướng phát triển

Dự án có thể tiếp tục được mở rộng thông qua các nội dung:

- Bổ sung các bài thực hành quản trị DHCP, DNS và Group Policy nâng cao.
- Triển khai quản lý bản cập nhật tập trung bằng WSUS.
- Nghiên cứu triển khai Windows Server Backup và các phương án khôi phục dữ liệu.
- Tích hợp hệ thống giám sát tập trung để theo dõi hoạt động của máy chủ và dịch vụ.
- Nâng cấp các mô hình VPN sử dụng giao thức bảo mật hiện đại hơn.
- Bổ sung các kịch bản kiểm thử lỗi và đánh giá khả năng phục hồi của hệ thống.

## 8. Kết luận

Windows Server Administration Lab là dự án thực hành nhằm củng cố kiến thức và kỹ năng triển khai, quản trị hạ tầng hệ thống Windows Server trong môi trường mô phỏng.

Thông qua các bài Lab về bảo vệ dữ liệu, kiểm toán bảo mật, tính sẵn sàng cao và truy cập từ xa, dự án thể hiện quá trình tiếp cận các nhiệm vụ quản trị hệ thống từ cấu hình dịch vụ, kiểm soát truy cập đến kiểm thử khả năng hoạt động của hạ tầng mạng.

Dự án được xây dựng với mục đích học tập, thực hành và phát triển kỹ năng chuyên môn trong lĩnh vực **System Administration, IT Infrastructure và Network Administration**.
