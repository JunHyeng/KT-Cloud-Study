# 5단계. 서버실 기초

[로드맵](../README.md) | 이전: [4단계 Python, Bash, Git](../04_Python_Bash_Git/README.md) | 다음: [6단계 컨테이너](../06_컨테이너/README.md)

## 왜 배우나

클라우드도 결국 누군가의 데이터센터에 있는 서버입니다. 디스크가 고장 나도 데이터를 지키는 방법, 서버 한 대를 여러 대처럼 나눠 쓰는 방법을 알면 클라우드 서비스가 왜 그렇게 생겼는지 이해됩니다. 데이터센터 과정에서는 특히 중심이 되는 내용입니다.

**이 단계의 목표**: 디스크 고장과 사람의 실수, 두 가지 사고에서 데이터를 되살린다.

## 개념: 이 순서로 공부하기

| 순서 | 개념 | 쉽게 말하면 | 스스로 답할 질문 |
| --- | --- | --- | --- |
| 1 | 하이퍼바이저 | 서버 한 대를 여러 대로 나누는 프로그램 | 내 PC의 VMware와 서버용 제품(ESXi, Proxmox)은 무엇이 다른가? |
| 2 | RAID | 디스크 여러 개를 묶기 | RAID 0, 1, 5, 10은 각각 몇 개까지 고장 나도 되나? |
| 3 | 백업 | 다른 곳에 사본 두기 | RAID가 있는데 왜 백업이 또 필요한가? |
| 4 | NAS와 SAN | 네트워크로 쓰는 저장 공간 | 파일 단위와 블록 단위는 무엇이 다른가? |
| 5 | Windows Server | 회사 내부 시스템에 많이 쓰는 서버 | 리눅스의 systemd, 로그에 해당하는 것은? |
| 6 | Active Directory | 회사 계정과 PC를 한곳에서 관리 | 직원이 퇴사하면 무엇을 해야 하나? |

**RAID 종류**

| 종류 | 방식 | 최소 디스크 | 견디는 고장 | 쓸 수 있는 용량 |
| --- | --- | --- | --- | --- |
| RAID 0 | 나눠 쓰기 | 2개 | 0개 | 전체 |
| RAID 1 | 똑같이 쓰기 | 2개 | 1개 (2개 구성) | 절반 |
| RAID 5 | 나눠 쓰고 복구 정보 저장 | 3개 | 1개 | 디스크 1개만큼 제외 |
| RAID 10 | 똑같이 쓴 묶음을 나눠 쓰기 | 4개 | 묶음마다 1개 | 절반 |

**RAID와 백업의 차이**

| 상황 | RAID 1 | 따로 둔 백업 |
| --- | --- | --- |
| 디스크 하나 고장 | 파일이 남음 | 파일이 남음 |
| 실수로 파일 삭제 | 두 디스크에서 모두 사라짐 | 파일이 남음 |

## 실습

### 실습 1. RAID 1을 만들고 디스크 고장 내기 (1시간 30분)

Ubuntu 가상머신에 5GB 디스크 2개를 새로 추가합니다.

```bash
lsblk                       # 새 디스크 두 개의 이름 확인 (예: sdb, sdc)
sudo apt install -y mdadm
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc
cat /proc/mdstat            # [UU]는 두 디스크 모두 정상
sudo mkfs.ext4 /dev/md0
sudo mkdir -p /raid
sudo mount /dev/md0 /raid
echo "important data" | sudo tee /raid/data.txt
```

디스크 하나를 고장 상태로 만들고 데이터가 남는지 봅니다.

```bash
sudo mdadm /dev/md0 --fail /dev/sdb
cat /proc/mdstat            # [_U]처럼 한쪽이 빠짐
cat /raid/data.txt          # 그래도 읽히는지 확인
sudo mdadm /dev/md0 --remove /dev/sdb
sudo mdadm /dev/md0 --add /dev/sdb
watch cat /proc/mdstat      # 복구되어 [UU]로 돌아오는 과정 (Ctrl+C로 종료)
```

> [!CAUTION]
> 디스크 이름은 환경마다 다릅니다. 2단계에서 LVM에 쓴 디스크나 운영체제 디스크를 고르지 않도록 `lsblk`로 확인합니다.

### 실습 2. RAID가 막지 못하는 사고 (30분)

```bash
mkdir -p ~/raid-backup
cp /raid/data.txt ~/raid-backup/     # 다른 디스크에 백업
sudo rm /raid/data.txt               # 실수로 삭제
ls /raid                             # RAID에서도 사라짐
sudo cp ~/raid-backup/data.txt /raid/
```

백업의 기본 원칙인 3-2-1(사본 3개, 저장 매체 2종류, 1개는 다른 장소)을 찾아보고, 내 노트와 사진은 지금 어떤 상태인지 점검해 봅니다.

### 실습 3. Windows Server에서 장애 원인 찾기 (2시간)

1. Microsoft 평가 센터에서 Windows Server 평가판을 받아 새 가상머신에 설치합니다. (메모리 4GB 이상, 설치할 때 **Desktop Experience** 선택)
2. 서비스 관리(`services.msc`)에서 `Print Spooler`가 실행 중인지 확인합니다.
3. 작업 관리자의 세부 정보 탭에서 `spoolsv.exe`를 강제로 끝냅니다.
4. 이벤트 뷰어(`eventvwr`) → Windows 로그 → 시스템에서 원본이 `Service Control Manager`인 항목을 찾아 읽습니다.

| 하고 싶은 일 | 리눅스 | Windows Server |
| --- | --- | --- |
| 서비스 확인 | `systemctl status` | `services.msc`, `Get-Service` |
| 로그 보기 | `journalctl` | 이벤트 뷰어, `Get-WinEvent` |
| 원격 접속 | SSH | 원격 데스크톱(RDP) |

### 실습 4. AD로 계정 관리하기 (2시간, 선택)

1. 서버 관리자 → 역할 및 기능 추가에서 **Active Directory Domain Services**를 설치합니다.
2. 도메인 컨트롤러로 승격하면서 새 포리스트 `lab.local`을 만듭니다. 연습용이므로 외부와 연결하지 않습니다.
3. `dsa.msc`에서 부서(OU)와 사용자를 만들고, 계정을 사용 안 함으로 바꿔 봅니다.

## 자주 막히는 곳

- **NAS와 SAN이 헷갈린다**: NAS는 공유 폴더처럼 **파일**로 보이고, SAN은 새 디스크를 꽂은 것처럼 **블록 장치**로 보입니다.
- **장비가 없어 실감이 안 난다**: 실제 장비는 수업에서 봅니다. 혼자서는 가상 디스크로 원리를 익히는 것으로 충분합니다.
- **PC가 느려진다**: 쓰지 않는 가상머신은 끄고, 한 번에 한 대만 켭니다.

## 통과 기준

- [ ] 디스크 하나를 떼어도 데이터가 남는지 확인하고 복구한다
- [ ] RAID와 백업이 각각 막아 주는 사고를 예로 들어 설명한다
- [ ] Windows 이벤트 로그에서 서비스가 멈춘 원인을 찾는다

## 참고 자료

- [Windows Server 공식 문서](https://learn.microsoft.com/ko-kr/windows-server/) (한국어)
- [Proxmox VE 공식 문서](https://pve.proxmox.com/pve-docs/) (영어)

## 내 노트

아직 없음
