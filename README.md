NAME : YUSRA AMIRAH BINTI MOHD ARIFIN
CLASS : L01-B02

IKB21403 Vulnerability Analysis: Chapter 5 Enumeration Technical Report

## 1. Environment Setup

The following table describes the tools, systems, and configurations used during the network enumeration and security assessment.

| Component | Details |
|---|---|
| **Attacker** | Kali Linux (Debian-based), using Terminal and Wireshark |
| **Victim** | Metasploitable 2 |
| **Victim IP Address** | `192.168.56.105` |
| **Victim Hostname** | `metasploitable` |
| **Port Scanner** | Nmap 7.95 |
| **DNS Client** | dig 9.20.11-4+b1-Debian |
| **SMB/NetBIOS Enumeration** | enum4linux 0.9.1 and Nmap NSE scripts |
| **RPC Client** | rpcinfo |
| **SNMP Client** | snmpwalk (Net-SNMP 5.9.4.pre2) |
| **Packet Analysis Tool** | Wireshark |
| **Network Interface** | eth0 |
| **DNS Resolver** | `10.52.235.246` |

## 2. Network Configuration

The assessment was conducted using Kali Linux as the attacking machine and Metasploitable 2 as the target machine.

| Machine | Role | IP Address |
|---|---|---|
| Kali Linux | Attacker | As configured in the lab |
| Metasploitable 2 | Victim | `192.168.56.105` |

## 3. Tools and Their Purposes

| Tool | Purpose |
|---|---|
| **Nmap** | To discover open ports, identify services, and perform service version detection. |
| **dig** | To perform DNS queries and retrieve DNS-related information. |
| **enum4linux** | To enumerate SMB and NetBIOS information from the target machine. |
| **Nmap NSE Scripts** | To perform additional service and network enumeration. |
| **rpcinfo** | To identify available RPC services and registered programs. |
| **snmpwalk** | To retrieve information from the target through SNMP. |
| **Wireshark** | To capture and analyse network traffic exchanged during the assessment. |

- **Assessment Tools:** Nmap, dig, enum4linux, rpcinfo, snmpwalk and Wireshark

---

## 4. Summary of Completed Challenges

| # | Challenge | Command | Headline Result |
|---|---|---|---|
| 1 | NetBIOS Enumeration | `nbtstat -a 192.168.56.105` | Names METASPLOITABLE `<00>`, `<03>`, `<20>`; workgroup WORKGROUP |
| 2 | Fast Nmap Scan | `nmap -F` | 18 open ports out of the top 100 |
| 3 | DNS Records | `dig ANY`, `dig MX`, `nslookup google.com` | A, AAAA, NS, SOA, HTTPS and MX records |
| 5 | TTL Fingerprinting | `ping` | TTL 64 on Windows and Linux: Linux/Unix |
| 6 | Anonymous LDAP Query | `ldapsearch -x`; `nmap -sV -p389,636` | Cannot contact server; ports filtered |
| 7 | SMTP VRFY / EXPN | `nc 192.168.56.105 25` | Postfix; VRFY reveals valid users; EXPN unsupported |
| 8 | NTP Enumeration | `ntpq -p` | Request timed out |
| 9 | FTP Banner | `nc 192.168.56.105 21` | vsFTPd 2.3.4 |
| 10 | Anonymous FTP Login | `ftp 192.168.56.105` | Anonymous login succeeded (230) |
| 11 | SMB NSE | `smb-os-discovery`, `smb-enum-users` | Samba 3.0.20-Debian, domain localdomain, user RIDs |
| 12 | enum4linux | `enum4linux -a` | Null session, 35 accounts, weak password policy |
| 13 | NFS Exports | `showmount -e` | `/` exported to `*` (everyone) |
| 15 | DNS Zone Transfer | `dig axfr`; `dnsrecon -t axfr` | Transfer refused |
| 17 | OS Detection | `nmap -O` | 23 open ports; no exact OS match |
| 18 | Finger Enumeration | `finger @192.168.56.105` | Connection refused |
| 19 | RPC Info | `rpcinfo -p` | portmapper, status, nfs, nlockmgr, mountd |
| 20 | DNSSEC Enumeration | `nmap --script dns-nsec-enum` | No NSEC data returned |
| 22 | Correlation Table | Merged SMB, SMTP, FTP results | Users confirmed across three sources |
| 23 | DNS Cache Snooping | `dig @192.168.56.105 +norecurse` | Not cached: root referral, no answer |
| 24 | Wireshark OS Detection | SYN/ACK filter | TTL 64, window 65535, MSS 1460 |
| 25 | IKE Scan | `nmap -sU -p500,4500`; `ike-scan` | No handshake; ports open |
| 29 | SMTP Enumeration via Nmap | `smtp-enum-users`, `smtp-open-relay` | Not an open relay; user enumeration inconclusive |

