* Memoryze - Grep Sensitive Strings
* EchoMirage
* NoPEProxy (Burp Extension)
* Wireshark
* http://split-code.com/strings2.html - search for sensitive strings in memory
* PowerView (Check permissions of user/group running the application if windows app) 
* RegShot to monitor changes in Registry
* ILSpy to decompile .NET source code

Findings:
* Username Enumeration
* Hardcoded Credentials
* Hardcoded API keys
* Data that is proprietary to the company
* Check for how data is transmitted over the wire. Is it readable in cleartext? Can you enumerate user accounts? Can you sniff passwords? Can you enumerate IP addresses/machine names on the network?

https://blog.appsecco.com/breaking-bad-tearing-apart-a-thick-client-app-to-steal-data-7e44f8698b2a

Methodology: http://securitywarrior9.blogspot.com/search?q=thick+client
* Dynamic Testing ( fuzzing, traffic interception, injections)
* System Testing ( checking for logs, data files, registry keys, process threads)
* Static Testing ( reverse engineering, binary analysis )

Traffic Interception:
1. Execute wireshark or EchoMirage and analyze the traffic going back and forth to the application. Identify any hosts that the application communicates with. 
2. Once you've identified all hosts that the application communicates with, you can use Burp Suite's NoPE Proxy or EchoMirage to intercept and modify requests going to that host. 
3. Once you've identified the URL (thickclient.target.com) that the application communicates with, set that host in your `C:\Windows\System32\drivers\etc\hosts` file like so: `127.0.0.1 thickclient.target.com`. Now any requests going to thickclient.target.com will be redirect to your localhost machine. 

Using socat to forward requests from a local port to destination:
`socat TCP-LISTEN:55505,fork TCP:10.19.55.156:55505`

You can also use Burp Suite to create a listener on the port which the application intends to send data to (ex: 4514). Create a burp suite listener for burp on port 4514, and you can also configure your listener on burp to forward traffic to redirect to actual application client (See Burp's "Request Handling" tab when creating a new proxy listener). 

Don't forget to enable burp's "Invisible Proxying" option. Which will have burp emulate a webserver as opposed to a traditional proxy. https://portswigger.net/support/using-burp-suites-invisible-proxy-settings-to-test-a-non-proxy-aware-thick-client-application