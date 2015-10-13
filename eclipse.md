### 问题：一个比较精简的eclipse其中安装了tomcat、m2e、wtp等插件，却在右键server容器add的时候检查不到工作间中的maven war项目
1. 首先这是由于war项目的.project文件里没有相关的wtp属性，eclipse只通过此文件里的nature来识别项目特性，符合wtp特性的才能被add到server中运行
2. 由于是maven项目，就不要手动添加wtp nature了，直接安装 m2e wtp插件<a href="http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=1789419" title="Drag and drop into a running Eclipse Indigo workspace to install Maven (Java EE) Integration for Eclipse WTP (Luna)">
  <img src="http://marketplace.eclipse.org/sites/all/modules/custom/marketplace/images/installbutton.png"/>
</a>这个安装只能安装到eclipse4.4哦 其他的自行去marketplace找吧，http://download.eclipse.org/m2e-wtp/releases/luna/1.1
3. 安装完成后，右键你的wtp项目 maven-》update project，这样就可以过去了

### svn插件报错Can't find dependent libraries no svnjavahl  in java.library.path
1. 修改Window -> Preferences -> Team -> SVN，将SVN接口的Client修改为SVNKit(Pure JAVA) SVNKit v1.7.9.XXXX选项

### 在eclipse中提示thymeleaf
1. thymeleaf eclipse plugin的github页面 https://github.com/thymeleaf/thymeleaf-extras-eclipse-plugin
2. 在html页面上加上命名空间 `<html xmlns:th="http://www.thymeleaf.org">`