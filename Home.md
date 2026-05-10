# KernelExtensions Wiki

> **本 Wiki 支持双语**：点击页面右上角语言切换（或使用下方导航）查看中文页面。  
> **This Wiki is bilingual**: Click the language switcher on the top right (or use the links below) for English pages.

---

## 📖 快速导航 / Quick Navigation

### 按系统浏览 / Browse by System
了解 KernelExtensions 提供的各个可配置系统：
- [自定义试炼 (Custom Trial)](./Custom-Trial-System) （[中文](./zh/Custom-Trial-System)）
- [虚拟机攻击 (VM Attack)](./VM-Attack-System) （[中文](./zh/VM-Attack-System)）
- [飞机守护进程 (Aircraft Daemon)](./Aircraft-Daemon-System) （[中文](./zh/Aircraft-Daemon-System)）
- [自定义动作 (Custom Actions)](./Custom-Actions) （[中文](./zh/Custom-Actions)）

### 按组件种类浏览 / Browse by Component Type
根据开发需求查找特定类型的组件：
- [可执行程序 (Executables)](./Executables) （[中文](./zh/Executables)）
- [守护进程 (Daemons)](./Daemons) （[中文](./zh/Daemons)）
- [自定义动作 (Actions)](./Actions) （[中文](./zh/Actions)）
- [配置文件参考 (Configuration Files)](./Configuration-Files) （[中文](./zh/Configuration-Files)）
- [工具类 (Utility Classes)](./Utility-Classes) （[中文](./zh/Utility-Classes)）
- [补丁与 Harmony (Patches & Harmony)](./Patches-and-Harmony) （[中文](./zh/Patches-and-Harmony)）

### 其他 / Other
- [安装与卸载 (Installation)](./Installation) （[中文](./zh/Installation)）
- [扩展作者指南 (Extension Author Guide)](./Extension-Author-Guide) （[中文](./zh/Extension-Author-Guide)）
- [更新日志 (Changelog)](./Changelog) （[中文](./zh/Changelog)）

---

## 📝 项目简介 / About

**KernelExtensions** 是一个使用 **Pathfinder API** 的 Hacknet 模组，旨在扩展游戏中硬编码的机制，为扩展作者提供高度可配置的试炼、虚拟机攻击、飞机守护进程以及一系列自定义动作。

**KernelExtensions** is a Hacknet mod using the **Pathfinder API**, designed to extend hardcoded mechanics in the game. It provides highly configurable trials, VM attacks, an aircraft daemon, and a collection of custom actions for extension authors.

### 前置要求 / Prerequisites

- **Hacknet** DLC **Labyrinths**（必须）
- **Pathfinder** 框架 5.3.4 或更高版本（必须）
- **Hacknet** DLC **Labyrinths** (required)
- **Pathfinder** framework 5.3.4 or higher (required)

> **注意**：本模组必须作为扩展的一部分运行，不支持全局插件模式。  
> **Note**: This mod must run as part of an extension; global plugin mode is not supported.

---

## ❤️ 特别感谢 / Special Thanks

- **April_Crystal**：制作了飞机 Daemon 相关部分，提出了大量宝贵建议，对模组的完善贡献巨大。  
  Created the aircraft daemon component, provided invaluable suggestions, and contributed immensely to the mod's refinement.
- **HN 扩展小屋的朋友们**：积极测试、反馈问题，为模组的稳定性提供了重要帮助。  
  The members of HN 扩展小屋 for actively testing and providing feedback, greatly aiding the mod's stability.

---

## 📂 源代码与问题反馈 / Source Code & Bug Reports

- 源码仓库： [https://github.com/LDTchara/KernelExtensions](https://github.com/LDTchara/KernelExtensions)
- 如有 Bug 或功能建议，请提交 Issue 并附上日志文件（`BepInEx/LogOutput.log`）和配置文件。