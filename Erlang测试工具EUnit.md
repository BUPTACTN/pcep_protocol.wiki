参考网址：http://learnyousomeerlang.com/eunit
http://blog.csdn.net/xiunai78/article/details/7614539
本文档对Erlang的工程测试进行了初步的归纳，还有地方需要做进一步的补充完善，此为不知道啥时候去做的工作。
1、	包含EUnit头文件
在erlang模块中用EUnit最简单的方法是在模块的开头增加如下代码：
-include_lib(“eunit/include/eunit.hrl”).
增加这个之后会有如下作用：
1、自动输出test/0函数(除非你关闭测试，并且你的模块中没有test/0函数)，它可以用来运行在本模块所有的单元测试
2、所有匹配…_test()或者…_test_()的函数自动输出(除非你关闭测试，或者定义了 EUNIT_NOAUTO宏)
3、让EUnit中的所有宏生效来帮助测试
注：网站上说需要设置搜索路径，目前Erlang已经具备了该lib库，所以无需考虑该问题。
2、	具体操作
首先，我们先给出一个简单的例子，然后对其进行逐步扩展
-module(ops).
-export([add/2]).

add(A,B) -> A + B.

-module(ops_tests).
-include_lib("eunit/include/eunit.hrl").
 
add_test() ->
4 = ops:add(2,2).
在控制台中，对ops和ops_tests进行编译，然后输入命令行eunit:test(ops).观测测试结果，其中，Failed为失败，Skipped为跳过，Passed为通过。
在此，我们先列举一下常用的assert宏：
名称	解释	范例
assert(BoolExpr)		?assert(f(X, Y) =:= [])

some_recursive_function(X, Y, Z) ->
?assert(X + Y > Z),
assertNot(BoolExpr)	与assert(BoolExpr)输出结果相反，用法相同	
assertMatch(GuardedPattern, Expr)	GuardedPattern can be anything	?assertMatch({found, {fred, _}}, lookup(bloggs, Table))

?assertMatch([X|_] when X > 0, binary_to_list(B))
assertNotMatch(GuardedPattern, Expr)	The inverse case of assertMatch	
assertEqual(Expect, Expr)	assertEqual is more suitable than assertMatch when the left-hand side is a computed value rather than a simple pattern, and gives more details than ?assert(Expect =:= Expr).	?assertEqual("b" ++ "a", lists:reverse("ab"))

?assertEqual(foo(X), bar(Y))

assertNotEqual(Unexpected, Expr)		
assertException(ClassPattern, TermPattern, Expr)	Evaluates Expr, catching any exception and testing that it matches the expected ClassPattern:TermPattern. If the match fails, or if no exception is thrown by Expr, an informative exception will be generated; see the assert macro for further details. The assertError,assertExit, and assertThrow macros, are equivalent to using assertException with a ClassPattern of error, exit, or throw, respectively.	
assertError(TermPattern, Expr)		?assertError(badarith, X/0)
   
assertExit(TermPattern, Expr)		?assertExit(normal, exit(normal))

assertThrow(TermPattern, Expr)		?assertException(throw, {not_found,_}, throw({not_found,42}))


在一个测试文件中可以有多个测试函数，但名字不能相同，如我们在ops_tests中增加一个new_add_test和add_test_:

new_add_test() ->
?assertEqual(4, ops:add(2,2)),
?assertEqual(3, ops:add(1,2)),
?assert(is_number(ops:add(1,2))),
?assertEqual(3, ops:add(1,1)),
?assertError(badarith, 1/0).


add_test_() ->
[test_them_types(),
test_them_values(),
?_assertError(badarith, 1/0)].
 
test_them_types() ->
?_assert(is_number(ops:add(1,2))).
 
