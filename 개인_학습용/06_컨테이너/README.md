# 6단계. 컨테이너

[로드맵](../README.md) | 이전: [5단계 서버실 기초](../05_서버실_기초/README.md) | 다음: [7단계 클라우드](../07_클라우드/README.md)

## 왜 배우나

"내 PC에서는 되는데 서버에서는 안 돼요"는 대부분 실행 환경이 달라서 생깁니다. 컨테이너는 앱과 실행 환경을 한 묶음으로 만들어 어디서나 똑같이 실행합니다. 쿠버네티스를 배우기 전에 꼭 필요한 단계입니다.

**이 단계의 목표**: 웹 서버와 DB를 파일 하나로 실행하고, 컨테이너를 지워도 데이터를 지킨다.

| 구분 | 가상머신 | 컨테이너 |
| --- | --- | --- |
| 운영체제 | 저마다 게스트 OS를 따로 실행 | 호스트의 커널을 함께 사용 |
| 관리 주체 | 하이퍼바이저 | 컨테이너 엔진 |
| 시작 시간 | 부팅이 필요해 느림 | 프로그램 실행 수준으로 빠름 |
| 격리 | 강함 | 상대적으로 약함 |

## 개념: 이 순서로 공부하기

| 순서 | 개념 | 쉽게 말하면 | 스스로 답할 질문 |
| --- | --- | --- | --- |
| 1 | 이미지 | 실행에 필요한 것을 담은 틀 | 이미지와 컨테이너는 어떤 관계인가? |
| 2 | 컨테이너 | 틀로 찍어 실행한 것 | 컨테이너를 지우면 안의 파일은 어떻게 되나? |
| 3 | 포트 연결 | 내 서버 포트와 컨테이너 포트 잇기 | `-p 8080:80`에서 어느 쪽이 내 서버인가? |
| 4 | Dockerfile | 이미지를 만드는 요리법 | 명령 순서에 따라 빌드 속도가 왜 달라지나? |
| 5 | 볼륨 | 컨테이너 밖에 두는 저장 공간 | DB에는 왜 꼭 필요한가? |
| 6 | 네트워크 | 컨테이너끼리 이름으로 찾기 | 컨테이너 안의 `localhost`는 어디인가? |
| 7 | Docker Compose | 여러 컨테이너를 파일 하나로 관리 | `down`과 `down -v`의 차이는? |

## 실습

Ubuntu 가상머신에서 진행합니다.

### 실습 1. 설치하고 첫 컨테이너 실행 (30분)

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2
sudo docker run hello-world
sudo docker run -d --name web -p 8081:80 nginx
curl -I http://localhost:8081
sudo docker ps
sudo docker logs web
```

`docker logs`는 2단계의 `journalctl`과 같은 역할입니다. 확인이 끝나면 `sudo docker rm -f web`으로 지웁니다.

### 실습 2. 내 이미지 만들기 (1시간)

`~/docker-lab` 폴더에 `index.html`과 `Dockerfile`을 만듭니다.

```bash
mkdir -p ~/docker-lab && cd ~/docker-lab
echo "<h1>my first image</h1>" > index.html
```

```dockerfile
# 바탕이 되는 이미지
FROM nginx:stable
# 내 파일을 이미지 안으로 복사
COPY index.html /usr/share/nginx/html/index.html
# 이 컨테이너가 쓰는 포트를 알려 주는 표시
EXPOSE 80
```

```bash
sudo docker build -t myweb:1.0 .
sudo docker run -d --name myweb -p 8082:80 myweb:1.0
curl http://localhost:8082
```

`index.html`만 고치고 새로고침해 보면 바뀌지 않습니다. 왜 이미지를 다시 만들어야 하는지 설명해 봅니다.

### 실습 3. 웹과 DB를 한 번에 실행 (1시간 30분)

같은 폴더에 `compose.yaml`을 만듭니다.

```yaml
services:
  web:
    build: .
    ports:
      - "8083:80"
    depends_on:
      - db

  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
      MYSQL_DATABASE: shop
    volumes:
      - db_data:/var/lib/mysql

volumes:
  db_data:
```

비밀번호는 `.env` 파일에 `DB_PASSWORD=연습용비밀번호` 형태로 따로 둡니다.

```bash
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs db
curl http://localhost:8083
```

> [!WARNING]
> `.env`에는 비밀번호가 들어 있으므로 커밋하지 않습니다. 이 저장소는 `.gitignore`로 막아 두었습니다.

### 실습 4. 컨테이너를 지워도 데이터 지키기 (1시간)

1. `sudo docker compose exec db mysql -uroot -p shop`으로 접속해 테이블을 만들고 데이터를 넣습니다.
2. `sudo docker compose down`으로 컨테이너를 모두 지웁니다.
3. `sudo docker compose up -d`로 다시 만들고 데이터가 남아 있는지 확인합니다.
4. 이번에는 `sudo docker compose down -v`로 지운 뒤 다시 만들어 봅니다. 볼륨까지 지워져 데이터가 사라집니다.

DB가 준비되기까지 시간이 조금 걸립니다. 접속이 안 되면 `logs db`를 보고 잠시 뒤 다시 시도합니다.

### 실습 5. 고장 내고 고치기 (30분)

- `compose.yaml`의 포트를 이미 쓰고 있는 번호로 바꾸고 오류 메시지를 읽습니다.
- `DB_PASSWORD`를 비운 채 새로 실행하고, `logs db`에서 이유를 찾습니다. (볼륨이 남아 있으면 재현되지 않으니 `down -v` 뒤에 합니다)

## 자주 막히는 곳

- **컨테이너가 바로 꺼진다**: 컨테이너는 안의 주 프로그램이 끝나면 함께 끝납니다. `docker ps -a`와 `docker logs`로 이유를 봅니다.
- **웹 컨테이너에서 `localhost`로 DB에 연결이 안 된다**: 컨테이너마다 `localhost`가 따로 있습니다. Compose에서는 서비스 이름(`db`)으로 찾습니다.
- **디스크가 금방 찬다**: `docker system df`로 확인합니다. `docker system prune`은 지우는 명령이므로 무엇이 지워지는지 읽고 실행합니다.

## 통과 기준

- [ ] Dockerfile을 직접 쓰고 각 줄의 역할을 설명한다
- [ ] 컨테이너를 지워도 데이터가 남도록 만든다
- [ ] 가상머신과 컨테이너의 차이를 그림으로 설명한다

## 참고 자료

- [Docker 시작하기](https://docs.docker.com/get-started/) (영어)
- [Docker Compose 문서](https://docs.docker.com/compose/) (영어)

## 내 노트

아직 없음
