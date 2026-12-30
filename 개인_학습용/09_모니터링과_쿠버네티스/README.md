# 9단계. 모니터링과 쿠버네티스

[로드맵](../README.md) | 이전: [8단계 코드로 배포](../08_코드로_배포/README.md) | 다음: [10단계 포트폴리오와 지원](../10_포트폴리오와_지원/README.md)

## 왜 배우나

만드는 것보다 운영하는 시간이 훨씬 깁니다. 사용자가 신고하기 전에 이상을 알아채는 것이 모니터링이고, 컨테이너가 죽으면 자동으로 다시 띄워 주는 것이 쿠버네티스입니다. **모니터링을 먼저** 익히고 쿠버네티스로 넘어갑니다.

**이 단계의 목표**: 서버 이상을 알림으로 먼저 받고, 앱이 스스로 복구되는 모습을 확인한다.

## 개념: 이 순서로 공부하기

### 모니터링

| 순서 | 개념 | 쉽게 말하면 | 스스로 답할 질문 |
| --- | --- | --- | --- |
| 1 | 지표와 로그 | 숫자 기록과 글 기록 | CPU가 높다는 사실과 그 이유는 각각 어디서 보나? |
| 2 | Prometheus | 숫자를 주기적으로 모으는 곳 | 서버가 죽으면 Prometheus는 어떻게 아나? |
| 3 | Grafana | 모은 숫자를 그래프로 보여 주는 화면 | 한 화면에 꼭 있어야 할 그래프 네 개는? |
| 4 | 알림 | 기준을 넘으면 알려 주기 | 알림이 너무 많으면 왜 위험한가? |
| 5 | 장애 보고서 | 증상, 원인, 조치, 재발 방지 | 사람 탓으로 끝내면 왜 안 되나? |

### 쿠버네티스

| 순서 | 개념 | 쉽게 말하면 | 스스로 답할 질문 |
| --- | --- | --- | --- |
| 1 | Pod | 컨테이너를 담는 가장 작은 단위 | Pod의 IP를 직접 쓰면 왜 안 되나? |
| 2 | Deployment | Pod를 정한 개수로 유지하는 관리자 | Pod 하나를 지우면 어떤 일이 생기나? |
| 3 | Service | Pod 앞에 두는 고정 주소 | Pod가 바뀌어도 접속되는 이유는? |
| 4 | YAML 선언 | 원하는 모습을 파일로 적기 | Terraform과 닮은 점은? |
| 5 | Gateway API | 밖에서 들어오는 길 정하기 | 3단계의 리버스 프록시와 무엇이 비슷한가? |

> [!NOTE]
> 예전 강의에 나오는 Ingress NGINX는 2026년 3월에 지원이 끝나 새로 배울 필요가 없습니다. ([공식 공지](https://www.kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/))

## 실습

### 실습 1. 내 서버를 그래프로 보기 (2시간)

6단계의 Docker Compose를 씁니다. Ubuntu 서버의 새 폴더에 파일 두 개를 만듭니다.

`prometheus.yml`

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: node
    static_configs:
      - targets: ["node-exporter:9100"]
```

`compose.yaml`

```yaml
services:
  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro

  node-exporter:
    image: prom/node-exporter

  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
```

1. `sudo docker compose up -d`로 실행합니다.
2. `http://서버IP:9090`에서 `up`을 검색해 값이 `1`인지 봅니다. 1은 정상, 0은 연결 실패입니다.
3. `http://서버IP:3000`에서 Grafana에 로그인하고(처음에는 admin/admin, 바로 변경) 데이터 소스로 `http://prometheus:9090`을 추가합니다.
4. 아래 식으로 CPU 사용률 그래프를 만듭니다.

```text
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

이 구성은 연습용이라 디스크와 네트워크 값은 컨테이너 기준으로 보일 수 있습니다. 실제 서버에서는 node-exporter를 서버에 직접 설치합니다.

### 실습 2. 사용자보다 먼저 알기 (1시간 30분)

1. Grafana에서 `up` 값이 1보다 작으면 알리는 규칙을 만들고, 알림을 디스코드나 이메일로 연결합니다.
2. `sudo docker compose stop node-exporter`로 일부러 멈춥니다.
3. 알림이 몇 분 만에 오는지 재고, 다시 켠 뒤 [장애 기록 템플릿](../../템플릿/장애_기록.md)으로 보고서를 씁니다.

디스코드 웹훅 주소는 비밀번호와 같으므로 저장소에 올리지 않습니다.

### 실습 3. 죽어도 되살아나는 앱 (2시간)

minikube와 kubectl을 설치한 뒤 진행합니다.

```bash
minikube start
kubectl create deployment web --image=nginx --replicas=3
kubectl get pods
kubectl delete pod Pod이름        # 하나를 골라 지우기
kubectl get pods                  # 새 Pod가 만들어져 다시 3개
kubectl expose deployment web --port=80 --type=NodePort
minikube service web --url        # 나온 주소로 접속
```

쿠버네티스는 적어 둔 개수(3개)와 실제 개수를 계속 비교해 차이를 메웁니다.

### 실습 4. 잘못된 배포를 되돌리기 (1시간)

```bash
kubectl set image deployment/web nginx=nginx:no-such-version
kubectl get pods                  # ImagePullBackOff 등 오류 확인
kubectl describe pod Pod이름      # 맨 아래 Events에서 원인 읽기
kubectl rollout undo deployment/web
kubectl get pods
```

오류가 났는데도 기존 Pod가 남아 접속이 유지되는 이유를 찾아봅니다.

### 실습 5. 명령을 파일로 바꾸기 (1시간)

```bash
kubectl get deployment web -o yaml > web.yaml
```

파일에서 `replicas`, `image`, `labels`를 찾아 읽고, [공식 문서의 Deployment 예제](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)를 바탕으로 직접 짧은 YAML을 써서 `kubectl apply -f`로 적용합니다. 끝나면 `minikube delete`로 정리합니다.

## 자주 막히는 곳

- **쿠버네티스가 너무 어렵다**: 6단계의 이미지, 포트, 볼륨이 흐릿하면 돌아가서 다시 합니다. 처음에는 Pod, Deployment, Service 세 개만 봅니다.
- **Pod가 계속 오류다**: `get pods` → `describe pod` → `logs` 순서로 봅니다. 2단계의 상태 확인, 로그 읽기와 같은 순서입니다.
- **그래프만 많고 쓸모가 없다**: CPU, 메모리, 디스크, 서비스 응답 여부 네 가지부터 시작합니다.

## 통과 기준

- [ ] 서버 이상을 사용자보다 먼저 알림으로 받는다
- [ ] 백업 파일로 실제 복구에 성공한다 (3단계 실습 4를 알림과 함께 다시 해 보기)
- [ ] Pod를 지워도 서비스가 유지되는 이유를 설명한다

## 참고 자료

- [Prometheus 첫걸음](https://prometheus.io/docs/introduction/first_steps/) (영어)
- [쿠버네티스 기초 학습](https://kubernetes.io/ko/docs/tutorials/kubernetes-basics/) (한국어)

## 내 노트

아직 없음
