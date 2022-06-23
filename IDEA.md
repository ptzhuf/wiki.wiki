### 如何按照驼峰命名删除或者移动光标
1. 打开plugin
2. 搜索 Camel
3. 修改列表中的所有东西  
```
ctrl delete
ctrl backspace 
ctrl 向右箭头
ctrl shift 向右箭头
ctrl 向左箭头
ctrl shift 向左箭头
```

### linux (ubuntu) 插件路径
```
Syntax
~/.local/share/JetBrains/<product><version>

Example
~/.local/share/JetBrains/IntelliJIdea2022.1
```

### [2021.1]open maven 项目失败 Maven sync fails with 143 error when calling IntelliJ IDEA from command line and passing pom.xml
https://youtrack.jetbrains.com/issue/IDEA-277121
1. 删除掉项目中的.wrapper maven包装器, 这个可能会引起导入问题. (.idea如果有建立也可以一起删除)
2. 重新new -> project from existing sources, 选择pom.xml文件确认打开项目
