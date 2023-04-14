系统版本：Linux Ubuntu 20.04 X86 64 Minimal Latest V2


sudo su    提升权限


apt-get update  升级


curl -sSL https://get.docker.com | sh   安装库


docker pull emqx/emqx   mqtt开源库


docker run -d --name emqx -p 18083:18083 -p 1883:1883 emqx/emqx:latest   启动mqtt
