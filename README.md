# Tools Webpage

个人工具系列的营销站点，纯静态页面（HTML + CSS + 原生 JS），无构建步骤。站点源码在 `public/`——托管的就是这个目录，换任何静态服务器都能直接用。

## 结构

```
tool_webpage/
├── public/                           # 站点根目录：对外托管的就是这里
│   ├── index.html                    # 统一首页：工具列表
│   ├── tools/
│   │   ├── ohmygraffle/
│   │   │   └── index.html            # OhMyGraffle 介绍页（macOS 原生概念图 / 流程图工具 + omg CLI / Agent SKILL，下载引导）
│   │   ├── notch-tasks/
│   │   │   └── index.html            # 任务坞 NotchTasks 介绍页（macOS 应用，下载引导）
│   │   ├── watch-your-claude/
│   │   │   └── index.html            # WatchYourClaude 独立介绍页（macOS 应用，下载引导）
│   │   ├── guandan-challenge/
│   │   │   └── index.html            # 大模型掼蛋挑战赛介绍页（网页产品，跳转即玩）
│   │   ├── trippy-wiki/
│   │   │   └── index.html            # 梦游 Wiki 介绍页（网页产品，跳转即逛）
│   │   ├── research-docs/
│   │   │   └── index.html            # 研和讨介绍页（网页产品，跳转即用）
│   │   ├── news/
│   │   │   └── index.html            # 纽斯（新闻知识库）介绍页（Agent Skill，引导装进智能体）
│   │   ├── gante/
│   │   │   └── index.html            # Gante 甘特图介绍页（网页产品 + AI Skill，引导打开站点并复制安装指令）
│   │   ├── project-manage-system/
│   │   │   └── index.html            # 软件流水线平台介绍页（网页产品 + 开放接口 / PMS Skill，引导打开 project.yao-yang.cn）
│   │   ├── php-vibe-coding-frame/
│   │   │   └── index.html            # 旧介绍页已下线，仅保留跳转页，整页跳转 https://www.php-frame.cn/
│   │   ├── kiki/
│   │   │   └── index.html            # Kiki 介绍页（macOS 菜单栏中文助手，下载引导）
│   │   ├── laya-server/
│   │   │   └── index.html            # laya-server 介绍页（本机 Laya 推理服务，App / 命令行，下载引导）
│   │   ├── scheduler/
│   │   │   └── index.html            # Scheduler 介绍页（macOS 菜单栏日程助手，下载引导）
│   │   ├── earshot/
│   │   │   └── index.html            # 耳录 EarShot 介绍页（macOS 会议待办助手，下载引导）
│   │   └── crewup/
│   │       └── index.html            # 集合出发吧介绍页（微信小程序，扫小程序码使用，无下载）
│   └── assets/
│       ├── css/style.css             # 全站共享设计系统（浅色暖调；产品 mock 保持深色）
│       ├── js/i18n.js                # 中英双语切换
│       ├── js/hero-gl.js             # 各页 hero 的 WebGL2 动态背景（flow/queue/scan/net/wire/sop/cue/local/slot/listen/gantt/graffle 十二种模式，无 WebGL 自动回退 CSS 光斑）
│       ├── js/hero-3d.js             # 掼蛋 / 梦游两页的 three.js 3D 场景（动态 import，失败即退 CSS）
│       ├── js/home.js                # 首页专属：卡片聚光/浮现
│       ├── vendor/                   # three.js 固定版本（仅 3D 页面懒加载）
│       ├── img/                      # 各工具图标、favicon
│       └── video/                    # 宣传片（kiki-mv.mp4 = Kiki 的 71 秒品牌片，配 kiki-mv-poster.jpg 封面；页内引用带 ?v= 缓存戳，换片时记得同步改）
└── project/
    ├── tool_webpage.Caddyfile        # Caddy 静态托管配置（product.yao-yang.cn；含 php-vibe-coding-frame 旧路径 301 跳转）
    └── after_push.sh                 # 部署脚本：软链 Caddyfile 并 reload
```

按产品类型区分 CTA：macOS 应用与跨平台应用的下载按钮统一指向各项目 GitHub 仓库的 Releases 页面（不带版本号，发新版本无需改页）；网页产品（无源码引导）直接跳转线上地址使用；甘特图协作平台（gante）是网页产品 + AI Skill，主 CTA 跳线上站点，页面内附复制安装指令与三步上手；软件流水线平台（project-manage-system）是网页产品 + 开放接口 / PMS Skill，主 CTA 跳线上站点 https://project.yao-yang.cn/，页面内展示只读界面、八节点流水线、工具链与三步上手；Agent Skill 引导把 skill 装进自己的智能体（主 CTA 跳产品站，页面内附安装口令，无下载、无源码引导）；微信小程序（集合出发吧）不放下载按钮，CTA 指向页内小程序码，扫码直接打开；php-vibe-coding-frame 已有独立官网，首页卡片直接外链 https://www.php-frame.cn/，本站旧介绍页整页跳转该地址。

## 双语机制

默认中文。页面上需要翻译的元素加 `data-i18n-zh` / `data-i18n-en` 两个属性（标签体内是中文默认文案）：

```html
<p data-i18n-zh="中文" data-i18n-en="English">中文</p>
```

`public/assets/js/i18n.js` 会遍历替换内容（属性值里可以写 `<em>`、`<br>` 等 HTML），并把用户选择存进 localStorage。新增文案时两个属性都要写。

## 新增一个工具

1. 新建 `public/tools/<tool-slug>/index.html`，以 WatchYourClaude 的页面为模板（资源路径用 `../../` 相对引用）。
2. 把工具图标放进 `public/assets/img/`。
3. 在 `public/index.html` 的 `.tools-grid` 里复制一张 `.tool-card.featured` 卡片，改链接和文案。
4. 如果新工具有自己的品牌色，在它的 `<body>` 上覆盖 CSS 变量即可（如 `style="--accent: #5ea5fa"`），全站样式自动跟随。

## 本地预览

```bash
python3 -m http.server -d public 8000
# 打开 http://localhost:8000
```

## 部署

线上托管在服务器 Caddy 上，域名 `product.yao-yang.cn`：

- `project/tool_webpage.Caddyfile`：`root * /var/www/tool_webpage/public` + `encode gzip`
- `project/after_push.sh`：把 Caddyfile 软链到 `/etc/caddy/0.tool_webpage.Caddyfile` 并 reload caddy

服务器上仓库放在 `/var/www/tool_webpage`，`git pull` 后执行一次 `./project/after_push.sh` 即可。
