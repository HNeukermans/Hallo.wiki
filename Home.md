Bonjour, is French for 'Hallo', which is Flemish for 'Hello'... but allow me to continue in C#.

May I introduce you to 'Hallo'. 'Hallo' is the name for my code project, that codes around the SIP protocol. In essence, 'Hallo' is nothing more then just another SIP stack, only this time, it's mine.

On the menu, I have some workshops prepared for you. The workshops will first guide you through some core concepts in 'Hallo' and then invite you to turn it into real coding practice.

[WorkShop 1: Invite world](https://github.com/Gittermans/Hallo/wiki/Workshop-1-:-'INVITE'-world)
 
The protocol stack will provide me the building blocks to develop my own, primitive, SIP network. Eventually, my network, will run 2 or more instances of a self developed SIP softphone. Those phones, will be serviced in a SIP domain, that supports address resolution. The domain is controlled, by a, self made, SIP proxy server. 
The Sip phone, must be able to talk to a SIP hard phone: ['BudgeTone 200 Grandstream'](http://www.grandstream.com/user_manuals/BT200_User_Manual.pdf).


1. How did I implement dialogs?
2. How did I implement transactions?
3. How are my SIP threads managed?
4. Architectural overview


Libraries I used:
1. [NLog](nlog-project.org)
2. [SmartThreadPool](https://github.com/amibar/SmartThreadPool)
3. [Reactive Framework (Rx)](http://msdn.microsoft.com/en-us/data/gg577609.aspx)
4. [Compare-Net-Objects](https://github.com/alexandrebaker/Compare-Net-Objects)
5. NUnit

Code projects which I used as a reference
1. [JSip](http://jsip.java.net/)
2. [Lumisoft](https://github.com/pruiz/LumiSoft.Net)