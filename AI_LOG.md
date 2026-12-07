# AI_LOG

## 需求澄清

本次实验需要完成号码路由、资源管理、整机呼叫控制、话单统计和场景验证，但教师云端只收集四个指定源码文件，因此实现不能依赖新增源码模块。开发过程必须先完成规格与计划，并对至少两项功能采用真实TDD，保留测试失败、实现修复、重新通过及对应提交编号，不能在实验结束后补写虚假记录。

## 建议与决策

根据资源池“先检查全部资源，再一次性写入”的接口约束，第一项TDD选择验证资源申请的原子性。测试让CALL-A先占用用户和中继，再让CALL-B同时申请空闲用户、已占用中继和另一个空闲用户。决定使用申请前资源表副本进行整体比较，避免只检查返回值而遗漏部分资源被错误写入的问题。

## 失败与修复

在未修改`src/resources.py`的情况下运行自拟测试，测试在CALL-A首次调用`ResourcePool.acquire()`时失败。实际异常为`NotImplementedError: 请完成实验四任务`，说明教师提供的资源申请函数仍处于未实现状态。当前只确认了失败原因并提交测试，下一阶段才会实现原子检查、统一写入和按呼叫释放逻辑。

## 验证证据

实际执行命令为`.\.venv\Scripts\python.exe -m pytest student_tests/test_resource_atomicity.py -q`。终端结果为`1 failed in 0.20s`，失败用例是`test_atomic_acquire_conflict_keeps_original_owners`，异常定位到`src/resources.py`中的`acquire()`。失败测试已通过提交`593c85f`保存，提交信息为“test: 添加资源原子申请失败用例”。