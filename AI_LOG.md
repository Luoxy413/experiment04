# AI_LOG

## 需求澄清

本次实验需要完成号码路由、资源管理、整机呼叫控制、话单统计和场景验证，但教师云端只收集四个指定源码文件，因此实现不能依赖新增源码模块。开发过程必须先完成规格与计划，并对至少两项功能采用真实TDD，保留测试失败、实现修复、重新通过及对应提交编号，不能在实验结束后补写虚假记录。

## 建议与决策

第一项TDD选择资源申请原子性，使用申请前资源表副本验证失败申请不会遗留占用。号码分析没有使用`isdigit()`，而是逐字符限制ASCII数字，避免全角数字被错误接受；路由从传入配置中动态选择最长前缀。话单统计使用`answer_ms is not None`判断应答，避免把0毫秒应答误判为未应答。第二项TDD选择旧DIAL定时器事件，检查事件到达后呼叫状态、资源归属和话单均保持不变。

## 失败与修复

第一项测试最初因`ResourcePool.acquire()`未实现而失败，随后采用先检查全部资源、再统一写入的两遍式逻辑完成修复。第二项测试最初在0毫秒`OFFHOOK`事件进入`Project.handle()`时触发`NotImplementedError`。修复时按照COLLECTING、RINGING、CONNECTED和ENDED状态实现事件处理，并在TIMEOUT处理中同时核对call_id、token、timer_kind和当前状态，旧token或类型不匹配的事件直接返回，不释放资源、不改变状态，也不生成话单。

## 验证证据

第一项资源测试由`1 failed in 0.20s`变为`1 passed in 0.03s`，教师资源测试为`6 passed in 0.04s`，失败与通过提交分别为`593c85f`和`b89a4f5`。路由测试为`6 passed`，话单测试为`6 passed`。第二项命令为`.\.venv\Scripts\python.exe -m pytest student_tests/test_stale_timer.py -q`，结果由`1 failed in 0.21s`变为`1 passed in 0.08s`；教师整机测试为`20 passed in 0.88s`，当前功能回归为`40 passed in 0.22s`。第二项失败测试提交为`873443a`，整机实现提交为`69c8846`。