test_them_values() ->
[?_assertEqual(4, ops:add(2,2)),
?_assertEqual(3, ops:add(1,2)),
?_assertEqual(3, ops:add(1,1))].
很显然，我们可以看到add_test_中assert…变为了_assert…这个变化是必须的。
此时我们在控制台键入eunit:test(ops).，我们将会测试三个函数，然而多数情况下不需要这样做，所以我们可以有选择性的测试函数，方法如下：
eunit:test({generator, fun ops_tests:add_test_/0}).
这样，我们只是测试了add_test_函数。
注：此处只是测试了generator functions，在这里，我们将{generator，Fun}称为测试陈述，常用测试陈述如下：
形式	含义
{module, Mod}	运行Mod中所有测试
{dir, Path}	运行发现于Path中的modules的所有测试（runs all the tests for the modules found in Path）
{file, Path}	运行单独的被编译的module中的测试
{generator, Fun}	如上述例子
{application, AppName}	runs all the tests for all the modules mentioned in AppName's .app file.
3、	Fixtures
这里有几种可用的fixture类型，第一个类型是比较简单的，成为setup fixture，存在如下形式：
{setup, Setup, Instantiator}
{setup, Setup, Cleanup, Instantiator}
{setup, Where, Setup, Instantiator}
{setup, Where, Setup, Cleanup, Instantiator}
关键词解释：
名称	用途
Setup	A function that takes no argument. Each of the tests will be passed the value returned by the setup function.
Cleanup	将setup function的结果作为一个参数， takes care of cleaning up whatever is needed. If in OTP terminate does the opposite of init, then cleanup functions are the opposite of setup functions for EUnit.
Instantiator	It's a function that takes the result of a setup function and returns a test set (remember, test sets are possibly deeply nested lists of ?_Macro assertions).
Where	Specifies how to run the tests: local, spawn, {spawn, node()}.
例子如下：
double_register_test_() ->
{setup,
fun start/0,               % setup function
fun stop/1,                % teardown function
fun two_names_one_pid/1}.  % instantiator
 
start() ->
{ok, Pid} = registry:start_link(),
Pid.
 
stop(Pid) ->
registry:stop(Pid).
 
two_names_one_pid(Pid) ->
ok = registry:register(Pid, quite_a_unique_name, self()),
Res = registry:register(Pid, my_other_name_is_more_creative, self()),
[?_assertEqual({error, already_named}, Res)].
该代码首先通过start/0启动了registry server（见附录代码A），然后，instantiator two_names_one_pid(ResultFromSetup) is called，在这个测试中，唯一我想实现的是尝试注册两次当前的进程。两次注册的结果存储在Res中。该测试可以被Eunit执行，并用过stop/1来终止进程。
该策略更好的一点为整个fixture本身都能够被放置到测试中。如下：（尚未看懂这句话是什么意思）
some_test_() ->
[{setup, fun start/0, fun stop/1, fun some_instantiator1/1},
{setup, fun start/0, fun stop/1, fun some_instantiator2/1},
...
{setup, fun start/0, fun stop/1, fun some_instantiatorN/1}].
该方法缺点为需要重复的setup。
下面我们将会介绍另一种fixture类型——foreach fixture：
{foreach, Where, Setup, Cleanup, [Instantiator]}
{foreach, Setup, Cleanup, [Instantiator]}
{foreach, Where, Setup, [Instantiator]}
{foreach, Setup, [Instantiator]}
它的结构与setup十分相似，其不同主要在于它采用了instantiator的列表，所以它是更优的，如下：
some2_test_() ->
{foreach,
fun start/0,
fun stop/1,
[fun some_instantiator1/1,
fun some_instantiator2/1,
...
fun some_instantiatorN/1]}.
现在我们能够建立一个fixture来支持一个instantiator，下面我们将要讲解怎样用一个setup function call 和一个teardown function来支持多个instantiators，换言之，我有多个instantiator，但是我想一次性的设置state：
some_tricky_test_() ->
{setup,
fun start/0,
fun stop/1,
fun (SetupData) ->
[some_instantiator1(SetupData),
some_instantiator2(SetupData),
...
some_instantiatorN(SetupData)]
end}.
4、	测试架构总结
•	Respect an interface similar to the Erlang default process registry
•	The Server will have a registered name so that it can be contacted without tracking its pid
•	A process can be registered through our service and can then be contacted by its name
•	A list of all registered processes can be obtained
•	A name that is not registered by any process should return the atom 'undefined' (much like the regular Erlang registry) in order to crash calls using them
•	A process can not have two names
•	Two processes can not share the same name
•	A process that was registered can be registered again if it was unregistered between calls
•	Unregistering a process never crashes
•	A registered process' crash will unregister its name
一般测试模块的架构如下：（详细代码见附录代码B）
-module(regis_server_tests).
-include_lib("eunit/include/eunit.hrl").
 
%%%%%%%%%%%%%%%%%%%%%%%%%%
%%% TESTS DESCRIPTIONS %%%
%%%%%%%%%%%%%%%%%%%%%%%%%%
 
