## 大方面
1. 文件编码没有统一采用UTF8
2. 注释不规范
3. 缺乏足够的测试
4. 没有经过dialyzer
5. 调试过于麻烦，不知有没有简单的方法
6. 不知如何发布版本

## 小方面
### 1. controlling_process不知有何用处
### 2. 在pcep_client.erl中handle_info消息需要重发open（of协议里表现为hello）吗？
### 3. \#state{}中的Parent是调用了

    `Parent = get_opt(controlling_process, Opts, self()),`

而get_opt方法的实现为：

    `get_opt(Opt, Opts, Default) ->  
        case lists:keyfind(Opt, 1, Opts) of  
            false ->  
                Default;  
            {Opt, Value} ->  
                Value  
        end.`
从上可以看出Parent的值是从controlling_process中得到的，如果没有指定，则默认值即为pcep_client.erl本身。但是其本身是gen_server，也不知

    `Parent ! {ofp_message, self(), Message},`
是具体调用的哪个方法，输入参数又是怎么传入进去的？