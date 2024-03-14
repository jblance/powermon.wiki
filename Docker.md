# Installing Docker on pi raspberry pi #
__on a fresh raspbian lite install__
* install git `sudo apt-get install git`
* install docker `curl -fsSL https://get.docker.com -o get-docker.sh` and then `sudo sh get-docker.sh`
* allow current user to run containers `sudo usermod -aG docker [user_name]`

# Run powermon in docker (using docker hub image)
- assuming docker is installed (otherwise see previous section)
- pull image
`$ docker pull jblance/powermon`
```
Using default tag: latest
latest: Pulling from jblance/mppsolar
f03b40093957: Already exists 
05c2151a829c: Already exists 
413e4e4760ae: Already exists 
92ec8b395aa1: Already exists 
295d2f1818b0: Already exists 
7f5a0b1f1088: Already exists 
Digest: sha256:a2861b484549d3351adc69b84251a75386033dc4fb88f57c94c018d8db569ac1
Status: Downloaded newer image for jblance/mppsolar:latest
docker.io/jblance/mppsolar:latest
```
`$ docker images`
```
REPOSITORY         TAG       IMAGE ID       CREATED          SIZE
jblance/mppsolar   latest    56784f786abf   58 minutes ago   151MB
```
- if wanted, add a simpler tag (for easier running) `$ docker tag jblance/mppsolar mpp`
```
REPOSITORY         TAG       IMAGE ID       CREATED             SIZE
jblance/mppsolar   latest    56784f786abf   About an hour ago   151MB
mpp                latest    56784f786abf   About an hour ago   151MB
```
- run a test command `$ docker run --rm mpp mpp-solar -v`
```
Solar Device Command Utility, version: 0.15.59
```

# Run development code in docker
* clone git repo
  * ensure you have setup ssh key for git https://docs.github.com/en/authentication/connecting-to-github-with-ssh
  * clone repo `git clone git@github.com:jblance/mpp-solar.git`
* create Dockerfile as below
```Dockerfile
FROM python:slim

COPY ./mpp-solar /mpp-solar/
RUN pip install -e /mpp-solar/
```
should have:
```bash
~ $ ls -l
-rw-r--r--  1 pi pi   84 May 18 15:16 Dockerfile
drwxr-xr-x 12 pi pi 4096 May 17 10:00 mpp-solar  
```

- build an image and tag it
  - `$ docker build -t mp .`
- then commands can be run against it
  - `$ docker run --rm mp powermon -C /mpp-solar/powermon/config/min.yaml`
  - `$ docker run --rm --device=/dev/hidraw0 mp mpp-solar -p /dev/hidraw0 -P pi30max -c QPI`

# running a simple mqtt container
`docker run --rm  --network=host -v ./docker/mosquitto/config:/mosquitto/config eclipse-mosquitto`

