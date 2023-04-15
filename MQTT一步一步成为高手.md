获取 Docker 镜像

docker pull emqx/emqx:5.0.22

启动 Docker 容器

docker run -d --name emqx -p 1883:1883 -p 8083:8083 -p 8084:8084 -p 8883:8883 -p 18083:18083 emqx/emqx:5.0.22

配置 EMQX Apt 源

curl -s https://assets.emqx.com/scripts/install-emqx-deb.sh | sudo bash

安装 EMQX

sudo apt-get install emqx

启动 EMQX

sudo systemctl start emqx

运行此命令前，请确保 [Docker (opens new window)](https://www.docker.com/)已安装且已启动。

docker run -d --name emqx -p 1883:1883 -p 8083:8083 -p 8084:8084 -p 8883:8883 -p 18083:18083 emqx/emqx:latest

前置准备

测试连接之前，应首先获取：

服务器地址：通常是您的服务器 IP 地址；
端口信息：可在 EMQX Dashboard 功能配置的监听器部分获取。