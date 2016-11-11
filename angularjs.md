### centos 7 上安装angularjs开发环境
1. 安装nodejs, 直接下载解压安装
2. 安装python , 如果不是minimal一般会自带一个 python 2.7, 不要用3.0+ 部分npm module会出问题
3. 安装karma(angularjs集成测试工具) `npm install -g karma`
4. 安装karma-jasmine `npm install -g karma-jasmine`
5. 安装chrome launcher `npm install -g karma-chrome-launcher `(如果运行不了, 可以考虑用火狐毕竟google不提供centos支持了... `npm install -g karma-firefox-launcher`)
6. 安装chrome 见https://github.com/ptzhuf/wiki/wiki/Linux-centos-7-%E5%AE%9E%E4%BD%93%E6%9C%BA%E5%AE%89%E8%A3%85%E8%AE%B0%E5%BD%95#%E5%AE%89%E8%A3%85chrome
7. 这样就基本完成了 angularjs的开发运行环境.(你还可以下载一个ide)

### angularjs 项目搭建
``` 
├─build
├─src            #源代码
│  ├─app         #应用
│  │  └─async    #模块名称
│  ├─assets      #图标
│  ├─common      #核心功能组件util
│  └─less        #css less
├─test           #测试代码
│  ├─config      #karma配置等
│  ├─e2e         #端到端集成测试
│  ├─unit        #单元测试
│  │  └─async
│  └─vendor      #测试用第三方库
│      └─angular #angularjs的mock包必须和angularjs的版本一样匹配
└─vendor         #第三方库可以放置angularjs, jquery等.
    └─angular    #angularjs库
```
1. 进入`test/config`目录, 执行`karma init karma.config.js`
2. 按照提示创建karma.config.js文件
3. 注意修改karma.config.js文件, 要在files里包含所有需要的js, 按照顺序 'vendor/angular/angularjs_1.4.7_angular.min.js',            'test/vendor/angular/angular-mocks.js', 'src/**/*.js', 'test/unit/**/*.spec.js'
4. 执行`karma start karma.config.js` 就可以自动运行测试代码了. 可以打开 http://localhost:9876 看看karma是否运行成功.在控制台里有提示测试用例的执行状况.

### angular js 上传文件
`bower install angular-file-saver`</br>
js:
```
function Controller(FileSaver, Blob)

            $http({
                url: '/car/api/cars/export',
                method: "GET",
                data: vm.queryData,
                headers: {'Content-Type': 'application/x-www-form-urlencoded'},
                responseType: 'arraybuffer'
            }).success(function (data, status, headers, config) {
                var blob = new Blob([data], {type: "text/csv"});
                FileSaver.saveAs(blob, "1.csv");//[headers('Content-Disposition').replace(/attachment;fileName=/, "")]);
            });
```


