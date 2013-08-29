The most important component is the SipProvider class. You can consider this as a facade. It allows you to hook up your Sip application. It really like an interface between an sip network and your sip application.
It provides you methods to send and receive sip messages to/from the SIP network.
 


Sip application :
This is a application that sends and receives SIP messages.

Sip

Sip transaction :
An SIP transaction, is part of the protocol specification RFC-3261. In short we can say that, a transaction, contains one sip request, together with provisonal response and one final response. So unlike HTTP, where one request, always has one response, an SIP request can have one final response and, zero or more non-final responses.  
