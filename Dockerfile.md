### Dockerfile 설명
- docker는 코드로 인프라를 구성할 수 있는 기능을 갖고 있음. 인프라의 구성 방법을 저장해둔 파일을 Dockerfile 이라고 한다.
- 기반이 되는 docker 이미지
- docker 컨테이너 안에서 실행되는 커맨드
- 환경변수 등의 설정
- docker 컨테이너 안에서 이루어지는 데몬 실행

### Dockerfile 명령어
- FROM 베이스 이미지 지정
- MAINTAINER 생성자
- RUN 커맨드 실행
- CMD 데몬 실행
- LABEL 라벨 설정
- EXPOSE 포트 export
- ENV 환경변수 설정
- ADD 파일 및 디렉터리 추가
- COPY 파일 복사
- VOLUME 볼륨 마운트
- ENTRYPOINT 데몬 실행
- USER 사용자 설정
- WORKDIR 작업 디렉터리 지정
- ONBUILD build 완료 후 실행될 명령어 


### FROM
```
FROM [이미지명] #태그명 생략하면 최신버전 
FROM [이미지명]:[태그명]
FROM [이미지명]@[Digest]

# CentOS
FROM centos:centos7
```


### ex
```
FROM centos:latest
RUN yum install -y httpd
COPY index.html /var/www/html/
CMD ["/usr/sbin/httpd", "-D", "FOREGROUND"] # apache 구동
```



