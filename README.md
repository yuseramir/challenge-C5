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

Challenge 4: SNMPwalk (attempted, not completed)
Command typed (Kali): snmpwalk -vl -c public 192.168.56.105
Evidence: Net-SNMP 5.9.4.pre2 answered “Invalid version specified after -v flag: l” and printed its usage text. The version was typed with a lowercase L instead of the digit 1, so no request was sent.
Correct command: snmpwalk -v1 -c public 192.168.56.105. SNMP uses UDP 161 and no UDP scan of it was run, so nothing can be concluded about the target.
Screenshot: snmpwalk usage error (bottom of the same capture as the dig MX query).

<img width="900" height="439" alt="image" src="https://github.com/user-attachments/assets/649ca5a9-4ad8-4afe-95ba-3134c80fc270" />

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








