%%%%%%%%%%%%%%%%%%%%%%%
%%% SETUP FUNCTIONS %%%
%%%%%%%%%%%%%%%%%%%%%%%
 
%%%%%%%%%%%%%%%%%%%%
%%% ACTUAL TESTS %%%
%%%%%%%%%%%%%%%%%%%%
 
%%%%%%%%%%%%%%%%%%%%%%%%
%%% HELPER FUNCTIONS %%%
%%%%%%%%%%%%%%%%%%%%%%%%









































附录代码A
%%% The core of the app: the server in charge of tracking processes.
-module(regis_server).
-behaviour(gen_server).

-export([start_link/0, stop/0, register/2, unregister/1, whereis/1,
         get_names/0]).
-export([init/1, handle_call/3, handle_cast/2, handle_info/2,
         code_change/3, terminate/2]).

%% We have two indexes: one by name and one by pid, for
%% MAXIMUM SPEED (not actually measured).
-record(state, {pid, name}).

%%%%%%%%%%%%%%%%%
%%% INTERFACE %%%
%%%%%%%%%%%%%%%%%
start_link() ->
    gen_server:start_link({local, ?MODULE}, ?MODULE, [], []).

stop() ->
    gen_server:call(?MODULE, stop).

%% Give a name to a process
register(Name, Pid) when is_pid(Pid) ->
    gen_server:call(?MODULE, {register, Name, Pid}).

%% Remove the name from a process
unregister(Name) ->
    gen_server:call(?MODULE, {unregister, Name}).

%% Find the pid associated with a process
whereis(Name) ->
    gen_server:call(?MODULE, {whereis, Name}).

%% Find all the names currently registered.
get_names() ->
    gen_server:call(?MODULE, get_names).

%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%% GEN_SERVER CALLBACKS %%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%
init([]) ->
    %% Using gb_trees to store items. gb_trees generally have
    %% good overall performance.
    {ok, #state{pid = gb_trees:empty(),
                name = gb_trees:empty()}}.

handle_call({register, Name, Pid}, _From, S = #state{pid=P, name=N}) ->
    case {gb_trees:is_defined(Pid, P), gb_trees:is_defined(Name, N)} of
        {true, _} ->
            {reply, {error, already_named}, S};
        {_, true} ->
            {reply, {error, name_taken}, S};
        {false, false} ->
            Ref = erlang:monitor(process, Pid),
            {reply, ok, S#state{pid=gb_trees:insert(Pid, {Name,Ref}, P),
                                name=gb_trees:insert(Name, {Pid,Ref}, N)}}
    end;
handle_call({unregister, Name}, _From, S = #state{pid=P, name=N}) ->
    case gb_trees:lookup(Name, N) of
        {value, {Pid,Ref}} ->
            erlang:demonitor(Ref, [flush]),
            {reply, ok, S#state{pid=gb_trees:delete(Pid, P),
                                name=gb_trees:delete(Name, N)}};
        none ->
            {reply, ok, S}
    end;