Section A: Basic enumeration
Challenge 1: NetBIOS enumeration
Command (Windows): nbtstat -a 192.168.56.105
Evidence: on the Ethernet 2 adapter (192.168.56.1) the NetBIOS name table lists METASPLOITABLE <00>, <03> and <20> as UNIQUE and WORKGROUP <00> and <1E> as GROUP, all Registered. The MAC shows as 00-00-00-00-00-00. The Wi-Fi and virtual adapters returned “Host not found”.
Interpretation: <00> is the host name, <03> the Messenger service and <20> the File Server service, so SMB is enabled. WORKGROUP <00> is the workgroup name and <1E> takes part in browser elections. The target is a standalone workgroup host, not a domain member.
Screenshot: nbtstat name table.

<img width="900" height="1067" alt="image" src="https://github.com/user-attachments/assets/35430c2d-4eca-4aee-80fd-4a92e4698c87" />

Challenge 2: Fast Nmap scan
Command (Windows, Nmap 7.992): nmap -F 192.168.56.105
Evidence: the host is up with 0.057 s latency; 82 of the 100 most common ports are closed and 18 are open, found in 1.23 s: 21 ftp, 22 ssh, 23 telnet, 25 smtp, 53 domain, 80 http, 111 rpcbind, 139 netbios-ssn, 445 microsoft-ds, 513 login, 514 shell, 2049 nfs, 2121 ccproxy-ftp, 3306 mysql, 5432 postgresql, 5900 vnc, 6000 X11 and 8009 ajp13. The MAC 08:00:27:B7:B0:DC belongs to an Oracle VirtualBox NIC.
Interpretation: the attack surface is very large. Telnet, rlogin/rsh (513, 514), NFS, X11 and VNC are all cleartext or weakly protected services.
Screenshot: nmap -F output.

<img width="900" height="673" alt="image" src="https://github.com/user-attachments/assets/621c2c7e-dac1-40c7-9c32-1e5d8bbd87ed" />

#### Challenge 3: DNS Records

**Commands:** 
- Windows: `nslookup google.com`
- Kali Linux: `dig ANY google.com`
- Kali Linux: `dig MX google.com`

All DNS queries were answered by the resolver `10.52.235.246`.

**Evidence:**

The `nslookup` command returned a non-authoritative answer containing four IPv6 addresses (`2404:6800:4001:c01::71`, `::65`, `::66`, `::8a`) and six IPv4 addresses (`173.194.41.100`, `.101`, `.102`, `.113`, `.138`, `.139`).

The `dig ANY` query returned `NOERROR` with 12 answers over TCP in 168 ms. The MX query returned one answer over UDP in 444 ms.

**DNS Records Identified:**

| Record | Value | TTL (s) |
|---|---|---:|
| A | `172.217.25.238` | 245 |
| AAAA | `2404:6800:4001:c01::66`, `::71`, `::8a`, `::8b` | 150 |
| NS | `ns1.google.com`, `ns2.google.com`, `ns3.google.com`, `ns4.google.com` | 551 |
| SOA | Primary: `ns1.google.com`; Admin: `dns-admin.google.com`; Serial: `1046140839`; Refresh: 900; Retry: 900; Expire: 1800; Minimum: 60 | 52 |
| HTTPS | `1 . alpn="h2,h3"` | 543 |
| MX | Priority 10: `smtp.google.com` (`173.194.41.26`, `173.194.41.27`, `173.194.118.26`) | 150 / 141 |

**Additional DNS Information:**

The additional section also resolved the four name servers:

| Name Server | IPv4 Address |
|---|---|
| ns1.google.com | `216.239.32.10` |
| ns2.google.com | `216.239.34.10` |
| ns3.google.com | `216.239.36.10` |
| ns4.google.com | `216.239.38.10` |

Each name server also has an IPv6 address within the `2001:4860:4802::/48` range.

**Interpretation:**

The A record provides the IPv4 address, while the AAAA record provides IPv6 addresses associated with the domain. The four NS records indicate the presence of multiple authoritative name servers, providing DNS redundancy. The MX record identifies the mail exchanger with priority 10.

The SOA record exposes administrative DNS information, including the primary name server, administrator contact, and zone timing parameters. Although these records are publicly available by design, they can provide useful infrastructure information during DNS reconnaissance.

