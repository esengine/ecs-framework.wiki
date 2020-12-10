TimerManager是一个简单的助手，它可以让你传入一个函数，这个函数可以被调用一次，也可以被重复调用，可以有或没有延迟。`Core.schedule`方法提供了对TimerManager的简单访问。当你调用`schedule`时，你会得到一个ITimer对象，该对象有一个`stop`方法，可以用来停止定时器再次启动。

```typescript
es.Core.schedule(0.05, false, this, t => {
    // 定时器在0.05秒后执行一次
});
```