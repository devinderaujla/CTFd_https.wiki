Welcome to the CTFd_https wiki!


I had success by installing it on Debian 12.5 x64 

Make sure sudo git curl docker docker.io docker-compose (1.9 or higher) is installed

1. All same except changed mount from single file to the whole folder in ./conf/nginx
2. Also disabled port 80 and enabled port 443 only
3. Create new certs in the folder ./conf/nginx/cert/   (inspired from https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-nginx-in-ubuntu-16-04)
   * cd CTFd_https
   * sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ./conf/nginx/cert/nginx-selfsigned.key -out ./conf/nginx/cert/nginx-selfsigned.crt
   * sudo openssl dhparam -out ./conf/nginx/cert/dhparam.pem 2048

cd ctfd_https

Edit the docker-compose.yml file to change worker number = 4

add random number file: head -c 64 /dev/urandom > .ctfd_secret_key

Now launch: sudo docker-compose -up
