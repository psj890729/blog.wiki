## 알아보기
### 알아두어야 할 지식
- 인프라
- 네트워크
- 하드웨어
- OS(Linux)
- 미들웨어
- 인프라 구성/관리

### 컨테이너 가상화 기술과 Docker
- 가상화 기술/역사 : 호스트 가상화, 하이퍼바이저 가상화, 컨테이너 가상화
- Docker 특징 : 이식성, 상호운용성, 
- Docker 기본 기능 : Docker 이미지 생성, Docker 컨테이너 동작, Docker 이미지 공개/공유, 
- Docker 컴포넌트
  - Docker Engine(Docker의 코어 기능) : Docker 이미지 생성과 컴포넌트 구동 등을 위한 Docker 코어 기능이다. Docker 커맨드 실행 및 Dockerfile을 통한 이미지 생성 등을 수행한다.
  - Docker Kitematic(Docker의 GUI 툴) : Docker 이미지 생성과 컴포넌트 구동 등을 위한 Docker의 GUI 툴이다.
  - Docker Registry(이미지 공개 및 공유) : 컨테이너 기반이 되는 Docker 이미지를 공개 및 공유하기 위한 레지스트리 기능이다. Docker 공식 레지스트리 서비스인 Docker Hub
  - Docker Compose(여러 컨테이너를 통합 관리) : 여러 컨테이너의 구성 정보를 코드로 정의하고 커맨드를 통해 애플리케이션 실행 환경을 구성하는 컨테이너 통합 관리 툴이다.
  - Docker Machine(Docker 실행 환경 구축) : 로컬 호스트용인 VertualBox를 시작으로 Amazone Web Services EC2와 DigitalOcean, SoftLayer 등 클라우드 환경에 Docker 실행 환경을 커맨드로 자동 생성하기 위한 툴이다.
  - Docker Swarm(클러스터 관리) : Docker Swarm은 여러 Docker 호스트를 클러스터화하기 위한 툴이다. Manager는 클러스터 관리와 API를 제공하며 Node는 Docker 컨테이너를 실행한다.
- Docker 동작 구조 : 컨테이너 구분, 리소스 관리, 네트워크 구성, 이미지 데이터 관리

