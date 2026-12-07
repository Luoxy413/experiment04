# ACCEPTANCE

## 验收对照

当前已完成SPEC和PLAN并通过提交`87e4978`保存，随后新增资源池原子申请测试。测试直接调用真实`ResourcePool`接口，并检查失败申请前后的完整资源归属表。现阶段测试按预期处于失败状态，且`src/resources.py`没有提前修改，符合先写测试、观察失败、再进行实现的TDD顺序。整机测试、20场景、结果文件和操作台验证将在对应功能完成后继续记录。

## TDD记录一

预期：CALL-A占用`user:1001`和`trunk:T1`后，CALL-B申请`user:1002`、`trunk:T1`和`user:1003`应整体失败，资源表必须与申请前完全一致。  
实际：测试在CALL-A第一次申请资源时即抛出`NotImplementedError`，说明资源池功能尚未实现。  
失败：终端显示`1 failed in 0.20s`，异常来自`src/resources.py`的`ResourcePool.acquire()`。  
通过：当前仍处于TDD红灯阶段，尚未修改实现；完成资源池后将使用完全相同的测试重新验证。  
命令：`.\.venv\Scripts\python.exe -m pytest student_tests/test_resource_atomicity.py -q`。  
提交：失败测试提交编号为`593c85f`，提交信息为“test: 添加资源原子申请失败用例”。

## TDD记录二

预期：第二项TDD将在整机呼叫控制阶段验证旧token或计时器类型不匹配的TIMEOUT事件不能结束当前呼叫，也不能释放当前呼叫持有的资源。  
实际：本阶段尚未开始第二项测试，因此没有执行结果。  
失败：尚未运行，不记录虚假失败信息。  
通过：尚未实现和验证，后续将使用同一测试完成从失败到通过的闭环。  
命令：将在Project接口及事件结构核对后确定实际pytest命令。  
提交：当前没有第二项TDD的测试或实现提交编号。