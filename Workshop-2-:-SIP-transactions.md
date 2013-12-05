In the first workshop we did sent an 'INVITE' message from one endpoint to another. 
Between the lines, it was understood, that the message was sent over UDP, since we created an UdpListeningPoint, that we passed as an argument to our SipProvider. Sending a message over UDP, means that we have no guarantee, whatsoever, that the message will reach the destination. 

To overcome this problem, RFC 3261 dictates the existence of a transaction layer. You can best approach this as a service, baked into the stack, that is responsible for reliable message delivery. 
This workshop will show you how you can use this transaction service in Hallo. 

For a good understanding, of what transactions can mean for you, let us assume, their absence. 
The problem were are now facing is, that we need to send an UDP message reliably over the wire.
How can we do that, because sending a message over UDP, is by nature, fire and forget?
We do know that in SIP every request has at least one response. Thus...

One technic to solve this problem would be to repeatedly send a request message each time an interval elapses, until the response is received. 
Ok, true. Problem solved at sender side. But what about receiver side. The receiver has to send a response, reliably. How's that done? 
Well, at receiver side, the response is sent, each time a request is received. Not receiving a request anymore, means the response is received, at sender side. 

This summarizes, what SIP transactions actually do: at sender side, send periodically, at receiver side, send response on each received request, and reset the wait time. The first is the responsibility of a client-transaction, the latter, is the responsibility of a server-transaction.

Now, let me show you how to use transactions in Hallo.

### Start coding...

First we are going to create a request, only this time, it will not be an 'INVITE', as 'INVITE' requests, behave slightly different when it comes to transactions. We will use a 'REGISTER' request. This request must be send transactionally. To do this, we will first ask the _SipProvider_ to create for us a _ClientTransaction_, by handing it over our request.
Then all we have to do is invoke the _SendRequest_() method on the transaction. 

At receiver side, we are going to send an 'OK' response back to the 'REGISTER' request. To do that, we will write inside our ISipListener ProcessRequest() method, code to create the OK response, then secondly, ask the SipProvider to create a ServerTransaction, and then let the _ServerTansaction_ send the reponse.
 
```
        public void ProcessRequest(SipRequestEvent requestEvent)
        {
            Console.WriteLine("Received '{0}' request", requestEvent.Request.CSeq.Command);

            var okResponse = requestEvent.Request.CreateResponse(SipResponseCodes.x200_Ok);

            var serverTransaction = _receiverProvider.CreateServerTransaction(requestEvent.Request);
            serverTransaction.SendResponse(okResponse);
            
            /*instruct the sipprovider that we have already sent the response*/
            requestEvent.IsSent = true;
        }

        public void ProcessResponse(SipResponseEvent responseEvent)
        {
            Console.WriteLine("Received '{0}' response, from '{1}' request", responseEvent.Response.StatusLine.ResponseCode, responseEvent.Response.CSeq.Command);
        }
```



To prove the demo, we will write out trace messages to the console, in both our ISipListener ProcessRequest() and ProcessResponse() method. Note, that ProcessResponse is only invoked at sender side. The inverse is true for ProcessRequest. I might have well have used 2 separate ISipListener, one for receiver, the other for sender side, but you may, consider this as a practical demo convenience.


```
            /*create a listener and register it against both providers*/
            var listener = new WorkShop2Listener(_receiverProvider);
            _receiverProvider.AddSipListener(listener);
            _senderProvider.AddSipListener(listener);

            /*create message*/
            SipRequest request = CreateRequest(SipMethods.Register);
            
            /*create the transaction*/
            var clientTransaction = _senderProvider.CreateClientTransaction(request);

            /*send the request*/
            clientTransaction.SendRequest();
```
### The output
When the workshop is run, you should see this

![](https://raw.github.com/Gittermans/Hallo/master/doc/wiki_images/screenshot_hallo_ws2.PNG)

