## 大方面
1. 文件编码没有统一采用UTF8
2. 注释不规范
3. 缺乏足够的测试
4. 没有经过dialyzer
5. 调试过于麻烦，不知有没有简单的方法
6. 不知如何发布版本

## 小方面
1. controlling_process不知有何用处
2. 在pcep_client.erl中handle_info消息需要重发open（of协议里表现为hello）吗？