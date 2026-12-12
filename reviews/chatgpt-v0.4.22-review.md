AJP1-LC/1 | MSG:REVIEW-RESP | DOC:W=v0.4.22 M=v0.3.23 | TS:2026-12-13
VERDICT: HOLD
P0: []
P1: []

FLAG-1: PASS | W§11.2 | 第二次回绕拒绝后的通知路径已明确限定为：
  ① 网关内部计数；
  ② 网关本地声光告警；
  ③ APP 推送告警家人。
  明确不产生 MQTT 事件、不发网关事件 32，也不走 0x08 定向恢复。实现路径没有再依赖未定义的“上送”通道。

FLAG-2: PASS | W§11.2 | 明确排除事件 30/31 复用：
  - 事件 30：设备被吊销；
  - 事件 31：配对尝试被锁定/审计。
  两者语义均不适用于中继第二次回绕。不会与设备吊销、配对锁定或设备需重配对混淆。

FLAG-3: PASS | M§版本引用 | 主协议 v0.3.23 的正文 live 引用已同步至 v0.4.22。全文统计 v0.4.22 共 32 处、v0.4.21 保留 5 处历史记录；与修订请求所述一致。

FLAG-4: STATIC PASS | W§15.1/15.3/15.5/15.7/15.14 | 与 v0.4.21 对应章节逐节比较，五个章节均字节级一致：
  V1=true, V3=true, V5=true, V7=true, V13=true。
  本轮静态检查未发现向量内容变化。

FLAG-5: PARTIAL | T/F | 当前脚本 SHA：
  T=`D73BD6A10B887E0631120D7689127E868DA05674`
  F=`9DE1CAF8193214276C0EDBDE1A9535666F31AB6C`
  脚本文件可经 GitHub 文件接口读取，但本地运行环境无法下载 raw 文件；未完成脚本执行逻辑与上一版的独立差分验证。

RUN:
- DOWNLOAD: FAIL
- ERROR: `curl: (6) Could not resolve host: raw.githubusercontent.com`
- RETRY: FAIL，同一错误
- EXIT: 6
- `python3 tools/verify_vectors.py`: NOT RUN
- `python3 tools/flip_test.py`: NOT RUN
- 脚本输出行：无
- W SHA=`8342AB3E0AC7A3AE79B4E3019CFED245A1FD7C1C`
- M SHA=`C6ACDD512D1B32B479AF89F9DA94FB0F9A6BD8E8`
- REQ SHA=`B1D4B236AFE153DC89C54AF828FC4D16608337DA`

NOTE:
本轮限定修订项静态复核通过，未发现新增 P0/P1。v0.4.22 已解决 v0.4.21 第二次回绕告警通道不明确的问题，通知方式、排除的 MQTT/网关事件以及不复用事件 30/31 均已写清。

但冻结门槛要求实际运行 `verify_vectors.py` 和 `flip_test.py`。两项均未运行，静态向量相同不能替代运行验证。因此本轮不投冻结票。

VEC: V1..V13 NOT RUN
FLIP: NOT RUN
VOTE: N | P0[0] P1[0] | VEC[NOT RUN] | FLIP[NOT RUN]
