# Advanced Security Auditing – SMB File Share Monitoring

## 1. Tổng quan

### 1.1. Mục tiêu

Triển khai cơ chế kiểm toán bảo mật (Security Auditing) trên Windows Server 2012 nhằm giám sát và ghi nhận hoạt động của người dùng Domain đối với tài nguyên chia sẻ qua mạng SMB.

Lab tập trung vào việc kết hợp Active Directory, NTFS Permissions, System Access Control List (SACL) và Group Policy để theo dõi các hành vi thao tác trên tập tin và thư mục.

Các mục tiêu cụ thể:

- Tổ chức tài khoản người dùng và nhóm bảo mật theo phòng ban trên Active Directory.
- Thiết lập quyền truy cập NTFS cho thư mục chia sẻ theo nguyên tắc Least Privilege.
- Cấu hình SACL để xác định các hành vi cần kiểm toán.
- Triển khai Audit Policy thông qua Group Policy.
- Theo dõi và phân tích nhật ký Security trên Windows Server.
- Xác định danh tính người dùng, địa chỉ IP nguồn, đối tượng và loại quyền được yêu cầu trong các hoạt động truy cập dữ liệu.

### 1.2. Công nghệ sử dụng

| Công nghệ | Chức năng |
|---|---|
| Windows Server 2012 | File Server và Domain Controller |
| Active Directory DS | Quản lý tài khoản và nhóm bảo mật |
| Group Policy | Triển khai chính sách kiểm toán |
| NTFS Permissions | Kiểm soát quyền truy cập dữ liệu |
| SACL (Auditing) | Xác định các hoạt động cần ghi nhận |
| SMB File Sharing | Chia sẻ tài nguyên qua mạng |
| Windows Event Viewer | Thu thập và phân tích Security Logs |
| Windows 10 | Máy trạm thực hiện kiểm thử |

## 2. Mô hình triển khai

### 2.1. Sơ đồ mạng

Hệ thống được triển khai trên môi trường ảo hóa với hai máy ảo kết nối trong cùng mạng nội bộ `192.168.1.0/24`.

![Network Topology](./images/01-network-topology.png)

### 2.2. Thông số cấu hình

| Thành phần | Domain Controller / File Server | Domain Client |
|---|---|---|
| Operating System | Windows Server 2012 | Windows 10 |
| Hostname | WIN-3310ULIVEUD | DESKTOP-Win10 |
| IP Address | 192.168.1.2 | 192.168.1.30 |
| Gateway | 192.168.1.1 | 192.168.1.1 |
| DNS | 192.168.1.2 | 192.168.1.2 |
| Domain | nhatnam.local | nhatnam.local |
| Role | AD DS, DNS, File Server | Domain Workstation |

## 3. Quá trình triển khai và cấu hình

### 3.1. Tổ chức OU, User và Security Group trên Active Directory

Trên Domain Controller, sử dụng Active Directory Users and Computers để tổ chức tài khoản theo cấu trúc phòng ban.

Cấu trúc OU được thiết lập:

```text
nhatnam.local
└── NNAM
    ├── IT
    │   ├── GG_S_IT
    │   └── hungnq
    │
    └── Sale
```

Thông tin đối tượng:

| Đối tượng | Giá trị |
|---|---|
| Domain | nhatnam.local |
| OU | NNAM → IT |
| User | Nguyen Quoc Hung |
| Username | hungnq |
| UPN | hungnq@nhatnam.local |
| Security Group | GG_S_IT |
| Group Scope | Global |
| Group Type | Security |

Tài khoản `hungnq` được thêm vào nhóm bảo mật `GG_S_IT` để quản lý quyền truy cập tài nguyên của phòng IT.

![Active Directory OU and Groups](./images/02-ad-ou-users-groups.png)

### 3.2. Cấu hình NTFS Permissions cho thư mục chia sẻ

Trên Domain Controller, tạo thư mục `C:\Data\IT` bên trong thư mục chia sẻ `C:\Data`.

