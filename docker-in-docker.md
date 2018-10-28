http://jpetazzo.github.io/2015/09/03/do-not-use-docker-in-docker-for-ci/


https://github.com/jpetazzo/dind

```
git clone https://github.com/jpetazzo/dind.git
cd dind
docker build --tag dind .
docker run -t -i --privileged dind
```


- gitlab runner config 변경 https://docs.gitlab.com/runner/configuration/advanced-configuration.html
- gitlab runner privileged mode https://docs.gitlab.com/runner/executors/docker.html#the-privileged-mode
