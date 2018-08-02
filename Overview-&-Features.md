# Overview & Features

Silentbridge is a tool for quickly bypassing wired 802.1x implementations during red team engagements. It offers a suite of attacks and techniques that can be used to facilitate this process, including:

| Technique | Description| Defeats 802.1x-2004 | Defeats 802.x-2010  / MACSEC|
|---|---|---|---|
| Bridged-based 802.1x Bypass| Classical 802.1x bypass using Linux bridges. Provides the ability to place a rogue device between a supplicant and authentication server without being detected, and to allow traffic to flow through the rogue device (where it can be sniffed).|Yes | No | 
| Packet Injection with Layer 2 NATing|Follow-up attack to Bridge-based 802.1x bypass. Allows the attacker to interact  with the network, actively sending packets as if they came from the supplicant. |Yes |No | 
| Rogue Gateway Attack |Steal EAP credentials by diverting the supplicant's traffic to a rogue authenticator controlled by the attacker, either purely through software or through the use of mechanical AB splitters. Since this technique is an attack against the authentication mechanism used to provide access to the network's 802.1x capabilities, rather than against 802.1x itself, it is unaffected by the mitigations introduced by 802.1x-2010. Networks that use EAP-TLS or that enforce certificate validation are immune to this attack.|Yes| Yes (when mechanical switching is used and EAP-TLS is not used)| 
|EAP-MD5 Forced Reauthentication Attack | Classical attack against EAP-MD5 with a new twist. Force the supplicant to reauthenticate by sending forged EAPOL-Start frames to the authenticator. Sniff hash from the resulting authentication attempt and crack it to obtain plaintext EAP credentials. | Yes| Yes (when EAP-MD5 and mechanical switching are used)|
|Bait n Switch Attack |Follow-up to the Rogue Gateway and EAP-MD5 Forced Reauthentication  attacks. Disconnects the supplicant from the network and replaces it with the attacker's device. The attacker spoofs the supplicant's MAC and IP addresses and uses a stolen set of credentials to authenticate directly with the switch. This attack works best when performed during off-hours when a temporary disruption in service is likely to go unnoticed. |Yes| Yes (when mechanical switching is used and EAP-TLS is not used)| 

### Complete Feature List (and relevant chapters)

Asdfasdf
Askasfasd