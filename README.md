# 斗罗纪元·四时长卷 3.2.4

[下载角色卡 PNG](https://raw.githubusercontent.com/kwer615/Douluo-Eras-The-Long-Scroll-of-Four-Seasons/main/downloads/%E6%96%97%E7%BD%97%E7%BA%AA%E5%85%83%C2%B7%E5%9B%9B%E6%97%B6%E9%95%BF%E5%8D%B7%20v3.2.4.png) · [下载配套预设 JSON](https://raw.githubusercontent.com/kwer615/Douluo-Eras-The-Long-Scroll-of-Four-Seasons/main/downloads/k%E5%96%B5%E5%96%B5%E5%96%B5%E5%96%B5%20v3.2.4.json) · [安装与开局](./MIGRATION.md) · [更新日志](./CHANGELOG.md)

**3.2 至 3.2.3 可以继续原档。** 先更新书页之间并刷新酒馆，再用卡内 Git 热更新同时更新卡内脚本和配套预设，等改名完成后刷新酒馆。3.2 以下需重新导入卡、卡内世界书和配套预设，再开新档。

## 这次更新

当前日期正确，原著却跳回了前一天，这一版修复了这个问题。比如走到斗三娜儿留信离开的场次，整章模式会读取第 24 章。导入的书缺少对应章节时，不会再拿相邻章节替代。配套预设只更新版本号。

## 开始游玩

1. 在酒馆安装或更新[酒馆助手](https://github.com/N0VI028/JS-Slash-Runner)和[书页之间](https://github.com/kwer615/Interleaf)。[Gal 导演引擎](https://github.com/kwer615/st-gal-engine)按需安装。书页之间 1.0.3 已内置 SQLite，已有服务端仍可继续使用。
2. 新玩家导入并选中「k喵喵喵喵 v3.2.4」，导入角色卡 PNG 原图，允许导入卡内世界书，启用角色和预设脚本。斗罗模板随卡提供。
3. 新建聊天，选择时代和身份。点开 k喵，在「模型与设置」配置方案。
4. 点输入框上方的「剧情进度」查看当前场次。在 Gal 舞台中，按钮位于场景名旁。可以自行导入原著 TXT，未导入时使用卡内剧情。
