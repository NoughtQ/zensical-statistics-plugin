# zensical-statistics-plugin

一个用于 Zensical 文档统计的插件，包括单页字数、代码块行数以及预计阅读时间等。

改编自 [@TonyCrane](https://github.com/TonyCrane) 前辈的 [mkdocs-statistics-plugin](https://github.com/TonyCrane/mkdocs-statistics-plugin) 插件，在此感谢 TonyCrane 前辈的贡献！

预览：<https://game.noughtq.top/cg/1>

## 快速开始

1. clone 本仓库

    ```sh
    $ git clone https://github.com/NoughtQ/zensical-statistics-plugin.git
    ```

2. 将目录中的代码文件拷贝到你的 Zensical 项目内的对应位置
    - 将 `statistics.css` 放在 `docs/css` 目录下
    - 将 `statistics.js` 放在 `docs/js` 目录下
    - 将 `content.html` 放在 `overrides/partials` 目录下

3. 来到 `zensical.toml` 启用功能：

    ```toml
    extra_css = [
        ...
        "css/statistics.css",
        ...
    ]

    extra_javascript = [ 
        ...
        "js/statistics.js",
        ...
    ]
    ```

4. 我自己的偏好是：当 md 文件 meta 部分中有 `counter: true` 字段时，在当前页面中启用统计功能。你可以调整启用的逻辑，具体方法为：
    1. 【可选】仿照 `statistics.js` 中 `isCounterEnabled` 新增一个返回 `bool` 值的函数，设置你想要的逻辑
    2. 把 `renderPageStatistics` 函数中第一个 `if` 语句的判别条件改为前一步设置的函数，或者直接通过比较表达式设置逻辑


## 贡献

由于这是临时起意用 GPT-5.5 搓出来的小玩意儿，加上 Zensical 本身还在开发中，所以这个插件可能存在不少问题，而且功能上也是原作的阉割版本。因此欢迎各位来提 Issue 或直接发起 PR🎉