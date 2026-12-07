# ACCEPTANCE

## 验收对照

当前已经完成规格、计划、资源池、号码路由、话单统计和整机呼叫控制。第一项与第二项TDD均保留了先失败、后实现、再通过的命令、结果和独立提交编号。资源、路由和话单各6项教师测试通过，整机20项场景测试通过，两项学生自拟测试也通过，当前功能回归合计40项通过。下一阶段需要运行实验入口生成五个真实结果文件，再执行Integration、报告结构和完整评分测试。

## TDD记录一

预期：CALL-A占用`user:1001`和`trunk:T1`后，CALL-B申请`user:1002`、`trunk:T1`和`user:1003`应整体失败，资源表必须与申请前完全一致。  
实际：实现前测试在CALL-A首次申请时触发`NotImplementedError`；实现两遍式原子申请后，同一测试通过，失败申请没有写入`user:1002`或`user:1003`。  
失败：首次运行结果为`1 failed in 0.20s`，异常来自教师初始版本的`ResourcePool.acquire()`。  
通过：同一自拟测试结果为`1 passed in 0.03s`，教师`grading/test_resources.py`的6项测试结果为`6 passed in 0.04s`。  
命令：红灯和绿灯均使用`.\.venv\Scripts\python.exe -m pytest student_tests/test_resource_atomicity.py -q`，并使用`.\.venv\Scripts\python.exe -m pytest grading/test_resources.py -q`进行模块验收。  
提交：失败测试提交为`593c85f`，资源池实现提交为`b89a4f5`。

## TDD记录二

预期：1001摘机并拨打1002进入RINGING后，摘机时建立的旧DIAL计时器在5000毫秒到达，系统必须因token或计时器类型已经失效而忽略该事件，呼叫继续保持RINGING，主被叫资源归属不变，并且不能提前生成话单。  
实际：实现前测试在处理0毫秒`OFFHOOK`时因`Project.handle()`未实现而失败；整机控制完成后，同一测试运行至5000毫秒，呼叫仍为RINGING，资源表与旧事件到达前一致，话单列表为空。  
失败：红灯结果为`1 failed in 0.21s`，异常是`NotImplementedError: 请完成实验四任务`。  
通过：绿灯结果为`1 passed in 0.08s`，教师整机20项测试全部通过，包含连接、释放、等待挂机、旧定时器、并发、中继和异常场景。  
命令：红灯和绿灯均使用`.\.venv\Scripts\python.exe -m pytest student_tests/test_stale_timer.py -q`，整机验收使用`.\.venv\Scripts\python.exe -m pytest grading/test_project.py -q`。  
提交：失败测试提交为`873443a`，整机实现与通过提交为`69c8846`。