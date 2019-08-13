
nodejs的热更新的原理就是通过 `delete require.cache[x]` 然后重新 `require`

现在pinus提供框架了 handler  remoter crons的热更新方法，

热更新流程大概是这样：

1. 先 delete 应用自己的 cache
2. manualReloadHandlers(app) 热更新 handler
3. manualReloadRemoters(app)  热更新 rpc handler
4. manualReloadProxies(app)   这个更新rpc代理接口，暂时只支持新添加的方法，不支持新添加的文件，还没有时间搞。
5. manualReloadCrons(app)    热更新crons。 

可以根据自己对应进程的逻辑需要来调用。  

至此，基本可以实现完整的应用不停机热更新。