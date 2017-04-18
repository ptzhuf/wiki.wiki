### yo 文件名、目录名或卷标语法不正确
修改 window的 path配置. 把C:\Users\win7\AppData\Local\Yarn\config\global\node_modules\.bin 加到
D:\Program Files\nodejs\; nodejs的path前面, 这样才能正确识别到正确的 yo.cmd.

~\\AppData\Local\Yarn\config\global\node_modules\.bin下的yo.cmd是正确的

### yarn 常用指令
```
yarn cache ls
```
Yarn 保存每个包到你文件系统上用户目录里一个全局缓存里面。yarn cache ls 会列印出每个缓存了的包。

```
yarn cache dir
```

运行 yarn cache dir 会打印出当前的 yarn 全局缓存在哪里。

```
yarn cache clean
```

运行这个命令会清除本地缓存。下次运行 yarn 或 yarn install 将会重新占用缓存。

### 改变 yarn 缓存路径

设置 cache-folder 来配置缓存目录。

```
yarn config set cache-folder <path>
```
你也可以用 --cache-folder 标志指定缓存目录：

```
yarn <command> --cache-folder <path>
```