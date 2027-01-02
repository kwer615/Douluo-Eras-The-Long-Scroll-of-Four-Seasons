# 斗罗纪元·四时长卷 3.3.3

[下载角色卡 PNG](https://raw.githubusercontent.com/kwer615/Douluo-Eras-The-Long-Scroll-of-Four-Seasons/main/downloads/%E6%96%97%E7%BD%97%E7%BA%AA%E5%85%83%C2%B7%E5%9B%9B%E6%97%B6%E9%95%BF%E5%8D%B7%20v3.3.3.png) · [下载配套预设 JSON](https://raw.githubusercontent.com/kwer615/Douluo-Eras-The-Long-Scroll-of-Four-Seasons/main/downloads/k%E5%96%B5%E5%96%B5%E5%96%B5%E5%96%B5%20v3.3.3.json) · [预设兼容更新脚本](https://raw.githubusercontent.com/kwer615/Douluo-Eras-The-Long-Scroll-of-Four-Seasons/main/downloads/update-3.2.json) · [安装与更新教程](./MIGRATION.md) · [更新日志](./CHANGELOG.md)

## 已有 3.2 或更新版本

打开原卡，点输入框上方的「检查更新」。升级后可以继续原档。

- **从文件全部更新**　点「导入新版卡」，选择上方的 3.3.3 PNG 原图，核对预设后点「全部更新」。这张 PNG 已附带配套预设。
- **在线更新**　勾选需要的项目并点「更新所选项」。想同步新版开局提示，请一并勾选「角色卡开场白与描述」。
- **旧卡没有「导入新版卡」，或提示预设不匹配**　把上方的[旧卡兼容更新脚本](https://raw.githubusercontent.com/kwer615/Douluo-Eras-The-Long-Scroll-of-Four-Seasons/main/downloads/update-3.2.json)导入酒馆助手的「全局脚本库」并启用，打开原卡，点「斗罗兼容更新」，再选「导入新版卡」。

完成后按提示刷新酒馆。书页之间和 Gal 在酒馆的扩展管理里单独更新。

## 初次安装或从 3.2 以前的版本升级

请分别下载配套预设 JSON 和角色卡 PNG。先导入并选中预设，再导入角色卡和卡内世界书，开新档。

**原著需要自行导入。** 选好时代后，点「剧情进度 → 导入原著」，选择有章节标题的 TXT。未导入时仍可使用世界书剧情。已导入的书无需重复添加。

## 升级后又导入旧卡

如果「检查更新」中显示的本地脚本版本高于实际导入的卡，可以下载[核对本地版本脚本](./downloads/FourSeasons-version-check.json)，导入酒馆助手的全局脚本库并启用。打开旧卡，点「核对本地版本」。确认后只备份并移除这张卡的过期更新记录。刷新酒馆，重新检查更新，随后可停用该脚本。

只看到远端版本较高属于正常提示。正常升级不需要这个脚本，请勿清除浏览器的站点数据。

## 时代与性转

在输入框上方点「时代与性转」。每个聊天单独保存选择，开启后，人物档案、气泡和 Gal 立绘会切到对应版本。剧情进度、原著引用、书页之间的状态与记忆也会使用新名字。关闭后沿用原名，原始聊天和导入的小说不会被改写。

唐舞琳和唐乐共用开关。故事中以唐乐身份出场时，仍叫唐乐。

## 开始游玩

1. 在酒馆安装或更新[酒馆助手](https://github.com/N0VI028/JS-Slash-Runner)和[书页之间](https://github.com/kwer615/Interleaf)。[Gal 导演引擎](https://github.com/kwer615/st-gal-engine)按需安装。
2. 选中「k喵喵喵喵 v3.3.3」，导入角色卡 PNG 原图和内置世界书，启用角色和预设脚本。斗罗状态模板随卡提供。
3. 新建聊天，选择时代和身份。点开 k喵，在「模型与设置」里配置方案。
4. 在「剧情进度」查看当前场次，展开「原著库」可管理五部作品。
5. 以后点「检查更新」即可查看新版。也可以通过扩展菜单里的「四时长卷 · 检查更新」打开窗口。
