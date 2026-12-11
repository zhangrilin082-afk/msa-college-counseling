# 探月学校 · 升学指导中心网站

面向学生与家长的升学资料库 + AI 升学助手。纯静态单页应用，无需登录、不收集个人信息，可直接部署在 GitHub Pages。

## 页面结构

| 路由 | 页面 | 说明 |
|---|---|---|
| `#/` | 主页 Home | 学段切换（G9/G10 · G11/G12）、「现在该做什么」、推荐内容、AI 提问入口 |
| `#/agent` | 升学助手 Agent | 对话式问答，回答附资料库来源，可按年级/目标国家定制 |
| `#/library` | 资料库 Library | 分类树浏览、搜索、条目详情页（支持文字/图片/视频） |

## 如何维护资料库（老师必读）

所有内容都在 `index.html` 中的 `LIBRARY` 数组里。新增一篇资料 = 复制一个条目对象并修改字段：

```js
{
  id: 'new-entry',                      // 唯一英文标识
  path: ['升学Q&A'],                     // 分类路径，需与 CATS 分类树对应
  title: '文章标题',
  grades: [11, 12],                     // 适配年级
  regions: ['美国'],                     // 适配国家/地区，['通用'] 表示不限
  updated: '2026-12-01',                // 更新日期
  timeSensitive: true,                  // 含截止日期/费用/政策时设为 true
  summary: '一句话摘要',
  points: ['要点一', '要点二'],          // AI 助手回答时引用的要点
  tags: ['搜索关键词'],
  body: `<p>正文，支持 HTML 标签。</p>`,
  media: { type: 'image', src: '图片地址或 data URI', caption: '图注' }  // 可选，图片或视频
}
```

新增分类：修改 `CATS` 分类树（支持任意层级嵌套）。

## 切换到真实 AI 接口

网站默认运行「演示模式」：基于资料库做本地检索并生成回答，无需 API Key，所有 P0 验收逻辑（来源链接、无答案声明、转介联系方式、时效标注）均已实现。

接入学校提供的大模型时，修改 `index.html` 顶部的 `AI_CONFIG`：

```js
const AI_CONFIG = {
  mode: 'api',                          // 'demo' → 'api'
  baseUrl: 'https://api.example.com/v1', // OpenAI 兼容接口地址
  apiKey: '学校提供的 Key',
  model: '模型名称'
};
```

> ⚠️ API Key 写在前端代码中对所有访问者可见。正式上线前建议由学校提供一层代理接口，或使用有限额、可随时吊销的 Key。

## 反馈与未解答问题的记录

- 「有用/没用」反馈和「资料库里没有的问题」会记录在访问者浏览器的 localStorage 中（`msa-feedback`、`msa-unanswered`）。
- 静态网站无法把数据汇总到服务器。若老师需要集中查看，可在浏览器控制台执行 `localStorage.getItem('msa-unanswered')` 导出，或后续接入表单/统计服务。

## 本地预览与部署

```bash
# 本地预览（任意静态服务器）
python3 -m http.server 8000
```

网站已通过 GitHub Pages 发布：仓库 Settings → Pages → Source 选择 `main` 分支根目录即可。
