
# Grafana
> Running on port 3000.


```js
docker run -d \
  --name=grafana \
  -p 3000:3000 \
  -v grafana_data:/var/lib/grafana \
  grafana/grafana:latest

```
- user: admin
- pass: admin

![alt text](image.png)

![alt text](image-1.png)


# cdAdvisor

```js
docker run -d \
  --name=cadvisor \
  -p 8081:8080 \
  --volume=/:/rootfs:ro \
  --volume=/var/run:/var/run:rw \
  --volume=/sys:/sys:ro \
  gcr.io/cadvisor/cadvisor:latest

```

# Prometheus

![alt text](image-2.png)

```js
cat <<EOF > prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'cadvisor'
    static_configs:
      - targets:
          - '36.50.134.216:8081'
EOF
````

## Tạo config

```js
docker run -d \
  --name prometheus \
  -p 9090:9090 \
  -v /root/quang-dev/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus


```
![alt text](image-3.png)


Sau đó vào grafana để setup datasource

 ![alt text](image-4.png)


Setup IP address

![alt text](image-5.png)

Saved and test

![alt text](image-6.png)

Kiểm tra container Prometheus có chạy không

```js
docker ps | grep prometheus
```

Connect thành công
![alt text](image-7.png)

Sau đó vào dashboard chọn Add visualize

![alt text](image-8.png)
![alt text](image-9.png)

grafana & prometheus

![alt text](image-10.png)

Chọn độ đo (metric)

![alt text](image-11.png)

prometheus thu thập metric từ các thằng node khác ( node là 1 máy chủ thôi)

Viết query prometheus bằng PromQL

![alt text](image-12.png)