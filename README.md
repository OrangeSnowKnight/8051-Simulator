# 芯片工坊 · 8051 Simulator

在左边写 C，在中间看三维开发板亮灯，在右边追踪每个引脚的电平。

**[下载最新版](https://github.com/OrangeSnowKnight/8051-Simulator/releases/latest)**　·　[点亮第一盏灯](#点亮第一盏灯)　·　[反馈问题](https://github.com/OrangeSnowKnight/8051-Simulator/issues)　·　[English](#english)

> 🌐 **Multilingual support at 51 stars**
>
> The simulator currently uses Simplified Chinese. Once this project passes 50 GitHub stars, I’ll add a language switcher with English and more languages. [Which language would you like to see?](https://github.com/OrangeSnowKnight/8051-Simulator/issues)
>
> **第 51 颗星，解锁多语言计划！** 目前模拟器界面为简体中文。仓库 Star 突破 50 后，我会加入语言切换功能，支持英语和更多语言。欢迎在 [Issues](https://github.com/OrangeSnowKnight/8051-Simulator/issues) 留言告诉我，你最想用哪种语言。

![芯片工坊运行画面，左侧是 C 代码，中间是 STC89C52 三维开发板，右侧显示 D1 对应的 P2.0 引脚状态](docs/board.jpg)

## 点亮第一盏灯

1. 打开[发布页](https://github.com/OrangeSnowKnight/8051-Simulator/releases/latest)，在 **Assets** 里下载模拟器压缩包，解压后启动。GitHub 自动生成的两个 **Source code** 压缩包里没有可运行的模拟器。
2. 点击 **写代码**，确认右侧 D1 连接到 `P2.0`，并使用低电平点亮模式。
3. 在编辑器里输入下面的代码，点击 **编译运行**。

```c
#include <REGX52.H>

sbit D1 = P2^0;

void main(void)
{
    D1 = 0;
    while (1) {}
}
```

**为什么写 0，灯却亮了？** 在这块板的默认接法下，P2.0 输出低电平时，电流可以流过 LED。把 `D1 = 0;` 改成 `D1 = 1;` 再运行一次，观察右侧 P2.0 的电平和板上 D1 的变化。

## 接下来可以试什么？

| 想做的实验 | 操作 |
| --- | --- |
| 看清 LED 和引脚的对应关系 | 旋转、缩放开发板，点选 D1 查看连线 |
| 观察八盏灯依次亮起 | 运行内置的「流水灯示例」，观察 P2 端口 |
| 找到改变电平的指令 | 暂停仿真，使用「单步」观察引脚状态 |
| 复用已有程序 | 导入 HEX 文件，或将编译结果导出为 HEX |

## English

**Chip Workshop** is an interactive 3D simulator for the STC89C52, an 8051-family microcontroller. Write C, inspect pin states, step through instructions, and import or export HEX files. The interface is in Chinese.

[Download the latest release](https://github.com/OrangeSnowKnight/8051-Simulator/releases/latest) and extract the simulator archive under **Assets**. The automatic source archives do not contain the application.

For a first experiment, paste the example above into **写代码** (Code) and select **编译运行** (Build and Run). With D1 connected to P2.0 in active-low mode, writing `0` turns the LED on. Change it to `1` and run again to turn it off.

---

由 [OrangeSnowKnight](https://github.com/OrangeSnowKnight) 在学习 51 单片机的过程中制作，开发时使用了 AI 辅助。遇到问题？欢迎在 [Issues](https://github.com/OrangeSnowKnight/8051-Simulator/issues) 附上版本号、操作步骤和预期结果。
