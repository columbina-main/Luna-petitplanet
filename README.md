# Luna-petitplanet

简体中文 | [English](./README_EN.md)

《星布谷地》（Petit Planet）的 Windows x64 辅助工具。

[下载成品](https://github.com/columbina-main/Luna-petitplanet/releases) · [反馈问题](https://github.com/columbina-main/Luna-petitplanet/issues)

## 功能

### Player

- **Move Speed**：移动加速，可在 1～5 倍之间调整，支持单独绑定热键。

### World

- **Auto Dialogue**：自动推进对话（Auto Chat）、自动选择对话选项（Auto Select）、跳过过场（Skip Cutscene）、去除对话等待（Disable Delay），四项可以分别开启。
- **Auto Navigation**：自动寻路，在设定范围内寻找资源，自动前往并交互。支持拾取物、果树、蘑菇、花、野生植物、成熟作物和海洋生物，优先选择附近目标，完成后继续寻找下一个。搜索半径最大 200 米。
- **Auto Fish**：手动抛竿后，自动响应咬钩并处理拉扯阶段。
- **Auto Eat**：体力低于设定比例时自动进食，默认阈值为 20%。按食物快捷栏的槽位顺序选择有库存、能恢复体力且未被锁定或保护的食物。钓鱼、捕捉、烹饪等忙碌状态下会等待。

### Visuals

- **ESP Options**：显示物品名称和距离，名称跟随游戏语言。支持拾取物、果树、蘑菇、花、野生植物、成熟作物、矿石、昆虫、鱼、海洋生物和宝箱，各类独立开关。
- **Hide UID**：隐藏画面上的 UID。

## 使用

1. 从 [Releases](https://github.com/columbina-main/Luna-petitplanet/releases) 下载发布包并完整解压。
2. 打开 `Luna.exe`，按启动器提示完成加载。
3. 进入游戏后，按 `Insert` 打开或收起菜单，勾选需要的功能。

首次使用时，各功能默认关闭。自动寻路需要同时开启 `Enable Auto Navigation` 并勾选目标类别；自动进食需要先在游戏的食物快捷栏放好食物。

移动加速、自动对话和自动寻路都可以单独绑定热键。未绑定时，功能按菜单中的勾选状态生效；绑定后，在勾选功能的基础上用热键切换。`Auto Dialogue Key` 统一控制已勾选的四项对话功能。

在 `Settings` 页中，`Save` 保存配置，`Load` 读取配置，`Reset` 恢复默认设置。配置文件名为 `Luna.cfg`。


## 反馈与支持

遇到问题可以提交 [Issue](https://github.com/columbina-main/Luna-petitplanet/issues)，附上游戏版本、Luna 版本和复现步骤。

[Discord](https://discord.gg/HFZGYdxJsh) · [爱发电](https://afdian.com/a/columbina_main)
