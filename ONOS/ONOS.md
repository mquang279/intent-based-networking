# 1. Định nghĩa
**ONOS** là một hệ điều hành mã nguồn mở, được thiết kế đặc biệt cho các nhà mạng muốn triển khai SDN ở quy mô lớn. Nó hướng đến 3 mục tiêu cốt lõi chính đó là:
- High Availability (Tính sẵn sàng cao)
- Scalability (Khả năng mở rộng)
- Flexibility (Linh hoạt)
# 2. Đặc điểm cốt lõi của ONOS
## 2.1 Distributed Architecture (Kiến trúc phân tán)
ONOS chạy theo cluster, nhiều node controller cùng hoạt động song song, chia sẻ trạng thái mạng với nhau thông qua giao thức Atomix. Nếu 1 node chết, các node còn lại vẫn hoạt động bình thường.
## 2.2 Intent Framework
Thay vì lập trình flow rule chi tiết, các ứng dụng ở tầng ứng dụng có thể nói với ONOS bằng các ngôn ngữ tự nhiên. Sau đó ONOS tự động dịch thành các flow rules và đẩy xuống các switch.
# 3. ONOS Architecture
![alt text](image-14.png)
## 3.1 Tầng Application
Là nơi các ứng dụng SDN chạy, tách biệt với phần điều khiển bên dưới. Tương tác với ONOS thông qua Northbound API.
## 3.2 Northbound API
Là các interface giữa Application và ONOS Core, giúp che giấu chi tiết network. Có 2 loại chính là **JAVA API** và **REST API**.
## 3.3 Distributed Core
Gồm các Service và các hệ thống lưu trữ dữ liệu phân tán. Bao gồm một số thuộc tính như:
- **Scalibility**: Core chạy trên cluster nhiều node. Thêm node sẽ tăng hiệu năng sử lý.
- **Availability**: Nếu 1 node chết, node khác tiếp tục thực hiện công việc mà không mất dữ liệu.
- **Performance**: Mọi trạng thái đưa lưu trong distributed in-memory store, giúp truy cập nhanh, không qua database bên ngoài.
- Bên trong core chứa các subsystem như Topology Manager, Device Manager, Flow Rule Manager,...
## 3.4 Southbound API
Sử dụng các giao thức như OpenFlow, NetConf,... để cài flow rule, config, thu thập dữ liệu từ các thiết bị trong mạng.
# 4. Ưu nhược điểm của ONOS
## 4.1 Ưu điểm
- Có sẵn Intent-based Framework, không cần viết flow rule chi tiết mà chỉ cần đưa ra Intent là ONOS tự động tính topology, chọn path và cài flow xuống các thiết bị trong mạng.
- Khả năng mở rộng tốt, scale ngang bằng cách thêm các node.
- Phù hợp để sử dụng cho các nhà mạng, backbone lớn.
- Có REST API, GUI đơn giản, CLI tốt, dễ dùng.
- Thiết kế với kiến trúc phân tán giúp tăng High Availability, không có single point of failure.
- Toàn bộ trạng thái mạng được lưu in-memory giúp truy cập nhanh, không phụ thuộc vào database.
## 4.2 Nhược điểm
- Vì có kiến trúc phân tán nên độ phức tạp sẽ cao hơn.
- Không thích hợp cho datacenter do có độ phức tạp cao.
- Khó debug lỗi trong hệ thống phân tán, trạng thái nằm rải rác ở nhiều node.
- Cộng đồng nhỏ, tài liệu ít.
## 4.3 So sánh với OpenDaylight
- OpenDaylight đa dụng hơn, có thể dùng trong datacenter, doanh nghiệp, NFV.
- ODL hỗ trợ clustering nhưng phức tạp hơn để cấu hình.
- ODL có hiệu năng ổn nhưng không tối ưu để sử dụng bởi các nhà mạng.
- ODL phải lập trình flow rule chi tiết chứ không hỗ trợ sẵn intent-based framework
- ODL ó cộng đồng lớn hơn, nhiều docs. 
# 5. Cluster Implementing Lab
# 6. Itent Framework Lab
# 7. VPLS Implementing Lab

