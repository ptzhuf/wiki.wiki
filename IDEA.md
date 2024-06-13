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

### idea win11 ctrl shift f 失效
1. 语言和区域选项 → 语言 → 中文(简体, 中国)旁边的三个点点点 → 语言选项 → 键盘 → 微软拼音 旁边三个 点点点 → 键盘选项 → 按键
2. 热键 关闭 简体/繁体中文输入切换

### idea shift f6 重命名失效
参考 `https://blog.csdn.net/qq_21743519/article/details/137511738`
1. 使用旧版微软拼音,开启兼容开关即可使用旧版
2. 使用三方输入法
3. 增加一种输入法语言,比如美国英语, 这样在使用idea的时候就可以切换成英语, 这个状态下不占用shift f6