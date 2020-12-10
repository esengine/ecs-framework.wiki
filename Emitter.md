Core提供了一个发射器，在一些关键时间发射事件。通过`Core.emitter.addObserver`和`Core.emitter.removeObserver`进行访问。`CoreEvents`枚举定义了所有可用的事件。

Emitter<T>类也可用于您自己的类中。你可以通过任何结构来键入事件。