# GuardSurface CN

GuardSurface CN 是 OpenEASD 的中文本地化衍生项目，目标是给中文使用者提供一个可自托管的外部攻击面巡检工具。项目保留 MIT 许可证和上游版权声明，不假装是从零开始的原创项目。

## 项目定位

- 面向中小团队、个人安全运维、内部资产巡检。
- 默认自托管，扫描数据保留在自己的机器上。
- 聚焦“攻击者第一眼能看到什么”：域名、子域名、端口、TLS/SSH、Web 安全头、CVE、Nuclei 结果。
- 后续优先补中文部署文档、常见误报说明、国内网络环境下的安装说明。

## 与上游的关系

本项目 fork 自 OpenEASD：

- 上游项目：`cybersecify/OpenEASD`
- 上游作者：Rathnakara G N / CyberSecify
- 原始许可证：MIT

本 fork 与 CyberSecify 没有关联，也不代表上游官方版本。所有上游版权声明和 MIT 许可证文本保留在 `LICENSE` 文件中。

## 当前维护差异

首批维护改动：

- 将前端基础品牌从 OpenEASD 调整为 GuardSurface CN。
- 增加中文项目说明。
- 给 `web_checker` 增加 HSTS 检查：
  - HTTPS 响应缺失 `Strict-Transport-Security` 时报告 `missing_hsts`，严重级别为 `medium`。
  - `max-age` 小于 6 个月时报告 `weak_hsts`，严重级别为 `low`。
  - HTTP URL 不检查 HSTS，避免误报。

## 快速启动

上游当前提供 Docker 镜像。这个 fork 尚未发布自己的镜像，因此可以先使用源码方式开发和验证：

```bash
git clone https://github.com/xiaoke949/guard-surface-cn.git
cd guard-surface-cn
```

完整生产部署会在后续版本整理。使用前请确认你只扫描自己拥有或被授权的资产。

## 维护路线

近期目标：

- 完成中文 README、部署说明、误报处理说明。
- 修复上游 issue 中适合本地化 fork 的小问题。
- 保持与上游主线可对照，避免无意义重命名造成难以合并。
- 建立基础 release notes，记录 fork 的每一次实质变化。

## 合规提醒

GuardSurface CN 是安全扫描工具，只应用于你拥有或明确授权的目标。不要把它作为未授权侦察或攻击工具使用。
