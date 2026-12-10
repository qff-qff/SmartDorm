# 智宿联动 SmartDorm

智慧宿舍场景规则编排与交互仿真系统。HarmonyOS 应用，ArkTS + ArkUI 开发，《移动应用开发基础》期末大作业（物联网工程专业，个人独立完成）。

没有真实硬件。宿舍里的灯、排风扇、空调、插座和温湿度传感器全部在本地仿真，应用完整实现"传感器读数 → 规则判定 → 执行器动作 → 日志记录"这条物联网基本回路，并允许用户自己编排联动规则，例如：

- 时段 23:00 – 05:00（跨夜）→ 关闭照明灯
- 温度 > 30 ℃ 或者 温度 < 0 ℃ → 开启空调
- 照明灯已关闭 并且 时段 22:00 – 06:00 → 关闭智能插座

多个条件可选"全部满足（并且）"或"任一满足（或者）"。

设备状态、规则和日志保存在 Preferences 中，关闭应用再打开不会丢失。

详细设计见 [SRS.md](./SRS.md)。

## 截图

| 设备总览 | 传感器调节与模拟时钟 | 规则管理 |
| :---: | :---: | :---: |
| <img src="docs/screenshots/01-home.png" width="220" alt="首页设备总览"> | <img src="docs/screenshots/02-sensor.png" width="220" alt="传感器与模拟时钟"> | <img src="docs/screenshots/03-rules.png" width="220" alt="规则列表"> |

| 新建 / 编辑规则 | 联动日志 | 自动触发效果 |
| :---: | :---: | :---: |
| <img src="docs/screenshots/04-rule-edit.png" width="220" alt="规则编辑"> | <img src="docs/screenshots/05-logs.png" width="220" alt="联动日志"> | <img src="docs/screenshots/06-auto-trigger.png" width="220" alt="规则触发后设备状态变化"> |

## 演示视频

完整操作演示见 [`docs/recordings/demo.mp4`](docs/recordings/demo.mp4)。

<video src="docs/recordings/demo.mp4" controls width="480" title="SmartDorm 功能演示"></video>

## 功能清单

| 模块 | 功能 |
| --- | --- |
| 设备总览 | 5 台仿真设备卡片，显示名称与状态；点击卡片开关灯、排风扇、空调、插座 |
| 传感器仿真 | 温湿度每 3 秒自动变化，空调、排风扇开启时温度向更低的目标值回落；卡片上有"温度 ±1""湿度 ±5"按钮，可手动注入读数 |
| 模拟时钟 | 首页可把"当前小时"拨快或拨慢，用来验证夜间类规则，随时恢复系统时间 |
| 规则管理 | 新建、编辑、删除规则；单条规则可启用或停用；列表中以文字显示规则内容 |
| 规则条件 | 温度、湿度、设备开关状态、时段（起止小时，可跨夜）；多个条件可选"全部满足"或"任一满足" |
| 规则校验 | 保存前检查名称、数值范围、时段起止、设备有效性、条件与动作是否相同，不合格时提示原因 |
| 规则引擎 | 每 2 秒检测所有已启用规则；条件由不成立变为成立时执行一次动作；目标设备已在目标状态时不重复执行 |
| 联动日志 | 记录每次自动触发的时间、规则名、规则内容、执行结果；最新在前，最多 200 条，可清空 |
| 数据持久化 | 设备状态、规则、日志、模拟时钟存入 Preferences，重启后恢复 |
| 恢复默认 | 首页底部一键恢复默认设备与规则，清空日志 |

首次启动自带两条示例规则：`夜间关灯`（跨夜时段）、`空调自启动`（OR 组合）。

## 开发环境

| 项目 | 说明 |
| --- | --- |
| IDE | DevEco Studio（需包含 HarmonyOS SDK 5.0.5(17)） |
| 系统 SDK | HarmonyOS 5.0.5，API 17（`compatibleSdkVersion` 与 `targetSdkVersion` 均为 `5.0.5(17)`） |
| 应用模型 | Stage 模型，单模块 `entry`，设备类型 phone / tablet / 2in1 |
| 语言与框架 | ArkTS、声明式 ArkUI |
| 使用的官方 Kit | `@kit.ArkUI`（router、promptAction、window）、`@kit.ArkData`（preferences）、`@kit.AbilityKit` |
| 第三方依赖 | 无 |
| 运行目标 | HarmonyOS 模拟器或真机 |

## 项目结构

