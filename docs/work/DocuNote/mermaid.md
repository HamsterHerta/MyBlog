---
title: Mermaid 绘图语言入门
createTime: 2026/12/02 12:05:00
permalink: /work/mermaid/
---

## 它是什么

Mermaid 是一门「用文本画图」的标记语言：你写几行类似伪代码的文本，渲染器把它变成 SVG 图。它被 GitHub、GitLab、Notion、Typora、Obsidian 以及本站的 Markdown 渲染管线原生支持。

和另外两种常见方案比：

| 方案 | 优点 | 缺点 |
| --- | --- | --- |
| draw.io / Visio | 排版自由，任意图形 | 图形文件难进版本库，改一次要重画 |
| PlantUML | 图表类型全，UML 语义严格 | 依赖 Java，语法偏重 |
| **Mermaid** | 纯文本、能 diff、能嵌进 Markdown | 布局自动，精细控制较弱 |

核心价值是**图随代码走**：图源是纯文本，和文档一起提交、一起 review，不会出现「图放在某人的网盘里」的情况。

## 在 Markdown 里使用

只要把代码块的语言标注写成 `mermaid`：

````markdown
```mermaid
flowchart LR
  A[开始] --> B[结束]
```
````

本站已在 [config.ts](/work/mermaid/) 中通过 `markdown.mermaid: true` 开启渲染（插件为 `@vuepress/plugin-markdown-chart`，依赖 `mermaid@11`），因此下面所有示例都会直接画出来。写文档时建议同时保留源码块和渲染结果，方便读者复制。

