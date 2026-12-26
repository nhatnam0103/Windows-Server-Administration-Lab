# EFS File Encryption with Active Directory Certificate Services (AD CS)

## 1. Tổng quan dự án

### 1.1. Mục tiêu

Triển khai và kiểm thử cơ chế mã hóa dữ liệu ở mức hệ thống tập tin bằng **Encrypting File System (EFS)**, kết hợp với hạ tầng chứng thực số **Active Directory Certificate Services (AD CS)** trong môi trường Windows Domain.

Các mục tiêu cụ thể:

- Xây dựng môi trường Domain với Windows Server 2012 đóng vai trò Domain Controller và Windows 10 làm máy trạm.
- Quản lý tài khoản người dùng tập trung thông qua Active Directory Domain Services (AD DS).
- Triển khai File Sharing và thiết lập quyền truy cập thư mục dùng chung.
- Sử dụng Enterprise CA để cấp phát chứng chỉ số phục vụ mã hóa EFS.
- Kiểm tra cơ chế mã hóa, giải mã dữ liệu dựa trên chứng chỉ và khóa bí mật của người dùng.
- Đánh giá khả năng bảo vệ dữ liệu trước những tài khoản khác trong cùng Domain.

### 1.2. Công nghệ sử dụng

| Công nghệ | Chức năng |
|---|---|
| Windows Server 2012 | Nền tảng máy chủ |
| Active Directory DS | Quản lý Domain và tài khoản người dùng |
| Active Directory CS | Cung cấp và quản lý chứng chỉ số |
| DNS Server | Phân giải tên miền nội bộ |
| Group Policy | Quản lý chính sách bảo mật |
| File and Storage Services | Chia sẻ và quản lý tập tin |
| Encrypting File System | Mã hóa dữ liệu ở mức hệ thống tập tin |
| Windows 10 | Máy trạm kiểm thử |

## 2. Mô hình triển khai

### 2.1. Sơ đồ hệ thống

Hệ thống được triển khai trên môi trường ảo hóa, gồm một Domain Controller và một Domain Client kết nối trong cùng mạng nội bộ.

![Network Topology](./images/01-network-topology.png)

### 2.2. Thông số cấu hình

| Thành phần | Domain Controller | Domain Client |
|---|---|---|
| Operating System | Windows Server 2012 | Windows 10 |
| Hostname | WIN-3310ULIVEUD | DESKTOP-Win10 |
| IP Address | 192.168.1.2 | 192.168.1.30 |
| Gateway | 192.168.1.1 | 192.168.1.1 |
| DNS | 192.168.1.2 | 192.168.1.2 |
| Domain | nhatnam.local | nhatnam.local |
| Role | Domain Controller | Domain Workstation |

**Các dịch vụ được triển khai trên Domain Controller:**

- Active Directory Domain Services (AD DS).
- Active Directory Certificate Services (AD CS).
- DNS Server.
- File and Storage Services.
- Internet Information Services (IIS).

## 3. Quá trình triển khai và cấu hình

### 3.1. Quản lý tài khoản người dùng trên Active Directory

Sử dụng công cụ Active Directory Users and Computers để quản lý tài khoản người dùng trong OU `NNAM` thuộc Domain `nhatnam.local`.

Hai tài khoản được tạo để phục vụ kịch bản kiểm thử:

| Tài khoản | Họ và tên | Vai trò |
|---|---|---|
| hungnq | Nguyen Quoc Hung | Chủ sở hữu và người mã hóa tập tin |
| nghialv | Le Van Nghia | Người dùng khác kiểm thử truy cập |

![Active Directory Users](./images/02-ad-user-accounts.png)

### 3.2. Tạo và cấu hình thư mục chia sẻ

Tạo thư mục `C:\Data` trên Domain Controller để lưu trữ các tập tin dùng chung trong mạng nội bộ.

Cấu hình Advanced Sharing với các thông số:

| Thuộc tính | Giá trị |
|---|---|
| Folder | C:\Data |
| Share Name | Data |
| Network Path | \\192.168.1.2\Data |
| Share Permissions | Everyone |
| Allowed Permissions | Change, Read |

![Shared Folder Permissions](./images/03-shared-folder-permissions.png)

**Mục đích:** Tạo môi trường kiểm thử trong đó nhiều tài khoản Domain có thể truy cập thư mục chia sẻ ở mức quyền Share, nhưng quyền đọc nội dung tập tin đã mã hóa vẫn phụ thuộc vào chứng chỉ EFS tương ứng.

*Lưu ý: Share Permissions và NTFS Permissions là hai lớp phân quyền độc lập. Quyền truy cập thực tế qua mạng chịu sự kết hợp của cả hai.*

### 3.3. Kiểm tra Group Policy liên quan đến EFS

Truy cập Group Policy Management Editor theo đường dẫn:

`Computer Configuration → Policies → Windows Settings → Security Settings → Public Key Policies → Encrypting File System`

Kết quả kiểm tra hiển thị:

`No Encrypting File System Policies Defined`

Điều này cho thấy chưa có chính sách EFS được cấu hình tại vị trí GPO đang kiểm tra, bao gồm cấu hình Data Recovery Agent (DRA) thông qua chính sách này.

![EFS Group Policy](./images/04-efs-group-policy.png)

Sau khi kiểm tra cấu hình, thực hiện cập nhật Group Policy trên máy chủ bằng lệnh:

```powershell
gpupdate /force
```

![Group Policy Update](./images/05-gpupdate.png)

### 3.4. Xác minh chứng chỉ EFS được cấp bởi Enterprise CA

Đăng nhập máy trạm Windows 10 bằng tài khoản `hungnq`.

