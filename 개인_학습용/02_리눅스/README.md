# 2단계. 리눅스

[로드맵](../README.md) | 이전: [1단계 네트워크 기초](../01_네트워크_기초/README.md) | 다음: [3단계 웹 서비스 구조](../03_웹_서비스_구조/README.md)

수업 노트: [01. 리눅스 서버 운영시스템](../../01_리눅스_서버_운영시스템/README.md)

## 왜 배우나

서버 대부분이 리눅스이고, 컨테이너와 클라우드도 리눅스 위에서 돌아갑니다. 서버에는 보통 화면(GUI)이 없어서 명령어로 일합니다.

**이 단계의 목표**: 명령을 많이 외우는 것이 아니라, **상태 확인 → 로그 읽기 → 수정 → 다시 확인**의 순서를 몸에 익힌다.

## 개념: 이 순서로 공부하기

| 순서 | 개념 | 쉽게 말하면 | 스스로 답할 질문 |
| --- | --- | --- | --- |
| 1 | 파일과 디렉터리 | 모든 것이 `/` 아래에 있다 | `/etc`, `/var/log`, `/home`에는 무엇이 있나? |
| 2 | 사용자와 권한 | 누가 읽고, 쓰고, 실행할 수 있나 | `chmod 640`은 누구에게 무엇을 허용하나? |
| 3 | sudo | 관리자 권한을 잠깐 빌리기 | 항상 root로 일하면 왜 위험한가? |
| 4 | 패키지 | 프로그램 설치와 업데이트 | `apt update`와 `apt upgrade`의 차이는? |
| 5 | 프로세스 | 실행 중인 프로그램 | `kill`과 `kill -9`는 어떻게 다른가? |
| 6 | systemd | 서비스를 켜고 끄고 지켜보는 관리자 | `start`와 `enable`의 차이는? |
| 7 | 로그 | 서버가 남긴 일기 | 서비스가 멈춘 이유는 어디서 보나? |
| 8 | SSH | 암호화된 원격 접속 | 비밀번호보다 키가 안전한 이유는? |
| 9 | 디스크와 LVM | 저장 공간을 나누고 늘리기 | `df`와 `du`는 각각 언제 쓰나? |
| 10 | cron | 정해진 시간에 자동 실행 | `0 3 * * *`는 언제 실행되나? |

Ubuntu는 `apt`, Rocky Linux는 `dnf`로 패키지를 설치합니다. 명령 이름이 달라도 개념은 같습니다.

## 실습

Ubuntu Server 기준입니다. 시작하기 전에 스냅샷을 찍습니다.

### 실습 1. 서버 설치와 첫 접속 (2시간)

1. VMware에서 가상머신을 만듭니다. (CPU 2개, 메모리 4GB, 디스크 25GB, 네트워크는 NAT)
2. Ubuntu Server를 설치하면서 **Install OpenSSH server**를 선택합니다.
3. 서버에서 `ip a`를 실행해 IP를 찾고, Windows PowerShell에서 접속합니다.

```powershell
ssh 사용자이름@서버IP
```

### 실습 2. 권한 이해하기 (1시간)

```bash
mkdir ~/practice && cd ~/practice
echo "hello" > note.txt
ls -l note.txt          # -rw-rw-r-- 처럼 표시되는 부분이 권한
chmod 000 note.txt      # 모든 권한 제거
cat note.txt            # Permission denied 확인
chmod 640 note.txt      # 나는 읽기와 쓰기, 그룹은 읽기만
cat note.txt
```

숫자는 읽기 4, 쓰기 2, 실행 1을 더한 값이고, 순서대로 소유자, 그룹, 나머지입니다.

### 실습 3. SSH 키로 접속하기 (1시간)

Windows PowerShell에서 키를 만들고, 공개 키만 서버에 등록합니다.

```powershell
ssh-keygen -t ed25519
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh 사용자이름@서버IP "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
ssh 사용자이름@서버IP
```

> [!WARNING]
> `.pub`이 붙은 것은 공개 키, 붙지 않은 `id_ed25519`는 **개인 키**입니다. 개인 키는 누구에게도 보내지 않고 저장소에도 올리지 않습니다.

### 실습 4. Nginx 띄우기 (30분)

```bash
sudo apt update
sudo apt install -y nginx
systemctl status nginx    # active (running) 확인
curl -I http://localhost  # HTTP/1.1 200 OK 확인
```

Windows 브라우저에서 `http://서버IP`를 열어 환영 화면이 보이면 성공입니다.

### 실습 5. 고장 내고 고치기 (1시간, 가장 중요)

1. 설정 파일을 백업합니다.

```bash
sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak
```

2. `sudo nano /etc/nginx/nginx.conf`로 열어 `worker_connections`가 있는 줄 끝의 `;`를 지웁니다.
3. `sudo systemctl restart nginx`를 실행하고 실패하는지 봅니다.
4. 답을 보지 말고 아래 순서로 원인을 찾습니다.

```bash
systemctl status nginx         # 살아 있나
journalctl -u nginx -n 30      # 왜 멈췄나
sudo nginx -t                  # 설정 파일 몇 번째 줄이 틀렸나
ss -tlnp                       # 80번 포트가 열려 있나
df -h                          # 디스크가 찼나
```

5. 고친 뒤 `sudo nginx -t`로 먼저 검사하고 재시작합니다. 전 과정을 [장애 기록 템플릿](../../템플릿/장애_기록.md)으로 남깁니다.

### 실습 6. 디스크 추가하고 늘리기 (1시간 30분)

가상머신을 끄고 VMware에서 5GB 디스크를 추가한 뒤 켭니다.

```bash
lsblk                                   # 새 디스크 이름 확인 (예: sdb)
sudo pvcreate /dev/sdb
sudo vgcreate data_vg /dev/sdb
sudo lvcreate -n data_lv -L 3G data_vg
sudo mkfs.ext4 /dev/data_vg/data_lv
sudo mkdir -p /data
sudo mount /dev/data_vg/data_lv /data
df -h /data                             # 약 3GB
sudo lvextend -r -L +1G /dev/data_vg/data_lv
df -h /data                             # 약 4GB로 늘어남
```

> [!CAUTION]
> 디스크 이름을 틀리면 운영체제가 지워질 수 있습니다. `lsblk`에서 크기가 5GB이고 아무것도 연결되지 않은 디스크인지 꼭 확인합니다.

## 자주 막히는 곳

- **명령어가 너무 많다**: 하루에 5개만, 실제로 쓰면서 익힙니다. 기억나지 않으면 `명령어 --help`를 봅니다.
- **SSH 접속이 안 된다**: 서버의 `ip a`로 IP가 바뀌지 않았는지, `systemctl status ssh`로 서비스가 켜져 있는지 확인합니다.
- **Permission denied**: 무조건 `sudo`나 `chmod 777`을 쓰지 말고, `ls -l`로 소유자와 권한부터 봅니다.

## 통과 기준

- [ ] 일부러 멈춘 Nginx를 로그만 보고 원인을 찾아 되살린다
- [ ] 비밀번호 없이 SSH 키로 서버에 접속한다
- [ ] 디스크를 추가하고 용량을 늘리는 과정을 순서대로 설명한다

## 참고 자료

- [Ubuntu Server 공식 문서](https://documentation.ubuntu.com/server/) (영어)
- 리눅스마스터 2급 교재: 명령어와 개념 정리용

## 내 노트

아직 없음
