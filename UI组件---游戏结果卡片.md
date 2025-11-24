# 游戏结果卡片

<cite>
**本文引用的文件**
- [components/GameResultCard.tsx](file://components/GameResultCard.tsx)
- [App.tsx](file://App.tsx)
- [api/common/types.ts](file://api/common/types.ts)
- [api/common/constants.ts](file://api/common/constants.ts)
- [api/chessRules.ts](file://api/chessRules.ts)
- [api/minimax.ts](file://api/minimax.ts)
- [api/minimaxV2.ts](file://api/minimaxV2.ts)
- [services/minimaxService.ts](file://services/minimaxService.ts)
- [services/minimaxWorker.ts](file://services/minimaxWorker.ts)
- [services/openaiService.ts](file://services/openaiService.ts)
- [components/GameView.tsx](file://components/GameView.tsx)
- [components/HistoryModal.tsx](file://components/HistoryModal.tsx)
- [utils/env.ts](file://utils/env.ts)
- [package.json](file://package.json)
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
本节介绍“游戏结果卡片”的作用与定位：在对局结束时，根据游戏模式（PVP 或 AI）与胜负状态展示对局摘要、统计数据与互动操作（查看棋谱、关闭等）。卡片还支持将当前界面导出为图片（注释掉的功能），并配合全局音效与庆祝动画增强体验。

## 项目结构
围绕“游戏结果卡片”，涉及的关键模块包括：
- 视图层：App.tsx 控制游戏生命周期与结果卡片的显示时机；GameView.tsx 展示棋盘与计时器；HistoryModal.tsx 展示棋谱。
- 业务规则：api/chessRules.ts 提供将死判定、走法合法性、棋盘复制与评估等能力。
- AI 与算法：api/minimax.ts、api/minimaxV2.ts 提供传统 Minimax 算法；services/minimaxService.ts 通过 Worker 或 API 调用；services/openaiService.ts 通过 LLM 提供 AI 下法。
- 类型与常量：api/common/types.ts、api/common/constants.ts 定义棋盘、颜色、棋子类型、初始布局等。
- 环境与工具：utils/env.ts 提供 API 基础地址构建；package.json 描述依赖与脚本。

```mermaid
graph TB
subgraph "视图层"
App["App.tsx"]
GameView["GameView.tsx"]
ResultCard["GameResultCard.tsx"]
History["HistoryModal.tsx"]
end
subgraph "业务规则"
Rules["api/chessRules.ts"]
end
subgraph "AI与算法"
MiniV1["api/minimax.ts"]
MiniV2["api/minimaxV2.ts"]
MiniSvc["services/minimaxService.ts"]
MiniWkr["services/minimaxWorker.ts"]
OpenAIService["services/openaiService.ts"]
end
subgraph "类型与常量"
Types["api/common/types.ts"]
Consts["api/common/constants.ts"]
end
Env["utils/env.ts"]
App --> GameView
App --> ResultCard
App --> History
App --> Rules
App --> MiniSvc
MiniSvc --> MiniWkr
MiniSvc --> MiniV1
MiniSvc --> MiniV2
App --> OpenAIService
App --> Types
App --> Consts
App --> Env
```

图表来源
- [App.tsx](file://App.tsx#L443-L533)
- [GameView.tsx](file://components/GameView.tsx#L1-L214)
- [GameResultCard.tsx](file://components/GameResultCard.tsx#L1-L357)
- [HistoryModal.tsx](file://components/HistoryModal.tsx#L1-L58)
- [api/chessRules.ts](file://api/chessRules.ts#L1-L390)
- [api/minimax.ts](file://api/minimax.ts#L1-L125)
- [api/minimaxV2.ts](file://api/minimaxV2.ts#L1-L487)
- [services/minimaxService.ts](file://services/minimaxService.ts#L1-L66)
- [services/minimaxWorker.ts](file://services/minimaxWorker.ts#L1-L19)
- [services/openaiService.ts](file://services/openaiService.ts#L1-L37)
- [api/common/types.ts](file://api/common/types.ts#L1-L68)
- [api/common/constants.ts](file://api/common/constants.ts#L1-L91)
- [utils/env.ts](file://utils/env.ts#L1-L51)

章节来源
- [App.tsx](file://App.tsx#L443-L533)
- [components/GameResultCard.tsx](file://components/GameResultCard.tsx#L1-L357)

## 核心组件
- 游戏结果卡片（GameResultCard）
  - 接收参数：游戏状态、模式（PVP/AI）、AI 模型、难度、算法版本、LLM 提供商、总时长、悔棋次数、将军次数、总步数、回调（关闭、查看棋谱）。
  - 行为：根据胜负与模式渲染不同主题样式与文案；格式化时间；根据 AI 模型与提供商选择难度与算法描述；随机输出祝贺/鼓励语句；可导出图片（当前注释）。
- App.tsx 中的触发逻辑
  - 在游戏结束（任一方胜）时，计算总时长，播放音效，并延时显示结果卡片。
  - 将游戏状态、统计数据与回调传递给 GameResultCard。

章节来源
- [components/GameResultCard.tsx](file://components/GameResultCard.tsx#L1-L357)
- [App.tsx](file://App.tsx#L117-L141)
- [App.tsx](file://App.tsx#L511-L530)

## 架构总览
下面的序列图展示了从游戏结束到结果卡片呈现的完整流程，以及用户与组件之间的交互。

```mermaid
sequenceDiagram
participant Game as "App.tsx"
participant View as "GameView.tsx"
participant Card as "GameResultCard.tsx"
participant Hist as "HistoryModal.tsx"
participant Rules as "api/chessRules.ts"
Game->>Game : "监听 gameStatus 变化"
Game->>Game : "计算总时长毫秒->秒"
Game->>Game : "播放音效胜利/失败"
Game->>Game : "延时显示结果卡片"
Game->>Card : "传入 gameStatus、gameMode、aiModel、diff、algo、provider、totalTime、undo、check、moves"
Card-->>Game : "onClose()"
Card-->>Hist : "onViewHistory() -> 切换到历史面板"
Note over Game,Card : "用户点击“查看棋谱”或“关闭”"
```

图表来源
- [App.tsx](file://App.tsx#L117-L141)
- [App.tsx](file://App.tsx#L511-L530)
- [components/GameResultCard.tsx](file://components/GameResultCard.tsx#L1-L357)
- [components/HistoryModal.tsx](file://components/HistoryModal.tsx#L1-L58)

## 详细组件分析

### 游戏结果卡片（GameResultCard）
- 数据来源与映射
  - 胜负判断：AI 模式下以红方胜利为“胜利”；PVP 模式下以红/黑胜利分别判定。
  - 时间格式化：将秒转换为“分+秒”字符串。
  - 难度与算法描述：根据 AI 模型（传统/LLM）与提供商映射文案。
  - 随机消息：根据胜负与模式输出不同风格的祝贺/鼓励语句。
- 视觉与交互
  - 胜利时采用暖色渐变背景与奖杯图标；失败时采用灰色系与爱心装饰。
  - 支持导出图片（当前注释掉）。
  - 操作按钮：查看棋谱、关闭。
- 与 App.tsx 的集成
  - App.tsx 在游戏结束时计算总时长并播放音效，随后延迟显示卡片。
  - 将 undoCount、checkCount、moveList.length 等数据传入卡片。

```mermaid
flowchart TD
Start(["进入 GameResultCard 渲染"]) --> Mode{"游戏模式？"}
Mode --> |AI| CheckWin{"是否红方胜利？"}
Mode --> |PVP| CheckPVP{"红方/黑方胜利？"}
CheckWin --> |是| Victory["渲染胜利样式<br/>显示奖杯/星/火花"]
CheckWin --> |否| Defeat["渲染失败样式<br/>显示爱心"]
CheckPVP --> |红方| RedWin["渲染红方胜利文案"]
CheckPVP --> |黑方| BlackWin["渲染黑方胜利文案"]
Victory --> Stats["渲染对战数据统计<br/>总步数/将军次数/悔棋次数"]
Defeat --> Stats
RedWin --> Stats
BlackWin --> Stats
Stats --> Msg["随机祝贺/鼓励语句"]
Msg --> Actions["渲染操作按钮<br/>查看棋谱/关闭"]
Actions --> End(["完成渲染"])
```

图表来源
- [components/GameResultCard.tsx](file://components/GameResultCard.tsx#L1-L357)

章节来源
- [components/GameResultCard.tsx](file://components/GameResultCard.tsx#L1-L357)

### App.tsx 中的游戏结束与卡片展示
- 结束条件
  - 当 gameStatus 变为红胜或黑胜时，计算总时长（毫秒差转秒），播放对应音效（AI 胜负不同，PVP 均为胜利音效），延时 500ms 后显示结果卡片。
- 数据聚合
  - totalTime：由游戏开始时间与当前时间差计算。
  - undoCount、checkCount：在落子与将军判定时更新。
  - totalMoves：基于 moveList 长度。
- 与 GameView 的衔接
  - GameView 作为棋盘与计时器的容器，GameResultCard 作为覆盖层弹出。

```mermaid
sequenceDiagram
participant App as "App.tsx"
participant Timer as "计时器/音效"
participant Card as "GameResultCard.tsx"
App->>Timer : "计算 gameDuration秒"
App->>Timer : "根据 gameMode/gameStatus 播放音效"
App->>App : "setTimeout(500ms)"
App->>Card : "setShowResultCard(true)"
Card-->>App : "onClose() / onViewHistory()"
```

图表来源
- [App.tsx](file://App.tsx#L117-L141)
- [App.tsx](file://App.tsx#L511-L530)

章节来源
- [App.tsx](file://App.tsx#L117-L141)
- [App.tsx](file://App.tsx#L511-L530)

### AI 与算法对结果的影响
- 传统 Minimax（v1/v2）
  - v1：简单 Minimax + Alpha-Beta，适合演示；可通过服务层通过 Worker 或 API 调用。
  - v2：包含置换表、历史表、杀手走法、空步裁剪、迭代加深等高级优化，适合更稳健的 AI。
- LLM AI
  - 通过 openaiService 发送棋盘、轮次、提供商与上一步信息，获得最佳走法与理由。
- 与结果卡片的关系
  - 结果卡片显示 AI 模型、难度/算法版本、提供商等信息，便于复盘与分享。

章节来源
- [api/minimax.ts](file://api/minimax.ts#L1-L125)
- [api/minimaxV2.ts](file://api/minimaxV2.ts#L1-L487)
- [services/minimaxService.ts](file://services/minimaxService.ts#L1-L66)
- [services/minimaxWorker.ts](file://services/minimaxWorker.ts#L1-L19)
- [services/openaiService.ts](file://services/openaiService.ts#L1-L37)

## 依赖关系分析
- 组件耦合
  - GameResultCard 仅依赖类型与常量（GameStatus、AIModel 等），保持低耦合。
  - App.tsx 作为协调者，负责将状态与回调注入 GameResultCard。
- 外部依赖
  - html2canvas（图片导出，当前注释）。
  - lucide-react（图标）。
  - comlink（Worker 通信）。
  - @google/genai（LLM 依赖，用于 openaiService）。
- 环境与 API
  - utils/env.ts 提供 API 基础地址构建，支持本地/部署环境切换。

```mermaid
graph LR
Result["GameResultCard.tsx"] --> Types["api/common/types.ts"]
Result --> Consts["api/common/constants.ts"]
App["App.tsx"] --> Result
App --> Rules["api/chessRules.ts"]
App --> MiniSvc["services/minimaxService.ts"]
MiniSvc --> MiniWkr["services/minimaxWorker.ts"]
MiniSvc --> MiniV1["api/minimax.ts"]
MiniSvc --> MiniV2["api/minimaxV2.ts"]
App --> OpenAIService["services/openaiService.ts"]
App --> Env["utils/env.ts"]
App --> Pkg["package.json"]
```

图表来源
- [components/GameResultCard.tsx](file://components/GameResultCard.tsx#L1-L357)
- [App.tsx](file://App.tsx#L443-L533)
- [api/common/types.ts](file://api/common/types.ts#L1-L68)
- [api/common/constants.ts](file://api/common/constants.ts#L1-L91)
- [api/chessRules.ts](file://api/chessRules.ts#L1-L390)
- [api/minimax.ts](file://api/minimax.ts#L1-L125)
- [api/minimaxV2.ts](file://api/minimaxV2.ts#L1-L487)
- [services/minimaxService.ts](file://services/minimaxService.ts#L1-L66)
- [services/minimaxWorker.ts](file://services/minimaxWorker.ts#L1-L19)
- [services/openaiService.ts](file://services/openaiService.ts#L1-L37)
- [utils/env.ts](file://utils/env.ts#L1-L51)
- [package.json](file://package.json#L1-L35)

章节来源
- [package.json](file://package.json#L1-L35)
- [utils/env.ts](file://utils/env.ts#L1-L51)

## 性能考量
- 导出图片
  - html2canvas 在大尺寸 DOM 上可能阻塞主线程，建议在空闲时段触发或限制缩放比例。
- AI 计算
  - v2 版本具备多项优化，适合更长时限；v1 适合演示与快速反馈。
  - Worker 与 API 两种路径需根据网络与性能选择，避免 UI 卡顿。
- 动画与音效
  - 结果卡片与胜利动画在结束时延时展示，确保音效优先播放，提升反馈及时性。

[本节为通用指导，无需特定文件来源]

## 故障排查指南
- 结果卡片未显示
  - 检查 gameStatus 是否为红胜或黑胜；确认 App.tsx 中的延时与 setShowResultCard 流程。
  - 确认 totalTime、undoCount、checkCount、moveList.length 是否正常传入。
- 导出图片无效
  - 当前导出逻辑被注释；如需启用，请取消注释并确保 html2canvas 可用。
- AI 下法异常
  - 检查 minimaxService 的 Worker/API 路径与返回值；确认 provider 与 lastMove 参数。
- 环境 API 地址
  - 使用 utils/env.ts 的 buildApiUrl 构建完整 URL；在部署环境确认 API_BASE_URL。

章节来源
- [App.tsx](file://App.tsx#L117-L141)
- [App.tsx](file://App.tsx#L511-L530)
- [services/minimaxService.ts](file://services/minimaxService.ts#L1-L66)
- [services/openaiService.ts](file://services/openaiService.ts#L1-L37)
- [utils/env.ts](file://utils/env.ts#L1-L51)

## 结论
游戏结果卡片作为对局结束后的总结与互动入口，通过简洁的视觉设计与丰富的统计数据，帮助玩家回顾对局要点。其与 App.tsx 的紧密协作确保了在合适时机展示，并结合 AI 与规则模块提供了准确的数据来源。未来可在导出图片、统计维度与文案个性化方面进一步扩展。