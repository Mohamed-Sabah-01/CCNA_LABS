# Telnet vs SSH: Remote Access and Traffic Capture

## Objective
Configure remote management on Cisco routers with Telnet, then with SSH, and capture the traffic in Wireshark to show why Telnet is insecure and SSH is not.

## Topology
Two Cisco 7200 routers connected through FastEthernet, each with a switch and a PC. Built in GNS3 and captured with Wireshark on the link between the routers.

The full topology is in the project file `Telnet&SSH.gns3`, open it in GNS3.

| Device | Interface | IP address |
|---|---|---|
| R1 | f1/0 | 1.1.1.1/30 |
| R1 | f0/0 | 192.168.10.1/24 |
| R2 | f1/0 | 1.1.1.2/30 |
| R2 | f0/0 | 192.168.20.1/24 |

Static routes on both routers so each LAN reaches the other.

## Part 1: Telnet

### Configuration
```
username user password 123
enable secret 123
line vty 0 4
 login local
 transport input telnet
```
- `login local` checks the local username database. A plain `login` only asks for the vty password.
- `enable secret` protects privileged mode.

### Test
From R1:
```
telnet 1.1.1.2
```
To leave the session open and go back to R1, press Ctrl+Shift+6 then x. To close it, type `exit`.

### Capture (Follow TCP Stream)
R1 to R2:

![telnet r1 to r2](telnet-r1-to-r2.jpeg)

R2 to R1:

![telnet r2 to r1](telnet-r2-to-r1.jpeg)

**Result:** the username, the password and the enable password appear in clear text. Anyone sniffing the link can read them.

## Part 2: SSH

### Configuration
```
hostname R2
ip domain-name lab.local
crypto key generate rsa modulus 1024
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
```
- The domain name and the RSA key are required for SSH.
- `ip ssh version 2` forces the more secure version.
- `transport input ssh` blocks Telnet on the vty lines.

### Test
From R1:
```
ssh -l user 1.1.1.2
```

### Capture (Follow TCP Stream)
R2 to R1:

![ssh r2 to r1](ssh-r2-to-r1.jpeg)

R1 to R2:

![ssh r1 to r2](ssh-r1-to-r2.jpeg)

**Result:** the session is encrypted (ssh-rsa key exchange, aes128-cbc). No username or password can be read.

## Comparison

| | Telnet | SSH |
|---|---|---|
| Port | 23 | 22 |
| Encryption | None | Yes |
| Credentials in capture | Visible | Hidden |
| Extra setup | None | Domain name and RSA key |

## Conclusion
Telnet sends everything in clear text, so it should not be used on real networks. SSH gives the same remote access with encryption.
