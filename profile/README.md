# Fishy Works

**Fishy Works 是一个专注于动画、漫画与游戏（ACG）的开源开发组织。** 我们用现代软件工程方法维护经典引擎、改进创作工具，探索 AI 在作品检索、开发与调试中的应用。

一部老游戏，可能是一个人想重温的故事，也是另一个人想学做游戏的起点。我们希望多年后，玩家依然能打开这部作品。那些好奇某段演出是怎么做出来的人，也能从引擎代码里找到答案，用同一套工具讲自己的故事。

## 我们的方向

- **传承** — 接续有价值的开源项目，保留原作者和贡献者的工作。遇到旧作在新系统上无法运行的问题，我们会追查原因，把能复现问题的例子留作测试。
- **现代化** — 让创作者更容易搭起开发环境，也更容易弄清作品运行时发生了什么。比如，剧本里明明写了角色登场，画面上却看不到人。我们希望创作者能直接查看图层的位置、可见性和遮挡关系，找到出错的那一步。
- **AI 融合** — 让 AI 助手通过明确的接口查询资料、比较版本，给出可以核对的出处。我们也在探索如何让它读懂引擎状态，协助排查脚本错误、运行测试和整理素材。

## 项目

### [KRKRSDL3](https://github.com/FishyWorks/krkrsdl3)

基于 C++17 和 SDL3 的跨平台吉里吉里（KiriKiri）视觉小说引擎。我们持续修复旧作在现代系统上的兼容性问题，也在开发 KRKR DevTools，让创作者能在游戏运行时查看日志、检查图层和观察性能。

### [EH Index MCP](https://github.com/RichardGuan1/eh-index-mcp)

为 AI 助手提供检索 E-Hentai 和 ExHentai 的只读接口。同一部作品有多个译本或重复上传时，你可以让助手按作品归组、比较版本，并沿着保留的来源链接逐项核对。

<details>
<summary>English</summary>

**Fishy Works is an open-source collective focused on anime, comics, and games.** We use modern software engineering practices to maintain classic engines and improve creative tools. We also explore how AI can help creators and developers in their day-to-day work.

For one player, an old game is a story worth revisiting. For another, it’s the reason they want to make a game of their own. Years later, we want people to be able to play it, understand how it works, and use familiar tools to tell their own stories.

## Our focus

- **Preservation** — We carry open-source projects forward and preserve the work of their authors and contributors. When an older title stops working on a new system, we investigate the cause and turn reproducible cases into regression tests.
- **Modernization** — We want to make it easier to set up a project and understand what happens as it runs. If a script brings a character onstage but the screen stays empty, creators should be able to inspect the character’s layer, check its position and visibility, and see what might be covering it.
- **AI integration** — We give AI assistants tools to search collections, compare editions, and cite sources people can check. We’re also exploring how assistants could use engine data to help diagnose script errors, run tests, and organize assets.

## Projects

### [KRKRSDL3](https://github.com/FishyWorks/krkrsdl3)

A cross-platform KiriKiri visual novel engine built with C++17 and SDL3. Alongside compatibility work for existing titles, we’re building KRKR DevTools so creators can read logs, inspect layers, and monitor performance while the game runs.

### [EH Index MCP](https://github.com/RichardGuan1/eh-index-mcp)

A read-only MCP server for searching E-Hentai and ExHentai. When a work has several translations or duplicate uploads, you can ask an AI assistant to group them, compare editions, and link back to the original listings for verification.

</details>
