# Active-Directory-Compromise-Defense-Lab-Red-Team-Excercise-
End to End Domain Takeover via Identity &amp; Misconfiguration Abuse
Overview

This repository documents a full Active Directory attack chain performed in a controlled lab environment, demonstrating how misconfigured identities and delegated privileges can lead to complete domain compromise without exploiting software vulnerabilities or deploying malware.

The engagement simulates a realistic enterprise failure mode:
trusted accounts + legacy permissions + poor credential hygiene = domain dominance.

This project focuses on identity abuse, credential pivoting, and protocol-level attacks, mirroring real-world intrusion techniques observed in enterprise breaches.

Environment

-Windows Active Directory Domain Controller

-Kerberos, SMB, NTLM authentication

-Multiple domain user and service accounts

-Attacker system (Linux-based tooling)



Attack Chain Summary (High-Level):

-Kerberos user enumeration and AS-REP Roasting

-Offline password cracking to recover service account credentials

-SMB share enumeration using valid domain credentials

-Discovery of exposed backup materials and credentials

-Privilege escalation via Active Directory replication abuse

-NTDS credential extraction

-Pass-the-Hash authentication

-Interactive access as multiple users including Domain Administrator

-Each step relied on legitimate Windows protocols used as designed, highlighting how attackers often succeed without “hacking” in the traditional sense.


Technical Walkthrough
1. Kerberos AS-REP Roasting

Identified domain accounts without Kerberos pre-authentication enabled and extracted AS-REP hashes for offline cracking.

Key takeaway:
Misconfigured Kerberos settings allow credential compromise without account lockouts.


2. Credential Recovery

Successfully cracked a service account password offline, providing initial authenticated domain access.



3. SMB Enumeration & Share Abuse

Enumerated domain SMB shares using valid credentials and identified a readable backup share containing sensitive material.

Skills demonstrated:

Authenticated SMB enumeration

Share permission analysis

Data discovery via lateral access


4. Credential Pivoting

Recovered additional credentials from backup artifacts and pivoted to a more privileged account.

Real-world parallel:
Backup systems are frequently overlooked yet often contain high-impact credentials.


5. Active Directory Replication Abuse

Abused directory replication permissions to extract NTDS credential data.

Techniques explored:

Directory replication concepts

NTDS.DIT exposure paths

Understanding why “backup” and “replication” permissions are dangerous


6. NTLM Hash Extraction

Obtained NTLM hashes for high-privilege accounts, including Domain Administrator.

Critical insight:
Hashes are credentials. Cracking is optional.


7. Pass-the-Hash Authentication

Authenticated as privileged users using NTLM hashes without ever knowing plaintext passwords.

Demonstrated impact:

Authentication bypass without password recovery

Immediate privilege escalation


8. Interactive Domain Access

Established remote administrative sessions and validated access by retrieving user-level artifacts.


Skills Demonstrated 
-Identity & Active Directory

-Active Directory security fundamentals

-Kerberos authentication weaknesses

-NTLM authentication mechanics

-Delegated privilege risk analysis


Offensive Security:

-Credential harvesting and pivoting

-Protocol abuse over exploit-based attacks

-Pass-the-Hash techniques

-Domain privilege escalation


Blue / Purple Team Value:

-Identifying high-risk account configurations

-Understanding how attackers chain low-severity issues

-Mapping attack paths to enterprise misconfigurations

-Translating offensive actions into defensive controls


Tools & Technologies:

-Kerberos tooling

-SMB enumeration

-Offline password cracking

-NTDS credential extraction

-Remote Windows management

Defensive Lessons Learned:

Service and backup accounts require strict privilege minimization

Kerberos pre-authentication should never be disabled without justification

Backup materials must be treated as high-sensitivity assets

NTLM should be restricted and monitored aggressively

Identity misuse is often more dangerous than software vulnerabilities

<img width="1783" height="748" alt="Screenshot 2026-01-11 210228" src="https://github.com/user-attachments/assets/e2140adb-72d5-4425-aeb8-5b6de1760e88" />

<img width="1914" height="864" alt="Screenshot 2026-01-11 193256" src="https://github.com/user-attachments/assets/bc5872c5-d86a-4add-b745-3bcb2beef39a" />
