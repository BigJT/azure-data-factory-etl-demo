**PS D:\project\cc-scratch\Claude-Code-Projects\ch02> Test-NetConnection 10.230.210.1
WARNING: Ping to 10.230.210.1 failed with status: TimedOut

ComputerName           : 10.230.210.1
RemoteAddress          : 10.230.210.1
InterfaceAlias         : WiFi
SourceAddress          : 192.168.1.166
PingSucceeded          : False
PingReplyDetails (RTT) : 0 ms

PS D:\project\cc-scratch\Claude-Code-Projects\ch02>
**

PS D:\project\cc-scratch\Claude-Code-Projects\ch02> Test-NetConnection 10.230.210.10 -DiagnoseRouting

ComputerName              : 10.230.210.10
RemoteAddress             : 10.230.210.10
SelectedSourceAddress     : 192.168.1.166
OutgoingInterfaceIndex    : 11
SelectedNetRoute          : DestinationPrefix: 0.0.0.0/0
                            NextHop: 192.168.1.254
RouteDiagnosticsSucceeded : True

PS D:\project\cc-scratch\Claude-Code-Projects\ch02>

Resolve-DnsName api.ga.internal.dev.roversafe.com

Test-NetConnection api.ga.internal.dev.roversafe.com -Port 443

curl.exe -iv --noproxy "*" --connect-timeout 10 https://api.ga.internal.dev.roversafe.com/engage-admin


PS D:\project\cc-scratch\Claude-Code-Projects\ch02> Resolve-DnsName api.ga.internal.dev.roversafe.com
Resolve-DnsName: api.ga.internal.dev.roversafe.com : DNS name does not exist.
PS D:\project\cc-scratch\Claude-Code-Projects\ch02>
PS D:\project\cc-scratch\Claude-Code-Projects\ch02> Test-NetConnection api.ga.internal.dev.roversafe.com -Port 443
WARNING: Name resolution of api.ga.internal.dev.roversafe.com failed

ComputerName   : api.ga.internal.dev.roversafe.com
RemoteAddress  :
InterfaceAlias :
SourceAddress  :
PingSucceeded  : False

PS D:\project\cc-scratch\Claude-Code-Projects\ch02>
PS D:\project\cc-scratch\Claude-Code-Projects\ch02> curl.exe -iv --noproxy "*" --connect-timeout 10 https://api.ga.internal.dev.roversafe.com/engage-admin
* Could not resolve host: api.ga.internal.dev.roversafe.com
* Could not resolve host: api.ga.internal.dev.roversafe.com
* Could not resolve: api.ga.internal.dev.roversafe.com:443
* closing connection #0
curl: (6) Could not resolve host: api.ga.internal.dev.roversafe.com
