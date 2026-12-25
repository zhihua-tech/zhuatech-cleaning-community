# 知华保洁预约与派工系统 · 社区源码版

[简体中文](README.md) · [English](README.en.md)

客户可以预约一次或周期保洁，调度按服务时段和人员班次派工，保洁员在手机网页办理，验收后由财务记录收款。适合学习家政保洁预约、现场排班和订单履约。

由 [知华科技（上海如静知华信息科技有限公司）](https://www.zhuatech.cn/) 提供。关键功能：保洁预约、排班派工、上门履约与收款台账。

## 派工重叠与转场复核

在工作台打开「派工重叠与转场复核」或访问部署后的 `/handover.html`。同一人员的履约时段不得重叠，结束后按该单的转场分钟预留时间。统一使用排班地时间。 先点击“载入示例”再“执行核对”，可复制输入格式，或导入最多 1 MiB、500 行的 UTF-8 JSON 数组。字段顺序不限：派工号、人员编码、上门时间、结束时间、转场分钟。可筛选异常并导出 CSV。

**转场排班冲突清单：** 按工程师和派工对列出时段重叠、前单转场要求、可用间隔及不足分钟。按编号及当前筛选导出本期数据，缺失记录不参与复算。任一端匹配即列出关联对，同一对仅一条。单次超过 10,000 对时拒绝导出，请缩小筛选范围。

**整改后复核：** 首次核对后点击「设为基线」，更新输入或导入同一范围的新批次，再执行核对。按派工号匹配，区分转为异常、持续异常、已恢复、新增及本期缺失。两期均无异常时也会标明调整。缺失不代表已解决，需单独核实。可按编号、变化和本期异常联合筛选，CSV 仅导出筛选结果。基线只在当前页内存保留，移除基线可保留本期输入；清空两期或离开页面即清除。

本地浏览器只读工具，不自动读取后台数据、不回写、不代替审批。请使用经授权的脱敏数据；关闭前妥善保存报告。测试：`node --test test/handover.test.mjs`。

## 业务流程

预约和报价 → 排班与派工 → 保洁员接单和履约 → 客户验收或返工 → 财务登记收款。

收款模块登记线下款项，不提供在线支付入口。

![待派队列中的排班与派工（演示数据）](docs/images/dispatch-lanes.png)

## 本地运行

需要 Java 21、Maven 3.9+、Node.js 22.12+（建议 Node 24）。在项目根目录执行：

```bash
npm --prefix frontend ci
npm --prefix frontend run build
mvn -f backend/pom.xml clean package
node scripts/start-local.mjs
```

访问 [本机页面](http://127.0.0.1:18961/)。首次在空本地库启动会创建 `admin`，随机初始密码见 `var/local/credentials.json`；不向仓库提交凭据。修改密码后以新密码为准。前端为 React、JavaScript、Vite 与 Fusion Next，后端为 Java 21／Spring Boot／Spring JDBC，Flyway 管理迁移。本地使用 H2，MySQL 8.4 作为关系数据库选项。

- [接口说明](docs/API.md) · [配置变量示例](.env.example)
- [业务规则](docs/WORKFLOW.md)

## 使用许可与联系

按 [知华科技社区源码许可](LICENSE) 公开源码，仅可用于**个人非商业学习、研究与技术交流**；商用须事先取得**书面授权**。这不是 OSI 认可的开源许可证。第三方依赖按各自许可证使用，见 [NOTICE](NOTICE)。

如需商业授权、深度定制、私有化部署、系统集成或软件实施，请访问 [知华科技官网](https://www.zhuatech.cn/)；也可以任选一个二维码扫码，微信号 **zhuatech** 或 **zhuatech2**。

<p>
  <img src="docs/images/zhuatech-wechat-consulting.png" width="220" alt="知华科技微信咨询二维码一" />
  <img src="docs/images/zhuatech-wechat-consulting-2.png" width="220" alt="知华科技微信咨询二维码二" />
</p>

Copyright © 2026 上海如静知华信息科技有限公司（知华科技）
