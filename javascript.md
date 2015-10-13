### ajax怎么提交带文件的表单
在form中有一个input是file的, 获取出来后放入formData即可. ajax中注意告诉jquery processData与 contentType都要设置成false, 无需jquery处理
```
var formData = new FormData();
formData.append("logo", document.getElementById("fileUpload")); // 或者用jquery $("#fileUpload")[0].files[0]
formData.append("name", "f3");
formData.append("status", 1);
$.ajax({url:"http://localhost:8080/admin/companies", type:"POST", data: formData, processData: false, contentType: false, success: function(data){console.log(data)}})
```

参考 https://developer.mozilla.org/zh-CN/docs/Web/Guide/Using_FormData_Objects