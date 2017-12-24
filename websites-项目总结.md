# websites 项目总结
实做者：董明娟 记录者：董明娟
### 查看项目

`cd websites`

`cd websites`

### model 层

1. User 和 Site

**备注：通过管理权限来实现，超级管理员和普通管理员看到的登录页面是不一致的。**

1)修改site 和 user 之间的关系，从one-many， 变成 one-one。

<https://github.com/zoemorgan0516/websites/commit/924e0f575380246acc1e73a765f158fee0bcacdd>

2)修改user 和 site 的model 关系

1）修改模型之间的关系。

<https://github.com/zoemorgan0516/websites/commit/6f46dcc171cbb90f192ce33608ff40b8d517d3bb>

2）修改sider_menu的写法。

<https://github.com/zoemorgan0516/websites/commit/81b9c7f13bc5ec324280367264b8a5ddbc916db4>

### 关于邮件

0.用send_cloud 发送邮件或者用自己的qq邮箱发送邮件的功能。 & 使用密码保护的gem。

https://github.com/zoemorgan0516/websites/commit/eb8fa3c9e1c317d3329c0dbb86a9cb69f1c75701

1）使用SendCloud-发送邮箱的方法

https://github.com/zoemorgan0516/websites/wiki/

2）绑定个人的邮箱发送邮件

https://github.com/zoemorgan0516/websites/wiki/

1.用户提交反馈时，可以同时发送两封邮件，一封邮件发送给用户；另一封邮件发送给站点管理员。

1）可以发送两封邮件 & 用letter_opener这个gem是否发送成功。

<https://github.com/zoemorgan0516/websites/commit/ce0a9483d494f2f6e75fe700bdbbc7da28558d67>

2）可以用send_cloud 发邮件。

<https://github.com/zoemorgan0516/websites/commit/2449deffedaca4c0b3d2d970f9d33aee6e8caf8f>

3）解决用send_cloud 发邮件，一直报一个501 Command parsing failed的错误。

<https://github.com/zoemorgan0516/websites/commit/e44e73008687fab9869a5f3b266860fbfd9215fe>

2.定制用户收到的邮件表头是不同站点的名字 

<https://github.com/zoemorgan0516/websites/commit/e2f2da8774f7e0b3a2ed934246c1a2f3b30cd64f>

3.邮件可以发送给用户填写真实地址。 

<https://github.com/zoemorgan0516/websites/commit/ccc986e627564bea95e5eda8c26e36a838a87d4a>

### devise

1. 超级管理员更新管理员资料时，必须输入密码才可以提交。

解决方法：

```
def update
    if params[:user][:password].blank?
       params[:user].delete(:password)
       params[:user].delete(:password_confirmation)
    end
    if @user.update(user_params)
       redirect_to users_path
    else
       render :edit
    end

   end
```



### git 的用法

1.git 的用法 ---- 把git clone 过来的项目，上传至自己的githup。

<https://github.com/dongmingjuan/article_collect/wiki/>



### turbolink

1.解决富文本编辑，必须要通过刷新页面才能出现的问题

<https://github.com/dongmingjuan/article_collect/wiki/>为什么富文本编辑页面需要刷新，才能出来？



### simple_form 的映射关系，要如何写

1. ！定义方法。如果不定义方法，它会自动地去寻找映射name属性。       <https://github.com/dongmingjuan/relationships_to_map/commit/0e6ff7bcaea9f5b53008cf16ce5c56b008f84be0>



### 关联关系

1. Has_one

```
-  def favorite
 -    self.build_site(site_url: self.url_address.site_url)
 -    self.site.build_footer(company_number: 3333)
 -    self.site.save
 -  end
```

备注：

1）Has_one 关系建立，在model 层建立一个新的有关联关系的实例的方法。 & Has_one 建立2层关联对象的方法。

2）![](https://ws4.sinaimg.cn/large/006tNc79ly1fmpps8gg1zj30kb0dm0um.jpg)



### 链接的写法

1.

```
              <li class="<%= "active" if controller_name == "admin::sites" %>">
                 <a href="/admin/sites/<%= current_user.site.id %>/edit" class="auto">
                  <i class="glyphicon glyphicon-blackboard"></i>
                  <span>站点管理</span>
                </a>
              </li>
```



2.

```
<a class="btn btn-default btn-xs" rel="nofollow" data-method="delete" href="/admin/advantage_pics/<%= advantage_pic.id %>" id="<%= advantage_pic.id %>btn">删除</a>
```

备注：以上代码来自`Classy`项目的上传多图部分的内容。

https://github.com/moohao/classify





### 原生代码的写法

1. `<%= f.input: %>`的原生写法。

   备注：重点是传3个参数`value="<%= article.title %>" name="article[title]" id="article_title">`

   1)

```
<div class="form-group string required article_title">
    <label class="col-sm-2 control-label string required" for="article_title">
      <abbr title="required">*</abbr>
      文章标题
    </label>
    <div class="col-sm-10">
       <input class="form-control string required" type="text" value="<%= article.title %>" name="article[title]" id="article_title">
    </div>
  </div>
```

2) raw 的用法

```
<div class="form-group text required page_content">
      <label class="text  col-sm-2 control-label" for="page_content">
        文章内容
      </label>
      <div class="col-sm-10">
            <script type="text/plain" id="contentEditor" name="article[content]" id="article_content" style="width:100%;height:300px;">
                <%= raw(@article.content) %>
            </script>
      </div>
  </div>
```

3）

```
  <div class="form-group string optional article_from">
    <label class="col-sm-2 control-label string optional" for="article_from">
      来源
    </label>
    <div class="col-sm-10">
       <input class="form-control string optional" type="text" value="<%= article.from %>" name="article[from]" id="article_from">
    </div>
  </div>
```
