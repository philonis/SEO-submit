# SEO & AI 一键提交助手

集成全球搜索引擎与国产 AI（元宝/豆包/DeepSeek）的 URL 提交工具。

## 功能特性

- **多站点管理**: 支持管理多个网站的配置，快速切换
- **一键提交**: 批量提交 URL 到多个搜索引擎
- **国产 AI 适配**: 支持百度、头条（豆包数据源）、Bing（DeepSeek 数据源）
- **安全存储**: Token 加密存储在本地浏览器
- **响应式设计**: 支持桌面端和移动端

## 支持的平台

| 平台 | 说明 | API 支持 |
|------|------|----------|
| Bing/DeepSeek | IndexNow 协议 | ✅ 真实 API |
| Baidu | 百度站长平台 | ✅ 真实 API |
| 头条/豆包 | 字节跳动站长平台 | ✅ 真实 API |
| Google | Google Search Console | 🔗 快捷跳转 |

## 使用方法

### 1. 打开工具

直接在浏览器中打开 `submit.html` 文件即可使用。

### 2. 添加站点

1. 点击 `+` 按钮添加新站点
2. 填写站点名称和主域名
3. 配置各平台的 API Token
4. 点击"保存当前站点配置"

### 3. 提交 URL

1. 在文本框中输入 URL（每行一个）
2. 勾选要提交的平台
3. 点击"同步分发至搜索引擎与 AI"

## 获取 API Token

### IndexNow Key (Bing/DeepSeek)

1. 访问 [Bing Webmaster IndexNow](https://www.bing.com/webmasters/indexnow)
2. 生成 32 位密钥
3. 在网站根目录放置密钥文件验证

### Baidu Token

1. 访问 [百度站长平台](https://ziyuan.baidu.com/linksubmit/index)
2. 添加网站并验证
3. 在"链接提交"页面获取 Token

### 头条 Token

1. 访问 [头条站长平台](https://zhanzhang.toutiao.com/)
2. 添加网站并验证
3. 获取 API Token

## 文件说明

```
SEO-submit/
├── submit.html      # 主程序文件
├── sites.json       # 站点配置模板（可选）
├── .gitignore       # Git 忽略规则
└── README.md        # 说明文档
```

## 注意事项

1. **CORS 限制**: 由于浏览器安全策略，部分 API 可能需要后端代理
2. **数据安全**: 配置保存在浏览器 localStorage，请勿在公共电脑保存敏感 Token
3. **API 配额**: 各平台有每日提交限额，请注意控制提交数量

## 国产 AI 收录建议

- **元宝（腾讯）**: 优先抓取微信公众号，建议通过公众号发布链接
- **豆包（字节）**: 依赖头条搜索，配置头条 Token 即可
- **DeepSeek**: 抓取 Bing 索引，配置 IndexNow Key 即可

## 技术栈

- HTML5 + CSS3 + JavaScript
- Tailwind CSS (CDN)
- 纯前端实现，无需后端服务

## License

MIT