**Screenshots:**
- `nslookup google.com`
- `dig ANY google.com`
- `dig MX google.com`

<img width="730" height="642" alt="image" src="https://github.com/user-attachments/assets/2c2148ae-75ef-4877-83ba-7635ddfb328f" />

<img width="900" height="439" alt="image" src="https://github.com/user-attachments/assets/c5cef96f-c711-41db-8e0c-102c6d38a206" />

<img width="900" height="439" alt="image" src="https://github.com/user-attachments/assets/ca9e2bab-185e-4df9-98b8-2d6d3bc2c05a" />

Challenge 4: SNMPwalk 

Command (Kali): snmpwalk -v1 -c public 192.168.56.105
Evidence: SNMP version 1 with community string public returned “Timeout: No Response from 192.168.56.105”.
Interpretation: the lab expects SNMP to leak sysName, sysDescr, the interface list, uptime and sometimes running processes. None of that came back, so the default community string public is not accepted and the SNMP agent is not reachable on UDP 161 from the attacker machine. This matches the TCP scans, which showed no SNMP-related service. A separate UDP scan was not run, so a closed port cannot be told apart from a filtered one.
Screenshot: snmpwalk -v1 timeout.

<img width="370" height="67" alt="image" src="https://github.com/user-attachments/assets/c78e5361-f008-4973-9cf5-7c1cd32a81f7" />


Challenge 5: TTL OS fingerprinting
Commands: ping -c 4 192.168.56.105 (Kali) and ping 192.168.56.105 (Windows).
Evidence: both hosts received 4 of 4 replies with TTL=64. Kali measured min/avg/max 3.257/12.130/17.971 ms; Windows measured 1/12/31 ms.
Interpretation: by the lab’s reference table, TTL 64 means Linux/Unix (128 would be Windows, 255 Cisco/BSD). The target is therefore a Linux host, which matches the Samba and Postfix banners found later.
Screenshots: Kali ping, Windows ping.

<img width="855" height="308" alt="image" src="https://github.com/user-attachments/assets/b12e9a70-3092-4cde-8753-6962ae1adadc" />

<img width="900" height="382" alt="image" src="https://github.com/user-attachments/assets/c546aa36-b73c-4461-9f7f-30eca39c72e4" />


Challenge 6: Anonymous LDAP query
Commands: ldapsearch -x -H ldap://192.168.56.105 -b "dc=example,dc=com" and sudo nmap -sV -p389,636 192.168.56.105.
Evidence: ldapsearch failed with “ldap_sasl_bind(SIMPLE): Can’t contact LDAP server (-1)”. Nmap 7.95 reported 389/tcp (ldap) and 636/tcp (ldapssl) as filtered, in 9.51 s.
Interpretation: there is no reachable LDAP service, so anonymous bind could not be tested. The earlier port scans list neither port as open.
Screenshots: ldapsearch error, nmap LDAP port scan.

<img width="863" height="102" alt="image" src="https://github.com/user-attachments/assets/88901660-a03b-41ee-9b2d-801ab30de450" />

<img width="900" height="269" alt="image" src="https://github.com/user-attachments/assets/5cfde334-32bf-4073-a9ce-f7e446a414e0" />

Challenge 7: SMTP VRFY and EXPN
Command: nc 192.168.56.105 25, then VRFY and EXPN by hand.
Evidence: the banner is “220 metasploitable.localdomain ESMTP Postfix (Ubuntu)”.

**SMTP VRFY / EXPN Enumeration Results**

| Input | Response |
|---|---|
| `VRFY root` | `252 2.0.0 root` |
| `VRFY msfadmin` | `252 2.0.0 msfadmin` |
| `VRFY user` | `252 2.0.0 user` |
| `VRFY fakeuser123` | `550 5.1.1 Recipient address rejected: User unknown in local recipient table` |
| `EXPN root` | `502 5.5.2 Error: command not recognized` |

**Interpretation:**

The SMTP VRFY command successfully identified three existing usernames: `root`, `msfadmin`, and `user`. The response `550 5.1.1` confirmed that `fakeuser123` does not exist in the local recipient table.
The EXPN command was not supported by the SMTP server, as indicated by the `502 5.5.2` response.
This indicates that SMTP user enumeration is possible through the VRFY command, potentially exposing valid usernames to attackers and increasing the risk of targeted password attacks.

<img width="900" height="260" alt="image" src="https://github.com/user-attachments/assets/c0a10756-648f-48b6-8ed2-f484f74147dd" />

