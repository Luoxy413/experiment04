# ACCEPTANCE

## 验收对照

当前已完成规格与计划以及资源池模块。SPEC和PLAN由提交`87e4978`保存，第一项TDD测试、失败证据、实现代码和通过结果均已形成独立记录。资源池能够原子申请多个资源，允许相同呼叫重复申请，拒绝其他呼叫占用已有资源，只释放指定呼叫拥有的资源，并对重复资源键抛出`ValueError`。自拟测试和教师资源模块6项测试均已通过。

## TDD记录一

预期：CALL-A占用`user:1001`和`trunk:T1`后，CALL-B申请`user:1002`、`trunk:T1`和`user:1003`应整体失败，资源表必须与申请前完全一致。  
实际：实现前测试在CALL-A首次申请时触发`NotImplementedError`；实现两遍式原子申请后，同一测试通过，失败申请没有写入`user:1002`或`user:1003`。  
失败：首次运行结果为`1 failed in 0.20s`，异常来自教师初始版本的`ResourcePool.acquire()`。  
通过：同一自拟测试结果为`1 passed in 0.03s`，教师`grading/test_resources.py`的6项测试结果为`6 passed in 0.04s`。  
命令：红灯和绿灯均使用`.\.venv\Scripts\python.exe -m pytest student_tests/test_resource_atomicity.py -q`，并使用`.\.venv\Scripts\python.exe -m pytest grading/test_resources.py -q`进行模块验收。  
提交：失败测试提交为`593c85f`，资源池实现提交为`b89a4f5`。

## TDD记录二

预期：第二项TDD将在整机呼叫控制阶段验证旧token或计时器类型不匹配的TIMEOUT事件不能结束当前呼叫，也不能释放当前呼叫持有的资源。  
实际：本阶段尚未开始第二项测试，因此没有执行结果。  
失败：尚未运行，不记录虚假失败信息。  
通过：尚未实现和验证，后续将使用同一测试完成从失败到通过的闭环。  
命令：将在Project接口及事件结构核对后确定实际pytest命令。  
提交：当前没有第二项TDD的测试或实现提交编号。