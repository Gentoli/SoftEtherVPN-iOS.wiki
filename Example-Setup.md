1. setup support files  
cd to `<SoftEtherVPN-iOS>/src/iOS`  
run  
~~~~ bash
$pod install
$python ./Scripts/strtable.py
~~~~
2. open SEVPN.xcworkspace
3. set server settings (currently hardcoded)  
goto line 54 in SENE/PacketTunnelProvider.swift  
change `CLIENT_AUTH.setup(\<username>, \<password>)`  
change `CLIENT_OPTION.setup(\<server addr>, \<port>)`  
4. build and run the app on a real device (simulator don't have vpn)  
when first opening the app, it will ask to install the vpn profile  
5. connect in settings "NEPacketTunnelVPNDemoConfig"