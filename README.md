# 老己健康度测评系统

单文件 HTML 应用，包含：

- 用户测评端（Landing / 问卷 / 加载 / 结果）
- 管理后台（密码登录 / 统计卡片 / Canvas 图表 / 明细表格 / 导出）

## 技术栈

- Tailwind CSS CDN
- Vanilla JS（单文件 `index.html`）
- LocalStorage 本地存储
- Canvas 手绘图表（无外部图表库）

## 本地使用

1. 直接双击 `index.html` 打开。
2. 或使用本地服务访问：
   - 用户端：`http://localhost:8091/index.html`
   - 管理端：`http://localhost:8091/index.html?admin=1`

## 管理端入口

- URL 直达：`index.html?admin=1`
- 隐藏入口：Landing 标题连续点击 5 次
- 默认密码：`laoji2026`
- 密码错误 3 次锁定 10 分钟（LocalStorage）

## 数据说明

- LocalStorage 键名：`laoji_survey_data_v1`
- 单条记录字段：`id, timestamp, answers, scores, type, typeCode, metadata`

## 部署方式

### 方式一：GitHub Pages（推荐）

1. 打开仓库 `Settings` -> `Pages`
2. `Build and deployment` 选择：
   - `Source`: `Deploy from a branch`
   - `Branch`: `main` + `/ (root)`
3. 保存后等待 1-3 分钟
4. 访问站点：
   - `https://yingjiangnodaisiki.github.io/CS101/`
   - 管理端：`https://yingjiangnodaisiki.github.io/CS101/?admin=1`

### 方式二：Netlify

1. 登录 Netlify，新建站点
2. 选择从 GitHub 导入仓库 `yingjiangnodaisiki/CS101`
3. 构建设置留空（静态单页）
4. 点击部署，获得 `*.netlify.app` 地址

## 注意事项

- LocalStorage 按域名隔离：本地与线上数据互不共享，属于正常现象。
- 若用于正式调研，建议定期在管理端导出 CSV / JSON 备份。

