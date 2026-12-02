# Lab 05: Cisco Router Password Recovery

## Objective
Recover access to a Cisco router when the enable and console passwords are unknown, without losing the existing configuration.

## Topology
One Cisco 2911 router (R1) connected to PC0 with a console cable. The recovery is done through the console, so no network connection is needed.

Tool: Cisco Packet Tracer.

![Topology](images/01-topology.png)

## How it works
The router reads its saved configuration (startup-config, which holds the passwords) at boot. The configuration register decides this behavior:

- `0x2102`: normal boot, loads startup-config.
- `0x2142`: boot ignoring startup-config.

So the idea is: boot without the saved config, load it manually into RAM, change the passwords, restore the register and save.

## Step 0: Initial setup (before recovery)
Set the hostname, enable secret, console password, a local user and SSH, then save with `write memory`.

![Before: login works](images/02-before-login.png)

## Step 1: Enter ROMMON
Reload the router and press Ctrl+C during boot until the `rommon 1 >` prompt appears.

## Step 2: Ignore the startup-config
```
confreg 0x2142
reset
```
`confreg 0x2142` makes the next boot skip startup-config. `reset` reboots the router.

![ROMMON and confreg](images/03-rommon-confreg.png)

## Step 3: Enter without a password
Answer `no` to the initial configuration dialog. The router opens with no password.

![No password prompt](images/04-no-password.png)

## Step 4: Restore the config and change the passwords
```
enable
copy startup-config running-config
configure terminal
enable secret 222
line console 0
password 222
exit
config-register 0x2102
end
write memory
```
`copy startup-config running-config` loads the old configuration into RAM (the old passwords come with it), then the new ones replace them. `config-register 0x2102` restores the normal boot behavior, and `write memory` saves everything.

![Config changes](images/05-config-changes.png)
![Config saved](images/06-saved.png)

## Step 5: Verify
Reload the router and log in with the new password.

![Login with new password](images/07-new-login.png)

`show version` must end with `Configuration register is 0x2102`.

![Register is 0x2102](images/08-show-version.png)

## Key takeaways
- Password recovery needs physical (console) access to the router, which is why physical security matters.
- Always restore the register to `0x2102` and save, otherwise the router ignores its config on every boot.
- Never run `write memory` while the router is running without the loaded config, or the old configuration will be overwritten.
