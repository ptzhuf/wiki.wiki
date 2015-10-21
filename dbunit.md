### dbunit执行DELETE_ALL或者truncate的时候报错外键约束删除失败delete a foreign key constraint fails
修改dataSet.xml文件, 将涉及到的table都加进去, 将被引用最多的表放在第一行即可
```
<?xml version="1.0" encoding="UTF-8"?>
<dataset>
	<user id="1" />
	<app />
	<domain />
	<field />
	<module />
	<page />
	<query_field />
	<query_type />
</dataset>
```