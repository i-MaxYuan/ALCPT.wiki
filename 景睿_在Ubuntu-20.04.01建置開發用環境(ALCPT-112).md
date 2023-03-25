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


