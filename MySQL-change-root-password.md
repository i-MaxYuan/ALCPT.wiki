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

## Howard version

#### Stop mysql
```bash
mysql.server stop
```

#### Run the server in safe mode
```bash
mysqld_safe --skip-grant-tables &
```

#### Access mysql
```bash
mysql -u root
```

#### Make login root don't need password
```mysql
UPDATE mysql.user SET authentication_string=null WHERE User='root';

FLUSH PRIVILEGES;

exit;
```

#### Reaccess mysql
```bash
mysql -u root
```

#### Set new password
```mysql
ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'yourpassword';

exit;
```

#### Restart your mysql
```bash
mysql.server restart
```

### You can use your new password to login now