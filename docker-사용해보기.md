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