# 4단계. Python, Bash, Git

[로드맵](../README.md) | 이전: [3단계 웹 서비스 구조](../03_웹_서비스_구조/README.md) | 다음: [5단계 서버실 기초](../05_서버실_기초/README.md)

수업 노트: [01. 리눅스 서버 운영시스템](../../01_리눅스_서버_운영시스템/README.md)

## 왜 배우나

서버 한 대는 손으로 관리할 수 있지만 100대는 못 합니다. 개발자가 되려는 것이 아니라, **반복 작업을 줄이고 실수를 막으려고** 배웁니다.

| 도구 | 언제 쓰나 | 예시 |
| --- | --- | --- |
| Bash | 리눅스 명령 몇 개를 묶을 때 | 매일 새벽 설정 파일 백업 |
| Python | 데이터를 정리하거나 조건이 복잡할 때 | 로그 분석, API 호출 |
| Git | 바뀐 이력을 남기고 되돌릴 때 | 스크립트와 설정 파일 관리 |

**이 단계의 목표**: 30줄 안팎의 스크립트를 읽고, 고치고, 설명한다.

## 개념: 이 순서로 공부하기

| 순서 | 개념 | 인프라에서 쓰는 곳 | 스스로 답할 질문 |
| --- | --- | --- | --- |
| 1 | 변수, 조건문, 반복문 | 서버 목록을 돌며 상태 확인 | `for`와 `while`은 언제 나눠 쓰나? |
| 2 | 리스트, 딕셔너리 | 서버 이름과 IP를 짝지어 저장 | 순서가 중요할 때는 어느 쪽인가? |
| 3 | 함수 | 같은 점검을 여러 번 재사용 | `print`와 `return`은 무엇이 다른가? |
| 4 | 파일 처리 | 로그 읽기, 결과 저장 | `with open(...)`을 쓰는 이유는? |
| 5 | 오류 처리 | 서버 한 대가 실패해도 계속 진행 | 모든 오류를 무시하면 왜 위험한가? |
| 6 | JSON | API와 클라우드 응답 읽기 | JSON은 Python의 어떤 자료형이 되나? |
| 7 | Bash 스크립트 | 백업, 정리 작업 | 첫 줄의 `#!/bin/bash`는 무엇인가? |
| 8 | Git 커밋, 브랜치 | 안전하게 실험하고 되돌리기 | 커밋과 푸시는 무엇이 다른가? |

1~3번은 지금 수업에서 배우는 내용입니다. 수업 예제를 아래 실습처럼 **서버 이야기로 바꿔** 다시 써 보면 오래 남습니다.

## 실습

### 실습 1. 디스크 사용률 점검 (30분)

수업에서 배운 조건문만으로 만들 수 있는 첫 점검 도구입니다. Windows에서도 실행됩니다.

```python
import shutil

LIMIT = 80

usage = shutil.disk_usage("/")
percent = usage.used / usage.total * 100

print(f"디스크 사용률: {percent:.1f}%")

if percent >= LIMIT:
    print("경고: 정리가 필요합니다")
else:
    print("정상")
```

바꿔 보기: 80% 이상은 `주의`, 90% 이상은 `위험`으로 세 단계로 나눠 봅니다. (`elif`)

### 실습 2. 서버 여러 대 점검 (1시간)

반복문, 딕셔너리, 함수, 오류 처리를 한 번에 연습합니다. 포트가 열려 있는지 확인하는 코드입니다.

```python
import socket

servers = {
    "웹": ("example.com", 443),
    "내 서버": ("127.0.0.1", 9999),
}


def is_open(host, port):
    try:
        with socket.create_connection((host, port), timeout=3):
            return True
    except OSError:
        return False


for name, (host, port) in servers.items():
    result = "정상" if is_open(host, port) else "연결 실패"
    print(f"{name} {host}:{port} -> {result}")
```

> [!WARNING]
> 내가 관리하는 서버만 점검합니다. 허락 없이 남의 서버 포트를 훑는 것은 문제가 될 수 있습니다.

### 실습 3. 로그에서 오류 찾기 (1시간)

