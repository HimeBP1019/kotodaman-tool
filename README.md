# 言霊戦士 検索ツール

**言霊戦士 検索ツール**（ことだま せんし けんさくつーる）
`Kotodama Warrior Search Tool` ・ 言灵战士检索工具

一个自包含的离线日语单词检索网页：把整部词库、字体、逻辑全部内嵌在**一个 HTML 文件**里，
双击即可使用，不需要服务器、不需要联网、不需要安装任何依赖。

在线试用：<https://HimeBP1019.github.io/kotodaman/>（开启 Pages 后生效）

## 功能

- 输入假名 / 汉字，按字格顺序检索词条（支持小假名、浊音、半浊音筛选）
- 结果以「字格 + 词条 + 字数标签」的形式展示，点一下可放大查看词义、读音、出处
- 内置虚拟键盘，手机端单手输入
- 深色 / 浅色主题
- 支持排除字、包含字、角色检索、手牌拼词等高级查询
- 全部数据内嵌，离线可用
- **词库自动更新**：打开页面自动拉取线上补丁，有新增词条静默合并（见下）

## 词库更新

主文件 15 MB，不适合每次改词都重传。所以更新走**增量补丁**：

词库不靠重传主文件更新，而是从 **sukekoro281-ui/kotodaman-dictionary** 拉词表：

- **连点三下「查询」标题**（或点说明面板里的「当前词库」）触发更新
- 只拉两个**游戏词表**：`words-kotodaman-extra.txt`、`words-local.txt`
- 只收假名、2~7 字的词；**没有释义的词也会入库**，只是查不出翻译
- 新增词条存进 `localStorage`，下次打开自动生效，不用重复下载

> `words-local.txt` 目前就是内置词库的来源，所以现在点更新通常是「已是最新」；
> 等上游仓库往这两个文件里补词，这里才会有增量。

## 使用方式

直接用浏览器打开 `index.html` 即可。

手机上可以把文件传到手机，用浏览器打开；也可以用 GitHub Pages 在线访问。

## 说明

- 词库约 28 万条，全部内嵌在 HTML 中，所以文件体积约 15.7 MB，首次加载稍慢属正常
- 其中约 25 万条带汉字写法（释义覆盖率 89.9%），剩下 2.8 万条暂时查不到释义，界面显示 `? ? ?`
- 页面针对手机（360–780px）和 PC 分别做了排版，手机端顶部区域固定一屏内

## 技术

纯前端单文件：HTML + CSS + 原生 JavaScript，无框架、无构建步骤。

## 特别鸣谢

这个工具是站在一堆人的肩膀上做出来的。数据、分类、图片、打包方案都不是我原创的，
下面这些项目和人才是真正的功臣：

### 一、词库与释义

| 用到的部分 | 出处 | 链接 |
|---|---|---|
**28 万词库、角色信息、在线更新词表** | sukekoro281-ui / kotodaman-dictionary | <https://github.com/sukekoro281-ui/kotodaman-dictionary> |
**3.7 万条汉字表记、一词多写法、连击数** | kotodaman-unofficial / dictionary | <https://github.com/kotodaman-unofficial/dictionary> |
**21.5 万基础词表、主题分类** | n2-freevas / Bakueztsu-searcher-for-Kotodaman | <https://github.com/n2-freevas/Bakueztsu-searcher-for-Kotodaman> |

- 词库更新读取 `kotodaman-dictionary` 仓库的 `words-kotodaman-extra.txt`（游戏内确认成立）与 `words-local.txt`（既有词库）
- 释义（汉字写法）来自 `kotodaman-unofficial/dictionary` 的 `words.json`，
  用 `https://unpkg.com/@kotodaman-unofficial/dictionary/dist/words.json` 可取到原始数据
- 「游戏内确认」的词由上游词表和玩家实测补充，例如 `いとうき`

### 二、角色与图片

| 用到的部分 | 出处 | 链接 |
|---|---|---|
**3300 张角色立绘与图鉴资料** | gamewith.jp コトダマン攻略 | <https://gamewith.jp/kotodaman/article/show/99665> |

- 图标仅用于检索时辨识角色，会缓存到浏览器本地（IndexedDB），不重新分发

### 三、工具与实现

| 用到的部分 | 出处 | 链接 |
|---|---|---|
**网页打包成安卓 App（APK）** | shiaho777 / web-to-app | <https://github.com/shiaho777/web-to-app> |
**在线托管（GitHub Pages）** | GitHub | <https://github.com> |

- 界面用到的字体调用的是设备本地字体（Hiragino / Yu Gothic / Meiryo / Noto Sans JP），不额外分发字体文件

### 四、关于游戏原作

『コトダマン』（Kotodaman）的著作权归 **SEGA / XFLAG** 所有。

本工具是**玩家自制的非官方检索工具**，与 SEGA / XFLAG 没有任何关系，也不代表官方立场；
所有游戏内的角色名、立绘、术语、数值版权归原权利人，本项目仅供学习交流使用。

### 五、还有

- 感谢上游仓库的**维护者**：词库、角色、确认词的持续更新都是他们在做
- 感谢**在游戏里实测并回报词条的玩家**：没有人工验证，词库里的“确认词”就无从谈起
- 感谢所有**反馈 bug、指出排版问题**的朋友

如果这份工具帮到了你，功劳主要在这些人和项目；剩下的才是我拼起来的部分。

## 许可

仅供学习交流使用，词库版权归原始出处所有。