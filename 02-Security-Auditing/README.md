# 02 - GIÁM SÁT VÀ KIỂM TOÁN BẢO MẬT (SECURITY AUDITING)

## 1. Giới thiệu

Thư mục này tập hợp các nội dung thực hành về giám sát và kiểm toán bảo mật trên nền tảng Windows Server, tập trung vào việc theo dõi hoạt động truy cập, ghi nhận các thao tác trên tài nguyên chia sẻ và phân tích nhật ký sự kiện bảo mật.

Trong môi trường doanh nghiệp, việc kiểm soát quyền truy cập là chưa đủ. Quản trị viên cần có khả năng theo dõi và xác định người dùng đã truy cập tài nguyên nào, thực hiện thao tác gì và hoạt động đó diễn ra từ thiết bị nào.

Thông qua bài thực hành, dự án hướng đến việc triển khai Windows Security Auditing kết hợp với Group Policy (GPO), System Access Control List (SACL) và Event Viewer để ghi nhận, kiểm tra và phân tích các sự kiện liên quan đến hoạt động truy cập thư mục chia sẻ SMB.

## 2. Danh sách bài thực hành

| STT | Bài thực hành | Nội dung chính |
|---|---|---|
| 01 | [SMB File Share Auditing](./SMB-File-Share-Auditing/) | Triển khai kiểm toán hoạt động truy cập thư mục chia sẻ SMB, cấu hình chính sách Audit, SACL và phân tích nhật ký bảo mật trên Windows Server. |

## 3. Công nghệ và dịch vụ sử dụng

| Công nghệ / Dịch vụ | Vai trò |
|---|---|
| Active Directory Domain Services (AD DS) | Quản lý người dùng, nhóm và đơn vị tổ chức (OU) trong miền. |
| Group Policy (GPO) | Triển khai chính sách kiểm toán bảo mật trên hệ thống. |
| Windows Security Auditing | Ghi nhận các sự kiện liên quan đến hoạt động truy cập và sử dụng tài nguyên. |
| System Access Control List (SACL) | Xác định đối tượng và loại hoạt động cần được kiểm toán. |
| Server Message Block (SMB) | Cung cấp cơ chế chia sẻ tập tin và thư mục trong mạng nội bộ. |
| NTFS Permissions | Kiểm soát quyền truy cập và thao tác trên tài nguyên hệ thống tệp. |
| Event Viewer | Theo dõi và phân tích nhật ký sự kiện bảo mật. |

## 4. Kiến thức và kỹ năng đạt được

Thông qua bài thực hành trong nhóm này, các nội dung kiến thức và kỹ năng được tập trung phát triển gồm:

- Tìm hiểu cơ chế Windows Security Auditing và vai trò của kiểm toán bảo mật trong quản trị hệ thống.
- Tổ chức tài khoản người dùng, nhóm bảo mật và OU trong Active Directory.
- Cấu hình chính sách kiểm toán thông qua Group Policy.
- Thiết lập SACL để xác định các hoạt động truy cập cần ghi nhận.
- Phân biệt Access Control List (ACL), Discretionary Access Control List (DACL) và System Access Control List (SACL).
- Triển khai và quản lý quyền truy cập NTFS đối với thư mục chia sẻ.
- Theo dõi hoạt động truy cập tài nguyên SMB từ máy trạm.
- Sử dụng Event Viewer để kiểm tra và phân tích nhật ký Security.
- Nhận biết các thông tin quan trọng trong sự kiện kiểm toán như tài khoản thực hiện, địa chỉ IP máy khách, đối tượng được truy cập và loại quyền được yêu cầu.

## 5. Một số sự kiện bảo mật quan trọng

Trong quá trình thực hành, cần chú ý phân biệt các sự kiện kiểm toán liên quan đến truy cập tài nguyên chia sẻ và thao tác trên hệ thống tệp.

| Event ID | Ý nghĩa |
|---|---|
| 5145 | Kiểm tra chi tiết yêu cầu truy cập đối tượng thông qua mạng chia sẻ SMB (Detailed File Share). |
| 4663 | Ghi nhận việc sử dụng một quyền truy cập trên đối tượng được kiểm toán, chẳng hạn tập tin hoặc thư mục. |
| 4660 | Ghi nhận sự kiện xóa đối tượng. |

**Lưu ý:** Event ID 5145 ghi nhận yêu cầu kiểm tra quyền truy cập đối tượng thông qua SMB, không tự nó chứng minh rằng tập tin đã bị xóa. Để kiểm toán thao tác trên hệ thống tệp, cần cấu hình thêm chính sách Audit File System và SACL phù hợp, sau đó phân tích các sự kiện như 4663 và 4660.

## 6. Cấu trúc thư mục

```text
02-Security-Auditing/
│
├── README.md
│
└── SMB-File-Share-Auditing/
    ├── README.md
    └── images/
        ├── 01-network-topology.png
        ├── 02-ad-ou-users-groups.png
        ├── 03-ntfs-permissions.png
        ├── 04-sacl-auditing-entry.png
        ├── 05-gpo-audit-policy.png
        ├── 06-client-file-operations.png
        ├── 07-event-5145-file-deletion.png
        └── 08-event-5145-folder-operation.png
```

## 7. Định hướng mở rộng

Một số nội dung có thể được nghiên cứu và triển khai bổ sung nhằm nâng cao khả năng giám sát và kiểm toán bảo mật:

- Bổ sung kiểm toán hệ thống tệp với Audit File System và phân tích các Event ID 4663, 4660.
- Kiểm thử cả hai trạng thái kiểm toán Success và Failure.
- Kết hợp các sự kiện bảo mật thông qua Logon ID để xác định mối liên hệ giữa các hoạt động của người dùng.
- Triển khai Windows Event Forwarding (WEF) để tập trung nhật ký từ nhiều máy chủ.
- Tích hợp nhật ký Windows Security với Wazuh SIEM để tập trung giám sát, phân tích và cảnh báo bảo mật.

---

**Lưu ý:** Các nội dung trong thư mục này được triển khai trong môi trường Lab phục vụ mục đích học tập và nghiên cứu. Những nội dung thuộc phần định hướng mở rộng không được xem là các cấu hình đã triển khai trong bài thực hành hiện tại.
