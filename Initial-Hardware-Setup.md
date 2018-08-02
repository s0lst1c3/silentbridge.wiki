## Initial Setup - Device

Blah blah blah LATERfillthisin

### Option 1 - Basic Configuration
*Effective against: 802.x-2004, 802.1x-2001*

Silentbridge is a tool for bypassing wired port security. As such, it is meant to be run on a dedicated, purpose-built, leave-behind device that can be run continuously without being shut down. We recommend using an small microcomputer such as an Intel NUC. 

There are many ways to configure a leave-behind device, but for Silentbridge to run correctly your implementation must have the following features:

- a reliable side channel interface such as an LTE modem (see: LATERRELEVENTSECTION)
- the ability to call home to a C2 server (see: LATERRELEVENTSECTION)

We document each of these features in the sections that follow. 

Additionally, the the leave-behind device must equipped with the following network interfaces:

- **PHY** —  the interface that is used to connect the device with the supplicant
- **upstream** — the interface that Is used to connect the device with the authenticator
- **sidechannel** — The sidechannel interface is used to establish the egress channel described in SECTION.

If you want to use Silentbridge to bypass 802.1x-2010 (or simply want to make your device extra stealthy) you'll need to equip your device with mechanical Ethernet splitters as described in LATERRELEEVENTSECTION. If you choose to go this route, we also recommend adding a passive Ethernet tap to your device as described in LATERSECTION.

Your device should implement the configuration shown in the diagram below (although don't worry about the transparent bridge, since this gets implemented in software by silentbridge).

![Basic Configuration](https://github.com/s0lst1c3/readme-images/raw/master/basic-configuration-2.png)

### Option 2 - Advanced Configuration With Mechanical Bypass
*Effective against: 802.1x-2010, 802.x-2004, 802.1x-2001*

Our second configuration builds off of Option 1, keeping all of the key design elements of the first device while adding two physical A/B Ethernet splitters that can be used to bypass the device entirely. When the splitters are in position A, they connect directly to each another using an ethernet patch cable. This causes the device acts as an ethernet extender, bypassing the network interfaces of the rogue device entirely.


![Splitters in Mode A ](https://github.com/s0lst1c3/readme-images/raw/master/splitters-a.png)

When the splitters are in position B, ethernet traffic passes directly to the upstream and PHY interfaces of the rogue device. Specifically, placing both splitters in position B connects the upstream interface to the authenticator, and connects the PHY interface to the supplicant.

![Splitters in Mode B ](https://github.com/s0lst1c3/readme-images/raw/master/splitters-b.png)

Both A/B splitters can be operated independently of one another.

#### Implementation

*Disclaimer - This configuration uses enough electrical power to seriously hurt you. We do not recommend messing with this if you feel that it is beyond your skill level, nor do we take any responsibility if you suffer from an electrical shock or manage to injure yourself in any other way. Additionallly, we do not take responsibility to any physical harm you manage to inflict on others as a result of this project.*

##### Parts List

- [4 x Small Solenoid](https://www.robotgeek.com/p/small-solenoid.aspx)
- [1 x RobotGeek Geekduino Sensor Shield Kit](https://www.trossenrobotics.com/robotgeek-geekduino-sensor-kit)
- [4 x RobotGeek Relay ](https://www.robotgeek.com/robotgeek-relay)
- [1 x 6V2A DC Power Supply](https://www.robotgeek.com/p/power-supply-6vdc-2a.aspx)
- [1 x 12V10A DC Power Supply](https://www.trossenrobotics.com/12v10a-power-supply)
- [1 x DC Squid Cable](https://www.trossenrobotics.com/dc-squid)
- [1 x RobotGeek Small Workbench](https://www.trossenrobotics.com/robotgeek-small-workbench.aspx)
- [1 x Barrel Jack Female Pigtail Lead](https://www.trossenrobotics.com/store/p/6612-Barrel-Jack-Female-Pigtail-Lead-2-1-5-5mm.aspx)
- [2 x Ethernet A/B Splitter](https://www.amazon.com/gp/product/B071P29XS6?pf_rd_p=d1f45e03-8b73-4c9a-9beb-4819111bef9a&pf_rd_r=CQJ7A1EJZFXBNMMVFA0C)

##### Wiring

Remove the outer casing from the mechanical A/B splitters, then build the device using the following wiring diagram.

![Wiring Diagram](https://github.com/s0lst1c3/readme-images/raw/master/Untitled%20Diagram.png)

### Establishing an Side Channel
Establishing a reliable side channel is absolutely vital for maintaining control of your leave-behind device, since silentbridge is designed to be deployed in hostile network environments where the ability to bypass egress filtering is not a guarantee. Previous tools for bypassing wired port security have relied on DNATing and hidden services to provide the attacker with connectivity to the leave-behind device. While this approach may have made sense at the time, the many drawbacks to this approach no longer make sense in an era in which reliable cellular modems are readily available on the commodity market.

Our recommendation is to establish a side channel using a USB LTE modem, as it should be sufficient in most cases. There are many Linux compatible modems out there, so just pick one that works for your choice of hardware platform. One example for setting up the LTE modem can be found here:

 - [https://trick77.com/setting-up-huawei-e3276-150-4g-lte-usb-modem-ubuntu-server-desktop/](https://trick77.com/setting-up-huawei-e3276-150-4g-lte-usb-modem-ubuntu-server-desktop/)

Make sure that when you configure your device to use the side channel to acquire an Internet connection on boot. 

### Adding Callhome Capabilities

Next, you'll need to configure your deice to allow remote access through your side channel interface. Once again, there are many ways of doing this. Perhaps the simplest and most reliable way of achieving this is to use a reverse SSH tunnel to an SSH redirector, as shown in the following diagram.

LATERDIAGRAM HERE

In this configuration, the rogue device initiates a reverse SSH tunnel from the side channel interface to the redirector. The redirector then forwards incoming SSH connections through the reverse tunnel to the rogue device. The following series of blog posts by LATERAUTHOR describes how to do this:

- [https://txlab.wordpress.com/2012/01/25/call-home-ssh-scripts/](https://txlab.wordpress.com/2012/01/25/call-home-ssh-scripts/)
- [https://txlab.wordpress.com/2012/03/14/improved-call-home-ssh-scripts/](https://txlab.wordpress.com/2012/03/14/improved-call-home-ssh-scripts/)

Once you've read through the links above to understand how the system works, you can download some automated setup scripts from the following repository, which will get this system working out-of-the-box:

- [https://github.com/s0lst1c3/txlab-ssh-callhome-scripts](https://github.com/s0lst1c3/txlab-ssh-callhome-scripts)

### Placing the Device

Before placing the device, ensure that you have properly setup the device following the instructions in DEVICE SETUP and ESTABLISHING_EGRESS_CHANNEL.

The device should be placed directly between the authenticator and the supplicant, as shown in the diagram below:

IMAGE HERE

The interface that is connected to the authenticator becomes the upstream interface. The interface that is connected to the supplicant becomes the PHY interface.
