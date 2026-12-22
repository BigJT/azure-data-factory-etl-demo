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