Đường dẫn truy cập qua mạng:

```text
\\192.168.1.2\Data\IT
```

Tại thẻ Security của thư mục `IT`, cấp quyền cho nhóm `NHATNAM\GG_S_IT`.

Các quyền được thiết lập:

- Modify
- Read & execute
- List folder contents
- Read
- Write

Không cấp quyền Full Control nhằm hạn chế khả năng người dùng tự ý thay đổi quyền truy cập hoặc chiếm quyền sở hữu thư mục.

![NTFS Permissions](./images/03-ntfs-permissions.png)

**Mục đích:** Quản lý quyền truy cập tập trung thông qua Security Group thay vì cấp quyền riêng lẻ cho từng tài khoản người dùng.

### 3.3. Cấu hình SACL – Auditing Entry

Truy cập:

`C:\Data\IT → Properties → Security → Advanced → Auditing`

Tạo Auditing Entry với các thông số:

| Thuộc tính | Giá trị |
|---|---|
| Principal | NHATNAM\GG_S_IT |
| Type | Success |
| Applies to | This folder, subfolders and files |

Các quyền được giám sát:

- Create files / write data
- Create folders / append data
- Write attributes
- Write extended attributes
- Delete subfolders and files
- Delete

![SACL Auditing Entry](./images/04-sacl-auditing-entry.png)

**Mục đích:** Xác định những thao tác trên tập tin và thư mục cần được hệ thống ghi nhận vào Security Log.

### 3.4. Triển khai Audit Policy thông qua Group Policy

Sử dụng Group Policy Management để tạo GPO có tên:

`Bat xoa file`

GPO được liên kết với OU `NNAM`.

Điều hướng trong Group Policy Management Editor:

`Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Audit Policy`

Tại chính sách:

`Audit object access`

Kích hoạt hai tùy chọn:

- Success
- Failure

![Audit Policy Configuration](./images/05-gpo-audit-policy.png)

**Mục đích:** Kích hoạt cơ chế kiểm toán truy cập đối tượng trên hệ thống Windows để các cấu hình Auditing Entry có thể phát huy tác dụng.

Sau khi cấu hình, thực hiện cập nhật Group Policy trên máy chủ lưu trữ dữ liệu và máy trạm khi cần thiết:

```powershell
gpupdate /force
```

**Lưu ý:** Audit Policy phải có hiệu lực trên máy chủ thực sự lưu trữ thư mục được kiểm toán. Trong mô hình này, File Server đồng thời là Domain Controller nên cần kiểm tra phạm vi áp dụng GPO đối với tài khoản máy tính của máy chủ.

## 4. Kịch bản kiểm thử và phân tích Event Logs

### 4.1. Thực hiện thao tác trên máy trạm

Đăng nhập Windows 10 bằng tài khoản Domain:

```text
NHATNAM\hungnq
```

Truy cập thư mục chia sẻ:

```text
\\192.168.1.2\Data\IT
```

Thực hiện các thao tác kiểm thử:

**Test 1 – Tạo dữ liệu mẫu**

- Tạo thư mục `tai lieu 01`.
- Tạo tập tin `tai lieu quan trong.txt` bên trong thư mục vừa tạo.

**Test 2 – Xóa và tạo mới đối tượng**

- Xóa tập tin `tai lieu quan trong.txt`.
- Xóa thư mục `tai lieu 01`.
- Tạo thư mục mới `tai lieu quan trong - AT20N0130`.

![Client File Operations](./images/06-client-file-operations.png)

### 4.2. Kiểm tra Event ID 5145 – Detailed File Share

Trên Windows Server, mở:

`Event Viewer → Windows Logs → Security`

Kiểm tra các bản ghi có Event ID `5145`.

Event ID 5145 thuộc nhóm Detailed File Share, cung cấp thông tin về việc kiểm tra quyền truy cập đối tượng trên tài nguyên chia sẻ mạng.

Các thông tin có thể phân tích:

