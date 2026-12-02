
# Docker 이미지와 컨테이너 실행·격리·버전 변경 실습
---
## 1. 프로젝트 개요

본 프로젝트는 **전북대학교 「웹서비스설계」 한국어 분반의 13주차 Docker 실습**이다. Nginx로 정적 HTML 페이지를 제공하는 이미지를 빌드하고, 해당 이미지로 여러 컨테이너를 실행하여 이미지와 컨테이너의 차이·포트 연결·파일 격리·재시작과 재생성·v1에서 v2로의 변경을 실습한다.


### 주요 실습 내용

1. Docker 이미지 빌드와 컨테이너 실행
2. 호스트 포트 연결과 HTTP 요청 로그 확인
3. 컨테이너 중지와 시작
4. 같은 이미지로 만든 컨테이너 A와 B의 파일 격리 확인
5. 재시작과 삭제 후 재생성에 따른 파일 유지 여부 비교
6. v1·v2 이미지 빌드와 버전별 웹페이지 확인
7. 실습 결과 정리 및 해석

## 2. 기술 스택 및 파일 구성

| 구분 | 사용 기술 |
|---|---|
| 컨테이너 실행 환경 | Docker Desktop |
| 컨테이너 유형 | Linux 컨테이너 |
| 웹 서버 | Nginx (`nginx:1.28-alpine`) |
| 웹 콘텐츠 | HTML 정적 페이지 |

| 주요 파일 | 설명 |
|---|---|
| `Dockerfile` | `nginx:1.28-alpine`을 기반으로 `index.html`을 `/usr/share/nginx/html/index.html`에 복사한다. |
| `index.html` | Nginx가 제공하는 정적 페이지이다. 화면에 표시되는 문구로 배포 버전을 확인한다. |
| `.dockerignore` | 빌드 컨텍스트에 `Dockerfile`과 `index.html`만 포함하도록 설정한다. |
| `README.md` | 실습 개요, 실행 방법, 결과 확인 기준을 안내한다. |


## 3. 로컬 실행 방법

### 3-1. 실습 환경 준비

Docker Desktop 또는 Docker Engine을 실행하고 Linux 컨테이너를 사용할 수 있는 상태인지 확인한다. 저장소를 내려받은 뒤 `Dockerfile`과 `index.html`이 있는 프로젝트 최상위 폴더에서 명령을 실행한다.

```bash
git clone https://github.com/chaehyeon107/Docker-practice.git
cd Docker-practice
docker info
```

저장소의 `index.html`에는 v2 문구가 들어 있으므로, 실습을 처음부터 진행하려면 제목을 `Release v1 is online.`으로 바꿔 저장한다.

### 3-2. v1 이미지 빌드 및 컨테이너 A 실행

Nginx 베이스 이미지를 내려받고 `wsd13ko:v1` 이미지를 빌드한다. `docker build` 명령 끝의 `.`은 현재 폴더를 빌드 컨텍스트로 사용한다는 의미이다.

```bash
docker pull nginx:1.28-alpine
docker build -t wsd13ko:v1 .
docker image ls wsd13ko

docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
docker ps --filter name=wsd13ko-
docker inspect --format "{{.Id}}" wsd13ko-a
```

