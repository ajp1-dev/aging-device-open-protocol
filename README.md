# 适老化设备开放协议（AJP1）

**AJP1** 是一套面向适老化智能设备的开放协议：以老人音箱为核心网关，连接跌倒检测雷达、智能药箱、门磁、烟感等设备，让不同厂商的设备能发现、配对、加密通信、确认事件并恢复连接——不需要买额外的网关盒子，不依赖云端也能本地告警。

> 状态：协议设计中，**先打磨框架再动工**（磨刀不误砍柴工）。参考实现尚未开始；当前工作是把规范磨到两个互不认识的开发者照着写就能互通的程度。

## 当前版本（以这两个为准）

| 文档 | 版本 | 状态 |
|---|---|---|
| 主协议 | [v0.3.24](protocol/ajp1-main-v0.3.24.md) | 当前版（草案） |
| 安全与线级协议规范 | [v0.4（冻结版）](wire/ajp1-wire-v0.4.md) | **已冻结**（2026-12-13；即 v0.4.22 草案的冻结版） |

- **主协议 v0.3.24**（草案）：架构、设备分级、消息模型、HA 对接、可靠投递、事件生命周期。
- **线级规范 v0.4（冻结版）**：空中帧格式、密钥派生、配对握手、CBOR Registry、测试向量。凡涉及空中帧格式、密钥派生、配对握手、CBOR 编号之处，**以线级规范为准**；与主协议冲突时，以线级规范为准。

历史版本保留在 `protocol/` 与 `wire/` 目录中，仅供追溯。

### 直接阅读链接（给不能递归展开仓库的工具用）

- 主协议 v0.3.24：https://raw.githubusercontent.com/25283531/aging-device-open-protocol/master/protocol/ajp1-main-v0.3.24.md
- 线级规范 v0.4（冻结版）：https://raw.githubusercontent.com/25283531/aging-device-open-protocol/master/wire/ajp1-wire-v0.4.md
- ChatGPT 对 v0.4.9 的评审：https://github.com/25283531/aging-device-open-protocol/blob/master/reviews/chatgpt-v0.4.9-review.md
- DeepSeek 对 v0.4.9 的评审：https://github.com/25283531/aging-device-open-protocol/blob/master/reviews/deepseek-v0.4.9-review.md
- 测试向量验证脚本：https://raw.githubusercontent.com/25283531/aging-device-open-protocol/master/tools/verify_vectors.py
- 翻转测试工具：https://raw.githubusercontent.com/25283531/aging-device-open-protocol/master/tools/flip_test.py
- LLM 间压缩通信格式 v1：https://raw.githubusercontent.com/25283531/aging-device-open-protocol/master/reviews/llm-compact-v1.md
- v0.4 冻结记录：https://raw.githubusercontent.com/25283531/aging-device-open-protocol/master/reviews/freeze-v0.4.md

## 架构一句话

两层：**ESP-NOW（设备 ↔ 音箱）+ MQTT（音箱 ↔ 云端/手机）**；音箱本身就是网关（broker 放云端，本地控制不走 broker，断网不断联）。HA 核心塞不进音箱，走「HA 来用我们的设备」（MQTT Discovery）。协议不只为 ESP32 设计——数据模型、通信协议、传输、网关接口四层分离。

冻结项：AES-128-GCM（唯一 AEAD）、HKDF-SHA256、Ed25519、确定性 CBOR（RFC 8949）、SPAKE2+（RFC 9383）。线级规范第 15 节有 13 组 Python 实测的十六进制测试向量（握手、中继、Rekey、Rekey 自愈、Class B 捎带、下行 Relay、冷启动 Rekey 恢复、CRL 线序化、失败场景），实现者必须先复现向量再谈互通；验证脚本随仓库发布：

```bash
pip install cbor2 cryptography
python3 tools/verify_vectors.py   # 退出码 0 = V1–V13 全部逐字节复现，且脚本必须能失败：改错任一公布字节或改错文档中的任一公布十六进制退出码非 0（脚本从 .md 正文抽 143 个公布值断言）
```

## 评审历史

本协议由 ChatGPT、Gemini 与 DeepSeek 三方交叉评审打磨，每一版的评审原文都在 [`reviews/`](reviews/)：

