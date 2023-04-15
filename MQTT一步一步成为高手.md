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