```
SmartDorm/
├── AppScope/                      应用级配置（bundleName: com.example.smartdorm）
├── build-profile.json5            构建配置
└── entry/src/main/ets/
    ├── common/Constants.ets       设备类型、条件类型、存储键、轮询间隔
    ├── model/Models.ets           Device / Condition / Rule / LogRecord / Settings
    ├── store/AppStore.ets         全局状态：持有数据、持久化、通知页面刷新
    ├── engine/RuleEngine.ets      规则引擎：2 s 轮询 + 3 s 传感器仿真
    ├── utils/
    │   ├── RuleParser.ets         条件求值、规则文字化、保存校验
    │   ├── StorageUtil.ets        Preferences 封装
    │   └── TimeUtil.ets           时间格式化
    ├── components/                DeviceCard / RuleItem / LogCard
    ├── pages/                     Index / RuleListPage / RuleEditPage / LogPage
    └── entryability/EntryAbility.ets   初始化存储 → 启动引擎 → 加载首页
```

## 编译运行

1. 克隆或下载本仓库，解压 `SmartDorm.zip`，得到 `SmartDorm` 工程目录。
2. 打开 DevEco Studio，选择 **File → Open**，选中解压出的 `SmartDorm` 目录（目录下有 `build-profile.json5`）。
3. 在 **File → Settings → Languages & Frameworks → SDK**（macOS 为 Preferences）确认已安装 HarmonyOS 5.0.5(17) 的 SDK，没有则勾选安装。
4. 等待工程自动 Sync。若同步或编译报错，关闭工程，删除 `oh_modules`、`.hvigor`、`entry/build` 三个目录后重新打开。
5. 准备运行设备：
   - 模拟器：**Tools → Device Manager → New Emulator**，选择 Phone 型号和 API 17 的系统镜像，创建后启动。
   - 真机：开启开发者模式与 USB 调试后连接。真机运行需要签名，在 **File → Project Structure → Signing Configs** 勾选 **Automatically generate signature**，按提示登录华为开发者账号。
6. 顶部运行目标选择 `entry` 和刚才的设备，点击 **Run**。
7. 仅需安装包时，可用 **Build → Build Hap(s)/APP(s) → Build Hap(s)**，产物在 `entry/build/default/outputs/default/`。该目录下的 `.hap` 未签名，不能直接安装到真机。

## 快速验证

| 想验证的内容 | 操作 | 现象 |
| --- | --- | --- |
| 手动控制 | 点"照明灯"卡片 | ON / OFF 切换 |
| 温度规则 | 传感器卡片连点"温度 +1"超过 30 ℃ | 约 2 秒内空调自动开启，日志新增"空调自启动" |
| 不重复触发 | 空调开启后手动关掉，温度保持 > 30 ℃ | 空调不会被再次打开 |
| 时间规则 | 先打开照明灯，再用"+1h"把时间拨到 23 点 | 约 2 秒内照明灯自动关闭，日志新增"夜间关灯" |
| 自定义规则 | 规则管理 → 新建"湿度 > 70 → 开启排风扇"，再点"湿度 +5" | 排风扇自动开启 |
| 重启保留数据 | 做完以上操作后，划掉应用后台再重新打开 | 设备状态、规则、日志、模拟时间都在 |
| 重置 | 首页底部"恢复默认数据" | 回到初始设备与两条示例规则 |

完整用例见 [SRS.md 第 8 节](./SRS.md#8-验收用例)。

## 实现要点

- **上升沿触发**：引擎记录每条规则上一轮的判定结果，只在"由不成立变成立"的那一轮执行动作。手动关掉被规则打开的设备后不会被立刻再打开，日志也不会刷屏。
- **传感器闭环**：仿真读数向目标温度回归，空调开启时目标 22 ℃，排风扇开启时 26 ℃，都没开时 28 ℃，执行器的动作会反过来影响后续读数。
- **单向数据流**：页面只读取 `AppStore` 返回的副本，所有修改都走 `AppStore` 的方法，由它完成持久化并通知订阅的页面。手动操作、规则联动、传感器仿真三种来源共用同一条更新路径。
- **模拟时钟**：时间类规则可以在任意时刻验证，设置同样会被持久化。

## 已知限制

- 一条规则只有一个动作，条件组合方式对整条规则统一为"并且"或"或者"。
- 规则引擎只在应用运行期间工作，没有后台常驻。
- 编辑页不提供"当前小时比较"条件，时间类条件统一用"时段"表示。
- 示例规则只在首次启动时写入；从旧版本升级后若仍是旧规则，可用首页"恢复默认数据"更新。

## 技术文档

[SRS.md](./SRS.md)：软件需求说明书，含功能模块、系统架构、模块接口、数据结构、存储方案。
