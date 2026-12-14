# MD05_SS17_Ex01 — Khởi tạo môi trường EFK / ELK Stack với Docker Compose

## 1. Phân tích lỗi & Cách khắc phục
- **Nguyên nhân lỗi `Elasticsearch is unreachable`:** Trong cấu hình ban đầu, `ELASTICSEARCH_HOSTS` trỏ tới `http://elasticsearch:9300`. Cổng `9300` là cổng giao tiếp nội bộ giữa các node Elasticsearch (Transport protocol), không phải HTTP REST API.
- **Khắc phục trong [`docker-compose.yml`](./docker-compose.yml):** Đổi `ELASTICSEARCH_HOSTS=http://elasticsearch:9200` (cổng HTTP REST API), kết hợp `healthcheck` trên Elasticsearch và `depends_on: condition: service_healthy` để Kibana chỉ khởi động khi Elasticsearch đã sẵn sàng.
- *(Ghi chú tương thích môi trường: Dùng bản vá `7.17.24` cùng dòng `7.17` để tránh lỗi `CgroupV2Subsystem` NPE của JDK 17 cũ trên kernel WSL2/cgroup v2).*

## 2. Hướng dẫn chạy & Kiểm thử
```bash
# 1. Khởi chạy Elasticsearch và Kibana
docker compose up -d

# 2. Kiểm tra Elasticsearch HTTP API (cổng 9200)
curl http://localhost:9200/_cluster/health

# 3. Kiểm tra trạng thái Kibana (cổng 5601) & mở giao diện http://localhost:5601
curl http://localhost:5601/api/status

# 4. Dọn dẹp container sau khi kiểm thử
docker compose down -v
```

## 3. Kết quả kiểm chứng thực tế
- **Elasticsearch (`GET http://localhost:9200/_cluster/health`):**
```json
{"cluster_name":"docker-cluster","status":"green","timed_out":false,"number_of_nodes":1,"number_of_data_nodes":1,"active_primary_shards":1,"active_shards":1,"active_shards_percent_as_number":100.0}
```
- **Kibana (`GET http://localhost:5601/api/status` & `GET http://localhost:5601/app/home`):**
  - `status.overall`: `{"state":"green","title":"Green","nickname":"Looking good"}` (`version: 7.17.24`)
  - Giao diện `/app/home` phản hồi `HTTP/1.1 200 OK` (`text/html`), không còn lỗi `server is not ready yet`.
