sudo su
apt-get update
curl -ssl https://get.docker.com | sh
dock pull emqx/emqx
dock run -d --name emqx -p 18083:18083 -p 1883:1883 emqx/emqx:latest
