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

## Supabase 云端汇总配置（关键）

当前版本已支持 Supabase。配置后，管理员后台可以看到所有用户提交，不再局限于本机浏览器。

### 1) 在 Supabase 建表

在 Supabase SQL Editor 执行：

```sql
create table if not exists public.laoji_survey_records (
  id text primary key,
  timestamp bigint not null,
  payload jsonb not null
);

alter table public.laoji_survey_records enable row level security;

create policy "allow anon read"
on public.laoji_survey_records
for select
to anon
using (true);

create policy "allow anon insert"
on public.laoji_survey_records
for insert
to anon
with check (true);

create policy "allow anon update"
on public.laoji_survey_records
for update
to anon
using (true)
with check (true);

create policy "allow anon delete"
on public.laoji_survey_records
for delete
to anon
using (true);
```

### 2) 填写前端配置

编辑 `index.html`，把下面两项替换成你的项目值：

- `SUPABASE_URL` -> `https://你的project-ref.supabase.co`
- `SUPABASE_ANON_KEY` -> 你的 `anon public` key

### 3) 验证

1. 用手机/另一台设备提交一份问卷
2. 在你的管理员后台刷新后应看到该记录
3. 删除/清空操作会同步到 Supabase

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

