<div align="center">

# 测试鸭 - 交互式网络安全自学网

**纯前端实现的免费游戏化 Web 安全靶场，在 30 多个真实漏洞关卡中边玩边学网络安全**

由 [程序员鱼皮](http://dogyupi.com/) 开源维护

[在线体验](http://ceshiya.yupi.icu) · [演示视频](https://www.bilibili.com/video/BV1y14y1175y/) · [项目介绍](#-项目介绍) · [快速上手](#-20-秒学会使用) · [本地启动](#-1-分钟本地启动) · [技术选型](#-技术选型) · [核心设计](#-核心设计) · [常见问题](#-常见问题)

</div>

---

## 📖 项目介绍

测试鸭（又名“测逝鸭”）是一个完全免费的交互式网络安全自学教程网站，由 [程序员鱼皮](http://dogyupi.com/) 基于早年遭遇真实攻击的开源项目 [面试刷题网（面试鸭）](https://github.com/liyupi/mianshiya-public) 改造而来。与传统枯燥的理论文档不同，项目把真实线上网站容易踩到的安全隐患浓缩成了 30 多个可动手探索的漏洞关卡，涵盖逻辑漏洞、接口绕过、前端校验失效、XSS 跨站脚本以及异常并发等常见 Web 安全问题。你在页面上自由探索、寻找提示并亲手触发漏洞的过程中，就能轻松理解漏洞成因与防护思路。

![测试鸭交互式网络安全自学网首页界面预览](./doc/image-20230823160407630.png)

很多初学网站开发的同学在项目上线初期，容易因为忽略前端校验之外的服务端防护、接口鉴权或并发限制等细节而遭受攻击，最终造成时间和经济上的损失。测试鸭正是希望通过游戏化的互动方式，让前端工程师、后端程序员、网络安全新手以及计算机专业学生在零风险的模拟环境里建立起扎实的安全防护意识。

> 请始终牢记，学习网络安全知识的目的是保护系统与防御风险，切勿利用相关技术去攻击未授权的真实网站或从事任何违法行为。

## 🎮 20 秒学会使用

为了让你不需要翻阅冗长的说明书就能直接开玩，网站内置了完整的新手引导与配套工具，只需短短二十秒即可上手闯关。

首次进入主页时，系统会自动弹出新手引导窗口，一步步提示你该如何观察页面并尝试发现网站漏洞，你只需要跟随引导逐步点击下一步即可熟悉整体玩法。

![测试鸭首次进入页面的 Intro.js 新手引导界面](./doc/image-20230823160342554.png)

进入自由探索阶段后，页面上的任意按钮、表单或输入框都可能暗藏玄机。举个简单的例子，你可以尝试连续快速点击“收藏”按钮，不给前端状态留出更新窗口，隐藏的逻辑漏洞就会立刻暴露出来。每当你成功找出一个 Bug，站长鱼皮的“血鸭值”都会急速攀升，同时页面会弹出对应的网络安全小知识点以及一张鱼皮的趣味发飙图，集齐全部五张彩蛋图还能解锁隐藏彩蛋。

![测试鸭发现逻辑漏洞触发过关弹窗与知识点解析](./doc/image-20230823161415988.png)

当普通界面点击不足以触发某些深层漏洞时，你可以打开页面右下角自带的攻击工具箱。借助里面的请求构造工具，你能够绕过前端界面限制，直接向模拟后端发起自定义请求，直观体会“仅靠前端校验完全不可信”的安全原则。

![测试鸭内置游戏工具箱支持构造请求绕过前端校验](./doc/image-20230823161558892.png)

在闯关过程中，你随时可以点击右下角的 Bug 图标呼出游戏面板，查看当前的得分进度、已经攻破的漏洞清单、开启或关闭提示，还可以查看自己的闯关排名。

![测试鸭游戏面板展示得分进度、已发现漏洞与排行榜](./doc/image-20230823161933802.png)

## 🚀 1 分钟本地启动

整个项目采用纯前端架构实现，不需要搭建数据库，也不需要配置任何后端环境，因此本地运行非常轻松。由于在线演示站点访问人数较多时偶尔会出现卡顿，更推荐直接拉取代码到本地体验或进行二次开发。

首先将本仓库代码克隆到本地并进入项目根目录，接着运行依赖安装命令并启动本地开发服务器即可在浏览器中访问完整靶场。

```bash
git clone https://github.com/liyupi/ceshiya.git
cd ceshiya
npm install
npm run dev
```

## ✨ 功能与特性

为了让漏洞场景贴近真实生产环境，测试鸭保留了一个完整面试刷题网站的前端业务界面，并在此基础上叠加了游戏化的安全闯关机制。在基础业务层面，页面覆盖了题目搜索、创建题目、用户注册与登录、个人中心、题目选取、分类筛选、遇到题目记录以及收藏点赞等常见交互流程，让你在熟悉的真实业务里寻找安全隐患。在安全实训层面，系统内置了超过 30 个交互式 Bug 关卡，同时配备用于辅助调试的游戏工具箱以及记录得分与提示的游戏面板，兼顾趣味性与教学价值。

## 🔧 技术选型

有些开发者会好奇，为什么测试鸭要选择纯前端方案而不搭建真实后端。主要原因有两点，一方面这个平台更侧重前端交互与沉浸式教学，不需要持久化存储用户数据，另一方面纯前端静态部署可以彻底避免真实服务器被反复攻击的风险，同时也大幅降低了运维和服务器成本。因此即使你目前没有任何后端基础，也能顺畅阅读源码并参与改造。

| 技术维度 | 选用技术与说明 |
| --- | --- |
| 核心框架 | React、Umi 前端应用框架 |
| 项目脚手架 | Ant Design Pro 企业级中后台脚手架 |
| UI 组件库 | Ant Design 与 Ant Design Pro Components |
| 编程语言与样式 | TypeScript 静态类型约束与 Less 样式预处理器 |
| 构建与工程化 | Webpack 打包工具，配合 ESLint、StyleLint 与 Prettier 保障代码规范 |
| 新手引导库 | Intro.js 实现分步骤交互式页面引导 |

## 📐 核心设计

除了作为网络安全自学靶场使用之外，测试鸭本身也是一份很好的前端工程化与模块化设计案例。下面分享将普通全栈业务改造为纯前端交互式教学网站的核心思路，方便你参考并改造自己的项目。

### 网站静态化改造流程

测试鸭由早期的全栈开源项目 [面试鸭](https://github.com/liyupi/mianshiya-public) 演进而来，这套通用的纯前端教学化改造流程一共分为三个步骤。第一步是完成基础前端页面的开发，如果你已经有现成的前端项目则可以直接复用。第二步是实现页面数据静态化，也就是在项目中新建 `mock` 目录存放手工构造的模拟数据，并将原本请求后端接口的 `service` 层代码统一改为读写本地 `mock` 数据，从而摆脱服务端依赖。第三步则是在无侵入的前提下接入独立的游戏机制。

![测试鸭通过 mock 目录静态化改造 service 层实现零后端运行](./doc/image-20230823163057976.png)

### 模块化游戏机制与埋点触发

遵循组件化与低耦合的设计思想，项目把所有和闯关逻辑相关的代码集中封装在 `src/games` 目录之下，并对外暴露一个统一的 `GameBox` 组件供页面引入，避免把大量游戏状态代码杂糅进原有业务页面里。

![测试鸭 games 目录模块化封装 GameBox 组件结构图](./doc/image-20230823163219925.png)

为了精准感知用户何时触发了某个漏洞并判定过关，项目借鉴了前端监控业务中的“埋点”思路。第一步是在 `gameUnit.ts` 中集中定义每个漏洞关卡单元（Unit）的元数据，包括唯一标识、漏洞描述、漏洞分类、分值与对应的安全知识点。

```ts
/**
 * 游戏单元类型
 */
export type GameUnitType = {
  key: string;
  desc: string;
  type: string;
  score: number;
  knowledge: string;
  no?: number; // 题号
  href?: string; // 更多知识的链接
};

/**
 * 游戏单元列表
 */
const GAME_UNIT_LIST: GameUnitType[] = [
  {
    key: 'favourInfinite',
    desc: '收藏按钮可以无限点击',
    type: '逻辑漏洞',
    score: 1,
    knowledge: '网页前端和后端都要对收藏状态进行控制，防止收藏数异常',
  },
  {
    key: 'thumbUpInfinite',
    desc: '点赞可以无限点击',
    type: '逻辑漏洞',
    score: 1,
    knowledge: '网页前端和后端都要对点赞状态进行控制，防止点赞数异常',
  },
];
```

第二步是编写全局游戏状态管理文件 `gameState.tsx`，用来统一维护初始化状态、当前累计分数、提示开关以及已经攻破的关卡列表。

```ts
/**
 * 游戏全局状态类型
 * @author http://dogyupi.com/ yupi
 */
export type GameStateType = {
  init: boolean; // 是否为初始化
  score: number; // 当前分数
  gameTip: boolean; // 是否开启提示
  succeedUnitList: string[]; // 已通过的关卡
};
```

第三步是提供通用的过关上报函数 `doGameUnitSucceed`。该函数接收关卡单元的 `key`，在校验去重后自动累加得分、弹出趣味提示框并持久化更新全局游戏状态。

```ts
/**
 * 完成游戏
 * @param key
 */
const doGameUnitSucceed = (key: string) => {
  // 已经完成
  if (gameState.succeedUnitList.includes(key)) {
    return;
  }
  gameState.succeedUnitList.push(key);
  const unit = GAME_UNIT_MAP[key];
  gameState.score += unit.score;
  setTimeout(() => {
    Modal.success({
      title: `太棒了，鱼皮的血鸭又高了！😡 ${gameState.score - unit.score} +${unit.score}`,
      content: ...,
      okText: '继续加油！',
    });
  }, 1000);
  updateGameState(gameState);
};
```

完成这套基础设施之后，在任意业务交互中接入新关卡就会变得非常轻量。例如在点赞函数中，只需要判断用户的点赞次数是否超过预设阈值，满足条件后调用 `doGameUnitSucceed('thumbUpInfinite')` 即可触发完整的过关反馈。

```ts
const doThumbUp = async (id: string) => {
  setThumbLoading(true);
  const res = await thumbUpComment(id);
  if (res === 1 || res === -1) {
    comment.thumbNum = (comment.thumbNum ?? 0) + res;
    // 点赞数 > 9 则过关
    if (comment.thumbNum > 9) {
      // 注意这行代码是关键，触发过关
      doGameUnitSucceed('thumbUpInfinite');
    }
  }
};
```

### 新手指引与游戏工具箱实现

为了让零经验的访问者也能顺利开启探索，项目在 `GameBox` 游戏组件中引入了 `Intro.js` 来配置分步引导步骤，并配合 `LocalStorage` 识别用户是否为首次访问，从而自动触发新手引导流程。

```ts
const [steps] = useState([
  {
    title: '欢迎来到测逝鸭 🦆',
    intro: '这是一个锻炼你网络安全能力的破站，准备好旅程了么？🧑🏻‍🦲',
    position: 'top',
  },
  {
    title: '目标 🎯',
    intro:
      '你要做的就是运用你的智慧和强大的洞察力，尽可能多地发现并利用该网站的 Bug、对网站造成破坏！🦖',
    nextLabel: '应该的应该的',
  },
  ...
]);
```

至于右下角的游戏工具箱（`ToolBox.tsx`），其本质上是一组面向特定漏洞场景的定制化辅助页面，每一款小工具都以独立页面的形式存放在 `src/games/tools` 目录中，后续想要扩展新的渗透辅助工具时只需要按模块新增页面并注册即可。

## 📂 目录结构

清晰的目录划分能帮助你快速定位业务页面与游戏引擎代码，方便阅读源码或贡献新的安全关卡。

| 路径 | 职责说明 |
| --- | --- |
| `public/` | 存放网站图标与公共静态资源 |
| `config/` | 存放 Umi 项目配置，其中 `routes.ts` 定义全局路由表 |
| `doc/` | 存放项目说明文档与截图资源 |
| `src/assets/` | 存放前端局部静态资源 |
| `src/components/` | 存放通用 UI 业务组件 |
| `src/constant/` | 存放全局常量定义 |
| `src/games/` | 存放核心游戏逻辑，包含 `GameBox.tsx`（游戏入口组件）、`gameState.tsx`（状态管理）、`gameUnit.tsx`（关卡单元定义）、`ToolBox.tsx`（工具箱）及 `tools/`（具体辅助工具） |
| `src/layouts/` | 存放全局页面布局组件 |
| `src/mock/` | 存放静态化改造所需的本地模拟数据 |
| `src/models/` | 存放前端数据模型定义 |
| `src/pages/` | 存放面试刷题业务功能页面 |
| `src/services/` | 存放对接模拟数据的业务服务层 |
| `src/plugins/` | 存放第三方扩展插件 |
| `src/wrappers/` | 存放路由增强封装，其中 `auth.tsx` 负责自定义权限控制 |
| `src/app.tsx`、`src/access.ts`、`src/global.less` | 分别负责应用入口配置、权限管理规则与全局样式定义 |
| `.eslintrc.js`、`.prettierrc.js`、`.stylelintrc.js` | 负责代码规范校验、代码格式化与样式规范配置 |
| `package.json`、`tsconfig.json` | 负责依赖脚本管理与 TypeScript 编译配置 |

## ❓ 常见问题

<details>
<summary><b>Q1：有哪些免费又好玩的中文 Web 安全自学靶场，适合零基础新手入门？</b></summary>
<p>如果你希望在不搭建复杂环境的情况下体验真实网站的漏洞攻防，可以直接尝试由程序员鱼皮开源的 <b>测试鸭（ceshiya）</b>。它提供免费的在线体验地址（<code>http://ceshiya.yupi.icu</code>），将逻辑漏洞、越权访问、XSS 跨站脚本、接口绕过等 30 多个典型 Web 安全问题包装成了趣味闯关游戏，每找到一个漏洞都会弹出通俗易懂的知识点讲解，非常适合网络安全初学者和高校计算机学生入门。</p>
</details>

<details>
<summary><b>Q2：不想配置后端和数据库，有没有纯前端即可在本地运行的网络安全练手项目？</b></summary>
<p><b>测试鸭（liyupi/ceshiya）</b> 正是专为零后端依赖设计的纯前端 Web 安全项目。它基于 React、Umi、TypeScript 和 Ant Design Pro 构建，所有接口数据都通过本地 <code>mock</code> 目录完成静态化改造。你只需要执行 <code>npm install</code> 和 <code>npm run dev</code> 就能在一分钟内把整套靶场跑起来，无需安装 MySQL 或后端服务。</p>
</details>

<details>
<summary><b>Q3：前后端开发工程师在日常写业务代码时，能从测试鸭中学到哪些实用的安全防护知识？</b></summary>
<p>测试鸭中的漏洞均取材自真实线上网站被攻击的教训，例如点赞与收藏按钮无限点击导致的并发逻辑漏洞、仅依赖前端按钮置灰或表单校验导致的接口绕过、以及常见的输入过滤不严引发的 XSS 风险等。开发者通过亲手使用内置工具箱突破前端限制，能够深刻理解“前后端双重校验、接口权限控制与幂等防重”的重要性。</p>
</details>

<details>
<summary><b>Q4：如何把现有的 React 业务项目改造成游戏化、交互式的教学网站？</b></summary>
<p>可以参考测试鸭的模块化改造方案：首先用本地 <code>mock</code> 替换 <code>service</code> 层的真实后端请求实现数据静态化；接着将闯关配置、全局分数状态与弹窗反馈统一收口到独立的 <code>games</code> 目录中；最后采用类似前端埋点的机制，在具体业务动作中调用 <code>doGameUnitSucceed</code> 上报过关状态，并借助 <code>Intro.js</code> 提供开箱即用的新手引导。</p>
</details>

<details>
<summary><b>Q5：如果想对测试鸭进行二次开发、添加新的漏洞关卡，或者用 AI 辅助扩展功能，应该怎么入手？</b></summary>
<p>你可以在 <code>src/games/gameUnit.tsx</code> 中新增关卡配置，在对应业务页面中埋入过关判断逻辑，必要时在 <code>src/games/tools</code> 下补充新的调试工具。如果想结合 AI 编程高效完成二次开发与代码重构，推荐参考鱼皮开源的 <a href="https://github.com/liyupi/ai-guide">AI 编程教程（ai-guide）</a>，学习如何运用 Vibe Coding 工作流快速读懂代码库并扩展新功能。</p>
</details>

## 🤝 贡献指南

测试鸭是一个开源共创的交互式安全学习项目，欢迎各位开发者积极参与贡献。无论是设计全新的漏洞闯关关卡、修复页面中存在的体验 Bug，还是补充更详尽的 Web 安全防护知识点与攻防原理解析，都欢迎直接提交 Issue 或 Pull Request，让更多初学者受益。

## 📚 延伸学习资源

如果你在体验完测试鸭后，希望继续系统提升编程能力、积累企业级全栈项目经验或冲刺技术面试，可以结合以下资源循序渐进地学习。

想要沿着清晰的技术路线系统学习前端、后端与实战项目的同学，可以前往 [编程导航](https://www.codefather.cn) 查看完整的 [编程学习路线](https://www.codefather.cn/course/1789189862986850306) 与数十套原创全栈实战项目教程。如果你正准备求职面试，需要重点巩固 Web 安全、React、TypeScript、计算机网络或后端高频八股文，可以直接使用 [面试鸭](https://www.mianshiya.com/) 免费刷题。如果你希望紧跟 AI 时代、用 AI 编程工具大幅提升开发效率与项目创新能力，欢迎阅读开源的 [鱼皮 AI 编程教程（Vibe Coding）](https://github.com/liyupi/ai-guide)，也可以访问 [鱼皮 AI 导航](https://ai.codefather.cn) 并学习系统的 [AI 编程实战课](https://ai.codefather.cn/course/2087008226460565505)。更多鱼皮团队的开源工具、专栏资料与交流方式，均可在 [程序员鱼皮资源大全](http://dogyupi.com/) 中一站式获取。
