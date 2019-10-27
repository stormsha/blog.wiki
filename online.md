# online 分支运行指导

## Step01 拉取 online 分支到本地

```bash
git clone git@github.com:stormsha/blog.git
```

**1 . 切换到项目中**

```bash
cd blog
```

**2 . 切换到 online 分支**

```bash
git checkout -b online  origin/online
```

## Step02 安装依赖

建议在虚拟环境中安装依赖，虚拟环境的使用可以参考[Django个人博客开发三 | 创建虚拟环境](https://www.stormsha.com/article/2026/)，当然，你也可以直接在本地环境安装依赖。

**1 . 不使用国内镜像**

```bash
(venv) F:/stormsha/blog> pip install -r requirements.txt
```

**2 . 使用国内镜像**

```bash
(venv) F:/stormsha/blog> pip install -r requirements.txt -i http://pypi.douban.com/simple
```

## Step03 执行数据库创建数据表

**1 . 映射数据表**

```bash
(venv) F:/stormsha/blog> python manage.py makemigrations
```

**2 . 迁移数据表**

```bash
(venv) F:/stormsha/blog> python manage.py migrate
```

**3. 如果想快速看到项目效果可以直接导入数据库即可**

在项目根目录下有一个`blog.sql`数据库文件，可以选择直接在本地创建一个同名数据库，直接运行此数据库文件即可
数据库内的分类表如果没数据可能会报错，根据根据报错去相应的数据表添加数据即可
## Step04 运行博客

**1. 建超级管理员用户**

```bash
(venv) F:/stormsha/blog> python manage.py createsuperuser
```

**2. 运行程序**

```bash
(venv) F:/stormsha/blog> python manage.py runserver
```


## 注意事项

**1. 安装依赖出现问题**

根据报错去Python第三方包下载网站，下载未安装成功的Python包

[Python依赖包下载](https://www.lfd.uci.edu/~gohlke/pythonlibs/)、[Python官方包](https://www.python.org/getit/)


<br>