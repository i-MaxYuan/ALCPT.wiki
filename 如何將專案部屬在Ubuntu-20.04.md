由於Ubuntu 20.04預設安裝中已有Python 3.8, pip及git，因此安裝起來會較CentOS 7方便許多。

### 1. 安裝專案  
```
git clone https://github.com/i-MaxYuan/ALCPT.git   
```
### 2. 安裝MySQL 8.0
```
 wget https://dev.mysql.com/get/mysql-apt-config_0.8.16-1_all.deb   
 sudo dpkg -i mysql-apt-config_0.8.16-1_all.deb   
 sudo apt-get update   
 sudo apt install mysql-client mysql-community-server mysql-server   
 sudo mysql_secure_installation   
 mysql -u root -p
```
密碼相關設定請參照CentOS 7安裝篇
### 3. 安裝pipenv
```
pip install pipenv
python -m pip install --upgrade pip
```
### 4. 安裝mysqlclient所需的library
```
sudo apt install python3-dev build-essential
sudo apt install libssl1.1
sudo apt install libssl1.1=1.1.1f-1ubuntu2
sudo apt install libssl-dev
sudo apt install libmysqlclient-dev
pip install mysqlclient
```
### 5. 使用pipenv安裝alcpt
```
pipenv install
```
### 6. 進入pyenv開發環境
```
pipenv shell
```
### 7. 建立所需資料庫
```
mysql -u root -p
```
使用以下命令新增一DB
```
create database alcpt;
```
在terminal中執行以下命令，將測試資料庫restore
```
mysql -u root -p alcpt < Dump20210315.sql
```
### 8. 啟動alcpt系統
```
./manage.py migrate
./manage.py runserver 0.0.0.0:8000
```
### 9. 安裝uwsgi及nginx
```
sudo apt install nginx
```
安裝完後，ubuntu會自行啟動nginx，並綁定port 80。
可用瀏覽器，或用curl查看localhost查看nginx的歡迎頁面

在pipenv環境下執行
```
pip install uwsgi
```
安裝uwsgi