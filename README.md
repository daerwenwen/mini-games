# 网页小游戏合集（投稿素材包）

参照《黄金矿工》同款架构：单文件 HTML + Canvas 2D + 原生 JS，浏览器打开即玩，无外部依赖、无构建步骤。

## 游戏清单

| 文件 | 玩法 | 模式 | 操作 | 在线链接 |
| --- | --- | --- | --- | --- |
| `snake.html` | 贪吃蛇对战，抢豆子得分，撞墙/撞身出局 | 双人同屏 | P1：`W A S D`；P2：`↑ ← ↓ →`；空格开始/暂停 | [贪吃蛇对战](https://vcnmnmvl0x2q.doubao.link/app/app_17mbhmeev4z) |
| `breakout.html` | 打砖块闯关，消完全部砖块过关，逐关加速 | 单人 | `←` `→` 或鼠标移动挡板，空格发球，3 条命 | [打砖块闯关](https://vcnmnmvl0x2q.doubao.link/app/app_17mbf7sktvm) |
| `tetris.html` | 俄罗斯方块，消行得分，堆到顶部失败 | 单人 | `←` `→` 移动，`↑` 旋转，`↓` 软降，空格硬降，`P` 暂停 | [俄罗斯方块](https://vcnmnmvl0x2q.doubao.link/app/app_17mbhmeezt6) |
| `index.html` | 合集入口卡片页 | — | 点击卡片进入对应游戏 | [合集入口](https://vcnmnmvl0x2q.doubao.link/app/app_17mbhyp1aw4) |

## 技术说明

- 逻辑分辨率 1200×720，按 `devicePixelRatio` 自适应高清渲染。
- 音效由 WebAudio 实时合成（吃食/命中/过关/失败等），右下角按钮可静音。
- 状态机：`menu / playing / paused / over`（打砖块另含 `clear` 过关态），`requestAnimationFrame` 主循环。
- 每个游戏独立成单文件，可单独部署成一个在线链接。

## 投稿备注

- 每个游戏单独发布后会得到一个在线链接，可作为投稿表单的「作品链接」。
- 笔记正文按平台规范处理：不出现外部平台信息、外链与联系方式；链接与账号信息只填活动官网表单。
