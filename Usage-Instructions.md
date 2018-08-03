## Classic 802.1x Bypass
_Effective against: 802.1x-2004, 802.1x-2001_

The classic 802.1x bypass is by far the simplest to perform, and is effective against 802.1x-2004 and 802.1x-2001 without any of the extra hardware mojo described in LATERSECTION.

### Step 1 - Passive Bypass

Begin connecting your rogue device between the supplicant and authenticator as described in LATERSECTION.

Then, connect to your device using your side channel (see: LATERSECTION).

If you are using the LATERLINKTODevice Configuration BSECTION, make sure both splitters are in the "connect" position by running the --splitterctl command:

_skip this if you are not using Device Configuration B_

`./silentbridge --splitterctl --upstream-splitter connect --phy-splitter connect`

Next, use the --create-bridge command to create a simple transparent bridge:

_substitute eno1, eno2, and eno3 for the names of your upstream, PHY, and sidechannel interfaces_

`./silentbridge --create-bridge  --upstream eno1 --phy eno2--sidechannel eno3`

That's it - you've just bypassed port security. You should be able to sniff traffic traveling to and from the supplicant.

### Step 2 - Adding Interaction

Now that we've performed our initial bypass, let's give ourselves the capability to interact with devices on the network.

First, use tcpdump to gather the following data points:
- MAC address of default gateway
- IP address of supplicant
- MAC address of supplicant
- MAC address of switch

Then, use the --add-interaction flag to add network interaction to your bridge:

_replace the interface names, IPs, and MAC addresses below with the data gathered using tcpdump_

`./silentbridge --add-interaction --gw-mac d0:17:c2:3f:af:e0 --client-ip 192.168.1.81 --upstream eno1 --client-mac 38:60:32:d0:ef:0b --phy eno2 --switch-mac 00:42:5a:87:09:85 --sidechannel eno3`

Congrats - you can now interact with anything on the network except the supplicant.

## Rogue Gateway Attack
_Effective against: 802.1x-2010 (Device Configuration B only), 802.1x-2004, 802.1x-2001_

In a Rogue Gateway attack, the attacker impersonates the authenticator in order to force the supplicant to perform EAP authentication with the attacker. This provides the attacker with a set of hashes that can be cracked to obtain plaintext credentials. These plaintext credentials can then be used to authenticate with the network using the Bait n Switch attack, effectively bypassing port-security without using a bridge.

When used with Device Configuration B, the Rogue Gateway Attack can be used to bypass 802.1x-2010 cases where weak EAP methods are used (note that this has not been tested against MACsec implemented with PSK).

Begin connecting your rogue device between the supplicant and authenticator as described in LATERSECTION.

Next, connect to your device using your side channel (see: LATERSECTION).

Then, follow the instruction set below that is relevant to your device's configuration:

### Rogue Gateway - Device Configuration A
Begin by performing a classic 802.1x bypass as described in LATERSECTION.

Then, use tcpdump to passively sniff the following data points:
- supplicant MAC address
- switch MAC address
- subnet netmask
- gateway IP

Then, use the --rogue-gateway command to perform the rogue gateway attack:

./silentbridge --rogue-gateway --upstream eno1 --client-mac 38:60:77:d0:ef:0b --phy eno2 --switch-mac 00:42:5a:87:57:85 --netmask 255.255.255.0 --gw-ip 192.168.1.1 

When finished, hit CTRL+C to terminate the attack. Then use the --bridge-up command to restore the classic 802.1x bypass:

./silentbridge --bridge-up

### Rogue Gateway - Device Configuration B

Begin by using the --splitterctl command to make sure that both splitters are in the "bypass" position:

`./silentbridge --splitterctl --upstream-splitter bypass --phy-splitter bypass`

Next, use tcpdump to sniff traffic on the interfaces connected to the device's passive tap. Gather the following data points:
- supplicant MAC address
- switch MAC address
- subnet netmask
- gateway IP

Then, use the --rogue-gateway command to perform the rogue gateway attack:

`./silentbridge --rogue-gateway --upstream eno1 --client-mac 38:60:77:d0:ef:0b --phy eno2 --switch-mac 00:42:5a:87:57:85 --netmask 255.255.255.0 --gw-ip 192.168.1.1 --use-splitters`

When finished, hit CTRL+C to terminate the attack. 

## Bait n Switch Attack
_Effective against: 802.1x-2010 (Device Configuration B only), 802.1x-2004, 802.1x-2001_
Once you have obtained a set of RADIUS credentials using the Rogue Gateway Attack (see SECTION), you can use them to authenticate with the network. In order to avoid tripping port security, we recommend you do this using a Bait n Switch attack.

The Bait n Switch attack uses the following steps give you access to the network without tripping port security:

1. Disconnect authorized client device from the network
2. Set MAC address of upstream interface to MAC address of authorized client device
3. Connect switch using upstream interface
4. Authenticate with switch using stolen credentials
5. Give upstream interface static IP address of client device

In essence, the Bait n Switch attack silently swaps the authorized device with the attacker's rogue device. Since this attack will cause a temporary denial of service for the authorized device, it is best to perform it during off hours during which the authorized device is not likely to be in use.

Begin connecting your rogue device between the supplicant and authenticator as described in LATERSECTION.

Next, connect to your device using your side channel (see: LATERSECTION).

Then, follow the instruction set below that is relevant to your device's configuration:

### Bait n Switch - Device Configuration A
Begin by performing a classic 802.1x bypass as described in LATERSECTION.

Then, use tcpdump to passively sniff the following data points:

- supplicant MAC address
- supplicant IP address
- subnet netmask
- gateway IP

Then, use the --bait-n-switch command to perform the Bait n Switch attack: 

`./silentbridge --bait-n-switch --upstream eno1 --gw-ip 192.168.1.1 --client-mac 38:60:77:d0:ef:0b --phy eno2 --netmask 255.255.255.0 --client-ip 192.168.1.93 --wired-conf wired.conf `

You'll need to use the --wired-conf flag to provide silentbridge with a valid wpa_supplicant configuration file containing your stolen EAP credentials for the Bait n Switch to work. Example wpa_supplicant configuration files have been provided in the 'sample-wpa-supplicant-configs' directory of the project repo.

### Bait n Switch - Device Configuration B

Begin by using the --splitterctl command to make sure that both splitters are in the "bypass" position:

`./silentbridge --splitterctl --upstream-splitter bypass --phy-splitter bypass`

Next, use tcpdump to sniff traffic on the interfaces connected to the device's passive tap. Gather the following data points:

- supplicant MAC address
- supplicant IP address
- subnet netmask
- gateway IP

Then, use the --bait-n-switch command to perform the Bait n Switch attack: 

`./silentbridge --bait-n-switch --upstream eno1 --gw-ip 192.168.1.1 --client-mac 38:60:77:d0:ef:0b --phy eno2 --netmask 255.255.255.0 --client-ip 192.168.1.93 --wired-conf wired.conf ` --use-splitters

You'll need to use the --wired-conf flag to provide silentbridge with a valid wpa_supplicant configuration file containing your stolen EAP credentials for the Bait n Switch to work. Example wpa_supplicant configuration files have been provided in the 'sample-wpa-supplicant-configs' directory of the project repo.

