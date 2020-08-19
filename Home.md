Welcome to the mysql_docker-compose wiki!
>
way to start mysql
>
git clone https://github.com/yangyuanpeng525/mysql_docker-compose.git
>
cd mysql_docker-compose
>
docker network create mysql-net
>
mv mysql-docker-compose.yml docker-compose.yml 
>
docker-compose up -d
>
docker-compose ps
>
ss -autnlp | grep 3306
>
#登录密码admin123,修改密码见docker-compose.yml 文件