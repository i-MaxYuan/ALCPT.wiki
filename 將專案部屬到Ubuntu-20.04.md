1. 安裝
git clone https://github.com/i-MaxYuan/ALCPT.git

 2441  wget https://dev.mysql.com/get/mysql-apt-config_0.8.16-1_all.deb
 2442  sudo dpkg -i mysql-apt-config_0.8.16-1_all.deb
 2443  sudo apt-get update
 2444  sudo apt install mysql-client mysql-community-server mysql-server
 2445  sudo mysql_secure_installation
 2446  mysql -u root -p

2450  pip install pipenv
2452  python -m pip install --upgrade pip

2458  sudo apt install python3-dev build-essential
 2459  sudo apt install libssl1.1
 2460  sudo apt install libssl1.1=1.1.1f-1ubuntu2
 2461  sudo apt install libssl-dev
 2462  sudo apt install libmysqlclient-dev
 2463  pip install mysqlclient
 2464  pipenv install

2465  pipenv shell
 2466  ls
 2467  python manage.py runserver
 2468  mysql -u root -p
 2469  ls
 2470  mysql -u root -p alcpt < Dump20210315.sql
 2473  ./manage.py migrate
 2474  ./manage.py runserver

