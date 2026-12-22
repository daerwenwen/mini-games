# 网页小游戏合集（投稿素材包）

参照《黄金矿工》同款架构：单文件 HTML + Canvas 2D + 原生 JS，浏览器打开即玩，无外部依赖、无构建步骤。

## 游戏清单

| 文件 | 玩法 | 模式 | 操作 | 在线链接 |
| --- | --- | --- | --- | --- |
| `snake.html` | 贪吃蛇对战，抢豆子得分，撞墙/撞身出局 | 双人同屏 | P1：`W A S D`；P2：`↑ ← ↓ →`；空格开始/暂停 | [贪吃蛇对战](https://vcnmnmvl0x2q.doubao.link/app/app_17mbhmeev4z) |
| `breakout.html` | 打砖块闯关，消完全部砖块过关，逐关加速 | 单人 | `←` `→` 或鼠标移动挡板，空格发球，3 条命 | [打砖块闯关](https://vcnmnmvl0x2q.doubao.link/app/app_17mbf7sktvm) |
| `tetris.html` | 俄罗斯方块，消行得分，堆到顶部失败 | 单人 | `←` `→` 移动，`↑` 旋转，`↓` 软降，空格硬降，`P` 暂停 | [俄罗斯方块](https://vcnmnmvl0x2q.doubao.link/app/app_17mbhmeezt6) |
| `sanguo.html` | 三国武将抽卡，十连必出 SR+，60 抽保底 SSR | 单人 | 空格单抽，回车十连，`C` 图鉴，`E` 兑换 | [三国群英抽卡](https://vcnmnmvl0x2q.doubao.link/app/app_17mgbpcrv4a) |
| `index.html` | 合集入口卡片页 | — | 点击卡片进入对应游戏 | [合集入口](https://vcnmnmvl0x2q.doubao.link/app/app_17mbhyp1aw4) |

## 三国 · 群英抽卡

`sanguo.html`：三十六员三国武将、魏蜀吴群四阵营、R/SR/SSR/UR 四档稀有度。

- 定价：单抽 100 玉符，十连 900 玉符，初始 5000 玉符。
- 概率：UR 1.5% / SSR 10.5% / SR 30% / R 58%；十连必出 SR+；累计 60 抽保底 SSR 并在出货后清零。
- 重复获得返将魂（稀有度 ×12），将魂 100 可兑换 500 玉符。
- 卡面有翻转动画，SSR 以上带呼吸光晕；图鉴 36 格记录已获得武将。
- 操作：空格单抽、回车十连、`C` 图鉴、`E` 将魂兑换、`ESC` 返回。
- 存档走 `localStorage`（key `sanguo_gacha_v1`），刷新不丢进度。

## 技术说明

- 逻辑分辨率 1200×720，按 `devicePixelRatio` 自适应高清渲染。
- 音效由 WebAudio 实时合成（吃食/命中/过关/失败等），右下角按钮可静音。
- 状态机：`menu / playing / paused / over`（打砖块另含 `clear` 过关态），`requestAnimationFrame` 主循环。
- 每个游戏独立成单文件，可单独部署成一个在线链接。

## 投稿备注

- 每个游戏单独发布后会得到一个在线链接，可作为投稿表单的「作品链接」。
- 笔记正文按平台规范处理：不出现外部平台信息、外链与联系方式；链接与账号信息只填活动官网表单。