Challenge 8: NTP enumeration
Command: ntpq -p 192.168.56.105
Evidence: the output was “***Request timed out”.
Interpretation: the target does not answer NTP queries on UDP 123, so no peer list or stratum could be read. NTP is not exposed on this host.
Screenshot: ntpq timeout.

<img width="394" height="148" alt="image" src="https://github.com/user-attachments/assets/436be5e5-42cb-4979-a059-3ab10aec658a" />

Challenge 9: FTP banner
Command: nc 192.168.56.105 21
Evidence: the banner is “220 (vsFTPd 2.3.4)”.
Interpretation: the version is vsFTPd 2.3.4, a release that was distributed with a backdoor (CVE-2011-2523). Recording the exact version is enough to flag it for patching; no exploit was attempted.
Screenshot: FTP banner grab.

<img width="363" height="152" alt="image" src="https://github.com/user-attachments/assets/ad18e32d-bff4-4dc2-982b-e7c9bac7a358" />

Challenge 10: Anonymous FTP login
Command: ftp 192.168.56.105, user anonymous, empty password.
Evidence: the server replied “331 Please specify the password” and then “230 Login successful”. The system type is UNIX and binary mode was selected. No directory listing was captured in the screenshot.
Interpretation: anonymous FTP is enabled, so anyone on the network can read whatever the FTP root exposes.
Screenshot: anonymous FTP login.

<img width="550" height="320" alt="image" src="https://github.com/user-attachments/assets/7cf141fc-d9e2-4216-9f2a-7a143792e6b1" />


Section B: Intermediate enumeration
Challenge 11: SMB NSE enumeration
Commands: nmap --script smb-os-discovery -p445 192.168.56.105 and nmap --script smb-enum-users -p445 192.168.56.105.
Evidence: smb-os-discovery reported OS Unix (Samba 3.0.20-Debian), computer name metasploitable, domain name localdomain and FQDN metasploitable.localdomain, with system time 2026-12-17T09:45:01-05:00 (7.43 s). smb-enum-users listed accounts with their RIDs, each flagged “Normal user account, Account disabled”: backup 1068, bin 1004, bind 1210, daemon 1002, dhcp 1202, distccd 1222, ftp 1214, games 1010 and gnats 1082. The screenshot cuts off after gnats.
Interpretation: the Samba version is old and exact. The user list comes without credentials, and the RIDs match those enum4linux found in challenge 12.
Screenshot: both NSE scripts.

<img width="900" height="439" alt="image" src="https://github.com/user-attachments/assets/22412a0f-2848-4806-bc55-f7586299d087" />


Challenge 12: enum4linux
Command: enum4linux -a 192.168.56.105, run on 17 December 2026 at 09:04:47.
Evidence:
•	Workgroup is WORKGROUP; the NetBIOS table matches challenge 1.
•	“Server 192.168.56.105 allows sessions using username ‘’, password ‘’”: a null session works. The domain SID is NULL.
•	OS information came from srvinfo: Samba 3.0.20-Debian, platform_id 500, OS version 4.9, server type 0x9a03. The smbclient method failed.
•	35 local accounts were listed (index 0x1 to 0x23), among them root, msfadmin, user, postgres, mysql, ftp, sshd, tomcat55 and www-data. Only msfadmin and user have acb 0x10 (enabled); the others show 0x11 (disabled).
•	Share mapping: IPC$ returned N/A and ADMIN$ was DENIED; listing returned NT_STATUS_NETWORK_ACCESS_DENIED.
•	Password policy: minimum length 5, no history, no maximum age, complexity flags 000000, account lockout threshold None. rpcclient reported complexity disabled and minimum length 0.
Interpretation: a null session exposes the full account list and the password policy. The policy is weak, with short passwords allowed and no lockout, so password guessing against these accounts would not be stopped.
Screenshots: target and session check, user list, password policy.

<img width="900" height="439" alt="image" src="https://github.com/user-attachments/assets/c96e7ba4-ea91-4de5-a265-e3599ba6bdfd" />

<img width="900" height="439" alt="image" src="https://github.com/user-attachments/assets/a7795812-b0c8-440b-9c7c-853c1bd14251" />

<img width="900" height="439" alt="image" src="https://github.com/user-attachments/assets/cc400f1d-754f-4974-96fb-162e41595325" />

Challenge 13: NFS exports
Command: showmount -e 192.168.56.105
Evidence: “Export list for 192.168.56.105: / *”.
Interpretation: the whole root filesystem is exported to every host. This is the most serious finding in the lab, since any client can attempt to mount the server’s entire disk.
Screenshot: showmount output.

