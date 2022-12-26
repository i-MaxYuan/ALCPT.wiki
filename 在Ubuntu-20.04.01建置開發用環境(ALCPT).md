# DJANGO INSTALL



1. 安裝專案
git clone https://github.com/i-MaxYuan/ALCPT.git
2. 安裝 MySQL 8.0
Step 1 — Installing MySQL
sudo apt update
sudo apt install mysql-server

Step 2 set root passwd
sudo systemctl start mysql.service
sudo mysql 
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'alcptalcpt';
CTRL+D (exit)

mysql -u root -p (using passwd alcptalcpt)
CREATE DATABASE alcpt;
exit

3. 建立 ALCPT 所需資料庫
mysql -u root -p
使用以下命令新增一個 DB
CREATE DATABASE alcpt;
在 terminal 中執行以下命令，將測試資料庫 restore
mysql -u root -p alcpt < "Dump20221218.sql"
4. 安裝 mysqlclient 所需的 library
sudo apt install python3-dev build-essential
sudo apt install libssl-dev
sudo apt install libmysqlclient-dev
pip install mysqlclient


安裝django 3.2
pip install django==3.2
安裝ALCPT所需LIB
pip install django-simple-captcha
pip install django_plotly_dash
pip install django_crontab
pip install django-dbbackup
pip install -e git+https://github.com/mjs7231/django-dbbackup.git#egg=django-dbbackup
pip install pandas
pip install xlrd
pip install 'Jinja2<3'
pip install markupsafe==2.0.1
4. 執行python3 manage.py makemigrations
5.如無錯誤執行python3 manage.py runserver
6.開啟瀏覽器進入127.0.0.1:8000
Done.

8. 啟動 alcpt 系統
./manage.py migrate
./manage.py runserver 0.0.0.0:8000
使用 browser 確認 alcpt 已可正常執行後，使用 ctrl-c 中止 django server 執行。


https://hackmd.io/@c1fxjZ7TS4KLRIa0IklJUQ/HkG1DI_fs






