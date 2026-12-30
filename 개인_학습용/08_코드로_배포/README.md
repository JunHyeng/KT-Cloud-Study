# 8단계. 코드로 배포

[로드맵](../README.md) | 이전: [7단계 클라우드](../07_클라우드/README.md) | 다음: [9단계 모니터링과 쿠버네티스](../09_모니터링과_쿠버네티스/README.md)

## 왜 배우나

7단계의 구조를 콘솔에서 클릭으로 다시 만들려면 몇 시간이 걸리고, 똑같이 만들었는지 확인하기도 어렵습니다. 구성을 코드로 남기면 명령 하나로 다시 만들고, 바뀐 부분을 검토하고, 되돌릴 수 있습니다.

**이 단계의 목표**: 전체 환경을 명령으로 지우고, 명령으로 똑같이 되살린다.

```mermaid
flowchart LR
    A["코드 수정"] --> B["Git에 올림"] --> C["자동 검사"] --> D["배포"] --> E["모니터링"]
    E -->|문제 발견| A
```

## 개념: 이 순서로 공부하기

| 순서 | 개념 | 쉽게 말하면 | 스스로 답할 질문 |
| --- | --- | --- | --- |
| 1 | IaC | 인프라를 코드로 적기 | 콘솔 클릭과 비교해 무엇이 좋아지나? |
| 2 | Terraform 기본 | 원하는 최종 모습을 적으면 맞춰 줌 | `plan`과 `apply`는 무엇이 다른가? |
| 3 | 상태 파일(state) | Terraform이 만든 것을 적어 둔 장부 | 왜 Git에 올리면 안 되나? |
| 4 | Ansible | 서버 안의 설정을 자동으로 맞추기 | Terraform과 역할이 어떻게 다른가? |
| 5 | 멱등성 | 여러 번 실행해도 결과가 같음 | 스크립트로 직접 짜면 무엇이 어려운가? |
| 6 | CI/CD | 올릴 때마다 자동 검사와 배포 | 사람이 직접 배포하면 어떤 실수가 생기나? |
| 7 | 비밀값 관리 | 비밀번호와 키를 코드 밖에 두기 | 이미 커밋했다면 무엇부터 해야 하나? |

**Terraform과 Ansible의 역할**: Terraform은 서버와 네트워크를 **만들고**, Ansible은 만들어진 서버 **안을 설정**합니다.

## 실습

### 실습 1. 요금 없이 Terraform 익히기 (1시간)

Terraform을 설치하고, 빈 폴더에 `main.tf`를 만듭니다. 클라우드 대신 내 PC에 파일을 만드는 예제입니다.

```hcl
terraform {
  required_providers {
    local = {
      source = "hashicorp/local"
    }
  }
}

resource "local_file" "hello" {
  content  = "hello terraform\n"
  filename = "${path.module}/hello.txt"
}
```

```bash
terraform init      # 필요한 플러그인 내려받기
terraform plan      # 무엇이 바뀔지 미리 보기
terraform apply     # 실제로 만들기
```

이제 `content`를 바꾸고 `plan`을 다시 실행해 무엇이 바뀐다고 나오는지 읽습니다. `hello.txt`를 직접 지운 뒤 `plan`을 실행해 보면 Terraform이 차이를 찾아내는 원리가 보입니다. 끝나면 `terraform destroy`로 지웁니다.

### 실습 2. 7단계 구조를 코드로 옮기기 (며칠)

한 번에 다 만들지 말고 작은 단위로 만들고 확인합니다.

1. VPC 하나만 만들고 콘솔에서 확인한 뒤 지웁니다.
2. 서브넷과 라우팅을 추가합니다.
3. 보안 그룹과 EC2 한 대를 추가합니다.
4. 로드밸런서와 두 번째 서버를 추가합니다.
5. 마지막으로 RDS를 추가합니다.

매번 `plan` 결과를 끝까지 읽습니다. `destroy`나 `replace`가 보이면 멈추고 이유를 확인합니다.

> [!CAUTION]
> `terraform apply`는 실제 요금이 나오는 자원을 만듭니다. 끝나면 `terraform destroy`를 실행하고 콘솔에서도 확인합니다.

### 실습 3. Ansible로 Nginx 설치하기 (1시간 30분)

2단계에서 SSH 키로 접속하게 만든 Ubuntu 서버를 대상으로, 다른 리눅스(가상머신이나 WSL)에서 실행합니다.

`inventory.ini`

```ini
[web]
192.168.0.10 ansible_user=사용자이름
```

`site.yml`

```yaml
- name: 웹 서버 설정
  hosts: web
  become: true
  tasks:
    - name: Nginx 설치
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Nginx 실행과 자동 시작
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

```bash
ansible-playbook -i inventory.ini site.yml --ask-become-pass
```

같은 명령을 한 번 더 실행해 `changed=0`이 되는지 봅니다. 이것이 멱등성입니다.

### 실습 4. 올릴 때마다 자동 검사 (1시간)

연습용 저장소의 `.github/workflows/check.yml`에 만듭니다. 4단계에서 만든 Python 파일의 문법을 자동으로 검사합니다.

```yaml
name: check

on: [push]

jobs:
  python:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Python 문법 검사
        run: python3 -m compileall -q .
```

`actions/checkout`은 저장소 페이지에서 최신 버전을 확인해 씁니다. 일부러 문법을 틀린 파일을 올려 빨간 표시가 뜨는 것도 확인합니다.

## 자주 막히는 곳

- **콘솔에서 직접 고쳤더니 꼬였다**: Terraform으로 만든 것은 Terraform으로만 고칩니다. `plan`으로 차이를 먼저 봅니다.
- **키를 커밋해 버렸다**: 파일을 지워도 이력에 남습니다. **그 키를 즉시 폐기**하고 새로 만드는 것이 먼저입니다.
- **무엇부터 해야 할지 모르겠다**: Terraform 실습 1과 2가 우선입니다. Ansible과 GitHub Actions는 읽고 고칠 수 있으면 됩니다.

## 통과 기준

- [ ] 전체 환경을 명령으로 지우고, 명령으로 똑같이 되살린다
- [ ] `plan` 결과를 읽고 무엇이 생기고 지워지는지 설명한다
- [ ] 비밀값을 코드에 적지 않고 전달한다

## 참고 자료

- [Terraform AWS 시작하기](https://developer.hashicorp.com/terraform/tutorials/aws-get-started) (영어)
- [Ansible 시작하기](https://docs.ansible.com/ansible/latest/getting_started/index.html) (영어)
- [GitHub Actions 문서](https://docs.github.com/ko/actions) (한국어)

## 내 노트

아직 없음
