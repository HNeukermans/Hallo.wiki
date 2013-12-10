The previous workshops explained you how transactions are used in Hallo.
Now suppose, you are faced with unexpected behavior happening in your ISipListener. 
One way, that can help you pinpoint the problem, is by observing the SIP transactions, for state changes.
Hallo, exposes the transactions in the table, and their related state changes, by means of the observer pattern. In fact, Hallo, takes, the observer pattern, a step further, and allows you to use Rx framework. Rx framework, can most easily be described as LINQ for events. This means that you can write LINQ queries against the transaction events that you receive. Very flexible and usefull when you want to monitor.

### Start coding

For this workshop, you need to reference 'System.Reactive.Core', 'System.Reactive.Interfaces' and 'System.Reactive.Linq'. Also add the 'System.Reactive.Linq' namespace, to get access to all linq extension methods.
To start observing, you need to use the _ObserveTxDiagnosticsInfo_() method on the ISipProvider, like so...
```
_observer1 =  _senderProvider.ObserveTxDiagnosticsInfo().Subscribe(WriteTxInfoToLog);

_observer2 = _receiverProvider.ObserveTxDiagnosticsInfo().Subscribe(WriteTxInfoToLog);
```

The subscribe method() returns you an IDisposable object. This object alows you to unsubscribe from the observable, by calling Dispose().

### The output

![](https://raw.github.com/Gittermans/Hallo/master/doc/wiki_images/screenshot_hallo_ws22.PNG)

(Tip) If you are just interested in the **_Completed _**events, all you need to do is write 
```
_observer1 = _senderProvider.ObserveTxDiagnosticsInfo()
.Where((e) => e.Value.CurrentState == SipTransactionStateName.Completed)
.Subscribe(OnNext);
```