| 版本 | ChatGPT | Gemini | DeepSeek |
|---|---|---|---|
| 主协议 v0.2 | [chatgpt-v0.2-review.md](reviews/chatgpt-v0.2-review.md) | [gemini-v0.2-review.md](reviews/gemini-v0.2-review.md) | — |
| 主协议 v0.3 | [chatgpt-v0.3-review.md](reviews/chatgpt-v0.3-review.md) | [gemini-v0.3-review.md](reviews/gemini-v0.3-review.md) | — |
| 主协议 v0.3.1 | [chatgpt-v0.3.1-review.md](reviews/chatgpt-v0.3.1-review.md) | [gemini-v0.3.1-review.md](reviews/gemini-v0.3.1-review.md) | — |
| 主协议 v0.3.2 | [chatgpt-v0.3.2-review.md](reviews/chatgpt-v0.3.2-review.md) | [gemini-v0.3.2-review.md](reviews/gemini-v0.3.2-review.md) | — |
| 线级规范 v0.4-draft | [chatgpt-v0.4-draft-review.md](reviews/chatgpt-v0.4-draft-review.md) | [gemini-v0.4-draft-review.md](reviews/gemini-v0.4-draft-review.md) | — |
| 线级规范 v0.4.1 | [chatgpt-v0.4.1-review.md](reviews/chatgpt-v0.4.1-review.md) | [gemini-v0.4.1-review.md](reviews/gemini-v0.4.1-review.md) | [deepseek-v0.4.1-review.md](reviews/deepseek-v0.4.1-review.md) |
| 线级规范 v0.4.3 | [chatgpt-v0.4.3-review.md](reviews/chatgpt-v0.4.3-review.md) | [gemini-v0.4.3-review.md](reviews/gemini-v0.4.3-review.md) | [deepseek-v0.4.3-review.md](reviews/deepseek-v0.4.3-review.md) |
| 线级规范 v0.4.4 | [chatgpt-v0.4.4.md](reviews/chatgpt-v0.4.4.md) | [gemini-v0.4.4.md](reviews/gemini-v0.4.4.md) | [deepseek-v0.4.4-review.md](reviews/deepseek-v0.4.4-review.md) |
| 线级规范 v0.4.5 | [chatgpt-v0.4.5.md](reviews/chatgpt-v0.4.5.md) | [Gemini-v0.4.5.md](reviews/Gemini-v0.4.5.md) | [deepseek-v0.4.5-review.md](reviews/deepseek-v0.4.5-review.md) |
| 线级规范 v0.4.6 | [chatgpt-v0.4.6-review.md](reviews/chatgpt-v0.4.6-review.md) | [gemini-v0.4.6-review.md](reviews/gemini-v0.4.6-review.md) | [deepseek-v0.4.6-review.md](reviews/deepseek-v0.4.6-review.md) |
| 线级规范 v0.4.7 | [chatgpt-v0.4.7-review.md](reviews/chatgpt-v0.4.7-review.md) | —（未参加） | [deepseek-v0.4.7-review.md](reviews/deepseek-v0.4.7-review.md) |
| 线级规范 v0.4.8 | [chatgpt-v0.4.8-review.md](reviews/chatgpt-v0.4.8-review.md) | —（未参加） | [deepseek-v0.4.8-review.md](reviews/deepseek-v0.4.8-review.md) |
| 线级规范 v0.4.9 | [chatgpt-v0.4.9-review.md](reviews/chatgpt-v0.4.9-review.md) | —（未参加） | [deepseek-v0.4.9-review.md](reviews/deepseek-v0.4.9-review.md) |
| 线级规范 v0.4.10 | [chatgpt-v0.4.10-review.md](reviews/chatgpt-v0.4.10-review.md) | —（未参加） | [deepseek-v0.4.10-review.md](reviews/deepseek-v0.4.10-review.md) |
| 线级规范 v0.4.11 | [chatgpt-v0.4.11-review.md](reviews/chatgpt-v0.4.11-review.md) | —（未参加） | [deepseek-v0.4.11-review.md](reviews/deepseek-v0.4.11-review.md) |
| 线级规范 v0.4.12 | [chatgpt-v0.4.12-review.md](reviews/chatgpt-v0.4.12-review.md) | —（未参加） | [deepseek-v0.4.12-review.md](reviews/deepseek-v0.4.12-review.md) |
| 线级规范 v0.4.13 | [chatgpt-v0.4.13-review.md](reviews/chatgpt-v0.4.13-review.md) | —（未参加） | [deepseek-v0.4.13-review.md](reviews/deepseek-v0.4.13-review.md) |
| 线级规范 v0.4.14 | [chatgpt-v0.4.14-review.md](reviews/chatgpt-v0.4.14-review.md) | —（未参加） | [deepseek-v0.4.14-review.md](reviews/deepseek-v0.4.14-review.md) |
| 线级规范 v0.4.15 | [chatgpt-v0.4.15-review.md](reviews/chatgpt-v0.4.15-review.md) | —（未参加） | [deepseek-v0.4.15-review.md](reviews/deepseek-v0.4.15-review.md) |
| 线级规范 v0.4.16 | [chatgpt-v0.4.16-reviiew.md](reviews/chatgpt-v0.4.16-reviiew.md) | —（未参加） | [deepseek-v0.4.16-review.md](reviews/deepseek-v0.4.16-review.md) |
| 线级规范 v0.4.17 | [chatgpt-v0.4.17-review.md](reviews/chatgpt-v0.4.17-review.md) | —（未参加） | [deepseek-v0.4.17-review.md](reviews/deepseek-v0.4.17-review.md) |
| 线级规范 v0.4.18 | [chatgpt-v0.4.18-review.md](reviews/chatgpt-v0.4.18-review.md) | —（未参加） | [deepseek-v0.4.18-review.md](reviews/deepseek-v0.4.18-review.md) |
| 线级规范 v0.4.19 | [chatgpt-v0.4.19-review.md](reviews/chatgpt-v0.4.19-review.md) | —（未参加） | [deepseek-v0.4.19-review.md](reviews/deepseek-v0.4.19-review.md) |
| 线级规范 v0.4.20 | [chatgpt-v0.4.20-review.md](reviews/chatgpt-v0.4.20-review.md) | —（未参加） | [deepseek-v0.4.20-review.md](reviews/deepseek-v0.4.20-review.md) |
| 线级规范 v0.4.21 | [chatgpt-v0.4.21-review.md](reviews/chatgpt-v0.4.21-review.md) | —（未参加） | [deepseek-v0.4.21-review.md](reviews/deepseek-v0.4.21-review.md) |
| 线级规范 v0.4.22 | [chatgpt-v0.4.22-review.md](reviews/chatgpt-v0.4.22-review.md) | —（未参加） | [deepseek-v0.4.22-review.md](reviews/deepseek-v0.4.22-review.md) |

