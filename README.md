# REDIS SENTINEL 
Hệ thống giàm sát và tự động chuyển đổi dự phòng cho redis.


Trong các hệ thống , Redis thường đựoc dùng để cache, quản lý session hoặc xử lý hàng đợi.
Tuy nhiên, nếu chỉ triển khai Redis đơn lẻ, khi hệ thống gặp sự cố , toàn bộ ứng dụng có thể bị gián đoạn.
Để giải quyết vấn đề này thì Redis Sentinel ra đời giúp Redis luôn duy trì tính sẵn sàng (high availability).



## Redis Sentinel là gì ?
Redis Sentinel là một thành phần trong hệ sinh thái Redis, được thiết kế giám sát các Redis instance, phát hiện lỗi 
và tự chuyển đổi dự phòng khi node master bị sự cố. Ngoài ra, Sentinel còn cung cấp thông tin định tuyến cho client, giúp ứng dụng
luôn kết nối được với Redis master hiện tại mà ko cần can thiệp thủ công.

## Các thành phần trong Redis Sentinel
Redis Sentinel hoạt động trên mô hình master-replica (trước đây gọi là master-slave).
Các thành phần của Redis Sentinel gồm:
- Master
- Replica: là các bản sao(slave) của master, chứa dữ liệu được đồng bộ từ master thống qua cơ chế replication.
Replica có thể phục vụ thao tác read nhằm giảm tải cho master. Khi master gặp sự cố, một trong các replica sẽ được các
sentinel chọn để làm master mới.
- Sentinel nodes: là các tiến trình giám sát độc lập, có nhiệm vụ theo dõi trạng thái của master và replica.
Ngoài ra nó còn có nhiệm vụ điều phối quá trình failover.

## Cơ chế hoạt động
Ví dụ bạn có một redis master và hai bản sao (slave).
Ba người giám sát là các redis sentinel sẽ liên tục theo dõi tình trạng Redis.
Nếu Redis master ngừng hoạt động và Sentinel nhận thấy điều đó, chúng nhanh chóng hội ý với nhau (dựa trên số lượng đủ gọi là quorum)
và bầu chọn một slave mới lên làm master. Toàn bộ việc này là tự động.

## Các tính nắng chính của  Redis sentinel 
- Monitoring
- Thông báo (Notification): Khi phát hiện có vấn đề , sentinel có thề gửi thông báo tới quản trị hệ thống hoặc các chương trình bên ngoài thông qua API.
- Tự động chuyển đổi dự phòng (Automatic Failover)
- cung cấp thông tin cấu hình: Sentinel giúp client biết được Redis master hiện tại là ai,..

## Cách triển khai Redis Sentinel
Chuẩn bị:
- Một Redis master: node chính để ghi và đọc dữ liệu
- Ít nhất một Redis replica (slave)
- Tối thiểu ba tiến trình Sentinel: Để đảm bảo khả năng giám sat, bầu chọn master và thực hiện failover một cách chính xác,
Redis sentinel cần ba tiến trình độc lập. Việc này giúp đạt đồng thuận số động (quorum) khi quyết định chọn master.
Để tránh lỗi điểm đơn(single point of failure) các Sentinel nên được triển khai trên các server khác nhau để đảm bảo tính sẵng sàng (hight availability)

## Một số câu lệnh cần nhớ khi dùng với docker

cd /redis-master
docker-compose -f docker-compose-master.yml up


cd redis-sentinel
docker-compose -f docker-compose-sentinel.yml up



cmd_1
docker exec -it redis-master bash
redis-cli INFO replication   // xem thông tin node này la master hay slave
redis-cli					// truy cập cli

set a 1 					// set key a = 1


cmd_2

docker exec -it redis-slave1 bash
redis-cli INFO replication   // xem thông tin node này la master hay slave
redis-cli					// truy cập cli

get  a 1 					// get key a = 1


tương tự cmd_3

Tiếp theo stop redis_master và check lại thấy slave đã được đầy lên làm master
start lại docker-compose -f docker-compose-master.yml up sau đó kiểm tra lại thì master thành slave