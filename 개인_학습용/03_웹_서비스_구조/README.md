# 3단계. 웹 서비스 구조

[로드맵](../README.md) | 이전: [2단계 리눅스](../02_리눅스/README.md) | 다음: [4단계 Python, Bash, Git](../04_Python_Bash_Git/README.md)

## 왜 배우나

"사이트가 안 열려요"라는 말만 듣고 어디가 문제인지 좁히려면, 주소를 입력하고 화면이 뜨기까지의 길을 알아야 합니다. 인프라 엔지니어가 다루는 서버 대부분이 이 길 위에 있습니다.

**이 단계의 목표**: 접속 과정을 지도로 삼아 장애 위치를 찾는다.

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant D as DNS 서버
    participant W as 웹 서버
    B->>D: 주소 질문
    D-->>B: IP 응답
    B->>W: TCP 연결
    B->>W: TLS 암호화 준비
    B->>W: HTTP 요청
    W-->>B: 200 OK, 화면 전달
```

## 개념: 이 순서로 공부하기

| 순서 | 개념 | 쉽게 말하면 | 스스로 답할 질문 |
| --- | --- | --- | --- |
| 1 | DNS | 이름을 IP로 바꿔 주는 전화번호부 | A 레코드와 CNAME은 무엇이 다른가? |
| 2 | HTTP | 요청과 응답의 약속 | GET과 POST는 언제 쓰나? |
| 3 | 상태 코드 | 응답 결과를 알려 주는 번호 | 4xx와 5xx는 각각 누구 쪽 문제인가? |
| 4 | HTTPS, 인증서 | 암호화하고 상대가 진짜인지 확인 | 인증서가 만료되면 어떤 일이 생기나? |
| 5 | 웹 서버와 WAS | 파일을 주는 서버, 프로그램을 실행하는 서버 | Nginx와 Tomcat의 역할은 어떻게 다른가? |
| 6 | 리버스 프록시 | 앞에서 요청을 대신 받는 문지기 | WAS를 직접 공개하지 않는 이유는? |
| 7 | 로드밸런싱 | 요청을 여러 서버에 나누기 | 서버 한 대가 죽으면 어떻게 되나? |
| 8 | 데이터베이스 | 데이터를 정리해서 보관하는 곳 | 백업은 왜 복원까지 해 봐야 하나? |

**전형적인 3단 구조**

```mermaid
flowchart LR
    U["사용자"] --> N["웹 서버<br/>Nginx"] --> T["WAS<br/>Tomcat"] --> D["DB<br/>MySQL"]
```

## 실습

2단계에서 만든 Ubuntu 서버에서 진행합니다.

### 실습 1. 접속 과정 따라가기 (30분)

```bash
curl -v https://example.com
```

출력에서 IP 연결(`Connected to`), TLS 준비(`TLS handshake`), 요청(`>`로 시작하는 줄), 응답(`<`로 시작하는 줄)을 찾아 위 그림과 짝지어 봅니다.

### 실습 2. 서버 두 대에 요청 나누기 (1시간 30분)

가상머신 한 대 안에서 포트가 다른 웹 서버 두 개를 띄웁니다.

```bash
mkdir -p ~/web1 ~/web2
echo "server 1" > ~/web1/index.html
echo "server 2" > ~/web2/index.html
python3 -m http.server 8081 --directory ~/web1 > /dev/null 2>&1 &
python3 -m http.server 8082 --directory ~/web2 > /dev/null 2>&1 &
```

`/etc/nginx/conf.d/lb.conf` 파일을 만듭니다.

```nginx
upstream backend {
    server 127.0.0.1:8081;
    server 127.0.0.1:8082;
}

server {
    listen 8080;

    location / {
        proxy_pass http://backend;
    }
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
for i in 1 2 3 4; do curl -s http://localhost:8080; done
```

`server 1`과 `server 2`가 섞여 나오면 성공입니다.

### 실습 3. 오류를 직접 만들어 구분하기 (1시간)

| 만들 상황 | 방법 | 결과 | 의미 |
| --- | --- | --- | --- |
| 서버 한 대 고장 | `pkill -f "http.server 8081"` | 계속 접속됨 | 로드밸런싱 덕분에 서비스 유지 |
| 없는 주소 | `curl -I http://localhost:8080/none` | `404` | 서버는 정상, 요청한 파일이 없음 |
| 뒤쪽 서버 모두 고장 | `pkill -f "http.server 8082"` | `502` | Nginx는 살아 있고 뒤쪽이 죽음 |
| 응답 없는 주소 | `curl -m 5 http://10.255.255.1` | 시간 초과 | 방화벽, 경로, 꺼진 서버를 의심 |

각 상황에서 `sudo tail /var/log/nginx/error.log`도 함께 읽어 봅니다.

### 실습 4. DB를 백업하고 되살리기 (1시간 30분)

```bash
sudo apt install -y mysql-server
sudo mysql
```

```sql
CREATE DATABASE shop;
USE shop;
CREATE TABLE items (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(50));
INSERT INTO items (name) VALUES ('keyboard'), ('mouse');
SELECT * FROM items;
EXIT;
```

백업한 뒤 일부러 지우고 복원합니다.

```bash
sudo mysqldump shop > ~/shop.sql
sudo mysql -e "DROP DATABASE shop;"
sudo mysql -e "CREATE DATABASE shop;"
sudo mysql shop < ~/shop.sql
sudo mysql -e "SELECT * FROM shop.items;"
```

두 줄이 다시 보이면 성공입니다. 익숙해지면 가상머신을 하나 더 만들어 `shop.sql`을 옮겨 복원해 봅니다.

## 자주 막히는 곳

- **502와 504가 헷갈린다**: 502는 뒤쪽 서버가 연결을 거부하거나 잘못 응답한 것, 504는 뒤쪽 서버가 제시간에 답하지 않은 것입니다.
- **설정을 바꿨는데 그대로다**: `nginx -t`로 검사한 뒤 `reload`를 했는지, 브라우저 캐시가 남은 것은 아닌지 확인합니다.
- **WAS가 와닿지 않는다**: Tomcat을 깊게 배울 필요는 없습니다. "프로그램을 실행해 결과를 만들고, 앞에 Nginx를 둔다" 정도로 시작합니다.

## 통과 기준

- [ ] 접속 과정을 DNS부터 화면까지 3분 안에 설명한다
- [ ] 404, 502, 시간 초과가 각각 어디 문제인지 구분한다
- [ ] 지운 데이터베이스를 백업 파일로 되살린다

## 참고 자료

- [MDN HTTP 문서](https://developer.mozilla.org/ko/docs/Web/HTTP) (한국어)
- [Nginx 초보자 안내서](https://nginx.org/en/docs/beginners_guide.html) (영어)

## 내 노트

아직 없음
