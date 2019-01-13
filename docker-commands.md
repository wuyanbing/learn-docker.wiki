## docker 命令
安装完成docker之后，就可以输入命令进行玩耍了。
主要命令有：
1. 列出Docker CLI 命令
```
docker 
docker container --help
```
2. 显示Docker版本和基本信息
```
docker --version
docker version
docker info
```
3. Execute Docker image
```
docker run hello-world
```
4. List Docker images
```
docker image ls
```
5. List Docker containers (running,all,all in quiet mode)
```
docker container ls
docker container ls --all
docker container ls -aq