最新一轮（v0.4.22 评审）结论：**合并 0 P0 / 0 P1，线级规范已冻结为 v0.4**（2026-12-13）。DeepSeek（PASS，**0 P0 / 0 P1**——第一次一票干净通过；两个工具都跑了、输出行与作者本地一致、五个向量小节逐节字节比对全相同；两个 FLAG 全确认；自建独立脚本 73 条断言全过）、ChatGPT（HOLD，0 P0 / 0 P1，向量未跑——连续第十四轮未能运行脚本，raw 解析失败；五个 SHA 与作者发布时核对的一致，文件本身没问题；五个 FLAG 中四个 PASS、一个 PARTIAL）。Gemini 未参加。这是连续第六轮 0 P0、首轮 P1 清零。ChatGPT 的 HOLD 为纯程序性：它明确确认 v0.4.22 已解决 v0.4.21 的第二次回绕告警通道问题、本轮未发现新增 P0/P1，只因环境无法下载仓库、两项脚本均未运行而不投冻结票。作者决定冻结：冻结版即 v0.4.22 草案内容（除版本标注外，仅按 DeepSeek 的可选建议在 §11.2 补一句“APP 推送由厂商后端实现，不占用 AJP1 事件号”，范围澄清、无行为改动），交叉实现（Python 生成帧由 ESP32 解、反之亦然）放在冻结之后做，万一发现问题走勘误。主协议同步 v0.3.24（正文 live 引用统一改 v0.4 冻结版）；主协议本身仍为草案，未随线级规范一同冻结。冻结记录见 [reviews/freeze-v0.4.md](reviews/freeze-v0.4.md)。

