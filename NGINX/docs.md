# Setup NGINX
```bash
sudo apt install nginx -y

```

# Cài SSL cloud server

Cài đặt openssl

```bash
sudo apt install openssl
```

### Bước 1: Đi đến thư mục bảo mật để lưu trữ SSL

```bash
cd /etc/ssl
```

### Bước 2: PRIVATE KEY Tạo chứng chỉ SSL tự ký (Self-Signed Certificate) 
```bash

sudo openssl req -x509 -newkey rsa:4096 -keyout private/key.pem -out certs/cert.pem -days 365

```

 Các tùy chọn:

    rsa:4096: Sử dụng thuật toán RSA với khóa dài 4096 bit.

    -keyout private/key.pem: Đặt vị trí của khóa riêng.

    -out certs/cert.pem: Đặt vị trí của chứng chỉ SSL.

    -days 365: Thời gian hiệu lực của chứng chỉ là 365 ngày.

    Trong quá trình chạy lệnh này, bạn sẽ được yêu cầu nhập một số thông tin như quốc gia, tên tổ chức, tên miền (điền localhost hoặc tên miền của bạn).

### Bước 3: bash hỏi mình ENTER PEM pass phrase

123456Aa@



```bash
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:VN
State or Province Name (full name) [Some-State]:Ho Chi Minh City
Locality Name (eg, city) []:Ho Chi Minh City
Organization Name (eg, company) [Internet Widgits Pty Ltd]:SunnyCommerce
Organizational Unit Name (eg, section) []:
```
![alt text](image-1.png)


## Buoc 4: Tao key-nopass
```bash 

sudo openssl rsa -in /etc/ssl/private/key.pem -out /etc/ssl/private/key-nopass.pem

```
⚠️ Bạn cần nhập passphrase cũ một lần duy nhất để giải mã và tạo bản mới.


# Tạo folder nginx

```bash
sudo mkdir -p /etc/nginx/sites-available
sudo mkdir -p /etc/nginx/sites-enabled
```
# Tạo file nginx

```bash
sudo nano /etc/nginx/sites-available/jenkins

```

# Let's Encrypt 

là một tổ chức cung cấp chứng chỉ SSL miễn phí, được hầu hết các trình duyệt và hệ điều hành tin cậy. Để cài đặt chứng chỉ từ Let's Encrypt, bạn có thể sử dụng một công cụ rất phổ biến tên là Certbot.

### Điều kiện cần:
Có domain hợp lệ trỏ về IP của server (ví dụ jenkins.quindart.shop đã trỏ về IP server).

NGINX đã được cài đặt.

Có quyền root (sudo) trên server.

Cần setup sites-available/yourfile để cấu hình trước SSL

### Setup nginx certbot

```bash
sudo certbot --nginx -d travelsummornersrift.quindart.shop
```
### Undo create nginx certbot

```cmd
# sudo certbot delete

```
![alt text](image-3.png)

fill your domain you want to delete by choose the number of list 

```cmd
Tự động cấu hình HTTPS trong NGINX.

Tạo và cài đặt chứng chỉ từ Let's Encrypt.

Thiết lập redirect từ HTTP → HTTPS.

Bạn sẽ được hỏi muốn redirect toàn bộ HTTP sang HTTPS không → nên chọn Yes.

```

### Thiết lập tự động gia hạn (Let’s Encrypt chứng chỉ có hạn 90 ngày)

```cmd
sudo systemctl status certbot.timer


# Nếu bạn muốn kiểm tra thử việc gia hạn có hoạt động:

sudo certbot renew --dry-run

```
![alt text](image-2.png)

# Cấu hình jenkin nginx PUBLIC KEY

```cmd
server {
    listen 443 ssl;
    server_name jenkins.quindart.shop;

    ssl_certificate /root/myCA/server.crt;
    ssl_certificate_key /root/myCA/server.key;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}

server {
    listen 80;
    server_name jenkins.quindart.shop;

    location / {
        return 301 https://$host$request_uri;
    }
}


```

# Cấu hình jenkin nginx PRIVATE KEY

```cmd

server {
    listen 443 ssl;
    server_name jenkins.quindart.shop;

    ssl_certificate /etc/ssl/certs/cert.pem;

    ssl_certificate_key /etc/ssl/private/key-nopass.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        proxy_pass http://localhost:8080;  
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}

server {
    listen 80;
    server_name jenkins.quindart.shop;

    location / {
        return 301 https://$host$request_uri;
    }
}

```

Để saved **Ctrl + O**  + Enter


# Sau đó tạo symbolic link:

Nó giống như shorcut dễ dàng truy cập

```bash
sudo ln -s /etc/nginx/sites-available/jenkins /etc/nginx/sites-enabled/
```

# PULIC KEY CA

Download

```bash

sudo apt-get install ca-certificates

```
Tạo thư mục chứa các file chứng chỉ và khóa của CA:


```bash

cd ~ 

mkdir -p ~/myCA/newcerts
cd ~/myCA
touch myCAindex


mkdir -p ~/myCA/private
mkdir -p ~/myCA/certs


# Sau khi đã tạo thư mục private, bạn có thể tiếp tục tạo khóa RSA cho CA như sau:

 cd ~/myCA

 openssl req -key private/myCA.key -new -x509 -out certs/myCA.crt

```

```cmd

Enter pass phrase for private/myCA.key:
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:VN
State or Province Name (full name) [Some-State]:Ho Chi Minh City
Locality Name (eg, city) []:Ho Chi Minh City
Organization Name (eg, company) [Internet Widgits Pty Ltd]:SunnyCommerce
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:quindart
Email Address []:lmqiuhdev@gmail.com

pass: 123456Aa@
```


# Tạo chứng chỉ cho server hoặc client

Tạo Private Key và CSR (Certificate Signing Request)

```bash
cd ~/myCA

openssl genpkey -algorithm RSA -out server.key

openssl req -new -key server.key -out server.csr


```
Content

```bash


You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:VN
State or Province Name (full name) [Some-State]:Ho Chi Minh City
Locality Name (eg, city) []:Ho Chi Minh City
Organization Name (eg, company) [Internet Widgits Pty Ltd]:SunnyCommerce
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:quindart
Email Address []:lmqiuhdev@gmail.com

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:123456Aa@
An optional company name []:SunnyCommerce

```

Ký chứng chỉ bằng CA:

```bash
openssl x509 -req -in server.csr \
  -CA certs/myCA.crt -CAkey private/myCA.key \
  -CAcreateserial -out server.crt -days 365 -sha256


```

# Kiểm tra cổng 80 và 443 có đang mở không

```bash

sudo ufw allow 80
sudo ufw allow 443

```


## Một số tip lệnh nginx

Kiểm tra log nginx

```bash
sudo tail -f /var/log/nginx/error.log
```

Reload nginx

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Start nginx

```bash
sudo systemctl start nginx
```

Status nginx

```bash

sudo systemctl status nginx
```



# Cấu hình NGINX với Socket.io

File path: **/etc/nginx/sites-available/zalo-api**

```cmd
server {
    listen 80;

    server_name admin.trustcoupon.com;

    client_max_body_size 0;

    location / {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}


```