브라우저에서 [http://127.0.0.1:18381/](http://127.0.0.1:18381/)에 접속하여 `Release v1 is online.`이 표시되는지 확인한다.

### 3-3. 요청 로그와 포트 확인

브라우저에서 [첫 번째 요청](http://127.0.0.1:18381/?visit=1)과 [두 번째 요청](http://127.0.0.1:18381/?visit=2)을 차례로 보낸다. 로그에서 두 요청의 경로와 HTTP 상태 코드를 확인한다.

```bash
docker logs --tail 30 wsd13ko-a
docker port wsd13ko-a
```

`127.0.0.1:18381:80`은 호스트의 루프백 주소 `127.0.0.1`에 있는 `18381` 포트를 컨테이너 내부의 Nginx 포트 `80`에 연결한다는 의미이다.

### 3-4. 컨테이너 중지 및 시작

컨테이너 A의 ID를 확인한 뒤 중지한다.

```bash
docker inspect --format "{{.Id}}" wsd13ko-a
docker stop wsd13ko-a
docker ps -a --filter name=wsd13ko-
```

A의 상태가 `Exited`인지 확인하고, [http://127.0.0.1:18381/?step=3](http://127.0.0.1:18381/?step=3)에 새로 요청하여 연결이 실패하는지 확인한다. 이후 같은 컨테이너를 다시 시작한다.

```bash
docker start wsd13ko-a
docker ps -a --filter name=wsd13ko-
docker inspect --format "{{.Id}}" wsd13ko-a
```

같은 주소에 다시 접속하면 v1 페이지가 표시된다. 중지 전과 시작 후의 컨테이너 ID는 동일하다.

### 3-5. 같은 이미지로 컨테이너 B 실행 및 파일 격리 확인

`wsd13ko:v1` 이미지로 컨테이너 B를 실행한다. B의 접속 주소는 [http://127.0.0.1:18382/](http://127.0.0.1:18382/)이다.

```bash
docker run -d --name wsd13ko-b -p 127.0.0.1:18382:80 wsd13ko:v1
docker inspect --format "{{.Name}} {{.Id}} {{.Image}}" wsd13ko-a wsd13ko-b

docker exec wsd13ko-a sh -c 'echo made-in-A > /tmp/note.txt'
docker exec wsd13ko-a cat /tmp/note.txt
docker exec wsd13ko-b cat /tmp/note.txt
```

A와 B는 이미지 ID가 같고 컨테이너 ID가 서로 다르다. A에서는 `made-in-A`가 출력되며, B에서는 파일이 없다는 오류가 표시된다. `/tmp/note.txt`가 A의 쓰기 계층에 저장되기 때문이다.

### 3-6. 재시작과 삭제 후 재생성 비교

A를 재시작하고 전후의 컨테이너 ID와 파일 내용을 비교한다.

```bash
docker inspect --format "{{.Id}}" wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt

docker restart wsd13ko-a
docker inspect --format "{{.Id}}" wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
```

이어서 A를 중지하고 삭제한 뒤 같은 이름과 포트로 새 컨테이너를 생성한다.

```bash
docker stop wsd13ko-a
docker rm wsd13ko-a
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1

docker inspect --format "{{.Id}}" wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
```

| 동작 | 컨테이너 ID | `/tmp/note.txt` |
|---|---|---|
| 같은 컨테이너 재시작 | 유지됨 | `made-in-A` 출력 |
| 삭제 후 같은 이름으로 재생성 | 새 ID가 부여됨 | 파일이 없다는 오류 출력 |

이번 실습에서는 볼륨과 바인드 마운트를 연결하지 않으므로, A를 삭제하면 파일이 저장되어 있던 쓰기 계층도 함께 제거된다.

### 3-7. v2 이미지 빌드 및 버전별 페이지 확인

`index.html`의 제목을 `Release v2 is online.`으로 수정한다. **파일을 저장한 직후** 기존 A에 접속해 v1 문구를 확인한다. 이어서 v2 이미지를 빌드한 뒤, 새 컨테이너를 실행하기 전에 A에 한 번 더 접속한다.

```bash
docker build -t wsd13ko:v2 .
```

이후 v2 컨테이너를 별도 포트에서 실행하고 이미지 목록과 실행 중인 컨테이너 목록을 확인한다.

```bash
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
docker image ls wsd13ko
docker ps --filter name=wsd13ko-
```

| 확인 시점 | 기존 A · [18381](http://127.0.0.1:18381/?step=6) | v2 접속 주소 · [18383](http://127.0.0.1:18383/?step=6) |
|---|---|---|
| `index.html` 수정 직후 | `Release v1 is online.` | 연결할 수 없음 |
| v2 이미지 빌드 직후 | `Release v1 is online.` | 연결할 수 없음 |
| v2 컨테이너 실행 후 | `Release v1 is online.` | `Release v2 is online.` |

수정한 `index.html`은 빌드할 때 v2 이미지에 복사된다. 기존 A는 생성 당시의 v1 이미지를 계속 사용하므로, v2 컨테이너를 실행한 뒤에도 A에서는 v1 페이지가 표시된다. 결과를 기록할 때는 브라우저 주소와 표시 문구를 함께 남긴다. [v2 변경 커밋](https://github.com/chaehyeon107/Docker-practice/commit/5d07460ca1da018032e2b788a11891239b6472cd)

### 3-8. 실습 자원 정리

실행 결과와 화면을 기록한 뒤, 실습에서 생성한 컨테이너 3개와 이미지 태그 2개를 제거한다.

```bash
docker stop wsd13ko-a wsd13ko-b wsd13ko-v2
docker rm wsd13ko-a wsd13ko-b wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2

docker ps -a --filter name=wsd13ko-
docker image ls wsd13ko
```

## 4. 실습 안내 및 제출

수업에서 제공한 `Week13_Docker_Lab_KO.html`의 0번 준비부터 7번 정리까지 순서대로 진행한다.

| 항목 | 내용 |
|---|---|
| 제출 마감 | 2026년 12월 6일(일) 23:59, 한국시간 |
| 제출물 | GitHub 저장소 URL, 실습 보고서 PDF |