`access.log` 파일을 만들고 아래 내용을 넣습니다. Nginx 기본 로그 형식입니다.

```text
10.0.0.1 - - [30/Dec/2026:10:00:01 +0900] "GET / HTTP/1.1" 200 612 "-" "curl"
10.0.0.2 - - [30/Dec/2026:10:00:02 +0900] "GET /pay HTTP/1.1" 502 150 "-" "curl"
10.0.0.3 - - [30/Dec/2026:10:00:03 +0900] "GET /pay HTTP/1.1" 502 150 "-" "curl"
10.0.0.1 - - [30/Dec/2026:10:00:04 +0900] "GET /cart HTTP/1.1" 500 150 "-" "curl"
```

```python
from collections import Counter

errors = Counter()

with open("access.log", encoding="utf-8") as f:
    for line in f:
        parts = line.split()
        if len(parts) > 8 and parts[8].startswith("5"):
            errors[parts[6]] += 1

for path, count in errors.most_common(5):
    print(count, path)
```

`2 /pay`, `1 /cart`가 나오면 성공입니다. 익숙해지면 2단계 서버의 `/var/log/nginx/access.log`로 바꿔 봅니다.

바꿔 보기: 404만 세기, 접속이 많은 IP 상위 5개 뽑기

### 실습 4. Bash로 설정 파일 백업 (1시간)

리눅스 서버에서 `backup.sh`를 만듭니다.

```bash
#!/bin/bash
set -euo pipefail

dest="$HOME/backup"
mkdir -p "$dest"

tar -czf "$dest/nginx_$(date +%Y%m%d_%H%M%S).tar.gz" -C /etc nginx
ls -lh "$dest"
```

```bash
chmod +x backup.sh
./backup.sh
crontab -e        # 맨 아래에 0 3 * * * /home/사용자이름/backup.sh 추가하면 매일 새벽 3시 실행
```

### 실습 5. Git으로 안전하게 고치기 (1시간)

리눅스 서버에서 진행합니다. 처음 쓴다면 이름과 이메일을 먼저 등록합니다. 연습용이라 실제 이메일이 아니어도 됩니다.

```bash
git config --global user.name "연습"
git config --global user.email "practice@example.com"

git init git-practice && cd git-practice
echo "v1" > check.txt
git add check.txt && git commit -m "lab(repo): 첫 버전"
git switch -c feature/edit      # 실험용 브랜치
echo "v2" > check.txt
git diff                        # 무엇이 바뀌었나
git commit -am "lab(repo): 두 번째 버전"
git switch -                    # 원래 브랜치로 돌아가기
cat check.txt                   # v1 그대로인지 확인
git merge feature/edit          # 합치기
```

## 자주 막히는 곳

- **강의는 이해되는데 혼자 못 짠다**: 정상입니다. 빈 파일에서 시작하지 말고, 위 예제를 조금씩 바꾸는 것부터 합니다.
- **AI가 만든 코드를 써도 되나**: 써도 되지만, 한 줄씩 설명할 수 있을 때만 서버에서 실행합니다. 특히 `rm`, `dd`, `chmod -R`이 있으면 멈추고 확인합니다.
- **들여쓰기 오류**: 웹에서 복사한 특수 공백이 원인일 수 있습니다. 해당 줄의 들여쓰기를 지우고 다시 입력합니다.

## 통과 기준

- [ ] 남이 쓴 30줄짜리 Python 스크립트를 읽고 필요한 부분을 고친다
- [ ] 다른 사람이 README만 읽고 내 스크립트를 실행할 수 있다
- [ ] 브랜치를 만들어 수정하고 합치는 과정을 설명한다

## 참고 자료

- [점프 투 파이썬](https://wikidocs.net/book/1) (한국어)
- [Python 공식 자습서](https://docs.python.org/ko/3/tutorial/) (한국어)
- [Pro Git](https://git-scm.com/book/ko/v2) (한국어)

## 내 노트

- [2026-12-31 반복문](2026-12-31_반복문.md): while 복습, for와 range, list와 for