### Docker 기본 커맨드
- Docker 이미지 실행 : docker pull(이미지 다운로드), docker images(이미지 목록 출력), docker inspect(이미지 세부 정보 확인), docker tag(이미지 태그 설정), docker search(이미지 검색), docker rmi(이미지 삭제), docker login, docker push, docker logout
- Docker 컨테이너 생성/구동/중지 : docker create(컨테이너 생성), docker run(컨테이너 생성 및 구동), docker start(컨테이너 구동), docker stop(컨테이너 중지), docker rm(컨테이너 삭제), docker ps(컨테이너 목록 확인), docker stats(컨테이너 구동 확인), docker restart(컨테이너 재시작), docker pause(컨테이너 일시정지), docker unpause(컨테이너 재시작)
```
#컨테이너 생성 옵션
-a, -attach=[STDIN|STDOUT|STDERR] # 표준 입력|표준 출력|표준 에러 출력
--cidfile="filename" # 컨테이너 ID를 파일로 출력
-d, --detach=false # 컨테이너를 생성하여 백그라운드에서 실행
-i, --interactive=false # 컨테이너 표준 입력 열기
-t, --tty=false # tty(단말 디바이스)를 사용
--name # 컨테이너명
-u, --user="username" # 사용자명 입력
--restart=[no|on-failure|on-failure:횟수n|always] # 커맨드 실행 결과에 따라 재기동
--rm # 커맨드 실행 완료 후 컨테이너 자동 삭제
--add-host=[호스트명:IP Address] # 컨테이너의 /etc/hosts에 호스트명과 IP Address를 설정
--dns=[IP Address] # DNS 서버의 IP Address를 설정
-- expose=[포트 번호] # 포트 번호 할당
--mac-address=[MAC Address] # 컨테이너의 MAC Address 설정
--net=[bridge|none|container:<nameId>|host] # 컨테이너의 네트워크 설정
-h, --hostname="hostname" # 컨테이너의 호스트명 설정
-P, --publish-all=[true|false] # 임의의 포트를 컨테이너에 할당
-p [호스트 포트 번호]:[컨테이너 포트 번호] # 호스트와 컨테이너의 포트를 매핑
--link=[컨테이너명:alias] # 다른 컨테이너에서 액세스 시 이름 설정
-c, --cpu-share=0 # CPU 리소스 분배
-m, --memory=[메모리 사용량] # 메모리 사용량 제한(단위는 b,k, m, g 등)
-v, --volume=[호스트 디렉터리]:[컨테이너 디렉터리] # 호스트와 컨테이너의 디렉터리 공유
-e, --env=[환경변수] # 환경변수 설정
--env-file=[파일명] # 파일에서 환경변수 설정
--privileged=[true|false] # privileged 모드에서 구동(호스트 커널 기능도 사용 가능)
--read-only=[true|false] # 컨테이너의 파일 시스템을 read-only로 설정
-w, --workdir=[경로] # 컨테이너의 작업 디렉터리를 설정
```
- Docker 컨테이너 사용 : docker attach(컨테이너 접속), docker exec(컨테이너의 프로세스 실행), docker top(컨테이너의 프로세스 확인), docker port(컨테이너의 포트 상태 확인), docker rename(컨테이너명 변경), docker cp(컨테이너 내에서 파일 복사) , docker diff(컨테이너 내에서 파일 변경 이력 확인)
- Docker 정보 확인 : docker version, docker info
- 컨테이너에서 이미지 생성 : docker commit(컨테이너에서 이미지 생성), docker export(컨테이너를 tar 파일로 저장), docker import(tar 파일에서 이미지 생성), docker save(이미지 저장), docker load(이미지로 되돌리기)

### Dockerfile로 서버 구축
- Dockerfile 기본 : docker는 코드로 인프라 구성하는 기능, 구성 방법을 저장해둔 파일을 Dockerfile이라고 한다.
- Dockerfile 용도 : 이미지, 커맨드, 환경변수, 데몬실행
- 커맨드 및 데몬 실행 : RUN, CMD, ENTRYPOINT, ONBUILD
- 환경 및 네트워크 설정 : ENV, WORKDIR, USER, LABEL, EXPOSE
- 파일 시스템 설정 : ADD, COPY, VOLUME



## 사용해보기

### mac에서 docker 사용 가이드 문서
https://docs.docker.com/docker-for-mac/


### mac에 docker 설치
- 도커 가입
- 다운로드
- docker 실행 후 터미널에서 docker version 실행해서 설치되었는지 확인하기

### docker 명령어
```
$ docker run {image...}
# docker 실행하기

$ docker ps
# docker 목록 확인

$ docker stop ${TENSORFLOW_CONTAINER_ID}
# docker 정지

$ docker rm [OPTIONS] CONTAINER [CONTAINER...]
# docker container 제거

$ docker images
# image 목록 확인하기

$ docker pull ubuntu:14.04
# image 다운로드

$ docker rmi [OPTIONS] IMAGE [IMAGE...]
# image 삭제

$ docker logs [OPTIONS] CONTAINER
# container log 보기

$ docker exec [OPTIONS] CONTAINER COMMAND [ARG...]
# container 명령어 실행

# container update
# pull -> stop -> rm -> run
```


### docker run
```
docker run -i -t --name "test" --add-host=hostname:0.0.0.0 centos:7 /bin/bash
# -i 컨테이너 표준 입력 열기
# -t tty(단말 디바이스)를 사용
# --name 컨테이너 이름
# -d 백그라운드 실행
```


### image 만들기 

...


