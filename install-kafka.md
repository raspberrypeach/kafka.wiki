DOCS: https://kafka.apache.org/documentation/#quickstart  

# 1. kafka 다운로드  
cd /opt  
wget https://downloads.apache.org/kafka/3.0.0/kafka_2.13-3.0.0.tgz  
tar xvf kafka_2.13-3.0.0.tgz  

# 2. 디렉토리 이동
mv kafka_2.13-3.0.0.tgz /opt/kafka

# 3. 프로세스 관리를 위해 데몬등록  
## 3.1 zookeeper  
vi /etc/systemd/system/zookeeper.service  

[Unit]  
Description=Apache Zookeeper service  
Documentation=http://zookeeper.apache.org  
Requires=network.target remote-fs.target  
After=network.target remote-fs.target  
  
[Service]  
Type=simple  
ExecStart=/opt/kafka/bin/zookeeper-server-start.sh /opt/kafka/config/zookeeper.properties  
ExecStop=/opt/kafka/bin/zookeeper-server-stop.sh  
Restart=on-abnormal  
[Install]  
WantedBy=multi-user.target  
  
## 3.2 kafka  
vi /etc/systemd/system/kafka.service  
[Unit]  
Description=Apache Kafka Service  
Documentation=http://kafka.apache.org/documentation.html  
Requires=zookeeper.service  
  
[Service]  
Type=simple  
ExecStart=/opt/kafka/bin/kafka-server-start.sh /opt/kafka/config/server.properties  
ExecStop=/opt/kafka/bin/kafka-server-stop.sh  
  
[Install]  
WantedBy=multi-user.target  
  
## 3.3 데몬 reload  
systemctl daemon-reload  
reload 후 systemctl 명령어로 프로세스관리  
