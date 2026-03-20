# Prototype MQ WIKI

`prototype-mq`는 **메시지 큐 인프라를 Docker로 제공하는 프로젝트**입니다.

이 프로젝트는 `prototype-next-app`과 `prototype-worker`가 비동기 작업을 처리하기 위해 사용하는 메시지 큐 시스템(Kafka, RabbitMQ, ActiveMQ)을 제공합니다.

## 포함된 메시지 큐

- **Kafka**: 대용량 이벤트 스트리밍 및 로그 처리
- **RabbitMQ**: 작업 큐 및 마이크로서비스 통신
- **ActiveMQ Artemis**: `apache/activemq-artemis` — JMS·AMQP 1.0 등 (호스트 AMQP 1.0 포트는 **5673**)

## Compose 파일

| 파일 | 용도 |
|------|------|
| `docker-compose.local.yml` | **로컬**: 호스트(PC)에서 실행하는 앱이 Kafka에 붙을 때 `localhost:9092`가 광고되도록 설정 |
| `docker-compose.yml` | **컨테이너 간**: 브로커 광고 주소가 `prototype-kafka-broker:9092` (Docker 네트워크용) |

## 빠른 시작

```bash
cd prototype-mq

# 로컬 개발(호스트에서 next/worker 실행 시 권장)
docker-compose -f docker-compose.local.yml up -d

# 또는 기본 파일
docker-compose up -d

# 중지
docker-compose down
# 로컬 파일로 띄운 경우 동일하게 -f docker-compose.local.yml 지정
```