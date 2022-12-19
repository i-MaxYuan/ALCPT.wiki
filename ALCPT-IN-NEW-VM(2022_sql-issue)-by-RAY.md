https://hackmd.io/@c1fxjZ7TS4KLRIa0IklJUQ/HkG1DI_fs

安裝專案
git clone https://github.com/i-MaxYuan/ALCPT.git

安裝 MySQL 8.0
Step 1 — Installing MySQL
sudo apt update
sudo apt install mysql-server
Step 2 set root passwd
sudo systemctl start mysql.service
sudo mysql_secure_installation
set passwd “1qaz!QAZ”
exit

mysql -u root -p (using passwd 1qaz!QAZ)
SET GLOBAL validate_password.policy=LOW; (lower the passwd sec_level)
ALTER USER ‘root’@‘localhost’ IDENTIFIED WITH mysql_native_password BY ‘alcptalcpt’;
exit

3. 安裝 mysqlclient 所需的 library
sudo apt install python3-dev build-essential
sudo apt install libssl1.1
sudo apt install libssl1.1=1.1.1f-1ubuntu2
sudo apt install libssl-dev
sudo apt install libmysqlclient-dev
pip install mysqlclient

4. 建立 ALCPT 所需資料庫
mysql -u root -p
使用以下命令新增一個 DB

create database alcpt;
在 terminal 中執行以下命令，將測試資料庫 restore

mysql -u root -p alcpt < Dump20221218.sql  #

