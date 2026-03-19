Welcome to the prototype-mq wiki!
# Prototype MQ 위키

`prototype-mq`는 **메시지 큐 인프라를 Docker로 제공하는 프로젝트**입니다.

이 프로젝트는 `prototype-next-app`과 `prototype-worker`가 비동기 작업을 처리하기 위해 사용하는 메시지 큐 시스템(Kafka, RabbitMQ, ActiveMQ)을 제공합니다.

## 포함된 메시지 큐

- **Kafka**: 대용량 이벤트 스트리밍 및 로그 처리
- **RabbitMQ**: 작업 큐 및 마이크로서비스 통신
- **ActiveMQ**: JMS 지원 및 다양한 프로토콜 지원

## 빠른 시작

```bash
# 메시지 큐 시작
docker-compose up -d

# 중지
docker-compose down
```


