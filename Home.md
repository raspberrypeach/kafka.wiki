1. 기본
> replication-factor 
kaftka는 가용성 향상을 위해 여러 broker에 복제하여 전송하는데, 이때 몇개의 broker에 복제할 지 결정. partition의 갯수보다는 작거나 같아야 함.
  
> 
![](https://miro.medium.com/max/700/0*dEeuSOb7Z8K7---q.png)  
  
zookeeper  
broker  

2. 운영에서 필요한 것들
kafka cluster  
  
DLQ관리  
  
 > idempotence  
enable.idempotence = true 
  
모니터링 시각화
  