| Trường thông tin | Ý nghĩa |
|---|---|
| Subject | Tài khoản thực hiện thao tác |
| Logon ID | Định danh phiên đăng nhập |
| Source Address | Địa chỉ IP máy trạm |
| Source Port | Cổng nguồn kết nối |
| Share Name | Tên tài nguyên chia sẻ |
| Relative Target Name | Đường dẫn tương đối của đối tượng |
| Accesses | Các quyền truy cập được yêu cầu |
| Access Mask | Mã biểu diễn các quyền truy cập |

#### Test Case 1 – Ghi nhận thao tác xóa tập tin

Event Viewer ghi nhận bản ghi có các thông tin:

| Thuộc tính | Giá trị |
|---|---|
| Event ID | 5145 |
| Task Category | Detailed File Share |
| Audit Result | Audit Success |
| Account | NHATNAM\hungnq |
| Logon ID | 0x644D84 |
| Source IP | 192.168.1.30 |
| Source Port | 58729 |
| Target Object | IT\tai lieu quan trong.txt |
| Access Mask | 0x10080 |

![Event 5145 File Deletion](./images/07-event-5145-file-deletion.png)

#### Test Case 2 – Ghi nhận thao tác trên thư mục

Tiếp tục kiểm tra bản ghi liên quan đến thao tác tạo thư mục `tai lieu quan trong - AT20N0130`.

Các thông tin được ghi nhận:

| Thuộc tính | Giá trị |
|---|---|
| Event ID | 5145 |
| Task Category | Detailed File Share |
| Account | NHATNAM\hungnq |
| Source IP | 192.168.1.30 |
| Source Port | 58729 |
| Target Object | IT\tai lieu quan trong - AT20N0130 |
| Audit Result | Audit Success |

![Event 5145 Folder Operation](./images/08-event-5145-folder-operation.png)

**Đánh giá:** Hệ thống đã ghi nhận các yêu cầu truy cập tài nguyên SMB, bao gồm danh tính người dùng, địa chỉ IP nguồn, đường dẫn đối tượng và quyền được yêu cầu.

## 5. Kết quả và đánh giá

### 5.1. Tổng hợp kết quả

| Hạng mục | Kết quả |
|---|---|
| Tổ chức OU, User và Security Group | Hoàn thành |
| Cấu hình NTFS Permissions | Hoàn thành |
| Thiết lập SACL Auditing Entry | Hoàn thành |
| Cấu hình Audit Policy qua GPO | Hoàn thành |
| Thực hiện thao tác trên SMB Share | Thành công |
| Kiểm tra Event ID 5145 | Thành công |
| Xác định tài khoản và IP nguồn | Thành công |

### 5.2. Kiến thức và kỹ năng đạt được

- Quản lý người dùng và nhóm bảo mật trong Active Directory.
- Triển khai phân quyền NTFS theo nhóm và nguyên tắc Least Privilege.
- Cấu hình SACL để kiểm toán các hoạt động truy cập tập tin và thư mục.
- Triển khai Audit Policy thông qua Group Policy.
- Phân tích Windows Security Event Logs.
- Xác định danh tính người dùng, nguồn truy cập và quyền được yêu cầu thông qua Event ID 5145.
- Hiểu vai trò của Windows Auditing trong giám sát và điều tra sự cố bảo mật.

### 5.3. Kết luận

Lab đã triển khai cơ chế kiểm toán truy cập tài nguyên chia sẻ SMB trên Windows Server 2012, kết hợp Active Directory, NTFS Permissions, SACL và Group Policy.

Thông qua các thao tác kiểm thử trên máy trạm Windows 10, hệ thống đã ghi nhận các sự kiện truy cập tài nguyên mạng trong Security Log với Event ID 5145.

Kết quả cho thấy Windows Security Auditing cung cấp thông tin hữu ích để quản trị viên giám sát hoạt động truy cập dữ liệu, xác định tài khoản thực hiện và nguồn phát sinh yêu cầu truy cập, hỗ trợ quá trình quản lý và điều tra sự cố trong môi trường Domain.