handle_call({whereis, Name}, _From, S = #state{name=N}) ->
    case gb_trees:lookup(Name, N) of
        {value, {Pid,_}} ->
            {reply, Pid, S};
        none ->
            {reply, undefined, S}
    end;
handle_call(get_names, _From, S = #state{name=N}) ->
    {reply, gb_trees:keys(N), S};
handle_call(stop, _From, State) ->
    {stop, normal, ok, State};
handle_call(_Event, _From, State) ->
    {noreply, State}.

handle_cast(_Event, State) ->
    {noreply, State}.

handle_info({'DOWN', Ref, process, Pid, _Reason}, S = #state{pid=P,name=N}) ->
    {value, {Name, Ref}} = gb_trees:lookup(Pid, P),
    {noreply, S#state{pid = gb_trees:delete(Pid, P),
                 name = gb_trees:delete(Name, N)}};
handle_info(_Event, State) ->
    {noreply, State}.

code_change(_OldVsn, State, _Extra) ->
    {ok, State}.

terminate(_Reason, _State) ->
    ok.

附录代码B：

-module(regis_server_tests).
-include_lib("eunit/include/eunit.hrl").

-define(setup(F), {setup, fun start/0, fun stop/1, F}).

%%%%%%%%%%%%%%%%%%%%%%%%%%
%%% TESTS DESCRIPTIONS %%%
%%%%%%%%%%%%%%%%%%%%%%%%%%

start_stop_test_() ->
    {"The server can be started, stopped and has a registered name",
     ?setup(fun is_registered/1)}.

register_test_() ->
    [{"A process can be registered and contacted",
      ?setup(fun register_contact/1)},
     {"A list of registered processes can be obtained",
      ?setup(fun registered_list/1)},
     {"An undefined name should return 'undefined' to crash calls",
      ?setup(fun noregister/1)},
     {"A process can not have two names",
      ?setup(fun two_names_one_pid/1)},
     {"Two processes cannot share the same name",
      ?setup(fun two_pids_one_name/1)}].
      
unregister_test_() ->
    [{"A process that was registered can be registered again iff it was "
      "unregistered between both calls",
      ?setup(fun re_un_register/1)},
     {"Unregistering never crashes",
      ?setup(fun unregister_nocrash/1)},
     {"A crash unregisters a process",
      ?setup(fun crash_unregisters/1)}].

%%%%%%%%%%%%%%%%%%%%%%%
%%% SETUP FUNCTIONS %%%
%%%%%%%%%%%%%%%%%%%%%%%
start() ->
    {ok, Pid} = regis_server:start_link(),
    Pid.

stop(_) ->
    regis_server:stop().

%%%%%%%%%%%%%%%%%%%%
%%% ACTUAL TESTS %%%
%%%%%%%%%%%%%%%%%%%%
is_registered(Pid) ->
    [?_assert(erlang:is_process_alive(Pid)),
     ?_assertEqual(Pid, whereis(regis_server))].

register_contact(_) ->
    Pid = proc_lib:spawn_link(fun() -> callback(regcontact) end),
    timer:sleep(15),
    Ref = make_ref(),
    WherePid = regis_server:whereis(regcontact),
    regis_server:whereis(regcontact) ! {self(), Ref, hi},
    Rec = receive
         {Ref, hi} -> true
         after 2000 -> false
    end,
    [?_assertEqual(Pid, WherePid),
     ?_assert(Rec)].

noregister(_) ->
    [?_assertError(badarg, regis_server:whereis(make_ref()) ! hi),
     ?_assertEqual(undefined, regis_server:whereis(make_ref()))].

two_names_one_pid(_) ->
    ok = regis_server:register(make_ref(), self()),
    Res = regis_server:register(make_ref(), self()),
    [?_assertEqual({error, already_named}, Res)].

two_pids_one_name(_) ->
    Pid = proc_lib:spawn(fun() -> callback(myname) end),
    timer:sleep(15),
    Res = regis_server:register(myname, self()),    
    exit(Pid, kill),
    [?_assertEqual({error, name_taken}, Res)].

registered_list(_) ->
    L1 = regis_server:get_names(),
    Pids = [spawn(fun() -> callback(N) end) || N <- lists:seq(1,15)],
    timer:sleep(200),
    L2 = regis_server:get_names(),
    [exit(Pid, kill) || Pid <- Pids],
    [?_assertEqual([], L1),
     ?_assertEqual(lists:sort(lists:seq(1,15)), lists:sort(L2))].

re_un_register(_) ->
    Ref = make_ref(),
    L = [regis_server:register(Ref, self()),
         regis_server:register(make_ref(), self()),
         regis_server:unregister(Ref),
         regis_server:register(make_ref(), self())],
    [?_assertEqual([ok, {error, already_named}, ok, ok], L)].

unregister_nocrash(_) ->
    ?_assertEqual(ok, regis_server:unregister(make_ref())).

crash_unregisters(_) ->
    Ref = make_ref(),
    Pid = spawn(fun() -> callback(Ref) end),
    timer:sleep(150),
    Pid = regis_server:whereis(Ref),
    exit(Pid, kill),
    timer:sleep(95),
    regis_server:register(Ref, self()),
    S = regis_server:whereis(Ref),
    Self = self(),
    ?_assertEqual(Self, S).

%%%%%%%%%%%%%%%%%%%%%%%%
%%% HELPER FUNCTIONS %%%
%%%%%%%%%%%%%%%%%%%%%%%%
callback(Name) ->
    ok = regis_server:register(Name, self()),
    receive
        {From, Ref, Msg} -> From ! {Ref, Msg}
    end.
