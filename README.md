# 728 棋牌平台还原工作区

728 平台的完整还原与二次开发素材库：引擎源码、原始包、解密产物、资源库、服务端与后台部署脚本都在这里。

> 仓库体积约 338MB / 22,268 个文件，**克隆请加 `--depth 1`**。

## 目录

| 目录 | 文件数 | 内容 |
|---|---:|---|
| `728_game_resources/` | 20687 | 游戏资源库（图集、音效、配置、动画） |
| `728_4games_engine/` | 687 | 四款游戏的 Cocos 引擎工程（`ZJH` 炸金花等，`import/` 为场景与预制体 JSON） |
| `728_original/` | 633 | 原始包解出的参考版本 |
| `728_platform_v2/` | 117 | 平台 v2（大厅 / 房间 / 入口） |
| `728_admin_deploy/` | 53 | 管理后台与部署脚本 |
| `728_decrypted/` | 30 | 解密/脱壳产物 |
| `728_server/` | 10 | 服务端 |
| `728_platform/` | 10 | 平台初版 |
| `728_analysis/` | 7 | 分析笔记与逆向记录 |
| `test/` | 9 | 验证用例 |

## 使用方式

```bash
git clone --depth 1 https://github.com/AthenDrakomin-hub/728.git
```

- 引擎工程用 Cocos Creator 2.x 打开 `728_4games_engine/<游戏>/`。
- 资源按 `import/` 下的 UUID 命名，改名会影响引用，改资源请走编辑器。
- 对应的 Node.js 服务端与 XXTEA 协议兼容实现见 `728-platform` 仓库。
