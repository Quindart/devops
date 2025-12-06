# Cập nhật hệ thống
sudo apt update
sudo apt upgrade -y

# Cài Java (Jenkins cần Java 11 trở lên)
sudo apt install openjdk-17-jdk -y

# Thêm Jenkins repository key và source

# Tải key GPG mới và lưu đúng cách (bắt buộc)
curl -fsSL https://pkg.jenkins.io/debian/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null

# Tạo lại file nguồn với tham chiếu đến keyring
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null


# cat file

cat /etc/apt/sources.list.d/jenkins.list


# Cài Jenkins
sudo apt update
sudo apt install jenkins -y

# Khởi động và bật Jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins


#  Ubuntu dùng ufw
sudo ufw allow 8080
sudo ufw allow OpenSSH
sudo ufw enable



#  Cách tối ưu khi chạy Jenkins .war trên máy 2GB RAM

## 1. Chạy với giới hạn bộ nhớ Java:
Khi khởi động Jenkins, bạn nên giới hạn bộ nhớ heap:

```cmd
    java -Xmx512m -Xms256m -jar jenkins.war
```
-Xmx512m: Giới hạn RAM tối đa Jenkins dùng là 512MB

-Xms256m: Dành trước 256MB khi khởi chạy

# Password

## Kiem tra password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword


# Setup jenkins

![alt text](image.png)

![alt text](image-1.png)

# Create account

![alt text](image-2.png)
123456Aa@


# Giải thích khái niệm

## Pipeline
> Pipeline trong Jenkins là quy trình tự động hóa gồm nhiều bước liên tiếp để:

- Build (biên dịch)

- Test (kiểm thử)

- Deploy (triển khai)

Nói nôm na, pipeline giống như một “công thức” để Jenkins biết phải làm gì từ khi code được push lên cho đến khi code đó được triển khai.

### Ví dụ:
"Khi có code mới push lên GitHub thì:
1️⃣ Clone code về
2️⃣ Cài đặt dependencies
3️⃣ Chạy test
4️⃣ Build ứng dụng
5️⃣ Deploy lên server"

→ Toàn bộ chuỗi hành động trên được gọi là một pipeline.

## Node

node là một máy (server) mà Jenkins có thể dùng để chạy các bước trong pipeline.


>Bạn là quản lý (Jenkins), có 3 nhân viên (node) tên là Linux1, Windows1, Docker1. Bạn đưa ra quy trình làm việc (pipeline) như: lấy code → test → deploy. Bạn bảo “ai rảnh thì làm” → đó là agent any.Bạn bảo “chỉ có bạn Docker1 được làm” → đó là agent { label 'docker' }.


# Jenkin file

Declarative Pipeline (cấu trúc rõ ràng, phổ biến hơn)

Scripted Pipeline (mạnh mẽ hơn, linh hoạt hơn – như code Groovy thuần)

> Phần này chuyên nghiệp hơn.

```js
pipeline {
    agent any  // Chạy trên bất kỳ node nào

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/user/repo.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the project...'
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'npm test'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying to server...'
                sh './deploy.sh'
            }
        }
    }
}

```


## Options setup pipeline jenkins

![alt text](image-3.png)

### Throttle builds
Giới hạn số lượng build chạy cùng lúc cho project hoặc nhóm project.

Discard old builds
Loại bỏ các build cũ để tiết kiệm dung lượng ổ đĩa.

Khi bật mục này, Jenkins sẽ chỉ giữ lại một số lượng build gần nhất (ví dụ: giữ lại 10 build gần nhất).
Hữu ích nếu bạn build thường xuyên và không cần giữ lịch sử build quá xa.

```js

pipeline {
    options {
        buildDiscarder(logRotator(daysToKeepStr: '7', numToKeepStr: '5'))
        disableConcurrentBuilds()
    }
    agent any
    stages {
        stage('Hello') {
            steps {
                echo 'Xin chào Jenkins!'
            }
        }
    }
}

```

Do not allow concurrent builds
Không cho phép chạy nhiều build cùng lúc.

Nếu đang có một build đang chạy, Jenkins sẽ đợi build đó xong mới chạy cái mới.

Dùng khi project không được phép build nhiều phiên bản cùng lúc (ví dụ: deploy sẽ bị xung đột nếu có 2 bản build chạy song song).


GitHub project
Dùng để liên kết Jenkins job với một GitHub repo cụ thể.

Nếu tick mục này, bạn có thể nhập URL GitHub, Jenkins sẽ hiện liên kết đến repo trên trang job.

Không ảnh hưởng pipeline, chỉ là thông tin metadata cho dễ theo dõi.

# Webhooks 

- Vào setting của repository để setup webhook
- Sau đó vào Jenkins Dashboard > Manage Jenkins > Manage Plugins.

![alt text](image-4.png)

# Thêm người dùng Jenkins vào nhóm docker để Jenkins có quyền chạy Docker mà không cần sudo:

```bash
sudo usermod -aG docker jenkins

```

# Install docker-compose

```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose


sudo chmod +x /usr/local/bin/docker-compose

docker-compose --version

```


### If Bug: /usr/local/bin/docker-compose: 1: Not: not found

>Lỗi này xảy ra khi bạn cài đặt Docker Compose, nhưng tệp thực thi bị hỏng hoặc không phải là file thực thi đúng. Thay vì là một tệp thực thi Docker Compose, có thể tệp này là một tệp văn bản (chẳng hạn như HTML hoặc tệp tải xuống không hợp lệ) do quá trình tải xuống không thành công.

Kiểm tra xem file /usr/local/bin/docker-compose có phải là file thực thi không. Bạn có thể làm như sau:

```bash
file /usr/local/bin/docker-compose

```
Nếu kết quả trả về là "ASCII text" hoặc "HTML", điều đó có nghĩa là Docker Compose chưa được cài đặt đúng cách.



# Cài đặt configure file plugin

![alt text](image-5.png)


# Truy cập vào manage file

![alt text](image-6.png)

Thiết lập config file id theo id trong jenkinfile
**zalo-meta-api-production**

Định dạng file : Properties File

![alt text](image-7.png)


```js
pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'PROD', url: 'https://github.com/Quindart/zalo-meta-api.git'
            }
        }

        stage('Copy .env file') {
            steps {
                configFileProvider([configFile(fileId: 'zalo-meta-api-production', targetLocation: '.env')]) {
                    sh 'ls -la && cat .env' 
                }
            }
        }

        stage('Build and Restart Docker Containers') {
            steps {
                script {
                    sh '''
                    cd docker
                    docker-compose down
                    docker-compose up --build -d
                    '''
                }
            }
        }
    }
}


```

# Setup Authentication & Authoz

> Cài đặt plugin Role-based Authorization Strategy

Vào Manage Jenkins > Configure Global Security.

Chọn Role-Based Strategy trong phần Authorization.

Nhấn Save để lưu lại.


Vào Manage Jenkins > Manage and Assign Roles > Manage Roles.

Tạo một role mới cho người dùng mà bạn muốn chỉ xem thông tin repository, ví dụ: repo-viewer.

Chỉ cấp quyền View cho repository mà họ có quyền xem. Đảm bảo không cấp quyền Build, Configure, hoặc Administer.

Job: Chỉ cho phép quyền Read (Xem) các job.

SCM: Cho phép quyền Read để xem thông tin liên quan đến repository.

Overall: Không cấp quyền Administer hoặc Configure.