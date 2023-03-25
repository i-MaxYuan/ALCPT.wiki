# 開始
我們會用uWSGI和nginx的組合來進行部署。<br>
## 簡答
作業系統目前為CentOS 7.0 64bit
1. 將專案clone下來
1. 安裝python3.8
1. 安裝mysql8.0
1. 安裝pipenv
1. 用pipenv安裝專案所需要的環境
1. 安裝nginx
1. 安裝中翻英的環境
## 詳解
### 🌟將專案clone下來
使用以下指令安裝git：
```
sudo yum install git
```
> 如果出現 XXX(使用者名稱) is not in the sudoers file.  This incident will be reported. 則需執行以下指令，將使用者加入權限  
> [xxx@localhost ~] su - (進入root權限)  
> [root@localhost ~] chmod u+w /etc/sudoers (添加文件編輯權限)  
> [root@localhost ~] vi /etc/sudoers (編輯文件) 在此文件內找到root ALL=(ALL) ALL此行 在此行下面添加xxx ALL=(ALL) ALL(xxx是指用戶名)，然後保存退出  
> [root@localhost ~] chmod u-w /etc/sudoers (撤銷文件編輯權限)  
> [root@localhost ~] exit (退出root權限)  
> 再次執行sudo yum install git即可

在terminal中到想要放置專案的位置輸入`git clone https://github.com/i-MaxYuan/ALCPT.git`<br>
專案會被打包成一個資料夾，不用擔心。<br>
### 🌟安裝python3.8
ubuntu參考這裡：https://www.huaweicloud.com/articles/ccfa682329f75fd2c10586cad0664664.html
#### 1.首先安裝需要的相關套件
```
sudo yum -y update
sudo yum install gcc make cmake zlib-devel bzip2 bzip2-devel readline-devel sqlite sqlite-devel openssl-devel xz xz-devel libffi-devel wget
```
#### 2.下載python的安裝包 **版本號可根據需求替換**
`wget https://www.python.org/ftp/python/3.8.6/Python-3.8.6.tgz`
#### 3.解壓縮下載好的安裝檔
`tar xvf Python-3.8.6.tgz`
#### 4.進入解壓縮出來的資料夾
`cd Python-3.8*/`
#### 5.開始安裝
```
./configure --enable-optimizations
sudo make altinstall
```
注意：python3.8安裝於/usr/local/bin/中，執行以下指令產生連結
```
sudo ln -s /usr/local/bin/python3.8 /usr/bin/python3
```
安裝Python 3.8時，也同時有pip3.8
#### 6.安裝完成後輸入python3.8測試看看是否成功安裝
### 🌟安裝mysql8.0
ubuntu參考這裡：https://zhuanlan.zhihu.com/p/262721133
#### 1.更新rpm
`sudo rpm -Uvh https://dev.mysql.com/get/mysql80-community-release-el7-3.noarch.rpm`
#### 2.安裝mysql
`sudo yum install mysql-community-server`
#### 3.設定mysql
`mysql_secure_installation`
> 如果出現Error:Can't connect to local MySQL server through socket '/var/lib/mysql/mysql.sock'則要先去確認MySQL server是否已啟動(啟動指令:sudo systemctl start mysql)

> 如果出現Error: Access denied for user 'root'@'localhost' (using password: YES)  
> 以root身分grep 'password' /var/log/mysqld.log中，應會有此訊息 A temporary password is generated for root@localhost: ...，此訊息顯示系統已自動產生一臨時性密碼，請以此密碼再次登入root  
> 在mysql中使用alter user 'root'@'localhost' identified by '1qaz!QAZ'; 設定符合安全要求之密碼  
> mysql> show variables like 'validate_password%';  
> +--------------------------------------+--------+  
> | Variable_name                        | Value  |  
> +--------------------------------------+--------+  
> | validate_password.check_user_name    | ON     |  
> | validate_password.dictionary_file    |        |  
> | validate_password.length             | 8      |  
> | validate_password.mixed_case_count   | 1      |  
> | validate_password.number_count       | 1      |  
> | validate_password.policy             | MEDIUM |  
> | validate_password.special_char_count | 1      |  
> +--------------------------------------+--------+  
> 7 rows in set (0.00 sec)  
>  
> mysql> set global validate_password.policy=LOW;  
> Query OK, 0 rows affected (0.00 sec)
>
> ALCPT系統中資料庫使用者為root, 密碼為'alcptalcpt', 因此，我們要以'alcptalcpt'設定root的密碼  
> mysql> alter user 'root'@'localhost' identified by 'alcptalcpt';  
> Query OK, 0 rows affected (0.00 sec)  
> 登出再使用新密碼即可
>
#### 安裝 mysql-community-devel
```
sudo yum install mysql-community-devel
```
### 🌟安裝pipenv
ubuntu要另外裝pip:https://www.delftstack.com/zh-tw/howto/linux/how-to-install-the-pip-package-manager-on-ubuntu/
#### 1.更新pip
`pip install -U pip` or
`python3 -m pip install --upgrade pip`
#### 2.安裝pipenv
`pip install pipenv`
### 🌟用pipenv安裝專案所需要的環境
#### 1.進入專案所在資料夾
`cd <your path>/ALCPT`
#### 2.安裝套件
`pipenv install`
### 🌟安裝Nginx
ubuntu參考這裡:https://oranwind.org/-node-js-ubuntu-shang-nginx-an-zhuang-yu-she-ding/
#### 1.安裝
```
sudo yum install -y epel-release
sudo yum –y install nginx
```
#### 2.啟動
`sudo systemctl start nginx`

### 🌟安裝中翻英的環境
#### 1.先啟動虛擬環境
```
pipenv shell
```
#### 2.進入<your path>/ALCPT資料夾中打指令
```
pip install python-gettext
python manage.py makemessages -l zh_Hant
django-admin compilemessages
```
#### 3.create database
```
輸入mysql -u root -p (進入msql) 
mysql>CREATE DATABASE alcpt; (create database)  
mysql>exit (退出)
```
#### 4.啟動專案即可看到中文
```
python manage.py runserver 
```
***
# uWSGI和nginx設定
> https://uwsgi-docs-zh.readthedocs.io/zh_CN/latest/tutorials/Django_and_nginx.html

