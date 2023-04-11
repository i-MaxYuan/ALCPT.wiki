### 1. 安裝專案
```
git clone https://github.com/i-MaxYuan/ALCPT.git
```

### 2. 建置 MySQL
Step 1 — Installing MySQL
```
sudo apt update
sudo apt install mysql-server
```
Step 2 set root passwd
```
sudo systemctl start mysql.service
sudo mysql 
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'alcptalcpt';
```
CTRL+D (exit)

Step 3 create database alcpt
```
mysql -u root -p (using passwd alcptalcpt)
CREATE DATABASE alcpt;
```
exit

Step 4 在GIT下來的ALCPT目錄下 terminal 中執行以下命令，將測試資料庫 restore
```
mysql -u root -p alcpt < "Dump20221218.sql" (需更改為目錄下sql檔之檔名)
```
### 3. 安裝 mysqlclient 所需的 library
```
sudo apt install python3-dev build-essential
sudo apt install libssl-dev
sudo apt install libmysqlclient-dev
pip install mysqlclient
```
### 4.安裝django 3.2
```
pip install django==3.2
```
安裝ALCPT所需library
```
pip install django-simple-captcha
pip install django_plotly_dash
pip install django_crontab
pip install django-dbbackup
pip install pandas
pip install xlrd
pip install 'Jinja2<3'
pip install markupsafe==2.0.1
```
### 5. 整合DB
```
python3 manage.py makemigrations
python3 manage.py migrate
```
### 6.如無錯誤執行
```
python3 manage.py runserver
```


### 7.開啟瀏覽器進入127.0.0.1:8000
使用 browser 確認 alcpt 已可正常執行後，使用 ctrl-c 中止 django server 執行。
Done.

### 安裝中翻英頁面
安裝gettext
```
sudo apt-get install gettext
```
Django執行以下指令，生成.mo檔，即完成中英頁面設定
```
./manage.py compilemessages
```

Install Mysql workbench
https://dev.to/gsudarshan/how-to-install-mysql-and-workbench-on-ubuntu-20-04-localhost-5828

allow workbench to connect
sudo snap connect mysql-workbench-community:password-manager-service :password-manager-service


### 9. 安裝 nginx
```
sudo apt install nginx
```
安裝完後，ubuntu 會自行啟動 nginx，並綁定 port 80，
可用瀏覽器，或用 curl 查看 localhost 查看 nginx 的歡迎頁面

修改 ALCPT_nginx.conf, 首先，將其中的
```
upstream django {
    server unix:///home/how/ALCPT/ALCPT.sock; # for a file socket
    # server 127.0.0.1:8001; # for a web port socket (we'll use this first)
}
```
改為
```
upstream django {
    # server unix:///home/how/ALCPT/ALCPT.sock; # for a file socket
    server unix:///tmp/ALCPT.sock;
    # server 127.0.0.1:8001; # for a web port socket (we'll use this first)
}
```
再修改 server block 中 alcpt 所有相關資源及絕對路徑，如server_name,  如為本機則為127.0.0.1, 如有IP, 則設定IP。
還需修改 media, static, 及 Django 相關資源，如
```
   # Django media
    location /media  {
        alias /home/max/ALCPT/media;  # your Django project's media files - amend as required
    }

    location /static {
        alias /home/max/ALCPT/static; # your Django project's static files - amend as required
    }

    # Finally, send all non-media requests to the Django server.
    location / {
        uwsgi_pass  django;
        include     /home/max/ALCPT/uwsgi_params; # the uwsgi_params file you installed
    }
```
在 /etc/nginx/sites-enabled 中產生連結檔
```
sudo ln -s /home/your_home_dir/ALCPT/ALCPT_nginx.conf /etc/nginx/sites-enabled/ALCPT_nginx.conf
```
重新啟動 nginx
```
sudo /etc/init.d/nginx restart
```
### 10. 安裝 uwsgi

在pipenv環境下安裝uwsgi

```
pip install uwsgi
```
修改 ALCPT_uwsgi.ini 其中相關的設定：
```
chdir = /your/alcpt/root/dir
home = /your/virtualenv/dir
socket = /tmp/ALCPT.sock
chmod-sock = 666 or 664
```
virtualenv 的位置通常在 your_home_dir/.local/share/virtualenvs/.../, 注意需絕對路徑，不可用 '~' !

socket 位置需與 nginx upstream django 中的 socket 路徑一致，否則 nginx 與 uwsgi 無法使用 socket 通訊。

chmod-sock 則是設定 socket 的使用權限，666 或是 664 看哪個 ok。

### 11. 安裝中翻英頁面

安裝gettext
```
sudo apt-get install gettext
```
執行以下指令，生成.mo檔，即完成中英頁面設定
```
./manage.py compilemessages
```

### 12. 使用 uwsgi 執行 ALCPT-Django

啟動 uwsgi, 並執行 ALCPT
```
uwsgi --ini ALCPT_uwsgi.ini
```
使用 browser，瀏覽 localhost 或設定的 IP，確定 ALCPT 可以正常運作！