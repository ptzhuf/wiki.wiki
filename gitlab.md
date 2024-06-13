### 默认用户名密码
1. 默认配置的用户名： admin@local.host 新的版本改成root了 密码：5iveL!fe

### bitnami安装后如何启动
1. ./ctlscript.sh start

### gitlab 官网安装
<code>
* sudo yum install openssh-server
* sudo yum install postfix
* sudo service postfix start
* sudo chkconfig postfix on 
* sudo rpm -i gitlab-7.4.3_omnibus.1-1.el6.x86_64.rpm

* sudo gitlab-ctl reconfigure
* sudo lokkit -s http -s ssh
</code>

Browse to the hostname and login 
Username: root 
Password: 5iveL!fe

### gitlab 调用user api创建用户如何跳过email认证（即使不认证其实在本地也是可以使用git的）
1. 找到api users.rb的路径→/opt/gitlab/embedded/service/gitlab-rails/lib/api/users.rb
2. 找到create user 功能里的 if user.save!
3. 在其上一行加上user.skip_confirmation!
4. 重启 gitlab-ctl restart, 因为文件在lib下所以修改这里的ruby文件是需要重启服务器的

### gitlab 修改返回的域名或者ip
1. vi /etc/gitlab/gitlab.rb
2. 修改里面的external_url "http://gitlab.example.com"
3. gitlab-ctl reconfigure

### gitlab 修改使用的repositories路径
1. vi /etc/gitlab/gitlab.rb
2. 添加一行 git_data_dir '/data/git/'
3. gitlab-ctl reconfigure
这样就会在 /data/git下创建 repositories目录和 gitlab-satellites目录

### gitlab 添加ldap认证
1. https://gitlab.com/gitlab-org/omnibus-gitlab/blob/master/README.md#setting-up-ldap-sign-in

### gitlab ldap 用户登录不允许修改email，并且由于是新用户gitlab要求修改profile完成email。（似乎是bug，或者是由于我们的ldap没有email）
1. vi /opt/gitlab/embedded/service/gitlab-rails/app/views/profiles/show.html.haml 修改第29行，把页面的readonly去掉<br/>
<pre>
          - if @user.ldap_user?
            = f.text_field :email, class: "form-control", required: true
            %span.help-block.light
              请修改这里的email地址↑
          - else
</pre>
2. vi /opt/gitlab/embedded/service/gitlab-rails/app/controllers/profiles_controller.rb 修改update方法去掉ldap用户认证，并且在更新成功后加入用户confirm成功的代码。<br />
<pre>
  def update
    # user_params.except!(:email) if @user.ldap_user?
    if @user.update_attributes(user_params)
      flash[:notice] = "Profile was successfully updated"
      user.confirm!
    else
      flash[:alert] = "Failed to update profile"
    end

    respond_to do |format|
      format.html { redirect_to :back }
      format.js
    end
  end
</pre>
3. gitlab-ctl reconfigure
4. gitlab-ctl restart

### gitlab 限速
1. 修改配置文件 vi /var/opt/gitlab/nginx/conf/gitlab-http.conf 在location @gitlab下加上 `limit_rate 512k;`
2. 重启nginx `/opt/gitlab/embedded/sbin/nginx -s reload -p /var/opt/gitlab/nginx/`
3. 注意如果使用gitlab-ctl reconfigure 重新配置, 则此配置文件就会被 gitlab.rb生成的配置覆盖掉~!

### gitlab developer无法push到master分支
在工程的配置页`http://192.168.3.74/ptzhuf/wuxing/protected_branches` 里修改master的保护配置, 允许developer做merge与push

### 如何从gitlab上clone整个group分组下的项目
参考这个github工程 `https://github.com/czy0727/batch-pull-project`
1. clone工程, 工程使用jdk8
2. 修改工程中的properties, 改成自己gitlab的api token, 修改gitlab地址
3. 如果是使用ssh方式clone要修改 service中的clone方法, 要获取sshGitUrl, 而不是用原来的httpGitUrl
4. 中文目录会有乱码...