Thực hiện mã hóa tập tin thông qua thuộc tính:

`Properties → Advanced → Encrypt contents to secure data`

Khi kích hoạt EFS, hệ thống sử dụng chứng chỉ phù hợp của người dùng. Trong môi trường Enterprise CA, chứng chỉ có thể được cấp thông qua cơ chế đăng ký chứng chỉ của Active Directory.

Kiểm tra chứng chỉ tại:

`Certificates - Current User → Personal → Certificates`

Thông tin chứng chỉ được ghi nhận:

| Thuộc tính | Giá trị |
|---|---|
| Issued To | Nguyen Quoc Hung |
| Issued By | NHATNAM-CA |
| Purpose | Encrypting File System |
| Private Key | Associated with user certificate |

![EFS Certificate](./images/06-efs-certificate.png)

**Kết quả:** Tài khoản `hungnq` có chứng chỉ EFS được cấp bởi CA nội bộ `NHATNAM-CA`, phục vụ quá trình mã hóa và giải mã dữ liệu.

## 4. Kiểm thử cơ chế bảo vệ dữ liệu

### 4.1. Chuẩn bị dữ liệu kiểm thử

Trong thư mục chia sẻ `\\192.168.1.2\Data`, chuẩn bị hai tập tin:

| Tập tin | Trạng thái |
|---|---|
| tai lieu.txt | Không mã hóa |
| tai lieu quan trong AT20N0130.txt | Đã mã hóa bằng EFS |

Tập tin được mã hóa có biểu tượng ổ khóa màu vàng trong Windows Explorer.

### 4.2. Test Case 1 – Truy cập bằng tài khoản chủ sở hữu

**Tài khoản:** `hungnq`

Thực hiện đăng nhập vào máy trạm Windows 10 bằng tài khoản `hungnq`, sau đó mở tập tin:

`\\192.168.1.2\Data\tai lieu quan trong AT20N0130.txt`

**Kết quả mong đợi:**

Người dùng có thể mở và đọc nội dung tập tin đã mã hóa.

**Kết quả thực tế:**

Tập tin được mở thành công bằng Notepad. Nội dung hiển thị:

```text
encrypted
```

**Đánh giá:**

EFS sử dụng khóa bí mật tương ứng với chứng chỉ của người dùng để giải mã khóa mã hóa tập tin (File Encryption Key - FEK), cho phép chủ sở hữu đọc dữ liệu mà không cần thực hiện thao tác giải mã thủ công.

### 4.3. Test Case 2 – Truy cập bằng tài khoản khác trong Domain

**Tài khoản:** `nghialv`

Đăng xuất tài khoản `hungnq`, sau đó đăng nhập bằng tài khoản `nghialv`.

Truy cập cùng đường dẫn:

`\\192.168.1.2\Data\tai lieu quan trong AT20N0130.txt`

**Kết quả mong đợi:**

Người dùng không có chứng chỉ và khóa bí mật phù hợp không thể giải mã nội dung tập tin.

**Kết quả thực tế:**

Windows hiển thị thông báo:

```text
You do not have permission to open this file.
See the owner of the file or an administrator to obtain permission.
```

![Unauthorized Access Denied](./images/07-other-user-access-denied.png)

**Đánh giá:**

Mặc dù tài khoản `nghialv` có quyền truy cập thư mục chia sẻ ở mức Share Permissions, người dùng vẫn không thể đọc nội dung tập tin được mã hóa bằng EFS do không có khóa bí mật tương ứng.

Điều này chứng minh cơ chế mã hóa EFS cung cấp thêm một lớp bảo vệ dữ liệu bên cạnh cơ chế phân quyền truy cập thông thường.

## 5. Tổng kết kết quả

| Hạng mục | Kết quả |
|---|---|
| Domain Controller và Domain Client | Hoàn thành |
| Quản lý tài khoản bằng AD DS | Hoàn thành |
| Cấu hình Shared Folder | Hoàn thành |
| Kiểm tra chính sách EFS qua GPO | Hoàn thành |
| Chứng chỉ EFS từ Enterprise CA | Hoàn thành |
| Mã hóa tập tin bằng EFS | Thành công |
| Chủ sở hữu truy cập tập tin | Thành công |
| Người dùng khác truy cập tập tin | Bị từ chối |

### Kiến thức và kỹ năng đạt được

- Triển khai và quản trị tài khoản người dùng trong môi trường Active Directory Domain.
- Cấu hình chia sẻ thư mục và phân biệt cơ chế Share Permissions với NTFS Permissions.
- Làm việc với Active Directory Certificate Services và chứng chỉ số.
- Hiểu nguyên lý mã hóa EFS, vai trò của chứng chỉ số, Private Key và File Encryption Key.
- Kiểm tra Group Policy và xác minh chính sách bảo mật trên hệ thống Windows.
- Thực hiện kiểm thử quyền truy cập dữ liệu giữa các tài khoản Domain khác nhau.

### Kết luận

Lab đã triển khai thành công cơ chế mã hóa tập tin EFS kết hợp với Active Directory Certificate Services trong môi trường Windows Domain.

Thông qua hai kịch bản kiểm thử, hệ thống thể hiện sự khác biệt giữa quyền truy cập thư mục chia sẻ và khả năng giải mã dữ liệu. Người sở hữu chứng chỉ EFS phù hợp có thể đọc tập tin, trong khi tài khoản khác không có khóa bí mật tương ứng bị từ chối truy cập nội dung đã mã hóa.

Qua đó, lab minh họa cách sử dụng chứng chỉ số để tăng cường tính bảo mật và tính bí mật của dữ liệu trong môi trường doanh nghiệp.
