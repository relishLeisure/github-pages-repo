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
    # 默认创建的内容如下
    +++
    date = '2026-08-22T18:34:18+08:00'
    draft = true
    title = 'My First Post'
    +++
    ```

  - 查看服务

    ```powershell
    # 启动服务查看，可以登陆网页查看
    hugo server --buildDrafts
    hugo server -D
    # 随后可以在 http://localhost:1313 上面查看
    ```

    ```toml
    # config.toml
    # 配置服务(服务发布的网址)
    baseURL = 'https://relishleisure.github.io/github-pages-repo/public/'	# 注意这里带了 public 而且以 / 结尾
    languageCode = 'cn-zh'
    title = '我的新 Hugo 网站'
    theme = 'ananke'
    ```

    ```cmd
    # 发布服务
    hugo
    # 访问网址
    https://relishleisure.github.io/github-pages-repo/
    ```

  - github 相关设置

    问题：部署后访问不到页面，报404错误问题

    ```markdown
    github仓库 setting >> pages >> build & deploy >> 使用github actions
    注意部署
    
    ```

    注意

    ```.gitignore
    public/			# 这个需要忽略，github 用命令自己构建
    # content/		# 这个不能写进去
    ```

    

1.2方法二：



2.jupyter notebook







# 检索功能

目录



搜索