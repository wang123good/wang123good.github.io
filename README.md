# 学习与写作

这是一个使用 GitHub Pages 和 Jekyll 的个人学习笔记网站。网站地址：<https://wang123good.github.io/>。

## 写一篇新文章

1. 在 `_posts` 新建 Markdown 文件，文件名使用 `YYYY-MM-DD-english-slug.md`，例如 `2026-12-20-my-first-note.md`。也可以在 GitHub 网页上进入 `_posts`，点 **Add file → Create new file**。
2. 复制下面的开头，然后在第二个 `---` 下方写正文：

   ```markdown
   ---
   layout: post
   title: "文章标题"
   date: 2026-12-20 09:00:00 +0800
   description: "一两句话介绍这篇文章。"
   tags: [学习方法, 笔记]
   ---

   正文从这里开始。支持 Markdown 标题、列表、代码块和图片。
   ```

3. 保存并提交到 `main` 分支。GitHub Pages 会重新构建网站；在仓库的 **Actions** 或 **Settings → Pages** 查看状态。

文件名中的日期和 `date` 应一致。日期在未来的文章默认不会显示。文章会自动出现在首页及「全部笔记」页，标签也会自动汇总。

## 修改网站

- `_config.yml`：网站名称、简介和地址。
- `index.html`：首页内容。
- `notes/index.html`：全部笔记与标签。
- `about.md`：关于页面。
- `assets/css/style.css`：颜色、字体与布局。
- `assets/img/`：可以存放文章图片；在文章中使用 `/assets/img/文件名` 引用。

首次建站后，建议在 GitHub **Settings → Pages** 确认发布来源为 `Deploy from a branch`，分支为 `main`，目录为 `/ (root)`。

## 本地预览（可选）

安装 Ruby 和 Bundler 后运行：

```sh
bundle install
bundle exec jekyll serve
```

浏览器打开 `http://localhost:4000`。修改 `_config.yml` 后需要重启服务。