<img width="488" height="141" alt="image" src="https://github.com/user-attachments/assets/e6f21e59-fb5a-4ca6-8506-e2e0ba1cadb0" />

Challenge 15: DNS zone transfer
Commands: dig axfr metasploitable.localdomain @192.168.56.105 and dnsrecon -d metasploitable.localdomain -t axfr.
Evidence: dig printed “; Transfer failed.”. dnsrecon resolved the SOA and NS records, removed duplicate name servers and reported “axfr: No records were returned”.
Interpretation: the zone transfer is refused, which is the secure result. The zone cannot be copied wholesale.
Screenshot: dig axfr and dnsrecon.

<img width="900" height="348" alt="image" src="https://github.com/user-attachments/assets/e66e3fd5-b943-42ab-9332-adb1f340d5d3" />


Challenge 17: OS detection
Command: nmap -O 192.168.56.105 (Nmap 7.95, 09:49, 58.42 s).
Evidence: 977 ports closed and 23 open: 21, 22, 23, 25, 53, 80, 111, 139, 445, 512, 513, 514, 1099, 1524, 2049, 2121, 3306, 5432, 5900, 6000, 6667, 8009 and 8180. Nmap guessed device type VoIP adapter, bridge or general purpose; “Running (JUST GUESSING)”: AT&T embedded 93%, Oracle VirtualBox 91%, Slirp 91%, QEMU 91%. Aggressive guesses: AT&T BGW210 voice gateway 93%, Oracle VirtualBox Slirp NAT bridge 91%. Result: “No exact OS matches for host (test conditions non-ideal)”.
Interpretation: the guess describes the VirtualBox NAT layer, not the guest, so accuracy is low. TTL 64 (challenge 5) and the Samba and Postfix banners show the real OS is Linux. The extra open ports compared with challenge 2 are 512, 1099 (Java RMI), 1524 (ingreslock backdoor port), 6667 (IRC) and 8180.
Screenshot: nmap -O.

<img width="900" height="872" alt="image" src="https://github.com/user-attachments/assets/a9bab334-a0b2-47e3-9496-0c0ca1686f4f" />

Challenge 18: Finger enumeration
Command: finger @192.168.56.105
Evidence: “finger: connect: Connection refused”.
Interpretation: the finger service (TCP 79) is not running, so no logged-in users leak this way.
Screenshot: finger refused.

<img width="567" height="113" alt="image" src="https://github.com/user-attachments/assets/7fe1cea1-4f4b-428f-814b-13ccaefae103" />

Challenge 19: RPC info
Command: rpcinfo -p 192.168.56.105

**RPC Enumeration Results**

The `rpcinfo -p` command was used to identify available RPC services and their registered program numbers, versions, and ports on the target machine.

| Program | Service | Versions | Ports |
|---|---|---|---|
| `100000` | portmapper | 2 | 111 TCP/UDP |
| `100024` | status | 1 | 50984 UDP, 54217 TCP |
| `100003` | nfs | 2, 3, 4 | 2049 TCP/UDP |
| `100021` | nlockmgr | 1, 3, 4 | 35468 UDP, 52741 TCP |
| `100005` | mountd | 1, 2, 3 | 36679 UDP, 56997 TCP |

**Interpretation:**

The RPC enumeration identified five registered RPC services on the target machine. The portmapper service operates on port 111, while NFS operates on port 2049.

The presence of NFS, mountd, and nlockmgr indicates that the target provides network file-sharing services. These services may expose shared resources if improperly configured.

The discovered RPC services and ports provide useful information for further network enumeration and security assessment.

<img width="669" height="792" alt="image" src="https://github.com/user-attachments/assets/2b0f7478-cb71-4d88-ad4c-7a2adcb97d3b" />

Challenge 20: DNSSEC enumeration
Command: nmap --script dns-nsec-enum google.com (Nmap 7.95, 09:55).
Evidence: Nmap scanned 173.194.41.113 (rDNS lhr08s02-in-f17.1e100.net), host up at 0.011 s latency, in 12.29 s. 998 ports were filtered; only 80/tcp http and 443/tcp https were open. The script printed no NSEC records.
Interpretation: the script only works against a DNS server, and this address exposes no DNS port, so there was nothing to walk. No NSEC chain was disclosed.
Screenshot: dns-nsec-enum (below the rpcinfo output).
 
<img width="900" height="439" alt="image" src="https://github.com/user-attachments/assets/f9177e5b-bd73-46cf-878c-6a8b6844ea8e" />

