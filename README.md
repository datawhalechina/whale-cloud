<div align="center">
  <img src="./assets/head.png" alt="whalecloud" width="100%">
  <h1>WhaleCloud 鲸云</h1>
</div>

<div align="center">
  <img src="https://img.shields.io/github/stars/datawhalechina/whalecloud?style=flat&logo=github" alt="GitHub stars"/>
  <img src="https://img.shields.io/github/forks/datawhalechina/whalecloud?style=flat&logo=github" alt="GitHub forks"/>
  <img src="https://img.shields.io/github/last-commit/datawhalechina/whalecloud" alt="last commit"/>
  <img src="https://img.shields.io/badge/PRs-welcome-blue" alt="PRs welcome"/>
  <img src="https://img.shields.io/badge/language-Chinese-brightgreen?style=flat" alt="Language"/>
</div>

<div align="center">

中文 | [English](./README_en.md)

</div>

<div align="center">
  <h3>🐋 Datawhale 自己的轻量化系列模型</h3>
  <p><em>不刷榜，只求能读懂、能跑通、能改、能用</em></p>
  <p>
    <a href="https://github.com/datawhalechina/whalecloud-theory">📚 理论 whalecloud-theory</a> ·
    <a href="https://github.com/datawhalechina/whalecloud-apply">🛠️ 应用 whalecloud-apply</a> ·
    <a href="#-鲸云-talk">🎙️ 鲸云 talk</a>
  </p>
</div>

---

## 🎯 项目介绍

&emsp;&emsp;**whalecloud（鲸云）** 是 Datawhale 自己的轻量化系列模型，覆盖 **理解、生成、统一理解生成、交互式视频世界模型** 四个板块。

&emsp;&emsp;现有的开源教学项目大多止步于**训练脚本能跑**，很难作为一整套系列模型，让大家在上面做基准测试、改算法、再发布出去。鲸云想补上这一块：每个模型都给出**完整的数据、训练、评测、部署流程**和**一条固定的基线**，你可以在任意一个模型上换掉一个模块、加上自己的算法，用同一套评测脚本证明它有没有变好，再以鲸云变体的形式发布。

&emsp;&emsp;我们不追求性能，追求的是**把一个模型从数据到上线的完整流程讲清楚、做出来**。有些能力要靠规模才会涌现，小模型做不出来，但看完一整套流程，你会知道一家公司是怎么把模型做出来、发出去的，对超大模型也就不那么畏惧了。

### ✨ 你将收获什么？

