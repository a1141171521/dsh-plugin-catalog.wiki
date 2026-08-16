Welcome to the dsh-plugin-catalog wiki!
# DeepSeek Harness（DSH）插件目录

> 本目录用于收录 DeepSeek Harness 生态的插件：官方内置、官方示例、社区插件、群友插件。
>
> 更新日期：2026年08月16日 ｜ 维护人：八米蔚蓝 ｜ 数据来源：本地仓库核对 + 社区提交
>
> ⚠️ 目录只做信息登记，不背书插件质量。安装前请查看作者说明，涉及文件、网络、密钥的插件请谨慎使用。

---

## 一、背景速览：DSH 插件是什么

- DSH 插件 = 一个导出 `apply(ctx)` 的 TypeScript 模块，通过 `cordis.yml` 加载，框架加载时调用 `apply` 并传入上下文 `ctx`。
- 插件通过 `ctx` 注册能力（工具、事件、服务、定时器等），插件卸载时自动清理。
- 安装/管理命令：`dsh plugin --profile <名称> <pnpm参数>`；插件包需在 package.json 声明 `dsh.bundle`。
- 用 `--patch` 加载 overlay：`dsh web --patch ./cordis.yml`。
- 官方教程：`docs/cordis-tutorial/`（7 章，从第一个插件到接入 harness）；第一个 Harness 插件见 `docs/user/develop/basic/`。

---

## 二、社区插件（高星 / 高质量）

| 插件名 | 作者 | 一句话说明 | 仓库链接 | 版本 / 日期 | 收费 | 状态 | 核实日期 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| dsh-better-sidebar | omdsh-dev | IDE 风格侧边工作台，内置文件编辑、终端、Git 面板 | https://github.com/omdsh-dev/DSH-better-sidebar | v0.5.2 / 2026-08-15 | 免费开源 | 维护中 | 2026-08-16 |
| dsh-at-file | omdsh-dev | 输入框 @ 快速引用工作区文件，优化上下文开销 | https://github.com/omdsh-dev/dsh-at-file | v0.4.0 / 2026-08-15 | 免费开源 | 维护中 | 2026-08-16 |
| modlens | liustack | 视觉 OCR 插件，为纯文本模型增加识图、截图解析能力 | https://github.com/liustack/modlens | v3.16.6 / 2026-08-14 | 免费开源 | 维护中 | 2026-08-16 |
| dsh-web-ui | zhu1090093659 | UI 全家桶，任务看板、Git 图谱、移动端访问、令牌统计、换肤 | https://github.com/zhu1090093659/dsh-web-ui | v1.2.1 / 2026-08-15 | 免费开源 | 维护中 | 2026-08-16 |
| dsh-market | MAXeaglet | 可视化插件市场，GUI 搜索、一键安装更新插件 | https://github.com/MAXeaglet/dsh-plugin-manager | v0.3.0 / 2026-08-14 | 免费开源 | 维护中 | 2026-08-16 |
| dsh-TUI | ccch1mneyyy | 终端 TUI 交互界面，Claude-Code 风格全屏终端操作 DSH | https://github.com/ccch1mneyyy/dsh-TUI | v0.2.7 / 2026-08-13 | 免费开源 | 维护中 | 2026-08-16 |
| dsh-thinking-effort | a1141171521 | 会话多文件夹挂载，第三方模型推理强度调节（本群自研） | https://github.com/a1141171521/dsh-thinking-effort | v0.1.4 / 2026-08-15 | 免费开源 | 维护中 | 2026-08-16 |
| deepseek-harness-desktop | anywhere-labs | 桌面客户端包装，托盘后台运行，无需命令行启动 DSH | https://github.com/anywhere-labs/deepseek-harness-desktop | v0.8.5 / 2026-08-12 | 免费开源 | 维护中 | 2026-08-16 |

---

## 三、群友插件（群成员提交）

| 插件名 | 作者（群昵称） | 一句话说明 | 链接 | 版本/日期 | 收费 | 状态 | 登记日期 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| dsh-thinking-effort | 八米蔚蓝 | 会话多文件夹挂载，第三方模型推理强度调节（本群自研） | https://github.com/a1141171521/dsh-thinking-effort | v0.1.4 / 2026-08-15 | 免费开源 | 维护中 | 2026-08-16 |

---

## 四、登记模板（提交新插件时复制填写）

```
插件名称：
作者：
一句话简介：
链接（仓库/下载/文档）：
版本号 + 更新日期：
收费情况：免费 / 开源 / 付费（价格）
状态：测试中 / 已发布 / 维护中 / 已弃用
```

## 五、收录规则

1. 官方部分由管理员从仓库核对维护；社区与群友部分按模板登记，管理员每周补录一次。
2. 目录只做展示，不背书质量；涉及安全（文件、网络、密钥）的插件需标注。
3. 停更或废弃的插件标记状态，不删除记录。
