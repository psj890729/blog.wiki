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

