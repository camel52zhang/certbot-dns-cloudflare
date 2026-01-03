# certbot-dns-cloudflare
certbot-dns-cloudflare

## 应用certbot-dns-cloudflare
在项目目录创建文件夹
~~~
# 创建文件夹certbot和certbot/letsencrypt
mkdir certbot
cd certbot
mkdir letsencrypt
# 创建文件credentials.ini
nano credentials.ini
# 粘贴下边内容进文件内（注意添你的CF APT token）：
dns_cloudflare_api_token = CF_API_TOKEN_XXXXXXXXXXXXXXXX
~~~
文件credentials.ini授权
~~~
chmod 600 credentials.ini
~~~
回到项目跟目录（certbot同级目录）创建docker-compose.yml
~~~
services:
  certbot:
    image: camel52zhang/certbot-dns-cloudflare:latest
    container_name: camelznav-certbot
    volumes:
      - ./certbot/letsencrypt:/etc/letsencrypt
      - ./certbot/credentials.ini:/credentials.ini:ro
    command: >
      certonly
      --dns-cloudflare
      --dns-cloudflare-credentials /credentials.ini
      --dns-cloudflare-propagation-seconds 30
      -d nav.xiagao.site
      --email eric.zhng@gmail.com
      --agree-tos
      --non-interactive
      --preferred-challenges dns-01
~~~
Cloudflare DNS 生效很快，设置的30 秒通常足够。



[阿里云certbot-dns](https://github.com/camel52zhang/certbot-dns-aliyun)

~~~
camel52zhang/certbot-dns-aliyun:latest
~~~

[腾讯云 certbot-dns](https://github.com/camel52zhang/certbot-dns-tencent)

~~~
camel52zhang/certbot-dns-tencent:latest
~~~

