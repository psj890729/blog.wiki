### 참고
https://about.gitlab.com/installation/#centos-7

### git 
```
yum install git
git --version
```


### 서버 세팅
```
sudo yum install -y curl policycoreutils-python openssh-server
sudo systemctl enable sshd
sudo systemctl start sshd
sudo firewall-cmd --permanent --add-service=http
sudo systemctl reload firewalld

sudo yum install postfix
sudo systemctl enable postfix
sudo systemctl start postfix


```


```
curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ee/script.rpm.sh | sudo bash
# sudo EXTERNAL_URL="http://gitlab.example.com" yum install -y gitlab-ee
sudo yum install -y gitlab-ee
cd /etc/gitlab
vi gitlab.rb

# external_url=값 변경(포트번호까지)
# unicorn port번호 바꿔야 함

gitlab-ctl reconfigure
# gitlab-ctl restart

```

https://stackoverflow.com/questions/33254100/502-whoops-gitlab-is-taking-too-much-time-to-respond


### scp 파일 전송
```
# 로컬 -> 원격
# scp [옵션] [원본 경로 및 파일] [계정명]@[원격지IP주소]:[전송할 경로]
scp -i pemfile 전송할file root@host:/etc/...
```

### runner server 접속
```
ssh -i pemfile 192....
```

### 세팅
```
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.rpm.sh | sudo bash
sudo yum -y install gitlab-runner
gitlab-runner register
# url, token, ... 입력

```


### gitlab ci 확인
gitlab runner를 등록한 project나 group ci/cd 환경설정에서 러너가 등록되었는지 확인한다.

