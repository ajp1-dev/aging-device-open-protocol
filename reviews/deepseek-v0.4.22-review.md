AJP1-LC/1 | MSG:REVIEW-RESP | DOC:W=v0.4.22 M=v0.3.23 | TS=2026-12-13
VERDICT: PASS
P0: NONE
P1: NONE
VEC: V1 OK | V2 OK | V3 OK | V4 OK(T) | V5 OK | V6 OK(T) | V7 OK | V8 OK | V9 OK | V10 OK | V11 OK | V12 OK | V13 OK
RUN: `python3 tools/verify_vectors.py` → `ALL V1-V13 LITERAL ASSERTIONS PASSED (spec bytes are pinned; flip any published byte and this run fails)`；`DOC EXTRACTION OK: 143 published values match the .md text (edit the doc and this run fails)`；exit 0（VEC_EXIT=0）。
RUN: `python3 tools/flip_test.py` → `lines with >=8 hex: 155`；`label:HEX lines: 139, of which any string exit 0: []`；`non-label lines: 16 = all-strings-exit-0: 13 + some-string-exit-1: 3`；`total hex strings flipped: 170, uncaught (exit 0): 27`；`doc restored identical (bytes)`；`classification matches section 16`；exit 0（FLIP_EXIT=0）。两组均为本机实跑。
FLAG: 第二次回绕上报通道 CONFIRM。§11.2 已写死「拒绝该帧、仅网关内部计数并通过网关本地声光 + APP 推送告警家人（不产生 MQTT 事件、不发网关事件 32，避免与「设备需重配对」混淆；…不走 `0x08` 定向恢复），不得二次重建」，v0.4.21 的「上送」歧义已消除。事件 30/31 排除正确：枚举里 30=`device_revoked`（设备被吊销）、31=`pair_attempt_blocked`（配对尝试被锁定/审计），与中继二次回绕语义均不符，L502 逐项核对无冲突。APP 推送的传输层不在本线级规范范围内（App 是家属侧客户端，本规范只定义空口帧与 CBOR；L781 已把「家属（App/语音）」列为外部行为方）；若冻结时要更严，可加一句「APP 推送由厂商后端实现，不占用 AJP1 事件号」，属可选，不影响本版。
FLAG: 无向量改动 CONFIRM。§15 整块 28490 B 与 v0.4.21 字节相同；§15.1 715 B、§15.3 1215 B、§15.5 860 B、§15.7 2111 B、§15.14 1769 B 逐节 identical；DOC 仍 143，翻转分类仍 155/139/16/170/27。两个工具与 v0.4.21 的差异仅为 docstring/注释；正文改动只有 §11.2 一句与版本标签（L154 只加历史串一项）。
NOTE: 方法：自建 `verify_v0422_indep.py`（V9 比对对象 v0.4.21）73 条断言全过、exit 0；§15 未动故未重复手工复算帧；M 中 `v0.4.22` 为 32 次 / 27 行（与 CTX 一致）。
