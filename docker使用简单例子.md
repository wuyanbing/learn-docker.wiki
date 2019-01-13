# Dockerfile
* 首先建立一个名为Dockerfile的文件，它定义了容器需要的镜像文件，以及要执行什么操作，代码入口文件等等。
* 下面是一个python程序的容器环境：
```
# Use an official Python runtime as a parent image
FROM python:2.7-slim

# Set the working directory to /app
WORKDIR /app

# Copy the current directory contents into the container at /app
COPY . /app

# Install any needed packages specified in requirements.txt
RUN pip install --trusted-host pypi.python.org -r requirements.txt

# Make port 80 available to the world outside this container
EXPOSE 80

# Define environment variable
ENV NAME World

# Run app.py when the container launches
CMD ["python", "app.py"]
```
* 这个文件定义好之后，就可以执行 ``` docker build --tag friendlyname .  ``` 生成image
* 生成image之后，就可以跑了。``` docker run [-d] -p 4000:80 friendlyname ```
* 想要停止容器也容易：``` docker container stop containerID```