Section C: Advanced enumeration
Challenge 22: Correlation table
Method: results from SMB (enum4linux and the smb-enum-users script), SMTP (VRFY) and FTP were merged by username. LDAP and SNMP produced no data, so they are not in the table.

#### User Account Correlation Results

The following table consolidates user account information collected from SMB enumeration using enum4linux and Nmap NSE scripts, SMTP VRFY, and FTP enumeration.

| Username | SMB enum4linux | SMB NSE | SMTP VRFY | FTP | Notes |
|---|---|---|---|---|---|
| root | RID 0x3e8, disabled | Not in captured part | 252 valid | None | Valid mail account despite SMB flag |
| msfadmin | RID 0xbb8, enabled | Not in captured part | 252 valid | None | Likely the main login account |
| user | RID 0xbba, enabled | Not in captured part | 252 valid | None | Full name: "just a user,111,," |
| ftp | RID 0x4be, disabled | RID 1214 | Not tested | Anonymous login accepted | Anonymous FTP confirmed |
| backup | RID 0x42c, disabled | RID 1068 | Not tested | None | RID agrees across tools |
| bin | RID 0x3ec, disabled | RID 1004 | Not tested | None | RID agrees across tools |
| games | RID 0x3f2, disabled | RID 1010 | Not tested | None | RID agrees across tools |
| gnats | RID 0x43a, disabled | RID 1082 | Not tested | None | RID agrees across tools |

**Interpretation:**

The correlation results demonstrate that multiple enumeration techniques can identify user accounts and their associated information.

The SMB enumeration identified eight accounts, including enabled and disabled accounts. The SMTP VRFY results independently confirmed three valid usernames: `root`, `msfadmin`, and `user`.

The FTP enumeration confirmed that anonymous login was accepted. Additionally, the matching RID values for `backup`, `bin`, `games`, and `gnats` across enum4linux and SMB NSE results provide consistency between the enumeration tools.

These findings demonstrate the importance of combining multiple enumeration techniques to build a more complete picture of the target system's user accounts and exposed services.

Interpretation: three sources agree on the same accounts. msfadmin and user are the only enabled SMB accounts and both are valid mail recipients. Hex RIDs from enum4linux convert to the decimal RIDs from Nmap, for example 0x4be = 1214.
Challenge 23: DNS cache snooping
Command: dig example.com @192.168.56.105 +norecurse (17 December 2026, 10:01:14).
Evidence: status NOERROR, flags qr ra, ANSWER 0, AUTHORITY 13. The authority section lists the 13 root servers A to M.ROOT-SERVERS.NET with TTL 3600000. Query time 72 ms over UDP.
Interpretation: the +norecurse option asks the server to answer only from its own cache. A cached name would return its A record; an uncached one returns a referral to the root servers. No address came back, so example.com is not cached and no user of this resolver has asked for it recently. The ra flag shows recursion is available, so the server can be probed this way for any other domain name to learn which sites its users visit.
Screenshot: dig +norecurse.

<img width="900" height="813" alt="image" src="https://github.com/user-attachments/assets/6b76b1e7-dc97-45c7-8963-a1f45aaf3b6b" />

Challenge 24: Wireshark OS detection
Capture: Wireshark on eth0 while scanning, with the display filter ip.src == 192.168.56.105 && tcp.flags.syn == 1 && tcp.flags.ack == 1.
Evidence: 3 of 13 packets matched: SYN/ACK replies from ports 25, 22 and 80 (frames 8, 9 and 12) to 10.0.2.15 port 36728, all with Seq=0, Ack=1, Win=65535, Len=0 and MSS=1460. Frame 8 in detail: flags 0x012 (SYN, ACK), window 65535, header length 24 bytes, options of 4 bytes (maximum segment size), ACK to frame 5 after 0.0069 s. The IP header bytes “40 06” give TTL 0x40 = 64 and protocol TCP.
Interpretation: TTL 64 points to Linux, agreeing with challenge 5. The window of 65535 is larger than the 5840 the lab gives for a Linux 2.6 kernel; it is probably the VirtualBox NAT path rewriting the handshake, the same effect that confused nmap -O in challenge 17. The TTL is the reliable signal.
Screenshots: filtered SYN/ACK list, frame 8 detail.

<img width="900" height="439" alt="image" src="https://github.com/user-attachments/assets/7ba8bb3f-e4a3-48ac-8d33-5a907ba69531" />

<img width="900" height="808" alt="image" src="https://github.com/user-attachments/assets/87bc4e23-079d-4b64-aee8-b01bdb97d564" />