- 🐋 **一整个系列模型**：从语言模型、视觉语言模型，到图像编辑、视频理解生成、交互式视频世界模型，模型之间复用主干、逐步叠加能力
- 🔍 **能读懂**：每个模型都对应 [whalecloud-theory](https://github.com/datawhalechina/whalecloud-theory) 里的章节，代码里的每个模块都能在理论里找到出处
- 🏃 **能跑通**：数据、预训练、微调、对齐、评测、部署，全流程脚本，单卡就能复现最小版本
- 🔧 **能改**：统一的目录结构和评测协议，换一个注意力、换一个损失，跑完就有可对比的数字
- 🚀 **能用**：提供权重、推理脚本和服务接口，落地样例见 [whalecloud-apply](https://github.com/datawhalechina/whalecloud-apply)

## 🔄 三个仓库 + 一个会场

<div align="center">
  <img src="./assets/ecosystem.png" alt="三个仓库与一个会场" width="100%">
</div>

| 组成 | 做什么 | 适合谁先来 |
| --- | --- | --- |
| [whalecloud-theory](https://github.com/datawhalechina/whalecloud-theory) | 出理论：四篇教程，讲清每个模型背后的原理与演化 | 想系统学原理、有想法想先写出来的同学 |
| **whalecloud**（主仓库） | 出模型：四个板块的系列模型，代码、权重、基线、评测 | 有一定基础、想动手改模型的同学 |
| [whalecloud-apply](https://github.com/datawhalechina/whalecloud-apply) | 出样例：鲸云模型在各个领域的落地 | 想做应用、做 demo 的同学 |
| [鲸云 talk](#-鲸云-talk) | 定期线上分享、论文讲解 | 所有人，尤其是零基础的同学 |

## 🔥 最新动态

- **2026-12**：鲸云项目启动，whalecloud-llm 开发中 🚧

<!-- 往后按时间倒序追加，超过 5 条的折叠进 details -->

## 🐋 模型家族

<table>
  <thead>
    <tr>
      <th>板块</th>
      <th>对应理论</th>
      <th>模型</th>
      <th>简介</th>
      <th>参数量</th>
      <th>状态</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="2" align="center"><b>🧠 理解模型</b></td>
      <td rowspan="2" align="center">第一篇</td>
      <td><a href="./whalecloud-llm/README.md">whalecloud-llm</a></td>
      <td>语言底座：分词、预训练、SFT、偏好对齐，整个系列共用的语言主干</td>
      <td align="center">待定</td>
      <td align="center">🚧</td>
    </tr>
    <tr>
      <td>whalecloud-vl</td>
      <td>图像理解：视觉编码器 + 连接器，接到 whalecloud-llm 上</td>
      <td align="center">待定</td>
      <td align="center">📅</td>
    </tr>
    <tr>
      <td rowspan="3" align="center"><b>🎨 生成模型</b></td>
      <td rowspan="3" align="center">第二篇</td>
      <td>whalecloud-vae</td>
      <td>图像 / 视频编码器：把像素压进潜空间</td>
      <td align="center">待定</td>
      <td align="center">📅</td>
    </tr>
    <tr>
      <td>whalecloud-image</td>
      <td>文生图与图像编辑：DiT + 流匹配</td>
      <td align="center">待定</td>
      <td align="center">📅</td>
    </tr>
    <tr>
      <td>whalecloud-video</td>
      <td>图生视频：时空注意力、条件控制、步数蒸馏</td>
      <td align="center">待定</td>
      <td align="center">📅</td>
    </tr>
    <tr>
      <td align="center"><b>🔄 统一理解生成模型</b></td>
      <td align="center">第三篇</td>
      <td>whalecloud-unify</td>
      <td>一个模型既能看图、又能画图</td>
      <td align="center">待定</td>
      <td align="center">📅</td>
    </tr>
    <tr>
      <td align="center"><b>🎮 交互式世界模型</b></td>
      <td align="center">第四篇</td>
      <td>whalecloud-world</td>
      <td>接收按键动作、边画边播的块因果视频生成器</td>
      <td align="center">待定</td>
      <td align="center">📅</td>
    </tr>
  </tbody>
</table>

> 状态说明：✅ 已发布（可点击进入模型主页） · 🚧 开发中 · 📅 规划中

## 🧪 在鲸云上做实验

&emsp;&emsp;鲸云的每个模型都是一条**可复现的基线**。如果你有一个新算法（新的注意力、新的位置编码、新的对齐方法……），推荐这样做：

1. 选一个模型，按它的 README 复现基线，确认你的数字和表里对得上；
2. 只改你要验证的那一处，其余配置保持不变；
3. 用模型目录下的 `eval/` 脚本跑完整评测；
4. 提交 PR，把结果追加到该模型 README 的「社区变体」表里。

| 模型 | 变体 | 改了什么 | 关键结果 | 作者 |
| --- | --- | --- | --- | --- |
| — | — | — | — | 等你来 |

## 📂 仓库结构

&emsp;&emsp;每个模型一个目录，目录内部结构统一，README 也用同一套模板（参考 [whalecloud-llm](./whalecloud-llm/README.md)）：

```text
whalecloud/
├── README.md
├── whalecloud-llm/          # 每个模型一个目录
│   ├── README.md            # 模型主页：介绍、快速开始、数据、结构、实验、评估、部署
│   ├── model/               # 模型结构
│   ├── trainer/             # 各阶段训练脚本
│   ├── dataset/             # 数据处理
│   ├── eval/                # 固定评测协议
│   └── scripts/             # 推理、服务、格式转换
├── whalecloud-vl/
├── ...
└── docs/                    # 跨模型的约定：命名、评测协议、发布流程
```

## 💡 如何学习

&emsp;&emsp;按你现在的基础，选一个入口：

| 你是 | 从哪开始 | 可以做什么 |
| --- | --- | --- |
| 🌱 零基础 | [鲸云 talk](#-鲸云-talk) 往期回放 + [whalecloud-theory](https://github.com/datawhalechina/whalecloud-theory) | 跟着分享学；theory 里没覆盖的基础，可以先学 Datawhale 的 [happy-llm](https://github.com/datawhalechina/happy-llm)、[self-llm](https://github.com/datawhalechina/self-llm) |
| 🌿 有一定基础 | whalecloud-theory + 本仓库的 [whalecloud-llm](./whalecloud-llm/README.md) | 参与建设 theory；复现并试着修改鲸云模型 |
| 🌳 基础扎实 | 本仓库任意一个模型 | 参与鲸云的建设，负责一个模型或一个训练阶段 |
| 🎓 资深研究者 | Issue / Discussion | 给路线和设计提建议，一起共建鲸云系列 |

&emsp;&emsp;建议的顺序是先读 theory 对应章节，再跑模型的最小版本，最后改一个模块看数字怎么变。

## 🎙️ 鲸云 talk

&emsp;&emsp;定期线上分享：最新论文讲解、模型开发进展、招募。ppt 和回放都会放在这里，后来的同学可以按顺序补课。

| 期数 | 日期 | 主题 | 分享人 | 资料 |
| --- | --- | --- | --- | --- |
| 第 1 期 | 待定 | 鲸云项目介绍 | 待定 | ppt · 回放 |

## 🗺️ 路线图

- [ ] **语言模型**：whalecloud-llm 发布基础版（预训练 + SFT）
- [ ] **视觉语言模型**：whalecloud-vl，在 whalecloud-llm 上接视觉编码器
- [ ] **图像生成与编辑**：whalecloud-vae、whalecloud-image-gen
- [ ] **视频理解与生成**：whalecloud-video、whalecloud-video-gen
- [ ] **统一理解生成**：whalecloud-unify
- [ ] **交互式视频世界模型**：whalecloud-world
- [ ] LLM 完善后，招募 infra、前端交互设计、数据评测方向的同学，一起完成评测、部署和发布

## 🤝 如何贡献

我们欢迎任何形式的贡献！

- 🐛 **报告 Bug**：发现问题请提交 Issue
- 🧪 **提交算法变体**：按「[在鲸云上做实验](#-在鲸云上做实验)」的流程提 PR
- 🐋 **认领模型**：路线图里 📅 的模型都可以认领，在 Issue 里说一声
- 📚 **补理论**：原理相关的内容请提到 [whalecloud-theory](https://github.com/datawhalechina/whalecloud-theory)
- 🛠️ **做应用**：落地样例请提到 [whalecloud-apply](https://github.com/datawhalechina/whalecloud-apply)

&emsp;&emsp;想深度参与的同学可以在鲸云 talk 上与我们联系，或通过 Issue 联系我们，我们会把你加入维护者。

## 🙏 致谢

### 核心贡献者

- [李昀迪](https://github.com/)（项目负责人，datawhale成员）

### 特别感谢

- 感谢 [@Sm1les](https://github.com/Sm1les) 对本项目的帮助与支持
- 感谢所有为本项目做出贡献的开发者 ❤️

<div align="center">
  <a href="https://github.com/datawhalechina/whalecloud/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=datawhalechina/whalecloud" />
  </a>
</div>

## ⭐ Star History

<div align="center">
  <a href="https://star-history.com/#datawhalechina/whalecloud&Date">
    <img src="https://api.star-history.com/svg?repos=datawhalechina/whalecloud&type=Date" alt="Star History" width="90%">
  </a>
  <p>⭐ 如果这个项目对你有帮助，请给我们一个 Star！</p>
</div>

## 🎓 引用

```bibtex
@misc{whalecloud2026,
  title        = {WhaleCloud: Datawhale's Lightweight Model Series},
  author       = {Datawhale},
  year         = {2026},
  howpublished = {\url{https://github.com/datawhalechina/whalecloud}}
}
```

## 📜 开源协议

代码采用 [Apache License 2.0](./LICENSE)；文档采用 [知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议](http://creativecommons.org/licenses/by-nc-sa/4.0/)；模型权重的许可以各模型 README 为准。
