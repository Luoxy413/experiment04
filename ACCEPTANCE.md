# ACCEPTANCE

## 验收对照

当前已经完成规格、计划、资源池、号码路由和话单统计。资源池自拟测试与教师6项资源测试通过，路由6项测试通过，话单6项测试通过，已实现模块及第一项自拟测试合计19项通过。第二项TDD已经完成测试设计、真实失败运行和失败测试提交，当前尚未修改Project实现，因此整机接续、20场景、结果文件和操作台验证仍需后续完成。

## TDD记录一

预期：CALL-A占用`user:1001`和`trunk:T1`后，CALL-B申请`user:1002`、`trunk:T1`和`user:1003`应整体失败，资源表必须与申请前完全一致。  
实际：实现前测试在CALL-A首次申请时触发`NotImplementedError`；实现两遍式原子申请后，同一测试通过，失败申请没有写入`user:1002`或`user:1003`。  
失败：首次运行结果为`1 failed in 0.20s`，异常来自教师初始版本的`ResourcePool.acquire()`。  
通过：同一自拟测试结果为`1 passed in 0.03s`，教师`grading/test_resources.py`的6项测试结果为`6 passed in 0.04s`。  
命令：红灯和绿灯均使用`.\.venv\Scripts\python.exe -m pytest student_tests/test_resource_atomicity.py -q`，并使用`.\.venv\Scripts\python.exe -m pytest grading/test_resources.py -q`进行模块验收。  
提交：失败测试提交为`593c85f`，资源池实现提交为`b89a4f5`。

## TDD记录二

预期：1001摘机并拨打1002进入RINGING后，摘机时建立的旧DIAL计时器在5000毫秒到达，系统必须因token或计时器类型已经失效而忽略该事件，呼叫应继续保持RINGING，主被叫资源归属不变，并且不能提前生成话单。  
实际：测试在处理0毫秒的`OFFHOOK`事件时进入`Project.handle()`并抛出`NotImplementedError`，尚未执行到振铃和旧超时断言，说明整机业务入口仍未实现。  
失败：实际结果为`1 failed in 0.21s`，异常定位到`src/project.py`中的`handle()`。  
通过：当前处于第二项TDD红灯阶段，尚未修改Project，因此不存在通过结果；整机实现后将重新执行完全相同的测试。  
命令：`.\.venv\Scripts\python.exe -m pytest student_tests/test_stale_timer.py -q`。  
提交：第二项失败测试提交编号为`873443a`，提交信息为“test: 添加旧定时器事件保护用例”；通过阶段提交尚未产生。