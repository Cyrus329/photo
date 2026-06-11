# 素材分类标注库

一个电脑和手机都能用的图片/视频分类标注网页应用。  
登录同一个 Supabase 账号后，素材、分类、标签、备注和星标会跨设备同步。

## 功能

- 邮箱注册和登录
- 上传图片和视频
- 新建、重命名、删除分类
- 给素材填写标题、分类、标签、备注和星标
- 按分类、类型、星标和关键词筛选
- 图片/视频私有存储，只有当前登录账号能读取
- 适配电脑和手机浏览器

## Supabase 设置

1. 新建 Supabase 项目。
2. 打开 Supabase 的 SQL Editor。
3. 复制并运行 `supabase/schema.sql` 的全部内容。
4. 在 Authentication 里启用 Email 登录。
5. 在 Project Settings 的 API 页面复制：
   - Project URL
   - anon public key

不要把 service role key 填进网页，也不要提交到 GitHub。

## 本地使用

直接打开 `index.html`。

第一次打开时填写 Supabase Project URL 和 anon key，保存后登录账号即可使用。配置只保存在当前浏览器里。

## 上传到 GitHub

1. 在 GitHub 新建一个仓库。
2. 把这个文件夹里的所有内容上传到仓库根目录。
3. 在仓库 Settings -> Pages 里启用 GitHub Pages。
4. 用手机和电脑打开 GitHub Pages 网址。
5. 首次访问时填写 Supabase Project URL 和 anon key。

如果开启了邮箱确认，记得在 Supabase Authentication URL Configuration 里添加 GitHub Pages 的网址。

## 文件说明

- `index.html`：应用入口。
- `assets/app.js`：Supabase 登录、上传、同步和界面逻辑。
- `assets/core.js`：标签、筛选、文件类型、存储路径等核心规则。
- `assets/styles.css`：电脑和手机界面样式。
- `supabase/schema.sql`：数据库表、私有存储桶和权限策略。
- `tests/`：本地检查脚本。

## 本地检查

有 Node.js 时可以运行：

```bash
npm test
```

也可以分别运行：

```bash
node tests/core.test.js
node --check assets/app.js
node tests/static-check.js
```
