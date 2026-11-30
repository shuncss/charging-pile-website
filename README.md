# 小应科技 XIAOYING TECH · 充电桩官网

新能源汽车智慧充电解决方案官网，纯静态站点（HTML / CSS / JavaScript），通过 GitHub Actions 自动部署到 GitHub Pages。

## 🌐 在线访问

部署完成后访问：`https://shuncss.github.io/charging-pile-website/`

## 📁 项目结构

```
charging-pile-website/
├── index.html                  # 官网首页（单页，含全部板块）
├── css/
│   └── style.css              # 全部样式（响应式）
├── js/
│   └── main.js                # 交互脚本（导航/Tab/动画/表单）
├── .github/
│   └── workflows/
│       └── deploy.yml         # GitHub Pages 自动部署配置
└── README.md
```

## ✨ 页面板块

- **首页 Hero**：品牌介绍、数据统计、充电桩插画
- **产品中心**：家用充电桩 / 直流快充桩 / 智慧充电站
- **解决方案**：社区 / 商业 / 公共交通 / 营运车队（Tab 切换）
- **核心优势**：自主研发、安全可靠、智能云平台、全球服务
- **合作案例**：项目展示与合作伙伴
- **联系我们**：预约咨询表单
- **页脚**：产品/方案/关于链接、联系方式

## 🚀 部署说明

### 自动部署（已配置）
1. 仓库 `Settings → Pages`，Source 选择 **GitHub Actions**
2. 之后每次 push 到 `main` 分支，`.github/workflows/deploy.yml` 会自动构建并发布

### 本地预览
```bash
cd charging-pile-website
python3 -m http.server 8000
```
浏览器打开 `http://localhost:8000`

## 🛠 修改内容

- 改文案：直接编辑 `index.html`
- 改配色：编辑 `css/style.css` 顶部的 `:root` 变量
- 改联系方式：搜索 `index.html` 中的 `400-888-6688` 和 `hello@xiaoyingtech.com`

## ⚠️ 注意事项

- 咨询表单目前是**前端演示版**（点击后本地提示，不发送数据）。如需真实收集线索，需要接入后端服务或第三方表单服务。
- 官网文案、数据、Logo 为示例内容，正式上线前请替换为真实信息。
