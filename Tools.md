* Memoryze - Grep Sensitive Strings
* EchoMirage
* NoPEProxy (Burp Extension)
* Wireshark
* http://split-code.com/strings2.html - search for sensitive strings in memory
* PowerView (Check permissions of user/group running the application if windows app) 
* RegShot to monitor changes in Registry

Findings:
* Username Enumeration
* Hardcoded Credentials
* Hardcoded API keys
* Data that is proprietary to the company
* Check for how data is transmitted over the wire. Is it readable in cleartext? Can you enumerate user accounts? Can you sniff passwords? Can you enumerate IP addresses/machine names on the network?