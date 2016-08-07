# LoginWorkerModel.PropertyChanged Event
 

属性已更改事件

**Namespace:**&nbsp;<a href="N_ScoreQuery_Models">ScoreQuery.Models</a><br />**Assembly:**&nbsp;ScoreQueryLib-Native (in ScoreQueryLib-Native.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public override event PropertyChangedEventHandler PropertyChanged
```

**VB**<br />
``` VB
Public Overrides Event PropertyChanged As PropertyChangedEventHandler
```

**C++**<br />
``` C++
public:
virtual  event PropertyChangedEventHandler^ PropertyChanged {
	void add (PropertyChangedEventHandler^ value);
	void remove (PropertyChangedEventHandler^ value);
}
```

**F#**<br />
``` F#
abstract PropertyChanged : IEvent<PropertyChangedEventHandler,
    PropertyChangedEventArgs>
override PropertyChanged : IEvent<PropertyChangedEventHandler,
    PropertyChangedEventArgs>
```


#### Value
Type: <a href="http://msdn2.microsoft.com/zh-cn/library/hyza7z75" target="_blank">System.ComponentModel.PropertyChangedEventHandler</a>

#### Implements
<a href="http://msdn2.microsoft.com/zh-cn/library/ms133023" target="_blank">INotifyPropertyChanged.PropertyChanged</a><br /><a href="http://msdn2.microsoft.com/zh-cn/library/ms133023" target="_blank">INotifyPropertyChanged.PropertyChanged</a><br />

## See Also


#### Reference
<a href="T_ScoreQuery_Models_LoginWorkerModel">LoginWorkerModel Class</a><br /><a href="N_ScoreQuery_Models">ScoreQuery.Models Namespace</a><br />