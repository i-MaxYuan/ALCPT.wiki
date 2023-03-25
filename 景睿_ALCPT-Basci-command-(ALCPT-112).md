### ALCPT BASCI COMMAND
### sql:
1.login
```
mysql -u root -p (password:alcptalcpt)
```

2.restore dump files (Dump20230213.sql)
```
mysql -u root -p alcpt < [Dumpfile_name]
```
3.dump db
```
mysqldump -u root -p alcpt > "Dumpfile_name.sql"
```

4.basic command (when logged in)
```
use [db_name]  使用某DB
drop database [db_name] 刪除某DB
create database [db_name] 創建某DB
SHOW TABLES; 查看所有表
```

### git: https://www.edureka.co/blog/git-commands-with-example/

1.access token and branch 

https://github.com/i-MaxYuan/ALCPT/wiki/%E4%B8%8A%E5%82%B3%E6%96%B0%E5%88%86%E6%94%AF-Setup-access-token-(ALCPT-112)

2.basic commands (use VSCode terminal)
```
git config
Usage: git config –global user.name “[name]”
Usage: git config –global user.email “[email address]”  
```    
```
git fetch 抓取遠端git資料
git checkout "branch_name" 跳至某分支
git pull 抓取該分支之資料
git status 查詢概況
git add . 加入所有資料至git追蹤
git commit -m "[your commit message]" 提交新進度，包含進度信息
git branch "your new branch_name" 建立新分支
git push origin "your branch name" 上傳新版本到遠端git
```