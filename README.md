# 横屏导演分镜 · Stage 1

根据剧本、场景参考和制作条件设计横屏剧情戏的导演方案与七列分镜。适用于整集、指定场次创作及已有分镜的局部修订。

此仓库发布独立的 Stage 1 Skill，包含完整规则、参考文件与辅助脚本；视频提示词由单独的 Stage 3 Skill 处理。

## 安装

将本仓库克隆到 Codex 的技能目录：

```bash
git clone https://github.com/sabrinawuwork-cell/horizontal-tv-stage1.git ~/.codex/skills/horizontal-tv-stage1
```

也可以使用 GitHub 的 **Code → Download ZIP** 下载，将解压后的目录重命名为 `horizontal-tv-stage1`，放入 `~/.codex/skills/`。保留整个目录及其相对结构，不能只复制 `SKILL.md`。若已有同名目录，先备份再替换。重新开启会话后使用。

## 调用

```text
使用 $horizontal-tv-stage1，读取我的剧本和场景参考，完成指定场次的导演分镜。
```

提供当前权威剧本、交付集号/场次和已有场景参考；拍摄语言、比例或制作条件有指定时一并说明。代理先读取完整相关剧本、设计整场，再展开镜头。

## 交付

- 整场导演方案 `director-plan.md`。
- 七列分镜：`场次｜镜号｜时长｜摄影机｜画面内容｜音效｜剪辑衔接`。
- Markdown 权威底稿及由同一底稿生成的 Excel。

用户确认当前场次或范围后标记为 `approved`，不自动进入视频提示词阶段。局部修订保护无关镜头，仅传播真实受到影响的内容。

## 文件与依赖

- [SKILL.md](SKILL.md)：实际工作入口。
- `references/`：导演方法、镜头语言、格式及连续性规则。
- `scripts/`：来源/格式检查、工作簿导出和局部更新辅助工具。共享内部解析模块不构成其他阶段的 Skill 入口。
- `agents/openai.yaml`：调用名称与界面信息。

Python 脚本使用 Python 3.10+。原 Excel 导出脚本另需 Node.js 和运行环境提供的 `@oai/artifact-tool`；该库不随仓库分发。缺少该库时，可使用环境可用的表格工具从同一 Markdown 忠实导出。

新生成分镜的检查入口：

```bash
python3 scripts/validate_v2_shotlist.py /path/to/stage1.md --require-plan
```

检查来源、摘要和明确格式关系，不代替对导演表达、表演、空间、节奏与真实视频执行效果的审读。

## 发布来源

来自横屏剧集分镜导演 V2 拆分出的独立 Stage 1 包。本次公开发布保留此前交付包的规则与脚本原文。
