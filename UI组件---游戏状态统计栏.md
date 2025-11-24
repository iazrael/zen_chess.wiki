# 游戏状态统计栏

<cite>
**本文引用的文件**
- [GameStatsBar.tsx](file://components/GameStatsBar.tsx)
- [TimeAndControlsModule.tsx](file://components/TimeAndControlsModule.tsx)
- [GameView.tsx](file://components/GameView.tsx)
- [App.tsx](file://App.tsx)
- [GameTimer.tsx](file://components/GameTimer.tsx)
- [types.ts](file://api/common/types.ts)
- [constants.ts](file://api/common/constants.ts)
- [chessRules.ts](file://api/chessRules.ts)
- [minimax.ts](file://api/minimax.ts)
- [minimaxV2.ts](file://api/minimaxV2.ts)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介
本文件聚焦“游戏状态统计栏”的设计与实现，围绕悔棋次数与总步数两个指标，解释其在界面中的呈现方式、数据来源、更新机制以及与游戏主流程的集成关系。同时，结合计时器模块与游戏视图的整体布局，说明统计栏如何在桌面端与移动端协同工作，并给出面向开发者的扩展建议与常见问题排查方法。

## 项目结构
- 统计栏由独立组件 GameStatsBar.tsx 实现，负责展示悔棋次数与总步数，并提供“查看历史”入口。
- 统计栏通过 TimeAndControlsModule.tsx 与计时器模块组合，形成侧边栏控制区。
- GameView.tsx 作为游戏主视图容器，将统计栏与棋盘、AI 思考模块等并排布局。
- App.tsx 管理全局游戏状态（包括历史、悔棋次数、总步数等），并向子组件传递统计栏所需的数据与回调。

```mermaid
graph TB
App["App.tsx<br/>全局游戏状态管理"] --> GameView["GameView.tsx<br/>游戏主视图容器"]
GameView --> TimeAndControls["TimeAndControlsModule.tsx<br/>计时器+控制按钮"]
TimeAndControls --> GameStatsBar["GameStatsBar.tsx<br/>游戏状态统计栏"]
GameView --> Board["Board 组件<br/>棋盘渲染"]
TimeAndControls --> GameTimer["GameTimer.tsx<br/>倒计时显示"]
App --> Rules["chessRules.ts<br/>规则与评估"]
App --> Minimax["minimax.ts / minimaxV2.ts<br/>AI 算法"]
```

图表来源
- [GameStatsBar.tsx](file://components/GameStatsBar.tsx#L1-L34)
- [TimeAndControlsModule.tsx](file://components/TimeAndControlsModule.tsx#L1-L122)
- [GameView.tsx](file://components/GameView.tsx#L1-L214)
- [App.tsx](file://App.tsx#L1-L535)
- [GameTimer.tsx](file://components/GameTimer.tsx#L1-L61)
- [chessRules.ts](file://api/chessRules.ts#L1-L390)
- [minimax.ts](file://api/minimax.ts#L1-L125)
- [minimaxV2.ts](file://api/minimaxV2.ts#L1-L487)

章节来源
- [GameStatsBar.tsx](file://components/GameStatsBar.tsx#L1-L34)
- [TimeAndControlsModule.tsx](file://components/TimeAndControlsModule.tsx#L1-L122)
- [GameView.tsx](file://components/GameView.tsx#L1-L214)
- [App.tsx](file://App.tsx#L1-L535)

## 核心组件
- GameStatsBar：展示悔棋次数与总步数，点击“总步数”触发打开历史面板。
- TimeAndControlsModule：整合计时器与控制按钮（悔棋、重来），并在底部嵌入统计栏。
- GameView：在桌面端左侧固定侧栏放置计时器与统计栏，在移动端顶部与底部分别渲染对应模块。
- App：维护历史、悔棋次数、总步数等状态，并向 GameView 传递这些数据与回调。

章节来源
- [GameStatsBar.tsx](file://components/GameStatsBar.tsx#L1-L34)
- [TimeAndControlsModule.tsx](file://components/TimeAndControlsModule.tsx#L1-L122)
- [GameView.tsx](file://components/GameView.tsx#L1-L214)
- [App.tsx](file://App.tsx#L1-L535)

## 架构总览
统计栏位于“计时器+控制按钮”区域的底部，作为游戏状态信息的补充展示。其数据来源于 App 层的状态管理，具体如下：
- 悔棋次数：由 App 在执行悔棋操作时递增。
- 总步数：由 App 维护的走法列表长度决定，每完成一步即追加一条走法记录。

```mermaid
sequenceDiagram
participant U as "用户"
participant GV as "GameView"
participant TCM as "TimeAndControlsModule"
participant GSB as "GameStatsBar"
participant APP as "App"
U->>GV : 点击“总步数”
GV->>TCM : onOpenHistory()
TCM->>GSB : onOpenHistory()
GSB->>APP : onOpenHistory()
APP-->>U : 打开历史面板
```

图表来源
- [GameStatsBar.tsx](file://components/GameStatsBar.tsx#L1-L34)
- [TimeAndControlsModule.tsx](file://components/TimeAndControlsModule.tsx#L1-L122)
- [GameView.tsx](file://components/GameView.tsx#L1-L214)
- [App.tsx](file://App.tsx#L1-L535)

## 详细组件分析

### GameStatsBar 组件
- 职责：展示悔棋次数与总步数，并提供“查看历史”按钮。
- 数据输入：
  - undoCount：来自父组件传递的悔棋次数。
  - totalMoves：来自父组件传递的总步数。
  - onOpenHistory：点击“总步数”时的回调。
- 交互：点击“总步数”按钮触发 onOpenHistory，用于打开历史面板。

```mermaid
flowchart TD
Start(["渲染 GameStatsBar"]) --> RenderHeader["渲染分割线"]
RenderHeader --> RenderCounts["渲染 悔棋次数 与 总步数"]
RenderCounts --> ClickHistory{"点击 历史按钮？"}
ClickHistory --> |是| CallCallback["调用 onOpenHistory()"]
ClickHistory --> |否| End(["结束"])
CallCallback --> End
```

图表来源
- [GameStatsBar.tsx](file://components/GameStatsBar.tsx#L1-L34)

章节来源
- [GameStatsBar.tsx](file://components/GameStatsBar.tsx#L1-L34)

### TimeAndControlsModule 组件
- 职责：在侧边栏区域整合计时器与控制按钮，并在底部嵌入统计栏。
- 数据输入：
  - undoCount、totalMoves：从父组件传递。
  - onOpenHistory：用于打开历史面板。
- 控制按钮：
  - 悔棋按钮：受历史长度、AI 思考状态与游戏状态限制。
  - 重来按钮：重置游戏。
- 计时器：分别显示红方与黑方倒计时，支持超时回调。

```mermaid
classDiagram
class TimeAndControlsModule {
+props : initialTime, gameResetKey, turn, gameStatus, onRedTimeOut(), onBlackTimeOut(), onUndo(), onReset(), onOpenHistory(), historyLength, aiThinking, undoCount, totalMoves
+render()
}
class GameTimer {
+props : initialTime, isActive, onTimeOut, label, colorClass, resetKey
+render()
}
class GameStatsBar {
+props : undoCount, totalMoves, onOpenHistory
+render()
}
TimeAndControlsModule --> GameTimer : "包含"
TimeAndControlsModule --> GameStatsBar : "包含"
```

图表来源
- [TimeAndControlsModule.tsx](file://components/TimeAndControlsModule.tsx#L1-L122)
- [GameTimer.tsx](file://components/GameTimer.tsx#L1-L61)
- [GameStatsBar.tsx](file://components/GameStatsBar.tsx#L1-L34)

章节来源
- [TimeAndControlsModule.tsx](file://components/TimeAndControlsModule.tsx#L1-L122)
- [GameTimer.tsx](file://components/GameTimer.tsx#L1-L61)

### GameView 组件
- 职责：组织页面布局，将计时器与统计栏在桌面端置于左侧，移动端在顶部与底部分别渲染。
- 数据与回调：
  - 传递 undoCount、totalMoves、onOpenHistory 等给 TimeAndControlsModule。
  - 传递初始计时、重置键、游戏状态、AI 思考状态等给计时器模块。

```mermaid
sequenceDiagram
participant GV as "GameView"
participant TCM as "TimeAndControlsModule"
participant GSB as "GameStatsBar"
GV->>TCM : 传入 initialTime/gameResetKey/turn/gameStatus/aiThinking/undoCount/totalMoves
GV->>TCM : 传入 onOpenHistory()
TCM->>GSB : 传入 undoCount/totalMoves/onOpenHistory
GV-->>GV : 根据设备尺寸切换布局
```

图表来源
- [GameView.tsx](file://components/GameView.tsx#L1-L214)
- [TimeAndControlsModule.tsx](file://components/TimeAndControlsModule.tsx#L1-L122)
- [GameStatsBar.tsx](file://components/GameStatsBar.tsx#L1-L34)

章节来源
- [GameView.tsx](file://components/GameView.tsx#L1-L214)

### App 状态与统计栏数据流
- 悔棋次数（undoCount）：
  - 在撤销操作时由 App 递增。
  - 传递至 GameView，再传递至 TimeAndControlsModule，最终传递至 GameStatsBar。
- 总步数（totalMoves）：
  - 由 App 维护的 moveList 长度决定。
  - 传递至 GameView，再传递至 TimeAndControlsModule，最终传递至 GameStatsBar。
- 历史记录（history）：
  - 每步棋都会写入历史，用于悔棋与历史面板展示。
  - 与 undoCount 协同工作，确保悔棋步数正确。

```mermaid
sequenceDiagram
participant APP as "App"
participant GV as "GameView"
participant TCM as "TimeAndControlsModule"
participant GSB as "GameStatsBar"
APP->>APP : 执行一步棋，更新 moveList/lastMove/history
APP->>GV : 传递 undoCount/totalMoves
GV->>TCM : 传递 undoCount/totalMoves
TCM->>GSB : 传递 undoCount/totalMoves
GSB-->>GSB : 展示 悔棋次数 与 总步数
```

图表来源
- [App.tsx](file://App.tsx#L1-L535)
- [GameStatsBar.tsx](file://components/GameStatsBar.tsx#L1-L34)
- [TimeAndControlsModule.tsx](file://components/TimeAndControlsModule.tsx#L1-L122)
- [GameView.tsx](file://components/GameView.tsx#L1-L214)

章节来源
- [App.tsx](file://App.tsx#L1-L535)

## 依赖关系分析
- GameStatsBar 依赖：
  - 类型定义：Color、GameStatus、Move 等来自 types.ts。
  - 常量与初始棋盘：constants.ts。
- TimeAndControlsModule 依赖：
  - GameTimer：计时器组件。
  - GameStatsBar：统计栏组件。
  - 类型定义：Color、GameStatus、AIModel 等来自 types.ts。
- GameView 依赖：
  - Board：棋盘渲染。
  - TimeAndControlsModule：计时器与统计栏。
  - AIThinkingModule：AI 思考模块。
- App 依赖：
  - chessRules：规则与评估。
  - minimax/minimaxV2：AI 算法。
  - types/constants：类型与常量。

```mermaid
graph LR
GSB["GameStatsBar.tsx"] --> Types["types.ts"]
TCM["TimeAndControlsModule.tsx"] --> GTimer["GameTimer.tsx"]
TCM --> GSB
GV["GameView.tsx"] --> TCM
GV --> Board["Board 组件"]
App["App.tsx"] --> GV
App --> Rules["chessRules.ts"]
App --> Minimax["minimax.ts / minimaxV2.ts"]
App --> Types
App --> Constants["constants.ts"]
```

图表来源
- [GameStatsBar.tsx](file://components/GameStatsBar.tsx#L1-L34)
- [TimeAndControlsModule.tsx](file://components/TimeAndControlsModule.tsx#L1-L122)
- [GameTimer.tsx](file://components/GameTimer.tsx#L1-L61)
- [GameView.tsx](file://components/GameView.tsx#L1-L214)
- [App.tsx](file://App.tsx#L1-L535)
- [types.ts](file://api/common/types.ts#L1-L68)
- [constants.ts](file://api/common/constants.ts#L1-L91)
- [chessRules.ts](file://api/chessRules.ts#L1-L390)
- [minimax.ts](file://api/minimax.ts#L1-L125)
- [minimaxV2.ts](file://api/minimaxV2.ts#L1-L487)

章节来源
- [types.ts](file://api/common/types.ts#L1-L68)
- [constants.ts](file://api/common/constants.ts#L1-L91)
- [chessRules.ts](file://api/chessRules.ts#L1-L390)
- [minimax.ts](file://api/minimax.ts#L1-L125)
- [minimaxV2.ts](file://api/minimaxV2.ts#L1-L487)

## 性能考量
- 统计栏本身为纯展示组件，渲染成本极低，无需额外优化。
- 悔棋与总步数的更新发生在 App 层，避免在统计栏内部进行复杂计算。
- 计时器模块按需重置（通过 resetKey），不会影响统计栏显示。
- 在移动端布局中，统计栏与计时器模块均采用条件渲染与类名切换，保持较低的重绘成本。

[本节为通用性能讨论，不直接分析具体文件，故无章节来源]

## 故障排查指南
- 悔棋次数未更新
  - 检查 App 的撤销逻辑是否正确递增 undoCount。
  - 确认 GameView 是否将 undoCount 传递至 TimeAndControlsModule。
  - 确认 TimeAndControlsModule 是否将 undoCount 传递至 GameStatsBar。
- 总步数不正确
  - 检查 App 在每步棋后是否正确追加 moveList。
  - 确认 GameView 将 totalMoves（moveList.length）传递至 TimeAndControlsModule 与 GameStatsBar。
- “查看历史”按钮无效
  - 检查 onOpenHistory 回调是否正确传递至 GameStatsBar。
  - 确认 GameView 的 onToggleHistory 是否能打开历史面板。
- 悔棋按钮不可用
  - 检查历史长度、AI 思考状态与游戏状态是否满足启用条件。
  - 确认按钮禁用逻辑与父组件状态一致。

章节来源
- [App.tsx](file://App.tsx#L1-L535)
- [GameStatsBar.tsx](file://components/GameStatsBar.tsx#L1-L34)
- [TimeAndControlsModule.tsx](file://components/TimeAndControlsModule.tsx#L1-L122)
- [GameView.tsx](file://components/GameView.tsx#L1-L214)

## 结论
游戏状态统计栏通过简洁的 UI 与清晰的数据流，为玩家提供了悔棋次数与总步数的即时反馈。其与计时器模块、历史面板、棋盘与 AI 思考模块共同构成完整的对局体验。App 层的状态管理确保了统计数据的准确性与一致性，而组件间的职责分离使得扩展与维护更加便捷。