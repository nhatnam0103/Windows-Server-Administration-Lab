# 03 - TÍNH SẴN SÀNG CAO (HIGH AVAILABILITY)

## 1. Giới thiệu

Thư mục này tập hợp các bài thực hành về triển khai và quản lý hệ thống có tính sẵn sàng cao (High Availability) trên nền tảng Windows Server.

Trong môi trường doanh nghiệp, các dịch vụ như Web Server cần được duy trì khả năng hoạt động ổn định nhằm hạn chế gián đoạn khi một máy chủ hoặc thành phần hệ thống gặp sự cố. Việc triển khai nhiều máy chủ kết hợp với cơ chế cân bằng tải giúp phân phối yêu cầu truy cập và tăng khả năng duy trì dịch vụ.

Thông qua bài thực hành, dự án tập trung tìm hiểu và triển khai Network Load Balancing (NLB) cho dịch vụ Internet Information Services (IIS), đồng thời kiểm thử khả năng tiếp tục cung cấp dịch vụ khi một nút trong cụm NLB gặp sự cố.

## 2. Danh sách bài thực hành

| STT | Bài thực hành | Nội dung chính |
|---|---|---|
| 01 | [NLB for IIS High Availability](./NLB-IIS-High-Availability/) | Triển khai cụm Network Load Balancing gồm hai máy chủ IIS, cấu hình địa chỉ IP ảo và kiểm thử khả năng duy trì truy cập Web khi một nút gặp sự cố. |

## 3. Công nghệ và dịch vụ sử dụng

| Công nghệ / Dịch vụ | Vai trò |
|---|---|
| Windows Server | Nền tảng triển khai các máy chủ trong cụm NLB. |
| Network Load Balancing (NLB) | Phân phối lưu lượng truy cập đến các nút trong cụm và hỗ trợ duy trì dịch vụ khi một nút không còn khả dụng. |
| Internet Information Services (IIS) | Cung cấp dịch vụ Web trên các máy chủ thành viên. |
| DNS | Phân giải tên miền dịch vụ Web đến địa chỉ IP ảo của cụm NLB. |
| TCP/IP Networking | Cấu hình địa chỉ IP, kết nối mạng và giao tiếp giữa các thành phần hệ thống. |
| Windows 10 | Máy trạm dùng để truy cập và kiểm thử dịch vụ Web. |

## 4. Kiến thức và kỹ năng đạt được

Thông qua bài thực hành trong nhóm này, các nội dung kiến thức và kỹ năng được tập trung phát triển gồm:

- Tìm hiểu khái niệm High Availability và vai trò của tính sẵn sàng cao trong hệ thống mạng doanh nghiệp.
- Phân biệt cơ chế cân bằng tải với cơ chế dự phòng và chuyển đổi khi xảy ra sự cố.
- Triển khai và cấu hình Network Load Balancing trên Windows Server.
- Tạo và quản lý cụm NLB với nhiều máy chủ thành viên.
- Cấu hình địa chỉ IP ảo (Virtual IP - VIP) cho cụm NLB.
- Triển khai dịch vụ IIS trên các nút trong cụm.
- Cấu hình DNS để phân giải tên miền dịch vụ đến địa chỉ IP ảo.
- Kiểm tra trạng thái hoạt động và khả năng hội tụ (Convergence) của các nút trong cụm.
- Thực hiện kiểm thử khả năng truy cập dịch vụ khi một nút gặp sự cố kết nối mạng.
- Đánh giá khả năng duy trì dịch vụ Web trong tình huống một máy chủ thành viên không còn khả dụng.

## 5. Kết quả triển khai

Trong bài thực hành NLB cho IIS, hệ thống được triển khai với hai máy chủ Web tham gia cùng một cụm NLB.

Các kết quả chính đã kiểm thử:

- Tạo thành công cụm NLB với địa chỉ IP ảo `192.168.1.100`.
- Thêm hai máy chủ Web vào cụm và ghi nhận trạng thái `Converged`.
- Cấu hình DNS để tên miền `www.nhatnam.local` phân giải đến địa chỉ IP ảo của cụm.
- Truy cập thành công dịch vụ Web thông qua tên miền từ máy trạm Windows 10.
- Vô hiệu hóa kết nối mạng trên một nút thành viên và kiểm tra lại khả năng truy cập dịch vụ.
- Dịch vụ Web vẫn có thể truy cập thông qua nút còn hoạt động.

Kết quả kiểm thử cho thấy cụm NLB có khả năng duy trì khả năng cung cấp dịch vụ Web khi một nút thành viên gặp sự cố kết nối mạng trong phạm vi kịch bản Lab.

## 6. Cấu trúc thư mục

```text
03-High-Availability/
│
├── README.md
│
└── NLB-IIS-High-Availability/
    ├── README.md
    └── images/
        ├── 01-network-topology.png
        ├── 02-web-node-1-ip-config.png
        ├── 03-web-node-2-ip-config.png
        ├── 04-nlb-cluster-converged.png
        ├── 05-normal-web-access.png
        ├── 06-node-2-network-disabled.png
        └── 07-web-access-after-failover.png
```

## 7. Định hướng mở rộng

Một số nội dung có thể được nghiên cứu và triển khai bổ sung nhằm đánh giá toàn diện hơn khả năng sẵn sàng cao của hệ thống:

- Kiểm thử khả năng phân phối yêu cầu truy cập giữa các nút NLB.
- Sử dụng nội dung trang Web hoặc nhật ký IIS riêng biệt trên từng nút để xác định máy chủ xử lý yêu cầu.
- Kiểm thử thêm các kịch bản lỗi ở cấp dịch vụ, chẳng hạn dừng dịch vụ IIS trên một nút.
- Theo dõi trạng thái các nút và tình trạng hoạt động của cụm NLB.
- Nghiên cứu các giải pháp dự phòng ở những thành phần khác như DNS, Firewall và hạ tầng mạng.
- Tách biệt các vai trò Domain Controller, DNS và Web Server nhằm xây dựng mô hình gần với môi trường doanh nghiệp thực tế hơn.

---

**Lưu ý:** Bài thực hành hiện tại tập trung vào Network Load Balancing cho dịch vụ IIS. Kết quả kiểm thử chứng minh dịch vụ vẫn truy cập được sau khi một nút bị vô hiệu hóa kết nối mạng; chưa đủ cơ sở để kết luận hệ thống không có gián đoạn hoặc đã kiểm chứng đầy đủ khả năng phân phối tải giữa hai nút.
