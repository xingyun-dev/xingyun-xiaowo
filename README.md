# 星云小窝（xingyun-xiaowo）

> ⚠️ **历史学习项目，已停止维护，演示站已下线，仅供学习参考，勿直接用于生产。**

基于 Flask + Bootstrap 的个人学习网站：博客笔记、工具库、聊天室、收藏、评论与数据看板。

## 功能模块（`controller/`）

| 文件 | 功能 |
| --- | --- |
| `index.py` / `home.py` | 首页、个人主页、笔记展示 |
| `user.py` | 注册、登录、找回密码、邮箱验证码、图形验证码 |
| `user_shezhi.py` / `ucenter.py` | 个人设置、用户中心 |
| `article.py` / `ueditor.py` | 文章（富文本 / Markdown）发布、草稿、编辑与图片上传 |
| `comment.py` / `favorite.py` | 评论、收藏 |
| `tools.py` | 工具库：分类、提交、介绍 |
| `chatroom.py` | 聊天室与私信（Flask-SocketIO） |
| `admin.py` / `py_echarts.py` | 后台管理与 pyecharts 数据看板 |

## 技术栈

Flask 3 · Flask-SQLAlchemy / SQLAlchemy 2 · PyMySQL（MySQL）· Flask-SocketIO · Redis（可选）· APScheduler · Pillow · pyecharts · Bootstrap / jQuery / Editor.md

## 目录结构

```
main.py          应用入口与全局配置（读取环境变量）
wsgi.py          蓝图注册，gunicorn 入口
common/          数据库、Redis、验证码/邮件等工具
controller/      路由与业务逻辑
model/           SQLAlchemy 模型
template/        Jinja2 模板
resource/        静态资源（CSS/JS/图片）
schema.sql       仅含表结构的建库脚本
.env.example     环境变量模板
```

## 本地运行

1. 创建 MySQL 数据库（`utf8mb4`），例如 `CREATE DATABASE xiaowo DEFAULT CHARSET utf8mb4;`
2. 导入表结构：`mysql -u root -p xiaowo < schema.sql`
3. 复制 `.env.example` 为 `.env`，填写 `SECRET_KEY`、`SQLALCHEMY_DATABASE_URI`、SMTP 等
4. 安装依赖：`pip install -r requirements.txt`
5. 启动：取消 `wsgi.py` 末尾 `socketio.run(...)` 注释后执行 `python wsgi.py`，或使用 `gunicorn`（原作者部署方式）；`main.py` 仅定义应用对象

> 说明：schema.sql 中 `users.password` 已扩为 `varchar(255)`。从旧库升级需执行
> `ALTER TABLE users MODIFY password VARCHAR(255) NOT NULL;`

## 安全说明（本次修复）

- 删除仓库中含真实用户邮箱、密码哈希、IP、聊天记录的数据库导出，仅保留表结构 `schema.sql`
- 邮箱验证码与目标邮箱、生成时间绑定，注册/重置时校验邮箱一致与 5 分钟有效期，且一次性使用（此前任意邮箱可凭任意验证码重置他人密码）
- 删除登录页 `vcode == '0000'` 万能验证码后门；图形验证码一次性有效
- 密码改用 `werkzeug` 加盐哈希；兼容旧 MD5 哈希，旧用户登录成功后自动升级
- 不再把密码哈希写入 cookie，移除基于该 cookie 的自动登录
- 删除用户接口仅限管理员；验证码生成改用 `secrets`
- `SECRET_KEY`、数据库、SMTP、Redis 配置全部改为环境变量；移除把全体用户密码写入 Redis 的函数
- 此前已泄露过的密钥与哈希视为已失效，如曾复用请自行更换

## 许可

[MIT](LICENSE)
