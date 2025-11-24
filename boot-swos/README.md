# how to change boot os on mikrotik switch - RouterOS -> SwOS

1. Open the terminal and connect via ssh 
- use wine and winbox to configure static IP
- or change machine subnet to 192.168.88.0/24 and machine IP to 192.168.88.2 connect directly via ethernet and go to 192.168.88.1

2. To unlock the RouterBOARD feature run the following in the terminal:

```bash
/system/device-mode/update routerboard=yes
```

3. Need to physically confirm the change After running the command:

- 5 minutes to prove you have physical access to the switch.

    - Method A: Press the Mode or Reset button on the device (the terminal message will specify which one, but usually a quick press of the Mode button works).

    - Method B: Unplug the power cable, wait a few seconds, and plug it back in (cold boot).

4. Change the boot OS

Once the device is back online, go back to the terminal and run:

```bash
/system/routerboard/settings/set boot-os=swos
```

- Note: Should now be able to do this from the GUI menu as well, but the terminal is more reliable.

5. Reboot into SwOS Finally, restart the switch to boot into SwOS:

```bash
/system/reboot
```

## Issues

1. Needed to update firmware
- Before doing any of this, go to [mikrotik download page](https://mikrotik.com/download) and grab the latest version of SwOS so you'll have it locally. 
- The firmware that comes with the switch does not support your SFP+ module and you will lose WAN connection. This is fixed via the update.
- Downloading it to your phone and then connecting that physically to your workstation so you can update the switch is not very efficient.

2. DHCP Address Issue
- Change the assignment to static in the system tab and give it an easy IP address.
- Failure to do so will mean that after the update you'll need to use nmap to find the new IP address.

3. Reverting
- If you need to go back to RouterOS and can't access the SwOS interface, you can usually hold the Reset button during power-up for ~5-10 seconds (until the LED flashes) to force it back to RouterOS.

4. Turn off flow control
- Turning off flow control on the port connected to the x550-t2 fixed the 2.5g connectivity issues.

&nbsp;

**466f724a616e6574**