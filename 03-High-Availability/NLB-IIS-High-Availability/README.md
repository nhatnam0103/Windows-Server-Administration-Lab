# Windows Server Network Load Balancing – IIS High Availability

## 1. Tổng quan

### 1.1. Mục tiêu

Triển khai giải pháp Network Load Balancing (NLB) trên Windows Server 2012 R2 nhằm phân phối lưu lượng truy cập dịch vụ Web IIS giữa nhiều máy chủ trong cùng một Cluster.

Lab tập trung vào việc xây dựng hệ thống Web có tính sẵn sàng cao (High Availability), đồng thời kiểm thử khả năng phát hiện sự cố và chuyển hướng lưu lượng khi một máy chủ thành viên mất kết nối mạng.

Các mục tiêu cụ thể:

- Triển khai dịch vụ Internet Information Services (IIS) trên hai máy chủ Windows Server.
- Cấu hình Network Load Balancing Cluster với địa chỉ IP ảo (Virtual IP).
- Đăng ký tên miền nội bộ trỏ đến địa chỉ IP của NLB Cluster.
- Kiểm tra trạng thái hội tụ (Convergence) của các node thành viên.
- Kiểm thử khả năng truy cập dịch vụ Web trong trạng thái hoạt động bình thường.
- Mô phỏng sự cố mất kết nối mạng trên một node và xác minh khả năng chuyển đổi dự phòng.

### 1.2. Công nghệ sử dụng

| Công nghệ | Chức năng |
|---|---|
| Windows Server 2012 R2 | Nền tảng triển khai máy chủ |
| Network Load Balancing | Phân phối lưu lượng và hỗ trợ tính sẵn sàng cao |
| Internet Information Services (IIS) | Cung cấp dịch vụ Web |
| DNS Server | Phân giải tên miền nội bộ |
| HTTP | Giao thức truy cập dịch vụ Web |
| Windows 10 | Máy trạm kiểm thử |

## 2. Mô hình triển khai

### 2.1. Sơ đồ mạng

Hệ thống được xây dựng trong môi trường mạng giả lập, bao gồm một Router, hai Web Server tham gia NLB Cluster và một máy trạm Client.

![Network Topology](./images/01-network-topology.png)

### 2.2. Thông số cấu hình

| Thiết bị | Hostname | IP Address | Vai trò |
|---|---|---|---|
| NLB Cluster | www.nhatnam.local | 192.168.1.100 | Virtual IP |
| Web Node 1 | WIN-3310ULIVEUD | 192.168.1.2 | Domain Controller, DNS, IIS, NLB |
| Web Node 2 | WIN-SRV | 192.168.1.3 | Domain Member, IIS, NLB |
| Client | DESKTOP-Win10 | 192.168.1.30 | Máy trạm kiểm thử |

**Thông số mạng chung:**

- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.1.1`
- DNS Server: `192.168.1.2`
- Domain: `nhatnam.local`
- Web Protocol: HTTP
- Service Port: TCP/80

### 2.3. Nguyên lý hoạt động

NLB Cluster cung cấp một địa chỉ IP ảo đại diện cho nhiều máy chủ thành viên.

Trong mô hình này:

- Web Node 1 sử dụng địa chỉ IP riêng `192.168.1.2`.
- Web Node 2 sử dụng địa chỉ IP riêng `192.168.1.3`.
- NLB Cluster sử dụng địa chỉ VIP `192.168.1.100`.
- Tên miền `www.nhatnam.local` được phân giải về địa chỉ VIP.

Khi Client gửi yêu cầu HTTP đến địa chỉ Cluster IP, NLB phân phối lưu lượng đến các node đang hoạt động theo cấu hình của Cluster.

Khi một node gặp sự cố, các node còn lại thực hiện quá trình hội tụ lại để tiếp tục xử lý lưu lượng truy cập.

## 3. Quá trình triển khai và cấu hình

### 3.1. Triển khai dịch vụ IIS trên các node

Cài đặt và cấu hình Internet Information Services (IIS) trên cả hai máy chủ:

- WIN-3310ULIVEUD – `192.168.1.2`
- WIN-SRV – `192.168.1.3`

Cả hai máy chủ được cấu hình cung cấp dịch vụ Web thông qua giao thức HTTP trên TCP Port 80.

Trang Web kiểm thử được thiết lập với nội dung:

```text
Ho Nhat Nam AT20N0130 Xin Chao
```

![Web Node 1 Configuration](./images/02-web-node-1-ip-config.png)

![Web Node 2 Configuration](./images/03-web-node-2-ip-config.png)

**Mục đích:** Đảm bảo các node thành viên đều có khả năng cung cấp dịch vụ Web trước khi tham gia NLB Cluster.

### 3.2. Triển khai Network Load Balancing Cluster

Sử dụng công cụ Network Load Balancing Manager để khởi tạo Cluster mới.

Các thông số cấu hình:

| Thuộc tính | Giá trị |
|---|---|
| Cluster IP | 192.168.1.100 |
| Web Node 1 | WIN-3310ULIVEUD |
| Node 1 IP | 192.168.1.2 |
| Web Node 2 | WIN-SRV |
| Node 2 IP | 192.168.1.3 |
| Service | IIS |
| Protocol | HTTP |
| Port | TCP/80 |

Thực hiện lần lượt:

1. Khởi tạo NLB Cluster mới.
2. Khai báo địa chỉ IP ảo `192.168.1.100`.
3. Thêm máy chủ WIN-3310ULIVEUD vào Cluster.
4. Thêm máy chủ WIN-SRV vào Cluster.
5. Kiểm tra trạng thái hoạt động của các node trong Network Load Balancing Manager.

**Kết quả:** Cả hai node đều hiển thị trạng thái `Converged`, cho biết các thành viên đã hoàn tất quá trình hội tụ cấu hình và sẵn sàng xử lý lưu lượng theo Cluster.

![NLB Cluster Converged](./images/04-nlb-cluster-converged.png)

### 3.3. Cấu hình DNS cho NLB Cluster

Trên DNS Server thuộc Domain `nhatnam.local`, cấu hình bản ghi phân giải tên miền:

| Thuộc tính | Giá trị |
|---|---|
| Record Type | A |
| Hostname | www |
| Domain | nhatnam.local |
| FQDN | www.nhatnam.local |
| IP Address | 192.168.1.100 |

Tên miền `www.nhatnam.local` được sử dụng làm địa chỉ truy cập Web từ các máy trạm trong mạng nội bộ.

**Mục đích:** Cho phép Client truy cập dịch vụ thông qua một tên miền thống nhất thay vì phải ghi nhớ địa chỉ IP của từng máy chủ.

## 4. Kiểm thử hoạt động và khả năng chịu lỗi

### 4.1. Test Case 1 – Truy cập Web khi Cluster hoạt động bình thường

**Mục tiêu:** Xác minh dịch vụ Web có thể được truy cập thông qua địa chỉ IP ảo của NLB Cluster.

**Thao tác thực hiện:**

Từ máy trạm DESKTOP-Win10 (`192.168.1.30`), mở trình duyệt và truy cập:

```text
http://www.nhatnam.local
```

Tên miền được DNS phân giải về địa chỉ `192.168.1.100`.

**Kết quả thực tế:**

Trình duyệt tải trang Web thành công và hiển thị nội dung:

```text
Ho Nhat Nam AT20N0130 Xin Chao
```

![Normal Web Access](./images/05-normal-web-access.png)

**Đánh giá:** Client có thể truy cập dịch vụ Web thông qua địa chỉ đại diện của Cluster khi các node đang hoạt động bình thường.

### 4.2. Test Case 2 – Mô phỏng sự cố mất kết nối trên một node

**Mục tiêu:** Kiểm tra khả năng duy trì dịch vụ Web khi một máy chủ thành viên gặp sự cố kết nối mạng.

**Thao tác thực hiện:**

Trên máy chủ WIN-SRV (`192.168.1.3`), truy cập Network Connections và thực hiện Disable card mạng Ethernet.

Thao tác này mô phỏng tình huống một node bị mất kết nối mạng.

![Node 2 Network Disabled](./images/06-node-2-network-disabled.png)

### 4.3. Xác minh hoạt động sau sự cố

Sau khi ngắt kết nối mạng trên WIN-SRV, quay lại máy trạm DESKTOP-Win10 và truy cập lại:

```text
http://www.nhatnam.local
```

**Kết quả thực tế:**

Website vẫn có thể truy cập thành công và hiển thị nội dung bình thường.

NLB Cluster phát hiện node WIN-SRV không còn tham gia xử lý lưu lượng và thực hiện quá trình hội tụ lại. Node WIN-3310ULIVEUD (`192.168.1.2`) tiếp tục phục vụ các yêu cầu truy cập Web.

![Web Access After Failover](./images/07-web-access-after-failover.png)

**Đánh giá:**

Kết quả kiểm thử chứng minh dịch vụ Web vẫn duy trì khả năng truy cập khi một node thành viên mất kết nối mạng, nhờ cơ chế phát hiện lỗi và hội tụ lại của NLB.

## 5. Tổng kết kết quả

### 5.1. Bảng đánh giá

| Hạng mục | Kết quả |
|---|---|
| Cài đặt và cấu hình IIS trên hai máy chủ | Hoàn thành |
| Khởi tạo NLB Cluster | Hoàn thành |
| Cấu hình địa chỉ IP ảo (VIP) | Hoàn thành |
| Thêm hai node vào Cluster | Hoàn thành |
| Kiểm tra trạng thái Converged | Thành công |
| Cấu hình DNS cho Cluster | Hoàn thành |
| Kiểm thử truy cập Web bình thường | Thành công |
| Mô phỏng sự cố mất kết nối một node | Thành công |
| Kiểm thử truy cập sau khi một node gặp sự cố | Thành công |

### 5.2. Kiến thức và kỹ năng đạt được

- Triển khai dịch vụ Web IIS trên Windows Server.
- Cấu hình Network Load Balancing Cluster.
- Làm việc với Virtual IP và Dedicated IP trong mô hình NLB.
- Quản lý và kiểm tra trạng thái các node thành viên.
- Cấu hình DNS phục vụ truy cập dịch vụ Web.
- Hiểu cơ chế Convergence và khả năng chịu lỗi của NLB.
- Thực hiện mô phỏng sự cố và kiểm thử tính sẵn sàng của dịch vụ.

### 5.3. Kết luận

Lab đã triển khai thành công hệ thống Network Load Balancing cho dịch vụ Web IIS trên hai máy chủ Windows Server 2012 R2.

Cả hai node đã tham gia Cluster và đạt trạng thái Converged. Trong quá trình kiểm thử, khi một máy chủ bị ngắt kết nối mạng, dịch vụ Web vẫn tiếp tục khả dụng thông qua node còn lại.

Qua đó, Lab minh họa khả năng sử dụng Network Load Balancing để phân phối lưu lượng và nâng cao tính sẵn sàng của dịch vụ Web trong môi trường mạng doanh nghiệp.
