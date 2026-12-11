# 🚲 自行车骑鹈鹕 · 跨代模型前端擂台

> **在线试玩地址**：https://dingyi580.github.io/pelican-arena/

这是一个围绕统一前端考题 **「一辆自行车正在骑着一只鹈鹕（A Bicycle Riding a Pelican）」** 构建的跨代大模型交互式实机评测擂台。

## 核心亮点

- **规模**：收录 **160 只** 完整闭合、零外链的实时交互作品，覆盖 **15 大渠道**、**17 家主流模型厂商**。
- **极速按需加载**：首页仅加载元数据，所有模型作品按需拉取并静默预取下一对，手机与弱网环境同样秒开。
- **三大独立赛道**：🎯 纯裸考 API / 🛠️ Agent 盲写 / 👁️ 视觉自审，公平分赛对比。
- **丰富对决模式**：支持三条赛道内全循环 1v1、同模型跨渠道打假、同渠道明牌 PK，以及 **🎛️ 自定义模式 (A vs B)** 全自由编排（单挑车轮战、跨渠道团体战、跨厂商大战，均支持盲斗）。
- **本地无上限永久存档**：投票记录、Elo 天梯、自定义标签全部保存在访问者自己的浏览器 IndexedDB 中，多人访问互不干扰。

## 本地运行

作品是按文件单独拉取的，**直接双击 `index.html`（file:// 协议）浏览器会拦截 fetch，所有作品都加载失败**。在仓库目录起一个静态服务即可：

```sh
python3 -m http.server 8000
# 或者 npx serve .
```

然后访问 http://localhost:8000/ 。零依赖、零构建，任何静态服务器都行。

## 目录结构

```
index.html      擂台本体：样式 + 全部逻辑 + 作品元数据（EMBEDDED_CRICKETS），单文件无构建
entries/        160 只作品，每只一个完整闭合的 HTML（按需拉取，不进首页体积）
.nojekyll       GitHub Pages 直出
```

## 收录一只新作品

1. 把作品的完整 HTML 放进 `entries/<id>.html`。要求**零外链**：全部样式脚本内联，不引用外部 CDN / 图片 / 字体。
2. 在 `index.html` 的 `EMBEDDED_CRICKETS` 数组里加一条元数据：

   ```js
   {
     id: "or-qwen-qwen3.9",              // 唯一 id，与 entries/ 文件名一致
     name: "qwen3.9 [OR]",               // 展示名
     nickname: "OpenRouter · Qwen",      // 副标题
     vendor: "Qwen",                     // 模型厂商
     modelFamily: "qwen3.9",             // 同模型跨渠道打假按它分组
     channelKey: "openrouter",           // 渠道 key（筛选、同渠道 PK 用）
     channelLabel: "OpenRouter",
     channelShort: "OR",
     channelKind: "第三方中转站",
     channelSite: "openrouter.ai",
     channelBadgeClass: "ch-or",         // 角标配色类
     year: 2026, date: "2026-12-01",     // 模型发布年份/日期
     testedAt: "2026-12-11 20:00",       // 实测时间
     toolChain: "直连 API 脚本 (OpenRouter)",
     thinkingLevel: "",                  // 思考档位（如 high），无则留空
     trackKey: "api",                    // 赛道：api（纯裸考 API）/ cli（Agent 盲写）/ visual（视觉自审）
     trackLabel: "🎯 纯裸考 API",
     tier: "新晋踢馆",                    // 档位标签
     elapsedSeconds: 12.3,               // 生成耗时（秒），未知 null
     totalTokens: 3000,                  // 总 token，未知 null
     lines: 200, bytes: 8192,            // 作品行数 / 字节数
     notes: "备注",
     htmlUrl: "./entries/or-qwen-qwen3.9.html?v=<内容哈希>"
   }
   ```

   `htmlUrl` 尾部的 `?v=` 是缓存破坏参数：作品文件内容变了就换一个值（用文件内容的短哈希即可），否则浏览器 `force-cache` 会一直用旧的。

## 数据与存档

- 投票、Elo、自定义标签都在**访问者自己浏览器**的 IndexedDB / localStorage 里，不上传、多人互不干扰；换浏览器/清站数据即丢失。
- 「📁 存档与记录」里可以按存档**导出 JSON** 备份；清票、删档前建议先导出。
- 快捷键：`←` / `→` 翻对战组合。
- 「导入」按钮或拖拽本地 HTML 文件，可以把任意作品拉进自定义对决（只在当前浏览器会话内有效，不进仓库）。
