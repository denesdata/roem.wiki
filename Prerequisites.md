# Background
The __🇷🇴💹📉📊 COVID-19 - Romanian Economic Impact Monitor__ is built using only open source technologies. You can recreate your own environment by following the instructions below. 
- The development environment has been tested on Ubuntu running on a `t2.micro` server on [AWS](https://aws.amazon.com/)
- The dashboard is built as a set of micro-services running in Docker. The environment should work the same way on Windows Linux and Mac, provided that your [Docker is set up correctly](https://docs.docker.com/get-docker/).
- You will need a terminal - not an issue for Mac/Linu. Under Windows preferably use PowerShell. If working with a cloud server under Windows, I suggest using [SmarTTY](https://sysprogs.com/SmarTTY/download/).
# Hosting
Unless you are just testing everything locally on your `localhost`, this project will require access to a DNS. I used GitHub pages routed through [Cloudflare](https://cloudflare.com/). Through the project setup tutorial, I will use `myserv.er` consistently as the demo domain. Replace this with yours. On the DNS settings of your registry you will need to set up 4 `A` type entries pointing to the IP address of your server:
- grafana.myserv.er
- jupyter.myserv.er
- html.myserv.er
- monitor.myserv.er  

You will also need ports 22 (for SSH), 80 (for HTTP) and 443 (for HTTPS) open on your server.
# Docker
To set up docker on a freshly started Ubuntu on AWS, follow these steps:
```
sudo bash
 
apt-get update
 
apt-get upgrade
 
apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
 
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
 
add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
   
apt-get update
 
apt-get install docker-ce docker-ce-cli containerd.io
 
docker run hello-world
 
docker ps
```
🎉 Congratulations! You're ready.
