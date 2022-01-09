listeners=INTERNAL://localhost:9092, EXTERNAL://0.0.0.0:9093  
  
상호 브로커 통신으로 PLAINTEXT를 사용한다.  
inter.broker.listener.name=INTERNAL  
  
Hostname and port the broker will advertise to producers and consumers. If not set,  
it uses the value for "listeners" if configured.  Otherwise, it will use the value  
returned from java.net.InetAddress.getCanonicalHostName().  
advertised.listeners=INTERNAL://localhost:9092, EXTERNAL://aasc-main.duckdns.org:9093  