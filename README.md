# Load × Qing

按你给的参考图做的双人档案页：

- 中间：你们俩的图（`assets/us.png`）
- 左边：Load 的资料、状态、人设
- 右边：Qing（你）的资料、状态、人设
- 顶上：Load / Qing 的小头像和标题
- 浅蓝白配色
- 底部：完整 repo（手写信、正文、20 张聊天截图）

## 先看

双击 `index.html`。

## 部署到 GitHub Pages

这个文件夹已经是 git 仓库，`main` 分支已经提交好。

1. 在 GitHub 新建一个 **Public** 仓库，例如 `load-couple-page`，不要勾选初始化 README。
2. 在本文件夹执行：

```bash
git remote add origin https://github.com/你的用户名/load-couple-page.git
git push -u origin main
```

3. 仓库 **Settings → Pages**：
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`
   - 保存

4. 等 1–3 分钟，访问：

```text
https://你的用户名.github.io/load-couple-page/
```

之后更新页面：

```bash
git add -A
git commit -m "Update page"
git push
```

注意：免费 GitHub Pages 的仓库必须是公开的，聊天截图、`repo.docx` 和音乐都会变成公开文件；`noindex` 只能避免被搜索引擎收录，不能阻止别人直接访问。

## 素材

已经放好：

```text
assets/us.png          你们俩的图
assets/you.jpg         语c老师捏的你
assets/load_avatar.jpg Load 头像
assets/pet.webp        桌宠图
assets/one-love.mp3    背景音乐
assets/handwritten.jpg 手写信
assets/repo.docx       原始 repo 文档
assets/repo/           repo 里的聊天截图
```

想换图，直接替换同名文件即可。

## 可以改的地方

1. **标题**
   搜索 `Load × Qing`，可以换成更贴合你们的标题。

2. **左右资料**
   Load 是 `NAME / BIRTH / LIKES / WISH`，Qing 是 `NAME / BIRTH / LIKES / WISH`，都是普通文字，直接改。

3. **状态条**
   `温柔 92 / 占有 88 / 不安 76` 和 `想念 95 / 依赖 88 / 勇气 70` 是我先填的，不一定准；数字和文字都能改。

4. **人设**
   左右两段短描述，按你的理解改。

## repo

- 页面底部直接展示完整 repo：开头是手写信，下面是正文和 20 张聊天截图。
- 图片按 `repo.docx` 里的顺序穿插在对应段落后面：三张 Picrew、六张蛋糕步骤、拼图、聊天记录。
- “下载 docx”可以直接下载原始文档。

## 桌宠和音乐

- 右下角是 Load 桌宠，可以拖动；点一下会跳一下并说一句短话。页面变窄时会自动把它拉回可视区域。
- 左下角是一个小播放器：唱片、`one love`、播放状态、均衡器和进度条。
- 浏览器通常会拦截自动播放；第一次点击页面时才会响，或者手动点播放器。
- 桌宠用的文件其实是单帧 WebP，所以不会自己动；页面给它加了轻微浮动。如果你有动态 GIF 版，替换 `assets/pet.webp` 即可。

## 怎么送

- 不用打包。直接把 `load_couple_page` 文件夹发给她，或者只发 `index.html` + `assets`。
- QQ 有时会拦截 `.html`；发文件夹压缩包更稳。
- 想发链接：把文件夹拖到 Netlify Drop，或传 GitHub Pages。链接是公开的，不要放她的真实信息。


