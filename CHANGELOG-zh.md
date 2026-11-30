# Exhentai Enhancer 汉化版改动总结

基于 [`sk2589822/Exhentai-Enhancer`](https://github.com/sk2589822/Exhentai-Enhancer) **v1.21.0**，汉化与自有功能在 `i18n/zh-cn` 分支维护，当前版本 **1.23.4**。

相对上游共 10 个提交、16 个文件，改动可归为四类：

| 类别 | 内容 |
| --- | --- |
| 汉化 | 界面、提示、文档、脚本元数据全部简体中文 |
| 新增功能 | 列表页每个画廊的图片数量徽标，按评分着色 |
| 行为调整 | H@H 分辨率链接恢复站方原生提交 |
| 上游跟进 | 合入 v1.21.1 的 4 项修复 |

---

## 一、汉化

### 1.1 覆盖范围

| 文件 | 改动 |
| --- | --- |
| `SettingsPanel.vue` | 4 个分区名（通用 / 画廊页增强 / 多页查看器增强 / 列表页增强）、全部开关名、8 个归档下载方式选项、归档会话 4 种处理方式、放大镜 7 项参数、按钮「应用并刷新」；油猴菜单命令改为「打开设置面板」 |
| `useArchive.ts` | 「使归档失效 / 正在失效… / 取消」、H@H「此画廊不提供 … 分辨率 / 未能找到 H@H 下载链接」、直接下载「此画廊不提供原始/重采样归档」、失败提示 |
| `useTorrent.ts` | 「复制磁力链接 / ✅ 已复制」、删除与移除种子的确认框 |
| `GalleriesEnhancer.vue` | 按钮悬停文字（隐藏 / 取消隐藏 / 查看归档）、「加载中…」 |
| `vite.config.ts` | 脚本名 `Exhentai Enhancer 汉化版`，中文描述（含 zh-CN / zh-TW / en 多语言头） |
| `README.md` / `CONTEXT.md` | 全文中文；术语表另加「汉化约定」一节 |

### 1.2 刻意保留的英文

以下字符串与站方交互，翻译会直接坏功能，代码里均已加注释说明：

| 位置 | 字符串 | 作用 |
| --- | --- | --- |
| `useArchive.ts` | `Download Original Archive` / `Download Resample Archive` | 归档表单的 `dlcheck` 值，站方靠它识别下载类型 |
| `useArchive.ts` | `Locating archive server and preparing file for download...` | 站方成功响应的匹配关键字 |
| `useFavorite.ts` | `Add to Favorites` / `Apply Changes` | 收藏表单的 `apply` 值，等同按钮文字 |
| `useTorrent.ts` | `includes('Delete')` | 区分「删除种子」与「移除种子」的链接文字判断 |

站方返回的正文一律保持原文，脚本不翻译、不改写；也不替站方组织提示文案。

---

## 二、新增功能：列表页图片数量徽标

### 2.1 数据来源：零额外请求

站方在「最小化」（`dm_m`）和「最小化 + 关注标签」（`dm_p`）模式下，**已经把页数写进了 HTML**，只是用 CSS 藏在 `.glthumb` 的悬停浮层里。脚本只读现有 DOM，不调 API、不抓详情页：

```ts
const LIST_SELECTOR = 'table.itg.gltm'
const PAGE_COUNT_RE = /^\s*(\d+)\s*(?:pages?|页|頁)\s*$/i

// 精确位置：悬停浮层内评分星星的下一个兄弟
const primary = getElement('.glthumb .ir + div', row)
// 兜底：在 .glthumb / .glhide 里找唯一的「N 页 / N pages」
```

- 每页增加请求数：**0**
- 兼容中文「195 页」与英文「195 pages」
- 只适配最小化两种模式；缩略图模式站方本来就显示页数

### 2.2 插入位置

徽标插进标题链接 `.gl3m.glname .glink` **内部首位**，而不是 `<td>` 里：

```ts
const title = getElement<HTMLElement>('td.gl3m.glname .glink', row)
title.insertBefore(badge, title.firstChild)
```

原因：站方 `g.css` 规定 `.gl3m > a > div:first-child { height: 18px; line-height: 18px }`，`.glink` 是那个固定单行容器。插在它外面会多出一个块级行盒，把标题顶到第二行。徽标为 `inline-block`，与标题文字共用同一行，也不改变表格列数。

另外徽标进入 `<a>` 后会被 `.glname a :not(.glink)` 染成暗红，样式用 `color: inherit !important` 覆盖。

### 2.3 评分读取与配色

列表页 DOM **没有精确分数**（如 4.55），只有 `.ir` 精灵图的偏移，表示 0~5 星、0.5 步进的显示值：

```ts
const n = 5 + x / 16                  // x = background-position 的横向偏移
const halfSteps = (y === -1) ? 2 * n : 2 * n - 1
const stars = halfSteps / 2           // 0 ~ 5，含 1.5 这类半星
```

`opacity` 与分数无关（票数 / 淡化），不参与换算。已用 6 本画廊详情页的精确分交叉验证，结果等于 `round(精确分 × 2) / 2`。

据此给徽标上底色（半透明底 + 描边，深浅两套主题都可读）：

| 评分 | 样式 |
| --- | --- |
| ≤ 2 星 | 红底 `rgba(203,68,68,.42)` |
| 2 < 评分 < 4 星 | 蓝底 `rgba(95,169,207,.28)`（中性） |
| ≥ 4 星 | 绿底 `rgba(62,168,96,.42)` + 白字 |
| 满分 5.0 星 | 绿底 + 亮金 `#ffd83d` 加粗 |

徽标只显示纯数字，鼠标悬停提示「共 N 张图片 · 评分 N 星」。满分档同时挂 `--high` 与 `--perfect` 两个 class，后者写在样式表后面覆盖字色与字重。

### 2.4 文件与开关

| 项 | 说明 |
| --- | --- |
| 新增模块 | `src/utils/gallery-page-count.ts`（168 行，含样式注入） |
| 挂载点 | `App.vue` 顶层调用 —— 不能放进 `getEnhancer()`，那个函数只在缩略图模式的 `.itg.gld` 存在时才执行 |
| 开关 | `showPageCountSwitch`，默认开启，位于设置面板「列表页增强」 |
| 幂等 | 每行已存在徽标则跳过，重复执行不重复插入 |

---

## 三、行为调整：H@H 分辨率链接

**问题**：原有实现拦截了「归档下载」弹窗里 H@H 下方的分辨率链接（`Original` / `800x` / … / `2560x`），改为脚本自己发 POST 再弹提示。实际结果是点击后只出现沙漏，请求不生效 —— 根因与上游 v1.21.1 修的同一处：`FormData` 是 multipart，站方不解析它的 `$_POST`。

**改法**：完全交回站方流程，脚本只补站方 `onclick` 内部原本执行的那一步：

```ts
input.value = resolution          // hathdl_xres
form.submit()                     // #hathdl_form 原生提交
```

| 项 | 改动前 | 改动后 |
| --- | --- | --- |
| 点击行为 | `preventDefault` + 脚本 POST | 原生表单提交，浏览器跳到站方结果页 |
| 沙漏动画 | 有 | 无 |
| 提示 | 脚本 toast | 无，直接显示站方结果页原文 |
| 请求数 | 1 次脚本 POST | 0 次，只有浏览器提交表单 |

保留 `data-hathdl-xres` 标记（「快速下载」需要靠它定位分辨率）；只处理 `onclick` 能匹配 `/'(org|\d+)'/` 的链接，弹窗内其他 `<a>` 不受影响。

> 弹窗是把 archiver 页面的 `#db` 搬过来的，站方 `onclick` 调用的全局函数不在这页，因此不能直接放开点击，必须由脚本代填字段后提交。

---

## 四、跟进上游 v1.21.1

上游 2026-11-07 发布 v1.21.1，8 个提交中跟了 4 个：

| 问题 | 修复 |
| --- | --- |
| 收藏点了没反应 | 收藏表单由 `FormData` 改为 `URLSearchParams`。站方 PHP **不解析 multipart 的 `$_POST`**，原写法提交的内容会被丢弃 |
| 直接下载类型不存在时没反应 | 站方对不提供的类型是把按钮设成 `disabled` 而非移除。新增 `isDirectDownloadOffered()` 判断，不提供时给出提示并打开弹窗 |
| 白烧 GP | 「先取消再下载」在类型不提供时会先取消已付费 session，而站方对不提供的类型不报错、改成重新解锁 Original。`getActionableDownloadType()` 增加可用性判断后跳过 |
| 页码电梯不同步 | 多页查看器滚回第 1 页时页码卡在后面的页。删除 `IntersectionObserver` 缓存的索引，改为二分查找首个 `bottom > 0` 的容器 |

未跟进的 3 项：H@H 请求改 urlencoded（本工程已是原生表单提交，天然 urlencoded）、依赖升级、`@types/lodash-es` 清理。

---

## 五、版本演进

| 版本 | 内容 |
| --- | --- |
| 1.21.0 | 上游基线 |
| 1.22.0 | 汉化 + 图片数量徽标 + 不再顶掉标题 + 徽标改纯数字 |
| 1.23.0 | 徽标按评分分档着色 |
| 1.23.1 | 绿底档数字改亮金加粗 |
| 1.23.2 | 绿底拆为 ≥4 星白字 / 满分 5 星亮金字 |
| 1.23.3 | H@H 分辨率链接改回站方原生提交 |
| 1.23.4 | 跟进上游 v1.21.1 四项修复 |

---

## 六、构建

```bash
npm install --legacy-peer-deps --registry=https://registry.npmmirror.com
npx vue-tsc --noEmit      # 类型检查
npx vite build            # 产出 dist/exhentai-enhancer.user.js
node --check dist/exhentai-enhancer.user.js
```

`dist/*.js` 提交进仓库，安装时可直接拖入浏览器；`raw.githubusercontent.com` 有 CDN 缓存，刚推完的版本可能仍返回旧版。
