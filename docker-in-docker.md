http://jpetazzo.github.io/2015/09/03/do-not-use-docker-in-docker-for-ci/


https://github.com/jpetazzo/dind

```
git clone https://github.com/jpetazzo/dind.git
cd dind
docker build --tag dind .
docker run -t -i --privileged dind
```