上一轮（v0.4.21 评审）结论：**1:1 未冻结**。DeepSeek（PASS，0 P0 + 1 P1，两个工具都跑了、输出行与作者本地一致、五个向量小节逐节字节比对全相同；三个 FLAG 全确认；自建独立脚本 73 条断言全过）、ChatGPT（HOLD，0 P0 + 0 P1，向量未跑——连续第十三轮未能运行脚本，raw 解析失败；四个 SHA 与作者发布时核对的一致，文件本身没问题；四个 FLAG 中三个 PASS、一个 PARTIAL）。Gemini 未参加。剩余 P1 一项（只有 DeepSeek）：第二次回绕拒绝那句“仅网关内部计数并上送家人侧告警（不发网关事件 32…）”里，“家人侧告警”的通道没定义——规范里网关→家人侧的通知只有事件 30–32（由网关直接发布到 MQTT/HA，不上空口），本句又明确排除事件 32；“上送”隐含一条已定义的上行路径，但正文没有说它走哪个事件号、还是走网关本地声光/APP 横幅（不产生 MQTT 事件），两个实现者会做出不同东西；这个分支实际不可达（2×65536 次启动且发送侧自检先停发），故按 P1、可留冻结后勘误。修法二选一写死——“网关本地声光 + APP 推送，不产生 MQTT 事件”或“复用事件 30/31 并带 `relay_node_id` + `observed_relay_boot`”；若维持现状，把“上送”改成“在网关本地告警（不产生事件）”。按这份清单修订的 v0.4.22 已发布（第二次回绕拒绝明确为仅网关内部计数并通过网关本地声光 + APP 推送告警家人、不产生 MQTT 事件、不发网关事件 32；不复用事件 30/31——30 是“设备被吊销”、31 是“配对尝试被锁定/审计”，语义都对不上），并同步发布主协议 v0.3.23（正文 live 引用统一改 v0.4.22，共 32 次 / 27 行）。
## 待决问题

- **线级规范 v0.4 已冻结**（2026-12-13）：冻结依据为两方对 v0.4.22 的针对性复核合并 0 P0 / 0 P1（DeepSeek PASS；ChatGPT HOLD 为纯程序性——静态复核全部通过、环境连续第十四轮无法运行脚本）。冻结判据按 DeepSeek 的提议走机械验收：① V1–V13 由 `tools/verify_vectors.py` 独立逐字节复现，**且脚本必须能失败**（改错任一公布字节或文档中的任一公布十六进制退出码非 0，冻结版已实测通过：§15 含 ≥8 hex 的行共 155 行，139 个标签行逐串翻转全 exit 1，另 16 个非标签行中 13 行逐串全 exit 0、3 行有串 exit 1，170 串共 27 串未捕获、全落在重复副本或 map 分解里；翻转测试 `tools/flip_test.py` 为二进制读写 + 标签行漏网即 exit 1，实测删 V1_KEY 断言后 exit 1（label_bad=[852]）、基线检查实测插错后 0.2 秒内停下、文档篡改 V13 帧一字符后 exit 1）；② 失败向量（错签、错 Nonce、旧 boot、重复 seq、错证书、错口令、错 CRL generation）每组给出预期处理 + 预期错误码 + 预期是否回 ACK；③ 交叉实现（Python 生成帧由 ESP32 解、反之亦然）——作者决定放在冻结之后做，万一发现问题走勘误。冻结后线级规范不再随评审轮次改版；发现的问题以勘误形式记录。
- **主协议是否冻结**：v0.3.24 已同步线级规范 v0.4（冻结版）的全部冲突点；主协议本身仍为草案，未随线级规范一同冻结，后续按实现进展再定。
- **CBOR Registry 是否拆独立文档**：两轮分歧，Gemini 维持不拆（单文件闭环查阅效率高），ChatGPT 上一轮曾建议拆；v0.4.5 维持不拆。
- 协议正式名（工作名：AJP1 / 适老化设备开放协议）。
- **参考实现**：冻结后进入 ESP32-C3（设备端）+ ESP32-S3（音箱网关）最小闭环原型验证；测试向量必须覆盖失败场景（错误签名、错误 Nonce、旧 boot、重复 seq、错误证书、错误 PAKE 口令）。

## 如何评审

1. 先读 [线级规范 v0.4（冻结版）](wire/ajp1-wire-v0.4.md)，再读 [主协议 v0.3.24](protocol/ajp1-main-v0.3.24.md)。
2. 先跑 `python3 tools/verify_vectors.py`，确认 V1–V13 逐字节复现；再跑 `python3 tools/flip_test.py`，确认翻转分类与第 16 节一致；再按评审标准检查。
3. 评审标准：**两个独立开发者能否仅凭规范实现并互通**——配对握手、密钥派生、帧格式、CBOR Registry 四个基础部分是否达到真正可互操作的程度。
4. 指出的问题请按 P0（导致认证失效、密钥无法正确派生、实现不兼容、异常无法恢复）/ P1（实现二义性）分级，并给出可执行的修改方案；不要建议推倒重写或直接开始写代码。

## 许可

本文档采用 [CC BY 4.0](LICENSE) 许可。

---

*发起：张晓辉（平顶山）。背景：以老人音箱为核心，扩展雷达监测、智能家居、智能药箱等全套适老化设备，吸引开发者共同制定标准。*
