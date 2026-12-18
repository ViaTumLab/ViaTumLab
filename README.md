<div align="center">

<h1><img src="icon.png" width="34" alt="星途弧光 InkMind 图标" style="vertical-align: middle"/> 星途弧光 InkMind</h1>

**构建跨场景智能基础设施**

连接模型、工具与真实世界，让智能在每一个场景中持续工作。

[InkMind 官网](https://inkmind-ai.com/) · [InkMind Harness](https://harness.inkmind-ai.com/home) · [接入文档](https://harness.inkmind-ai.com/docs) · [InkMind Space](https://inkmindspace.com/)

</div>

---

## InkMind Harness · 按任务匹配专业工作流

通过 **InkMind Harness** 的统一 API，你可以在 Codex、Claude Code、Cursor 等客户端调用模型，也可以用增强版 API Key 为 Agent 接入专业工作流。

制作演示文稿时，工作流会引导 Agent 先明确受众和目标，再梳理大纲、编排页面，最后检查排版并交付可编辑的 PPTX。制作视频时，Agent 则从整理素材和规划分镜开始，剪辑后再检查画面、声音和节奏。

| API Key | 使用方式 |
| --- | --- |
| 普通版 | 调用所选渠道的模型，沿用客户端已有的指令、工具和工作流。 |
| 增强版 | 在演示文稿、视频制作、商业分析等已支持的场景中，为 Agent 提供执行步骤、工具使用指导和成果检查点。 |

在控制台选择渠道并创建 API Key，然后按[接入文档](https://harness.inkmind-ai.com/docs)配置客户端的 API 地址、密钥和模型。文件读写和命令执行仍由客户端按已有权限完成。

## 智能体基础设施（Agent Infra）

**MetaHarness** 是 InkMind 的跨领域通用内核，负责组织执行步骤、管理上下文与记忆、接入工具，并支持评测与权限审计。

基于这一内核，我们适配不同模型和客户端，把专业任务的操作方法与验收标准整理成可复用的工作流。定制工作流时，我们还会接入企业知识库和业务系统，用实际任务评测效果、改进流程。

我们正在探索金融、医疗、教育、科研和政务等领域的[行业方案](https://inkmind-ai.com/#scenarios)。当前可用的工作流见 [InkMind Harness 场景列表](https://harness.inkmind-ai.com/home#scenarios)。

## 研究方向

### [MetaHarness](https://inkmind-ai.com/#metaharness) · 跨领域工作流复用

分析业务数据和复现论文实验都需要整理数据、调用工具、核对结果。我们研究如何让 Agent 复用这些步骤，并根据不同领域的知识、工具和审核规则调整工作流。

### [Agent Infra](https://inkmind-ai.com/#agent-infra) · 专业任务评测

我们研究如何把专业任务的验收要求转化为可检验的标准。以复现论文实验为例，评测既要核对实验设置和最终指标，也要检查中间结果是否完整、每项结论能否追溯到对应的实验记录。

### InkMind RSI · 递归自我改进

我们探索如何让 Agent 根据每轮执行结果和评测反馈，改进下一轮的工作流。例如，当复现结果与论文中的数据不一致时，Agent 能否从执行记录中找出偏差来源，调整实验步骤，再通过新一轮实验验证判断？

[观看 InkMind RSI 改进前后的执行对比](https://inkmind-ai.com/#viarsi)

## InkMind 团队

InkMind 孵化于国家重点实验室。创始团队来自北京大学和清华大学，多位成员曾参与基础模型研发。

<table>
  <tr>
    <td align="center" width="20%">
      <a href="https://github.com/AxiomJin">
        <img src="https://github.com/AxiomJin.png" width="100px;" alt="AxiomJin"/><br />
        <sub><b>靳宏博（AxiomJin）</b></sub>
      </a>
      <br />
      <sub>创始人 · CEO</sub>
      <br />
      <sub>北京大学</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://github.com/whu125">
        <img src="https://github.com/whu125.png" width="100px;" alt="Wenhao Zhang"/><br />
        <sub><b>张文昊（Vince）</b></sub>
      </a>
      <br />
      <sub>联合创始人 · CTO</sub>
      <br />
      <sub>北京大学</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://trilarflagz.github.io/">
        <img src="https://github.com/Trilarflagz.png" width="100px;" alt="田景绮 (Keira)"/><br />
        <sub><b>田景绮 (Keira)</b></sub>
      </a>
      <br />
      <sub>联合创始人</sub>
      <br />
      <sub>清华大学</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://github.com/farewellthree">
        <img src="https://github.com/farewellthree.png" width="100px;" alt="Ryan Liu"/><br />
        <sub><b>Ryan Liu</b></sub>
      </a>
      <br />
      <sub>Tech Lead</sub>
      <br />
      <sub>北京大学</sub>
      <br />
      <sub><a href="https://scholar.google.com/citations?user=pZ3sWH0AAAAJ&amp;hl=en">Google Scholar ↗</a></sub>
    </td>
    <td align="center" width="20%">
      <a href="https://scholar.google.com/citations?hl=zh-CN&amp;user=0XooOf0AAAAJ">
        <img src="avatars/alex_sun.jpg" width="100px;" alt="Alex Sun"/><br />
        <sub><b>Alex Sun</b></sub>
      </a>
      <br />
      <sub>联合创始人 · 科研团队（Infra、后训练）</sub>
      <br />
      <sub>北京大学</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="20%">
      <a href="https://www.ece.pku.edu.cn/info/1046/2658.htm">
        <img src="avatars/pku_logo.png" width="100px;" alt="Ge Li"/><br />
        <sub><b>李革 Ge Li</b></sub>
      </a>
      <br />
      <sub>首席科学家 · 多媒体处理 · 人工智能与数据挖掘</sub>
      <br />
      <sub>北京大学信息工程学院</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://github.com/KuanweiLin910730">
        <img src="https://github.com/KuanweiLin910730.png" width="100px;" alt="Kuanwei Lin"/><br />
        <sub><b>林冠帏 Kuanwei Lin</b></sub>
      </a>
      <br />
      <sub>产研核心</sub>
      <br />
      <sub>北京大学</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://github.com/cheblubenren">
        <img src="avatars/chen_lu.jpg" width="100px;" alt="Chen Lu"/><br />
        <sub><b>陈鲁 Chen Lu</b></sub>
      </a>
      <br />
      <sub>清华大学博士</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://scholar.google.com/citations?user=tJaYoQgAAAAJ&amp;hl=en">
        <img src="avatars/xu_jiang.jpg" width="100px;" alt="Xu Jiang"/><br />
        <sub><b>蒋旭 Xu Jiang</b></sub>
      </a>
      <br />
      <sub>科研团队（Agentic RL）</sub>
      <br />
      <sub>北京大学</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://github.com/Kunyanli230">
        <img src="avatars/li_kunyan.jpg" width="100px;" alt="Kunyan Li"/><br />
        <sub><b>李昆晏 Kunyan Li</b></sub>
      </a>
      <br />
      <sub>MetaHarness团队</sub>
      <br />
      <sub>香港理工大学</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="20%">
      <a href="https://github.com/ticotica4">
        <img src="https://github.com/ticotica4.png" width="100px;" alt="Zhichen Chen"/><br />
        <sub><b>陈智宸 (Zhichen Chen)</b></sub>
      </a>
      <br />
      <sub>MetaHarness团队</sub>
      <br />
      <sub>北京大学</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://github.com/sodaYoYo-0">
        <img src="https://github.com/sodaYoYo-0.png" width="100px;" alt="Xiaoxi Zeng"/><br />
        <sub><b>曾小茜 (Xiaoxi Zeng)</b></sub>
      </a>
      <br />
      <sub>MetaHarness团队</sub>
      <br />
      <sub>清华大学</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://github.com/wiwiqqfmm">
        <img src="avatars/li_jiayang.jpg" width="100px;" alt="Jiayang Li"/><br />
        <sub><b>李佳阳 Jiayang Li</b></sub>
      </a>
      <br />
      <sub>MetaHarness团队</sub>
      <br />
      <sub>香港理工大学</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://github.com/1596030776">
        <img src="https://github.com/1596030776.png" width="100px;" alt="杨宗 ZongYang"/><br />
        <sub><b>杨宗 ZongYang</b></sub>
      </a>
      <br />
      <sub>Harness 架构师</sub>
      <br />
      <sub>武汉大学</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://github.com/chipfighter">
        <img src="https://github.com/chipfighter.png" width="100px;" alt="Junjie Wang"/><br />
        <sub><b>王俊杰 Junjie Wang</b></sub>
      </a>
      <br />
      <sub>Harness 架构师</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="20%">
      <a href="https://github.com/reeeexchen">
        <img src="https://github.com/reeeexchen.png" width="100px;" alt="Kengbin Chen"/><br />
        <sub><b>陈铿彬 Kengbin Chen</b></sub>
      </a>
      <br />
      <sub>Harness 研发</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://scholar.google.com/citations?user=ej0paiIAAAAJ&amp;hl=en">
        <img src="avatars/zhongjing_du.jpg" width="100px;" alt="Zhongjing Du"/><br />
        <sub><b>杜忠璟 Zhongjing Du</b></sub>
      </a>
      <br />
      <sub>科研团队（AIGC）</sub>
      <br />
      <sub>北京大学</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://github.com/JiayuDing031020">
        <img src="https://github.com/JiayuDing031020.png" width="100px;" alt="Jiayu Ding"/><br />
        <sub><b>丁家钰 Jiayu Ding</b></sub>
      </a>
      <br />
      <sub>科研团队（大模型、多模态）</sub>
      <br />
      <sub>北京大学</sub>
    </td>
    <td align="center" width="20%">
      <a href="https://github.com/ZyQiu6">
        <img src="https://github.com/ZyQiu6.png" width="100px;" alt="邱子毅 Ziyi Qiu"/><br />
        <sub><b>邱子毅 Ziyi Qiu</b></sub>
      </a>
      <br />
      <sub>LLM Infra 团队负责人</sub>
      <br />
      <sub>清华大学</sub>
    </td>
  </tr>
</table>

## 合作与交流

- **[项目合作](https://inkmind-ai.com/#contact)** · 欢迎企业、高校和科研团队来信 [eter1118@163.com](mailto:eter1118@163.com)，洽谈 AI 应用定制、模型与系统开发或联合研发。
- **[InkMind Space](https://inkmindspace.com/)** · 加入开放研究社区，参与多模态、大语言模型与智能体方向的课题研究、交流和成果分享。