调试图表最快的办法是 [mermaid.live](https://mermaid.live)，左边改代码、右边实时预览，报错会直接指出行号。

## 流程图

最常用的一类，关键字 `flowchart`（旧写法是 `graph`，新特性只在 `flowchart` 下可用）。

````md title="源码"
```mermaid
flowchart LR
  A[需求] --> B{是否明确}
  B -->|是| C[设计]
  B -->|否| D[澄清]
  D --> A
  C --> E[开发]
  E --> F[测试]
  F -->|不通过| E
  F -->|通过| G[上线]
```
````

```mermaid
flowchart LR
  A[需求] --> B{是否明确}
  B -->|是| C[设计]
  B -->|否| D[澄清]
  D --> A
  C --> E[开发]
  E --> F[测试]
  F -->|不通过| E
  F -->|通过| G[上线]
```

### 方向

第一行的方向决定整体布局：`TB`（上到下，默认）、`TD`（同 TB）、`BT`、`LR`、`RL`。

### 节点形状

| 写法 | 形状 |
| --- | --- |
| `A[文本]` | 矩形 |
| `A(文本)` | 圆角矩形 |
| `A([文本])` | 体育场形 |
| `A[[文本]]` | 子程序 |
| `A[(文本)]` | 圆柱（数据库） |
| `A((文本))` | 圆形 |
| `A{文本}` | 菱形（判断） |
| `A{{文本}}` | 六边形 |
| `A[/文本/]` | 平行四边形 |
| `A[\文本\]` | 反向平行四边形 |

### 连线

| 写法 | 含义 |
| --- | --- |
| `A --> B` | 实线箭头 |
| `A --- B` | 实线无箭头 |
| `A -.-> B` | 虚线箭头 |
| `A ==> B` | 粗线箭头 |
| `A <--> B` | 双向箭头 |
| `A -- 文字 --> B` | 带标签的连线 |
| `A -->|文字| B` | 同上，更常用 |
| `A --o B` / `A --x B` | 圆形端点 / 叉形端点 |

一条链可以连续写：`A --> B --> C`，也可以一次连多个：`A --> B & C`。

### 子图

````md title="源码"
```mermaid
flowchart TB
  subgraph 客户端
    A[浏览器] --> B[移动端]
  end
  subgraph 服务端
    C[网关] --> D[业务服务]
    D --> E[(数据库)]
  end
  A --> C
  B --> C
```
````

```mermaid
flowchart TB
  subgraph 客户端
    A[浏览器] --> B[移动端]
  end
  subgraph 服务端
    C[网关] --> D[业务服务]
    D --> E[(数据库)]
  end
  A --> C
  B --> C
```

子图内部可以再写 `direction LR` 单独控制方向。

### 样式

````md title="源码"
```mermaid
flowchart LR
  A[正常] --> B[告警] --> C[失败]
  classDef warn fill:#ffe9b3,stroke:#c90,stroke-width:2px
  classDef bad fill:#ffd6d6,stroke:#c00
  class B warn
  class C bad
```
````

```mermaid
flowchart LR
  A[正常] --> B[告警] --> C[失败]
  classDef warn fill:#ffe9b3,stroke:#c90,stroke-width:2px
  classDef bad fill:#ffd6d6,stroke:#c00
  class B warn
  class C bad
```

`classDef 名字 属性;` 定义样式类，`class 节点 类名` 应用；单个节点也可以直接 `style A fill:#f9f`。

## 时序图

描述「谁在什么时候对谁说了什么」，关键字 `sequenceDiagram`。

````md title="源码"
```mermaid
sequenceDiagram
  autonumber
  participant U as 用户
  participant W as 前端
  participant S as 服务端
  participant D as 数据库

  U->>W: 点击下单
  W->>S: POST /orders
  activate S
  S->>D: 写入订单
  D-->>S: 主键 id
  S-->>W: 201 Created
  deactivate S
  W-->>U: 跳转支付页

  Note over U,W: 整个流程在 3 秒内完成
```
````

```mermaid
sequenceDiagram
  autonumber
  participant U as 用户
  participant W as 前端
  participant S as 服务端
  participant D as 数据库

  U->>W: 点击下单
  W->>S: POST /orders
  activate S
  S->>D: 写入订单
  D-->>S: 主键 id
  S-->>W: 201 Created
  deactivate S
  W-->>U: 跳转支付页

  Note over U,W: 整个流程在 3 秒内完成
```

- `->>` 实线箭头、`-->>` 虚线箭头、`-` 无箭头线、`-x` 叉号、`-)` 开放箭头。
- `participant X as 别名` 起别名，`actor` 画成小人。
- `activate/deactivate`（或 `->>+` / `-->>-` 简写）画生命线激活块。
- `autonumber` 自动给消息编号。

控制结构：

````md title="源码"
```mermaid
sequenceDiagram
  participant C as 客户端
  participant API as 接口
  C->>API: 登录
  alt 校验通过
    API-->>C: token
  else 密码错误
    API-->>C: 401
  end
  loop 每 5 分钟
    C->>API: 心跳
  end
  opt 首次登录
    API-->>C: 引导页
  end
```
````

```mermaid
sequenceDiagram
  participant C as 客户端
  participant API as 接口
  C->>API: 登录
  alt 校验通过
    API-->>C: token
  else 密码错误
    API-->>C: 401
  end
  loop 每 5 分钟
    C->>API: 心跳
  end
  opt 首次登录
    API-->>C: 引导页
  end
```

`alt/else/end`、`loop/end`、`opt/end`、`par/and/end`（并行）、`critical/option/end`、`rect rgb(240,240,240)` 背景块都可用。

## 类图

````md title="源码"
```mermaid
classDiagram
  class Animal {
    +String name
    -int age
    +eat() void
    +sleep(hours) void
  }
  class Dog {
    +bark() void
  }
  class Owner {
    +String phone
  }

  Animal <|-- Dog : 继承
  Owner "1" o-- "0..*" Animal : 饲养
  Dog ..> Owner : 依赖
```
````

```mermaid
classDiagram
  class Animal {
    +String name
    -int age
    +eat() void
    +sleep(hours) void
  }
  class Dog {
    +bark() void
  }
  class Owner {
    +String phone
  }

  Animal <|-- Dog : 继承
  Owner "1" o-- "0..*" Animal : 饲养
  Dog ..> Owner : 依赖
```

| 关系 | 写法 |
| --- | --- |
| 继承 | `<|--` |
| 实现 | `..|>` |
| 组合 | `*--` |
| 聚合 | `o--` |
| 关联 | `-->` |
| 依赖 | `..>` |

成员前的 `+` `-` `#` `~` 分别对应 public、private、protected、package。

## 状态图

````md title="源码"
```mermaid
stateDiagram-v2
  [*] --> 待支付
  待支付 --> 已支付 : 付款成功
  待支付 --> 已取消 : 超时
  已支付 --> 已发货 : 出库
  已发货 --> 已完成 : 签收
  已完成 --> [*]

  已支付 --> 退款中 : 申请退款
  退款中 --> 已退款

  state 退款中 {
    [*] --> 审核
    审核 --> 打款 : 通过
    审核 --> [*] : 驳回
  }
```
````

```mermaid
stateDiagram-v2
  [*] --> 待支付
  待支付 --> 已支付 : 付款成功
  待支付 --> 已取消 : 超时
  已支付 --> 已发货 : 出库
  已发货 --> 已完成 : 签收
  已完成 --> [*]

  已支付 --> 退款中 : 申请退款
  退款中 --> 已退款

  state 退款中 {
    [*] --> 审核
    审核 --> 打款 : 通过
    审核 --> [*] : 驳回
  }
```

`[*]` 表示起点或终点，冒号后的文字是转移条件，`state 名字 { }` 表示复合状态。

## 实体关系图

数据库建模用 `erDiagram`：

````md title="源码"
```mermaid
erDiagram
  CUSTOMER ||--o{ ORDER : 下单
  ORDER ||--|{ LINE_ITEM : 包含
  PRODUCT ||--o{ LINE_ITEM : 属于

  CUSTOMER {
    string id PK
    string name
    string email
  }
  ORDER {
    string id PK
    string customer_id FK
    datetime created_at
  }
```
````

```mermaid
erDiagram
  CUSTOMER ||--o{ ORDER : 下单
  ORDER ||--|{ LINE_ITEM : 包含
  PRODUCT ||--o{ LINE_ITEM : 属于

  CUSTOMER {
    string id PK
    string name
    string email
  }
  ORDER {
    string id PK
    string customer_id FK
    datetime created_at
  }
```

基数符号 `||`、`o|`、`}o`、`}|` 依次表示「恰好一个」「零或一个」「零或多」「一或多」，`--` 是强实体关系，`..` 是弱实体关系。

## 甘特图

````md title="源码"
```mermaid
gantt
  title 文档站改版计划
  dateFormat YYYY-MM-DD
  axisFormat %m-%d

  section 设计
    需求梳理        :a1, 2026-12-01, 3d
    视觉稿          :a2, after a1, 4d

  section 开发
    框架搭建        :b1, after a2, 5d
    内容迁移        :b2, after b1, 10d

  section 上线
    内测            :c1, after b2, 3d
    正式发布        :milestone, after c1, 0d
```
````

```mermaid
gantt
  title 文档站改版计划
  dateFormat YYYY-MM-DD
  axisFormat %m-%d

  section 设计
    需求梳理        :a1, 2026-12-01, 3d
    视觉稿          :a2, after a1, 4d

  section 开发
    框架搭建        :b1, after a2, 5d
    内容迁移        :b2, after b1, 10d

  section 上线
    内测            :c1, after b2, 3d
    正式发布        :milestone, after c1, 0d
```

`dateFormat` 定义输入格式，`axisFormat` 定义坐标轴显示格式；`after 任务名` 表示依赖；`milestone` 画菱形里程碑；`excludes weekends` 排除周末。

## 饼图

````md title="源码"
```mermaid
pie showData
  title 流量来源占比
  "直接访问" : 42
  "搜索引擎" : 33
  "社交媒体" : 18
  "其他" : 7
```
````

```mermaid
pie showData
  title 流量来源占比
  "直接访问" : 42
  "搜索引擎" : 33
  "社交媒体" : 18
  "其他" : 7
```

数值会自动换算成百分比，`showData` 让图上同时显示原始数字。

## 思维导图

````md title="源码"
```mermaid
mindmap
  root((Mermaid))
    流程图
      flowchart
      子图
      样式
    时序图
      alt
      loop
    其他
      甘特图
      类图
```
````

```mermaid
mindmap
  root((Mermaid))
    流程图
      flowchart
      子图
      样式
    时序图
      alt
      loop
    其他
      甘特图
      类图
```

缩进表示层级，`(( ))` `( )` `[ ]` 等符号决定根节点形状，需要 mermaid 9.3 以上。

## 时间线

````md title="源码"
```mermaid
timeline
  title Mermaid 版本演进
  section 2022
    9.0 : 新架构
    9.1 : 时间线
  section 2023
    10.0 : 依赖升级
  section 2024
    11.0 : 更好的布局
```
````

```mermaid
timeline
  title Mermaid 版本演进
  section 2022
    9.0 : 新架构
    9.1 : 时间线
  section 2023
    10.0 : 依赖升级
  section 2024
    11.0 : 更好的布局
```

`section` 分段，`时间 : 事件` 一行一个节点。

## Git 图

````md title="源码"
```mermaid
gitGraph
  commit id: "init"
  branch develop
  checkout develop
  commit id: "feat: 登录"
  commit id: "fix: 校验"
  checkout main
  merge develop
  commit id: "release"
```
````

```mermaid
gitGraph
  commit id: "init"
  branch develop
  checkout develop
  commit id: "feat: 登录"
  commit id: "fix: 校验"
  checkout main
  merge develop
  commit id: "release"
```

适合在文档里画分支策略，比贴截图更清晰。

## 用户旅程图

````md title="源码"
```mermaid
journey
  title 用户下单体验
  section 浏览
    打开首页: 5: 用户
    搜索商品: 4: 用户
  section 下单
    加入购物车: 3: 用户
    填写地址: 2: 用户
    支付: 4: 用户, 系统
```
````

```mermaid
journey
  title 用户下单体验
  section 浏览
    打开首页: 5: 用户
    搜索商品: 4: 用户
  section 下单
    加入购物车: 3: 用户
    填写地址: 2: 用户
    支付: 4: 用户, 系统
```

`任务: 评分: 角色`，评分 1~5 决定情绪曲线的高低。

## 配置与主题

块内最前面可以用 YAML frontmatter 或 init 指令改配置：

````md title="源码"
```mermaid
---
title: 带标题的图
---
flowchart LR
  A --> B
```
````

```mermaid
---
title: 带标题的图
---
flowchart LR
  A --> B
```

````md title="源码"
```mermaid
%%{init: {'theme': 'forest', 'flowchart': {'curve': 'basis'}}}%%
flowchart LR
  A[甲] --> B[乙] --> C[丙]
```
````

```mermaid
%%{init: {'theme': 'forest', 'flowchart': {'curve': 'basis'}}}%%
flowchart LR
  A[甲] --> B[乙] --> C[丙]
```

内置主题有 `default`、`neutral`、`dark`、`forest`、`base`。更细的控制写在 `themeVariables` 里，例如 `'primaryColor': '#4f46e5'`。

本站的深色模式由主题自动处理，一般不必手写 `dark`——写死反而会在浅色页面里出现一块黑图。

## 导出图片

需要 PNG/SVG 文件（比如放进 PPT）时，用官方的 Node CLI：

```bash
npm i -g @mermaid-js/mermaid-cli
mmdc -i diagram.mmd -o diagram.svg -t dark -b transparent
```

`mmdc` 依赖无头 Chromium，首次运行会自动下载；在内网环境里这一步常常失败，可以直接用 mermaid.live 的导出功能代替。

## 常见坑

1. **代码块没标 `mermaid`**：标成 `text` 或 `md` 就只会显示源码。
2. **节点文本含括号**：`A[查询(PK)]` 会解析失败，改成 `A["查询(PK)"]`。
3. **斜杠和反斜杠**：形状语法本身就用了 `/` 和 `\`，文本里出现时一律加引号。
4. **`end` 是保留字**：节点 ID 写成 `end` 会让 `subgraph` 提前结束，改用 `End` 或 `endNode`。
5. **缩进敏感**：mindmap、gantt、timeline 靠缩进定层级，混用 Tab 和空格容易错位。
6. **中英文标点**：中文全角括号不会被当作语法符号，但全角冒号在 `sequenceDiagram` 的消息里会被当成文本，问题不大；真正致命的是全角引号。
7. **版本差异**：`graph` 不会报错但缺少新形状；升级 mermaid 后旧图可能布局变化，属正常。
8. **图太大**：一张图超过几十个节点就难读，拆成多张或用子图分组。

## 速查

```text
flowchart LR            流程图，方向 LR / TB / RL / BT
sequenceDiagram         时序图
classDiagram            类图
stateDiagram-v2         状态图
erDiagram               实体关系图
gantt                   甘特图
pie                     饼图
mindmap                 思维导图
timeline                时间线
gitGraph                Git 分支图
journey                 用户旅程

%% 注释
A --> B                 连线
A -->|是| B             带标签连线
subgraph 名字 ... end   子图
classDef 名 fill:#fff   样式类
```