Challenge 25: IKE scan VPN fingerprinting
Commands: sudo nmap -sU -sV -p500,4500 192.168.56.105 and sudo ike-scan -v 192.168.56.105.
Evidence: Nmap reported 500/udp isakmp and 4500/udp nat-t-ike as open|filtered after 127.29 s. ike-scan 1.9.6 completed three passes in 2.513 s with “0 returned handshake; 0 returned notify”.
Interpretation: no IKE responder answered, so there is no VPN service to fingerprint and no authentication, hash or encryption details to record. UDP scans cannot tell open from filtered without a reply, which explains the open|filtered label.
Screenshot: nmap UDP scan and ike-scan.

<img width="900" height="385" alt="image" src="https://github.com/user-attachments/assets/e75aabf3-1f0b-48ef-b184-b7ce67f2bcc7" />

Challenge 29: SMTP enumeration via Nmap
Commands: nmap -p25 --script=smtp-enum-users 192.168.56.105 and nmap -p25 --script=smtp-open-relay 192.168.56.105.
Evidence: smtp-enum-users stopped with “Method RCPT returned a unhandled status code” (7.54 s). smtp-open-relay ended with “Server doesn’t seem to be an open relay, all tests failed” (82.68 s).
Interpretation: the server is not an open relay, which is good. The script could not enumerate users because of the status code the server returns, but the manual VRFY test in challenge 7 already found three valid accounts, so the exposure is real.
Screenshots: smtp-enum-users, smtp-open-relay.

<img width="888" height="328" alt="image" src="https://github.com/user-attachments/assets/3d51033a-4bad-447e-af12-b858408f2297" />

<img width="900" height="295" alt="image" src="https://github.com/user-attachments/assets/7e7f47c5-6dd9-441e-b4a2-10c60b2e2ec7" />

Challenge 30: Final CTF enumeration

Method: the findings the lab sheet expects from a typical vulnerable VM were checked against the evidence from the earlier challenges. No new commands were run.


| Expected Finding | Result on 192.168.56.105 | Evidence |
|---|---|---|
| OS: Linux (Ubuntu/Debian) | Found: Linux, with Samba 3.0.20-Debian and Postfix (Ubuntu) | Challenges 5, 11, 7 |
| Dozens of open ports | Found: 23 open TCP ports in the full scan | Challenges 2, 17 |
| SMB: Guest login allowed | Found: Null session (empty username and password); guest login itself was not tested | Challenge 12 |
| SNMP public string works | Not found: `snmpwalk` timed out | Challenge 4 |
| DNS zone transfer enabled | Not found: Zone transfer refused | Challenge 15 |
| LDAP anonymous bind allowed | Not found: LDAP ports filtered; server unreachable | Challenge 6 |
| NFS export `/home` | Found, and worse: `/` is exported to everyone | Challenge 13 |
| SMTP VRFY shows valid users | Found: `root`, `msfadmin`, and `user` confirmed | Challenge 7 |
| IKE scan shows PSK support | Not found: No handshake returned | Challenge 25 |
| IPv6 address responding | Not tested | None |
| NTP pointing to upstream servers | Not found: No response to `ntpq` | Challenge 8 |

Result: 5 of the 11 expected findings are present, 5 were enumerated and found absent, and IPv6 was not tested. That is 10 of 11 categories enumerated. The lab sheet asks for 10 of 13 categories, but it lists only 11, so the sheet’s own count does not match its list.
Extra findings beyond the sheet: anonymous FTP login on vsFTPd 2.3.4 (challenges 9 and 10), a weak SMB password policy with no lockout (12), DNS recursion open to cache snooping (23), and RPC services exposed through the portmapper (19).
Interpretation: the target is a Linux host whose main weaknesses are in file sharing and account disclosure (NFS, SMB, SMTP, FTP). Its network infrastructure services (SNMP, LDAP, NTP, IKE, zone transfers) are not exposed. The one gap is IPv6, which would need nmap -6 against the host’s IPv6 address.


## 5.Consolidated Findings and Risk Assessment

The most serious exposures identified on `192.168.56.105` are the NFS export of `/` to all hosts, a null-session SMB service with a weak password policy, anonymous FTP access through vsFTPd 2.3.4, and SMTP VRFY account disclosure.

The following table presents the consolidated enumeration profile based on the completed challenges.

