Let me introduce you my framework in a very familiar fashion: 'The hello world application'. Hmm... only one problem...in the SIP world 'Hello' messages do not exist. Therefore, I can't use a 'Hello' message, but instead I will send out an 'INVITE' to the world. Readers familiar with SIP and RFC 3261, will immediately understand 'the why' of this. If not, then, first read RFC 3261. 
### SipStack
The very beginning of each '**Hallo**' application starts off, with a class called _SipStack_. 
This class behaves as a **builder**(= software pattern), because it will build ous all primary components engaged in a SIP system. In order to know how to build those blocks for you, the API-user needs to  provide it with configuration, first. 
### SipListeningPoint
The most important configuration, is perhaps, the _SipListeningPoint_. This class, plays its role only at configuration time, and is translated by the stack, into a socket, at run time. So basically it is configuration-equivalent of a socket. To create a SipListeningPoint, you simply invoke the  _CreateUdpListeningPoint_ method, and pass it an IPAddress and port number, to where you want your SIP component to listen for incoming UDP datagrams. With this piece of configuration, set, the stack is now able to create, for you, an _ISipProvider_ instance. 
###ISipProvider
The ISipProvider interface behaves as a **facade**(software pattern), because it hides all inner RFC 3261 sip protocol details, and converts it into a API-user friendly interface. In more detail this interface allows you to send messages, create transactions and dialogs. Additionally this interface allows an external component to register itself, as a listener, to receive events that are happening in the stack.  It's the responsibilty of the SipProvider that these events get forwarded up to the level of the _ISipListener_. For example if a request is received, the SipProvider will invoke the ProcessRequest method on the registered ISipListener.
###Creating the message
In order to compete this workshop, only one question remains unanswered. How do we create the 'INVITE' message that we are going to send? 
A SIP message is quite a large object, so we would like some sort of builder or factory to help us out. This is where we recall our SipStack instance. It has methods that returns me all sorts of SIP-factory instances. Those factories are going to help me to build my message. Creating a sip message in **Hallo**, is done bottom up, starting off with SIP-addresses, then the SIP headers, and then finalize with the message itself.

### Start coding ...

This piece of code shows a snippet from the class WorkShop1, which you can find in Hallo.WorkShops project.
It creates 2 separate SIP providers, each listening on a different udp endpoint. Further more it register ,our listener against the provider of the receiver side.
```csharp 
    _ipAddress = Dns.GetHostAddresses(string.Empty).Where(a => a.AddressFamily == AddressFamily.InterNetwork).First();  
            
    /*create stack*/
    _stack = new SipStack();

    /*create sipproviders*/
    _senderProvider = _stack.CreateSipProvider(_stack.CreateUdpListeningPoint(_ipAddress, 12345));
    _receiverProvider = _stack.CreateSipProvider(_stack.CreateUdpListeningPoint(_ipAddress, 23456));
           
    /*create a listener and register it against the receiver provider*/
    var listener = new SipListener();
    _receiverProvider.AddSipListener(listener);       
```

In the next code block, we show the ProcessRequest() method implementation of the ISipListener. For demo purposes, our listener, simply writes the 'Command' of the message to the console. Note, that you also need to set IsSent to true, on the requestEvent. This is to prevent the stack from returning a 500 error response. 

```csharp

        public void ProcessRequest(SipRequestEvent requestEvent)
        {
            Console.WriteLine("Received '{0}' message", requestEvent.Request.CSeq.Command);

            /*prevent a exception from being thrown*/
            requestEvent.IsSent = true;
        }

```

To create the message we are going to use the AddressFactory, the HeaderFactory, and the MessageFactory, all together.
```csharp
    private SipRequest CreateInvite()
    {
            /*create the 'INVITE' message*/
            var addressFactory = _stack.CreateAddressFactory();
            var headerFactory = _stack.CreateHeaderFactory();
            var messageFactory = _stack.CreateMessageFactory();

            var senderSipUri = addressFactory.CreateUri(string.Empty, new IPEndPoint(_ipAddress, 12345).ToString());
            var senderSipAddress = addressFactory.CreateAddress(string.Empty, senderSipUri);

            var receiverSipUri = addressFactory.CreateUri(string.Empty, new IPEndPoint(_ipAddress, 23456).ToString());
            var receiverSipAddress = addressFactory.CreateAddress(string.Empty, senderSipUri);

            var toHeader = headerFactory.CreateToHeader(receiverSipAddress);
            var fromHeader = headerFactory.CreateFromHeader(senderSipAddress, SipUtil.CreateTag());
            var cseqHeader = headerFactory.CreateSCeqHeader(SipMethods.Invite, 1);
            var callIdheader = headerFactory.CreateCallIdHeader(SipUtil.CreateCallId());
            var viaHeader = headerFactory.CreateViaHeader(_ipAddress, 12345, SipConstants.Udp, SipUtil.CreateBranch());
            var maxForwardsHeader = headerFactory.CreateMaxForwardsHeader();
            var request = messageFactory.CreateRequest(
                receiverSipUri,
                SipMethods.Invite,
                callIdheader,
                cseqHeader,
                fromHeader,
                toHeader,
                viaHeader,
                maxForwardsHeader);

            var contactHeader = headerFactory.CreateContactHeader(senderSipUri);
            request.Contacts.Add(contactHeader);

            return request;
        }
```
To conclude this workshop, we are going to send the message from sender to receiver. Your console output should look like the screenshot below.

```
            /*start both providers*/
            _senderProvider.Start();
            _receiverProvider.Start();

            SipRequest message = CreateInvite();

            _senderProvider.SendRequest(message);
```

### The output
![](https://raw.github.com/Gittermans/Hallo/master/doc/wiki_images/screenshot_hallo_ws1.PNG)