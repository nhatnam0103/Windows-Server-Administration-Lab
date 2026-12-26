# 01 - BẢO MẬT DỮ LIỆU (DATA SECURITY)

## 1. Giới thiệu

Thư mục này tập hợp các bài thực hành về bảo mật dữ liệu trên nền tảng Windows Server, tập trung vào việc bảo vệ tính bảo mật của dữ liệu thông qua cơ chế mã hóa tập tin và quản lý chứng chỉ số.

Các bài Lab được triển khai trong môi trường mạng nội bộ sử dụng Windows Server và Windows Client, kết hợp các dịch vụ như Active Directory Domain Services (AD DS), Active Directory Certificate Services (AD CS) và Encrypting File System (EFS).

Thông qua các bài thực hành, dự án hướng đến việc tìm hiểu cách bảo vệ dữ liệu được lưu trữ trên máy chủ, kiểm soát khả năng truy cập tập tin và đánh giá hiệu quả của các cơ chế bảo mật khi có nhiều người dùng cùng làm việc trên hệ thống.

## 2. Danh sách bài thực hành

| STT | Bài thực hành | Nội dung chính |
|---|---|---|
| 01 | [EFS File Encryption & AD CS](./EFS-File-Encryption-ADCS/) | Triển khai mã hóa tập tin bằng EFS, sử dụng chứng chỉ số được cấp bởi AD CS và kiểm thử quyền truy cập dữ liệu giữa các người dùng. |

## 3. Công nghệ và dịch vụ sử dụng

| Công nghệ / Dịch vụ | Vai trò |
|---|---|
| Active Directory Domain Services (AD DS) | Quản lý tài khoản người dùng, nhóm và miền nội bộ. |
| Active Directory Certificate Services (AD CS) | Triển khai dịch vụ cấp phát và quản lý chứng chỉ số. |
| Encrypting File System (EFS) | Mã hóa tập tin trên hệ thống tệp NTFS nhằm bảo vệ dữ liệu. |
| Group Policy (GPO) | Quản lý và áp dụng các chính sách bảo mật trong môi trường miền. |
| SMB File Sharing | Chia sẻ dữ liệu giữa máy chủ và máy trạm trong mạng nội bộ. |
| Windows 10 / Windows Server | Nền tảng triển khai và kiểm thử các cơ chế bảo mật. |

## 4. Kiến thức và kỹ năng đạt được

Thông qua các bài thực hành trong nhóm này, các nội dung kiến thức và kỹ năng được tập trung phát triển gồm:

- Tìm hiểu cơ chế mã hóa tập tin EFS trên hệ điều hành Windows.
- Triển khai và quản lý chứng chỉ số phục vụ mã hóa dữ liệu thông qua AD CS.
- Hiểu mối liên hệ giữa chứng chỉ số, khóa công khai và khóa riêng trong quá trình mã hóa, giải mã tập tin.
- Cấu hình và kiểm tra chính sách bảo mật thông qua Group Policy.
- Thiết lập thư mục chia sẻ và kiểm soát quyền truy cập dữ liệu.
- Kiểm thử khả năng truy cập tập tin giữa người dùng được cấp quyền và người dùng không sở hữu chứng chỉ EFS phù hợp.
- Phân biệt quyền truy cập thư mục chia sẻ (Share Permissions), quyền NTFS và cơ chế mã hóa dữ liệu EFS.

## 5. Cấu trúc thư mục

```text
01-Data-Security/
│
├── README.md
│
└── EFS-File-Encryption-ADCS/
    ├── README.md
    └── images/
        ├── 01-network-topology.png
        ├── 02-server-roles.png
        ├── 03-ad-user-accounts.png
        ├── 04-shared-folder-permissions.png
        ├── 05-efs-group-policy.png
        ├── 06-gpupdate.png
        ├── 07-efs-certificate.png
        ├── 08-encrypted-file.png
        ├── 09-owner-access-success.png
        └── 10-other-user-access-denied.png
```

## 6. Định hướng mở rộng

Một số nội dung có thể được nghiên cứu và triển khai bổ sung nhằm nâng cao khả năng bảo vệ dữ liệu:

- Sao lưu và khôi phục chứng chỉ EFS cùng khóa riêng.
- Triển khai Data Recovery Agent (DRA) để hỗ trợ khôi phục dữ liệu được mã hóa khi cần thiết.
- Kiểm tra và đánh giá ảnh hưởng của quyền NTFS đến khả năng truy cập tập tin.
- Tìm hiểu cơ chế thu hồi chứng chỉ và những ảnh hưởng liên quan đến việc sử dụng chứng chỉ EFS.

---

**Lưu ý:** Các nội dung trong thư mục này được triển khai trong môi trường Lab phục vụ mục đích học tập và nghiên cứu, không đại diện cho một hệ thống bảo mật hoàn chỉnh dành cho môi trường doanh nghiệp thực tế.
