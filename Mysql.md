some tools use the **Mysql sql** driver for Java (mysql-jdbc)

Download it from http://www.oracle.com/technetwork/developer-tools/sql-developer/thirdparty-095608.html

Edit the file **build.properties** and set the property mysql.jar to the mysql-connector.jar. For example:
```
(...)
mysql.jar=/home/lindenb/package/mysql-connector.jar
(...)
```