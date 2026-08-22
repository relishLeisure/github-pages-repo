# pages基本使用

设置pages

上传文件





## 文件类型转为HTML

1.markdown的方法

1.1方法一：hugo

- 安装hugo

- 配置环境变量

- 命令

  ```cmd
  hugo new site quickstart
  cd quickstart
  git init
  # 配置 hugo 使用的 主题（外观）
  git submodule add https://github.com/theNewDynamic/gohugo-theme-ananke.git themes/ananke
  echo theme = 'ananke' >> hugo.toml
  # 启动
  hugo server
  ```

  - 转换markdown

    ```cmd
    hugo new content/posts/my-first-post.md
    ```

    ```markdown
    # 默认创建的draft内容如下
    +++
    date = '2026-08-22T18:34:18+08:00'
    draft = true
    title = 'My First Post'
    +++
    ```

  - 查看服务

    ```powershell
    # 启动服务查看，可以登陆网页查看
    hugo server --buildDrafts						# 把创建的draft转为html
    hugo server -D								    # 
    # 随后可以在 http://localhost:1313 上面查看
    ```

    ```toml
    # config.toml
    # 配置服务(服务发布的网址)
    baseURL = 'https://relishleisure.github.io/github-pages-repo/'
    languageCode = 'cn-zh'
    title = '我的新 Hugo 网站'
    theme = 'ananke'
    publishDir = "docs"		
    ```
    
    ```cmd
    # 发布服务————启动本地服务器，生成静态文件到磁盘，不渲染草稿
    hugo
    ```
    
    

1.2方法二：



2.jupyter notebook





# git出现的问题与解决

1.代码合并问题

```cmd
# 
git pull origin master --rebase
```



2.修改了 .gitignore ,之后文件重新追踪

```cmd
#
git rm -r --cached .
git add .
```



# 检索功能

目录



搜索