安裝ALCPT所需LIB
（1）pip install django-simple-captcha
(2) pip install pandas
(3) pip install xlrd
pip install ‘Jinja2<3’
4. 執行python3 [manage.py](http://manage.py/) makemigrations
5.如無錯誤執行python3 [manage.py](http://manage.py/) runserver
6.開啟瀏覽器進入127.0.0.1:8000
Done.

啟動 alcpt 系統
./manage.py migrate
./manage.py runserver 0.0.0.0:8000
使用 browser 確認 alcpt 已可正常執行後，使用 ctrl-c 中止 django server 執行。

安裝 nginx
sudo apt install nginx
安裝完後，ubuntu 會自行啟動 nginx，並綁定 port 80， 可用瀏覽器，或用 curl 查看 localhost 查看 nginx 的歡迎頁面

修改 ALCPT_nginx.conf, 首先，將其中的

upstream django {
server unix:///home/how/ALCPT/ALCPT.sock; # for a file socket
# server 127.0.0.1:8001; # for a web port socket (we’ll use this first)
}
改為

upstream django {
# server unix:///home/how/ALCPT/ALCPT.sock; # for a file socket
server unix:///tmp/ALCPT.sock;
# server 127.0.0.1:8001; # for a web port socket (we’ll use this first)
}
再修改 server block 中 alcpt 所有相關資源及絕對路徑，如server_name, 如為本機則為127.0.0.1, 如有IP, 則設定IP。 還需修改 media, static, 及 Django 相關資源，如

Django media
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
在 /etc/nginx/sites-enabled 中產生連結檔

sudo ln -s /home/“your_home_dir”/ALCPT/ALCPT_nginx.conf /etc/nginx/sites-enabled/ALCPT_nginx.conf (check ALCPT pwd)
重新啟動 nginx

sudo /etc/init.d/nginx restart
10. 安裝 uwsgi
在pipenv環境下安裝uwsgi
pip install uwsgi
修改 ALCPT_uwsgi.ini 其中相關的設定：

chdir = /your/alcpt/root/dir
home = /your/virtualenv/dir
socket = /tmp/ALCPT.sock
chmod-sock = 666 or 664
virtualenv 的位置通常在 your_home_dir/.local/share/virtualenvs/…/, 注意需絕對路徑，不可用 ‘~’ !

socket 位置需與 nginx upstream django 中的 socket 路徑一致，否則 nginx 與 uwsgi 無法使用 socket 通訊。

chmod-sock 則是設定 socket 的使用權限，666 或是 664 看哪個 ok。

安裝中翻英頁面
安裝gettext
sudo apt-get install gettext
執行以下指令，生成.mo檔，即完成中英頁面設定

./manage.py compilemessages
12. 使用 uwsgi 執行 ALCPT-Django
啟動 uwsgi, 並執行 ALCPT

uwsgi --ini ALCPT_uwsgi.ini
使用 browser，瀏覽 localhost 或設定的 IP，確定 ALCPT 可以正常運作！

如何將專案部署在CentOS 7
i-MaxYuan edited this page on 20 Jul 2021 · 1 revision
Pages 16
Find a page…
Home
Achievement
API introduction
Data dictionary
Development tool
Experiments
Model
MySQL change root password
pipenv
Question state
Static plugin version
System Permission Architecture
To Do list
中英語言切換
如何將專案部屬在Ubuntu 20.04
Clone this wiki locally
https://github.com/i-MaxYuan/ALCPT.wiki.git
開始
我們會用uWSGI和nginx的組合來進行部署。

簡答
作業系統目前為CentOS 7.0 64bit

將專案clone下來
安裝python3.8
安裝mysql8.0
安裝pipenv
用pipenv安裝專案所需要的環境
安裝nginx
安裝中翻英的環境
詳解
🌟將專案clone下來
使用以下指令安裝git：

sudo yum install git
如果出現 XXX(使用者名稱) is not in the sudoers file. This incident will be reported. 則需執行以下指令，將使用者加入權限
[xxx@localhost ~] su - (進入root權限)
[root@localhost ~] chmod u+w /etc/sudoers (添加文件編輯權限)
[root@localhost ~] vi /etc/sudoers (編輯文件) 在此文件內找到root ALL=(ALL) ALL此行 在此行下面添加xxx ALL=(ALL) ALL(xxx是指用戶名)，然後保存退出
[root@localhost ~] chmod u-w /etc/sudoers (撤銷文件編輯權限)
[root@localhost ~] exit (退出root權限)
再次執行sudo yum install git即可

在terminal中到想要放置專案的位置輸入git clone https://github.com/i-MaxYuan/ALCPT.git
專案會被打包成一個資料夾，不用擔心。

🌟安裝python3.8
ubuntu參考這裡：https://www.huaweicloud.com/articles/ccfa682329f75fd2c10586cad0664664.html

1.首先安裝需要的相關套件
sudo yum -y update
sudo yum install gcc make cmake zlib-devel bzip2 bzip2-devel readline-devel sqlite sqlite-devel openssl-devel xz xz-devel libffi-devel wget
2.下載python的安裝包 版本號可根據需求替換
wget https://www.python.org/ftp/python/3.8.6/Python-3.8.6.tgz

3.解壓縮下載好的安裝檔
tar xvf Python-3.8.6.tgz

4.進入解壓縮出來的資料夾
cd Python-3.8*/

5.開始安裝
./configure --enable-optimizations
sudo make altinstall
注意：python3.8安裝於/usr/local/bin/中，執行以下指令產生連結

sudo ln -s /usr/local/bin/python3.8 /usr/bin/python3
安裝Python 3.8時，也同時有pip3.8

6.安裝完成後輸入python3.8測試看看是否成功安裝
🌟安裝mysql8.0
ubuntu參考這裡：https://zhuanlan.zhihu.com/p/262721133

1.更新rpm
sudo rpm -Uvh https://dev.mysql.com/get/mysql80-community-release-el7-3.noarch.rpm

2.安裝mysql
sudo yum install mysql-community-server

3.設定mysql
mysql_secure_installation

如果出現Error:Can’t connect to local MySQL server through socket '/var/lib/mysql/mysql.sock’則要先去確認MySQL server是否已啟動(啟動指令:sudo systemctl start mysql)

如果出現Error: Access denied for user ‘root’@‘localhost’ (using password: YES)
以root身分grep ‘password’ /var/log/mysqld.log中，應會有此訊息 A temporary password is generated for root@localhost: …，此訊息顯示系統已自動產生一臨時性密碼，請以此密碼再次登入root
在mysql中使用alter user ‘root’@‘localhost’ identified by ‘1qaz!QAZ’; 設定符合安全要求之密碼
mysql> show variables like ‘validate_password%’;
±-------------------------------------±-------+
| Variable_name | Value |
±-------------------------------------±-------+
| validate_password.check_user_name | ON |
| validate_password.dictionary_file | |
| validate_password.length | 8 |
| validate_password.mixed_case_count | 1 |
| validate_password.number_count | 1 |
| validate_password.policy | MEDIUM |
| validate_password.special_char_count | 1 |
±-------------------------------------±-------+
7 rows in set (0.00 sec)

mysql> set global validate_password.policy=LOW;
Query OK, 0 rows affected (0.00 sec)

ALCPT系統中資料庫使用者為root, 密碼為’alcptalcpt’, 因此，我們要以’alcptalcpt’設定root的密碼
mysql> alter user ‘root’@‘localhost’ identified by ‘alcptalcpt’;
Query OK, 0 rows affected (0.00 sec)
登出再使用新密碼即可

安裝 mysql-community-devel
sudo yum install mysql-community-devel
🌟安裝pipenv
ubuntu要另外裝pip:https://www.delftstack.com/zh-tw/howto/linux/how-to-install-the-pip-package-manager-on-ubuntu/

1.更新pip
pip install -U pip or python3 -m pip install --upgrade pip

2.安裝pipenv
pip install pipenv

🌟用pipenv安裝專案所需要的環境
1.進入專案所在資料夾
cd <your path>/ALCPT

2.安裝套件
pipenv install

🌟安裝Nginx
ubuntu參考這裡:https://oranwind.org/-node-js-ubuntu-shang-nginx-an-zhuang-yu-she-ding/

1.安裝
sudo yum install -y epel-release
sudo yum –y install nginx
2.啟動
sudo systemctl start nginx

🌟安裝中翻英的環境
1.先啟動虛擬環境
pipenv shell
2.進入/ALCPT資料夾中打指令
pip install python-gettext
python [manage.py](http://manage.py/) makemessages -l zh_Hant
django-admin compilemessages
3.create database
輸入mysql -u root -p (進入msql)
mysql>CREATE DATABASE alcpt; (create database)
mysql>exit (退出)
4.啟動專案即可看到中文
python [manage.py](http://manage.py/) runserver

發表於 [ HackMD](https://hackmd.io/)
 17
讚賞 收藏 已訂閱