| Area | Finding | Challenges | Risk |
|---|---|---|---|
| Open Ports | 23 TCP ports open, including Telnet, rlogin/rsh, NFS, X11, VNC, MySQL, PostgreSQL, ingreslock (1524) and IRC | 2, 17 | High |
| OS Fingerprint | Linux: TTL 64, Samba 3.0.20-Debian, Postfix (Ubuntu). Nmap `-O` only guessed the VirtualBox NAT layer | 5, 17, 24 | Info |
| Service Versions | vsFTPd 2.3.4 (backdoored release), Samba 3.0.20-Debian, Postfix ESMTP | 7, 9, 11 | High |
| NFS | `/` exported to `*` (everyone); NFS v2, 3 and 4, mountd and nlockmgr registered | 13, 19 | High |
| SMB Users and Shares | Null session allowed; 35 accounts listed; minimum password length 5 (0 via rpcclient), no lockout; ADMIN$ denied | 11, 12 | High |
| FTP | Anonymous login accepted | 10 | High |
| SMTP | VRFY confirms root, msfadmin, user; EXPN disabled; not an open relay | 7, 29 | Medium |
| DNS | Zone transfer refused; recursion available and cache snooping possible | 15, 23 | Medium |
| RPC | Portmapper on 111 lists NFS-related programs | 19 | Medium |
| NetBIOS | Names METASPLOITABLE and WORKGROUP; SMB file server active | 1 | Low |
| LDAP | Ports 389 and 636 filtered; no anonymous bind possible | 6 | None |
| NTP | No response to ntpq | 8 | None |
| Finger | Connection refused | 18 | None |
| IKE / VPN | No handshake returned | 25 | None |
| SNMP | Not tested (command typo, no UDP 161 scan) | 4 | Unknown |

The same accounts appear in SMB, SMTP and FTP results (Challenge 22), indicating overlapping account exposure across multiple services. For example, a weak account such as `msfadmin` could increase the risk of unauthorized access if the same credentials are reused across services.

## 6. Recommendations

For a production environment, the high-risk findings should be addressed first. In this laboratory environment, these vulnerabilities demonstrate how misconfigured services can expose a system to potential attacks.

### 1. NFS Security

- Restrict `/etc/exports` to specific trusted hosts or subnets instead of allowing access to `*`.
- Export only the required directories rather than the root directory `/`.
- Enable root squashing to prevent remote root users from having unrestricted root privileges.
- Disable NFS versions 2 and 3 if they are no longer required.

### 2. SMB Security

- Disable null sessions and restrict anonymous access.
- Configure `map to guest = never` where appropriate.
- Upgrade Samba 3.0.20 to a currently supported version.
- Enforce a minimum password length of at least 12 characters.
- Enable password complexity requirements and account lockout policies.

### 3. FTP Security

- Replace vsFTPd 2.3.4 with a current supported release.
- Disable anonymous access by setting `anonymous_enable=NO`.
- Consider replacing FTP with SFTP for secure file transfers.

### 4. SMTP Security

- Disable the VRFY command using the Postfix configuration option `disable_vrfy_command = yes`.
- Ensure that valid and invalid usernames receive consistent responses.
- Maintain appropriate restrictions against unauthorized email relaying.

### 5. DNS Security

- Restrict DNS zone transfers to authorized secondary DNS servers.
- Configure `allow-recursion` to permit queries only from trusted clients.
- Review DNS cache settings to reduce information disclosure through cache snooping.

### 6. Remove Cleartext and Legacy Services

- Disable unnecessary Telnet, rlogin/rsh (ports 512–514), X11, VNC, ingreslock (1524) and IRC services.
- Replace insecure remote-access protocols with SSH.
- Apply host-based firewall rules to block unnecessary services and ports.

### 7. Restrict RPC Services

- Restrict access to portmapper on port 111.
- Firewall RPC high ports to prevent access from untrusted networks.
- Disable unnecessary RPC services and NFS-related components.
- Allow RPC communication only from authorized hosts.

## 7. Limitations and conclusion

•	Challenge 4 (SNMPwalk) timed out with no response, so no SNMP data was obtained and UDP 161 was not scanned separately. Challenge 14 (SNMP NSE) was not run.

•	VirtualBox NAT distorted the OS fingerprint (challenges 17 and 24), so the TTL is a better guide than the Nmap guess.

•	The Kali and Windows hosts used different Nmap versions (7.95 and 7.992); results were compared only at the level of open ports.


### Overall Assessment

The enumeration identified several security weaknesses involving network services, user account exposure, file-sharing permissions and service configurations. The findings demonstrate how multiple individually exposed services can increase the overall attack surface of a system.

Applying the recommended security controls would help reduce unauthorized access, limit information disclosure and improve the overall security posture of the target environment.















