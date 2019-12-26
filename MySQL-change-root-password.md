1. sudo /usr/local/mysql/support-files/mysql.server stop `Turn off MySQL`
1. cd /usr/local/mysql/bin/ `Into the mysql directory`
1. sudo su `Into the superuser do`
1. ./mysqld_safe --skip-grant-tables & `Turn on mysql in safe mode`
1. ./mysql `Enter the mysql command line`
1. use mysql; `Start resetting password`
1. update user set authentication_string=''  where user='root'; `Clear previous password`
1. flush privileges; `Refresh`
1. ALTER user 'root'@'localhost' IDENTIFIED BY 'newpassword'; `Set new password`
1. flush privileges; `Refresh`
1. quit; `quit`
1. exit; `quit`
1. sudo /usr/local/mysql/support-files/mysql.server start `Turn on MySQL`