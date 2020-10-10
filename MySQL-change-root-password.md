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

### Other Problems with mysql
https://www.mmbyte.com/article/45016.html

`import pymysql
pymysql.install_as_MySQLdb()`