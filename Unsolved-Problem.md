## 大方面
1. 文件编码没有统一采用UTF8
2. 注释不规范
3. 缺乏足够的测试
4. 没有经过dialyzer
5. 调试过于麻烦，不知有没有简单的方法
6. 不知如何发布版本

## 小方面
##### 1. controlling_process不知有何用处
##### 2. 在pcep_client.erl中handle_info消息需要重发open（of协议里表现为hello）吗？
##### 3. \#state{}中的Parent是调用了

    Parent = get_opt(controlling_process, Opts, self()),

而get_opt方法的实现为：

    get_opt(Opt, Opts, Default) ->  
        case lists:keyfind(Opt, 1, Opts) of  
            false ->  
                Default;  
            {Opt, Value} ->  
                Value  
        end.
从上可以看出Parent的值是从controlling_process中得到的，如果没有指定，则默认值即为pcep_client.erl本身。但是其本身是gen_server，也不知

    Parent ! {ofp_message, self(), Message},
是具体调用的哪个方法，输入参数又是怎么传入进去的？
刚才看到linc下有linc_logic.erl这个作为gen_server的module，该module中有关于ofp_message的处理方法：

    handle_info({ofp_message, Pid, #ofp_message{body = MessageBody, 
                                                xid = Xid} = Message},
                #state{backend_mod = Backend,
                       backend_state = BackendState} = State) ->
       ?DEBUG("Received message from the controller: ~p", [Message]),
        BState2 = Backend:set_monitor_data(Pid, Xid, BackendState),
        NewBState = case Backend:handle_message(MessageBody, BState2) of
                        {noreply, NewState} ->
                            NewState;
                        {reply, Replies, NewState} when is_list(Replies) ->
                            send_replies(Pid, Backend, Replies, Message),
                            NewState;
                        {reply, Reply, NewState} ->
                            send_reply(Pid, Backend, Reply, Message),
                            NewState
                    end,
        {noreply, State#state{backend_state = NewBState}};
除此以外，handle_info能够处理的消息还有ofp_connected, ofp_closed, timeout三种消息。估计linc_logic应该作为controlling_process的值被传入了pcep_protocol/pcep_client.erl中去，这个需要进入apps里面寻找。详情可见在LINC-SWITCH-PCEP中的[调用链分析](https://github.com/BUPTACTN/LINC-SWITCH-PCEP/wiki/calling-chain-from-apps-linc--to-apps-linc_us*--to-deps-of_protocol)