In the first workshop we did sent an 'INVITE' message from one endpoint to another. 
Between the lines, It was understood, that the message was sent over UDP, since we created an UdpListeningPoint, that we passed as an argument to our SipProvider. 

Sending a message over UDP, means that we have no guarantee, whatsoever, that the message will reach the destination. 
To overcome this problem, RFC 3261 dictates the existence of a transaction layer. You can best approach this as a service, baked into the stack, that is responsible for reliable message delivery. 
This workshop will show you how you can use this transaction service in Hallo. 

One technic to solve this problem would be to resend the message periodically over time, untill the response is received. Also, if we send two messages one after another, we need to be able to
distinguish both responses, and also to assign them to their actual request. On the receiver side, the same story, both in opposite direction, there retransissions, must be distinguished from, non- retransmit requests. Luckily, the API user, does not  have to deal with this tasks. SIP offers a service, that is responsible for reliable message delivery. This service is described in RFC 3261 and is called the 'transaction' layer. 
To send a message transactionally, you need to create a transaction first. Then use that transaction to send the message.