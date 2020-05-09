## Configure the pykafkaadmintools tool

Below are the property name, usage, type of value.

*   config.     : **app.hostname**
*   description : Hostname to expose HTTP endpoint
*   value.      : 0.0.0.0, 192.168.56.107, test.server.com, etc

<br>
<br>

*   config.     : **app.port**
*   description : Port for the tools HTTP endpoint
*   value.      : 80, 443, 8080

<br>
<br>

*   config.     : **app.debug**
*   description : Enable debug logging
*   value.      : True, False

<br>
<br>

*   config.     : **app.ssl_enabled**
*   description : Enable SSL
*   value.      : yes, no

<br>
<br>

*   config.     : **app.ssl_cert**
*   description : SSL Certificate file
*   value.      : /data/kafka/conf/server.cert

<br>
<br>

*   config.     : **app.ssl_key**
*   description : SSL Key file
*   value.      : /data/kafka/conf/server.key

<br>
<br>

*   config.     : **app.valid_users**
*   description : List of value user and password separeated by ,
*   value.      : user1:password1,user2:password2

<br>
<br>

*   config.     : **cluster.broker.listeners**
*   description : Kafka Cluster broker
*   value.      : server2:9092,server2:9092,server3:9092

<br>
<br>

*   config.     : **cluster.security.protocol**
*   description : Security Protocol
*   value.      : SSL, PLAINTEXT

<br>
<br>

*   config.     : **cluster.ssl.cafile**
*   description : Kafka Cluster SSL CA file
*   value.      : /data/kafka/conf/ca

<br>
<br>

*   config.     : **cluster.ssl.keyfile**
*   description : Kafka Client SSL Key File
*   value.      : /data/kafka/conf/server.key

<br>
<br>

*   config.     : **cluster.ssl.certfile**
*   description : Kafka Client SSL Certifiate File
*   value.      : /data/kafka/conf/server.cert

<br>
<br>

*   config.     : **cluster.kafka.config**
*   description : Kafka Broker configuration file
*   value.      : /data/kafka/conf/server.properties

<br>
<br>

*   config.     : **ssh.user**
*   description : Kafka cluster broker host ssh login user
*   value.      :

<br>
<br>

*   config.     : **ssh.password**
*   description : Kafka cluster broker host ssh login password
*   value.      :

<br>
<br>

*   config.     : **ssh.issudo**
*   description : Kafka cluster broker service script need sudo priviledge 
*   value.      : yes, no

<br>
<br>

*   config.     : **ssh.kafka.service_script**
*   description : Kafka cluster broker service script
*   value.      : service kafka

<br>
<br>

*   config.     : **ssh.kafka.get_expected_string**
*   description : Kafka cluster broker service script status check expected output
*   value.      : started

<br>
<br>

*   config.     : **ssh.kafka.start_expected_string**
*   description : Kafka cluster broker service script startup expected output
*   value.      : started

<br>
<br>

*   config.     : **ssh.kafka.stop_expected_string**
*   description : Kafka cluster broker service script shutdown expected output
*   value.      : stopped

