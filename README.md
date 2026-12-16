# Red Teaming Writeups  ![Pathway Status](https://img.shields.io/badge/pathway-in_progress-yellow?style=for-the-badge)
![Banner](./IMAGES/redteaming_img.png?raw=true)
![License](https://img.shields.io/badge/License-CC_BY_4.0-green) ![Writeups](https://img.shields.io/badge/Published_Writeups-0/13-blue) [![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/v4l1k4hn) ![GitHub User's stars](https://img.shields.io/github/stars/valikahn?style=flat&logo=github) ![Discord](https://img.shields.io/discord/521382216299839518?style=flat&logo=discord&color=purple) [![TryHackMe Profile](https://img.shields.io/badge/TryHackMe-Certificates-black)](https://tryhackme.com/p/V4L1K4HN?tab=certificates)

### **As of 22 July 2026, the official [TryHackMe Red Teaming](https://tryhackme.com/path/outline/redteaming) learning path does not contain any dedicated challenge rooms. This repository therefore includes a separate selection of suggested TryHackMe challenges that align with Sections 2-6 of the pathway; these are personal recommendations and are not official components of the learning path. The pathway will continue to be monitored, and this repository will be updated if TryHackMe adds official challenges, an examination or any other relevant content.**
---
This repository contains my personal [TryHackMe](https://tryhackme.com/) writeups, study notes and walkthroughs from the [TryHackMe Red Teaming](https://tryhackme.com/path/outline/redteaming) learning path.

The purpose of this repository is to document my methodology, commands, observations, mistakes, troubleshooting steps and lessons learned while developing the skills required to conduct authorised adversary emulation exercises. These notes are intended for revision, portfolio development, technical reference and continuous improvement.

## About This Repository

Each writeup is based on work completed within an authorised TryHackMe training environment. The rooms, networks and systems covered are intentionally designed for cyber security education, practical exploitation and controlled experimentation.

Where relevant, the writeups may include IP addresses assigned during an individual lab session. Testing is performed using either the TryHackMe AttackBox or my own Kali Linux virtual machine connected to the TryHackMe network through OpenVPN.

**PLEASE NOTE:** This repository focuses on the complete Red Teaming learning path. The material progresses beyond traditional vulnerability assessment and penetration testing by examining how an operator may emulate realistic adversary activity across multiple stages of an engagement.

The format of each entry will vary according to the room, objective and level of complexity. Some rooms may focus on a single technique, while others may require several weaknesses to be chained together into a full exploitation path.

> [!IMPORTANT]
> This repository will **never** contain material taken from TryHackMe professional certification examinations or other restricted assessments.
>
> Flags, passwords, cracked credentials, private keys, tokens and other sensitive values will not be published. Where such a value is required to explain the methodology, it will be replaced with a clearly marked placeholder.
>
> These notes are not intended to replace independent learning. Try the room first, make mistakes, investigate the evidence and only then compare approaches. That is where the useful learning happens.
>  
> If you are looking for any assistance, answers, guides, specific walkthroughs you will **NOT** find any of those here, help/assistance is limited, but available via the [TryHackMe Discord](https://discord.com/invite/tryhackme).

## What a Writeup May Include

Depending on the room, module and learning objective, a writeup may contain:

- Room and module overview;
- Learning objectives;
- Red team engagement planning and operational security;
- Scope and authorised target information;
- Attacker and target IP address details;
- Lab preparation and connectivity checks;
- Threat intelligence and operational planning;
- Passive and active reconnaissance;
- Host, service and Active Directory enumeration;
- Active Directory compromise and persistence;
- Initial access methodology;
- Password attack methodology;
- Weaponisation and phishing;
- Phishing infrastructure and delivery concepts;
- Command and control configuration;
- Payload generation and execution;
- Shell stabilisation and session management;
- Windows privilege escalation;
- Local and domain persistence;
- Credential harvesting;
- Lateral movement and network pivoting;
- Data staging and exfiltration;
- Windows internals and API analysis;
- Antivirus and endpoint security evasion;
- Obfuscation and signature evasion;
- User Account Control bypass methodology;
- Runtime detection evasion;
- Logging and monitoring evasion;
- Living-off-the-land techniques;
- Firewall and sandbox evasion;
- Commands and selected sanitised output;
- Mistakes, troubleshooting and alternative approaches;
- Key findings and lessons learned;
- Detection opportunities and defensive recommendations; and
- References and supporting documentation.

Writeups are intended to explain the methodology and decision-making process rather than provide a simple list of answers.

## Learning Path

**Learning Path:** [Red Teaming](https://tryhackme.com/path/outline/redteaming)

The TryHackMe Red Teaming path is designed to develop the skills required to execute adversary attack emulations as a Red Team Operator. It focuses on conducting realistic engagements in complex environments and challenging an organisation's defensive capability.

At the time this README was created, the path contained six sections, 36 hands-on labs and an estimated completion time of approximately 51 hours.

| Section | Focus Area |
| --- | --- |
| Red Team Fundamentals | Engagement concepts, threat intelligence, operational security and command and control. |
| Initial Access | Reconnaissance, weaponisation, password attacks and phishing. |
| Post Compromise | Host discovery, enumeration, privilege escalation, persistence, lateral movement, pivoting and data exfiltration. |
| Host Evasions | Windows internals, antivirus evasion, obfuscation, UAC bypass, runtime evasion and logging evasion. |
| Network Security Evasion | Network security controls, firewall evasion and sandbox evasion. |
| Compromising Active Directory | Breaching, enumerating, exploiting and persisting within Active Directory environments. |

## Published Writeups

### Suggested Red Teaming Challenges

The official Red Teaming learning path does not currently contain dedicated challenge rooms. The following TryHackMe challenges have therefore been selected as suitable opportunities to apply the knowledge developed throughout Sections 2-6 of the pathway.

These rooms are not official components of the Red Teaming pathway. They have been grouped according to their strongest practical alignment, although several challenges cover techniques from more than one section.

## Practical Training Roadmap

The following challenges complement the theoretical learning material through 
practical, hands-on penetration testing exercises within controlled TryHackMe 
lab environments.

### Training Progress

| Total Challenges | Completed | Remaining | Progress |
| :---: | :---: | :---: | :---: |
| 13 | 3 | 10 | 23% |

> [!NOTE]
> Completed challenge badges link directly to their corresponding published 
> technical writeups, where available.

### Initial Access

Develop reconnaissance, credential discovery and initial exploitation skills 
to establish an initial foothold within a target environment.

| No. | Challenge | Difficulty | Status | Learning Objectives |
| :---: | --- | :---: | :---: | --- |
| 01 | [Capture!][room-capture] | ![Easy][badge-easy] | ![Planned][badge-planned] | Login-form analysis, password attacks and application-level rate limiting. |
| 02 | [Anthem][room-anthem] | ![Easy][badge-easy] | ![Planned][badge-planned] | Reconnaissance, open-source intelligence gathering, credential discovery and initial access. |

### Post Compromise

Build upon an established foothold through continued enumeration, credential 
discovery, privilege escalation and validation of compromise.

| No. | Challenge | Difficulty | Status | Learning Objectives |
| :---: | --- | :---: | :---: | --- |
| 03 | [GoldenEye][room-goldeneye] | ![Medium][badge-medium] | ![Planned][badge-planned] | Service enumeration, credential reuse and multi-stage attack progression. |
| 04 | [Relevant][room-relevant] | ![Medium][badge-medium] | ![Planned][badge-planned] | Windows host enumeration, exploitation, privilege escalation and impact validation. |
| 05 | [Retro][room-retro] | ![Hard][badge-hard] | ![Planned][badge-planned] | Windows enumeration, local privilege escalation and alternative escalation paths. |

### Host Evasions

Develop an understanding of host-based defensive controls, offensive tooling 
and execution methods within Windows environments.

| No. | Challenge | Difficulty | Status | Learning Objectives |
| :---: | --- | :---: | :---: | --- |
| 06 | [Blueprint][room-blueprint] | ![Easy][badge-easy] | ![Planned][badge-planned] | Payload selection, execution techniques, host protection awareness and credential recovery. |
| 07 | [Enterprise][room-enterprise] | ![Hard][badge-hard] | ![Planned][badge-planned] | Windows tradecraft, controlled tool execution and host-based defensive controls. |

### Network Security Evasion

Explore network-based defensive controls and develop an understanding of 
how offensive activity may be identified, restricted or detected.

| No. | Challenge | Difficulty | Status | Learning Objectives |
| :---: | --- | :---: | :---: | --- |
| 08 | [Hack Back][room-hackback] | ![Hard][badge-hard] | ![Planned][badge-planned] | Controlled network traffic, selective service interaction and detection awareness. |
| 09 | [RazorBlack][room-razorblack] | ![Medium][badge-medium] | ![Planned][badge-planned] | Controlled enumeration, authentication abuse, lateral movement and network security controls. |
| 10 | [Fusion Corp][room-fusioncorp] | ![Hard][badge-hard] | ![Planned][badge-planned] | Alternative attack paths, adaptive network activity and defensive control awareness. |

### Compromising Active Directory

Develop practical skills in Active Directory security assessment, credential 
access, lateral movement and domain compromise.

| No. | Challenge | Difficulty | Status | Learning Objectives |
| :---: | --- | :---: | :---: | --- |
| 11 | [Reset][room-reset] | ![Hard][badge-hard] | [![Complete][badge-complete]][writeup-reset] | Active Directory enumeration, credential access, lateral movement and domain compromise. |
| 12 | [Operation Endgame][room-operation-endgame] | ![Hard][badge-hard] | [![Complete][badge-complete]][writeup-operation-endgame] | Advanced Active Directory assessment, domain-level weaknesses and compromise. |
| 13 | [Attacktive Directory][room-attacktive-directory] | ![Medium][badge-medium] | [![Complete][badge-complete]][writeup-attacktive-directory] | Active Directory enumeration, Kerberos-based credential attacks and domain compromise. |

> [!NOTE]
> TryHackMe may update room names, URLs, ordering or path content. Direct room links will be added or corrected as each module is completed and documented.

### Status Key

| Status | Meaning |
| --- | --- |
| ![Planned](https://img.shields.io/badge/Planned-lightgrey) | The room has been selected but documentation has not started. |
| ![In Progress](https://img.shields.io/badge/In%20Progress-yellow) | The room is currently being completed and documented. |
| ![Complete](https://img.shields.io/badge/Complete-brightgreen) | The writeup has been published. |
| ![Archived](https://img.shields.io/badge/Archived-red) | The room or writeup is no longer actively maintained. |
| ![Issue Reported](https://img.shields.io/badge/Issue-Reported-orange) | A lab or room issue has been encountered and reported. |

## Tools Commonly Used

The tools used will vary according to the room, engagement stage and target behaviour. The following list is representative rather than exhaustive.

### Reconnaissance, Initial Access and Credentials

| Reconnaissance and Enumeration | Initial Access and Credentials |
| --- | --- |
| [Nmap](https://nmap.org/) | [Burp Suite](https://portswigger.net/burp) |
| [RustScan](https://github.com/RustScan/RustScan) | [Hydra](https://github.com/vanhauser-thc/thc-hydra) |
| [Gobuster](https://github.com/OJ/gobuster) | [John the Ripper](https://www.openwall.com/john/) |
| [ffuf](https://github.com/ffuf/ffuf) | [Hashcat](https://hashcat.net/hashcat/) |
| [Feroxbuster](https://github.com/epi052/feroxbuster) | [Responder](https://github.com/lgandx/Responder) |
| [Amass](https://github.com/owasp-amass/amass) | [Evilginx2](https://github.com/kgretzky/evilginx2) |
| [theHarvester](https://github.com/laramies/theHarvester) | [GoPhish](https://getgophish.com/) |
| [Dig](https://www.isc.org/bind/) | [Social-Engineer Toolkit](https://github.com/trustedsec/social-engineer-toolkit) |
| [Wireshark](https://www.wireshark.org/) | [msfvenom](https://docs.metasploit.com/docs/using-metasploit/basics/how-to-use-msfvenom.html) |
| [Scapy](https://scapy.net/) | [Netcat](https://nmap.org/ncat/) |

### Post Compromise, Active Directory, Evasion and Command and Control

| Post Compromise and Active Directory | Evasion and Command and Control |
| --- | --- |
| [NetExec](https://github.com/Pennyw0rth/NetExec) | [PowerShell](https://learn.microsoft.com/en-us/powershell/) |
| [Impacket](https://github.com/fortra/impacket) | [Windows API](https://learn.microsoft.com/en-us/windows/win32/api/) |
| [BloodHound](https://github.com/SpecterOps/BloodHound) | [Metasploit Framework](https://www.metasploit.com/) |
| [Evil-WinRM](https://github.com/Hackplayers/evil-winrm) | [Sliver](https://github.com/BishopFox/sliver) |
| [Mimikatz](https://github.com/gentilkiwi/mimikatz) | [Covenant](https://github.com/cobbr/Covenant) |
| [Rubeus](https://github.com/GhostPack/Rubeus) | [Cobalt Strike](https://www.cobaltstrike.com/) |
| [PowerView](https://github.com/PowerShellMafia/PowerSploit/tree/master/Recon) | [Veil](https://github.com/Veil-Framework/Veil) |
| [SharpHound](https://github.com/SpecterOps/SharpHound) | [Sysinternals](https://learn.microsoft.com/en-us/sysinternals/) |
| [Chisel](https://github.com/jpillora/chisel) | [LOLBAS](https://lolbas-project.github.io/) |
| [Sshuttle](https://github.com/sshuttle/sshuttle) | [Donut](https://github.com/TheWover/donut) |

### Additional References

| Reference | Primary Use |
| --- | --- |
| [MITRE ATT&CK](https://attack.mitre.org/) | Adversary tactics, techniques and procedure mapping. |
| [LOLBAS](https://lolbas-project.github.io/) | Windows living-off-the-land binaries, scripts and libraries. |
| [GTFOBins](https://gtfobins.github.io/) | Unix binary abuse and privilege escalation reference. |
| [HackTricks](https://book.hacktricks.wiki/) | Penetration testing and red teaming reference material. |
| [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) | Payload examples and exploitation techniques. |
| [SecLists](https://github.com/danielmiessler/SecLists) | Wordlists for enumeration, fuzzing and password attacks. |

On my Kali Linux system, SecLists wordlists are accessed from:

```text
/usr/share/wordlists/seclists/
```

## Operational Security

Red team activity is not simply a louder version of penetration testing. Operational security affects how infrastructure, payloads, communications and operator actions are planned and managed.

Within these controlled labs, I aim to consider:

- What information an action may expose;
- What logs or alerts an action may generate;
- Whether a technique is proportionate to the objective;
- Whether an alternative approach is less detectable;
- How infrastructure or tooling may be attributed;
- Whether collected data is handled responsibly; and
- When the exercise objective has been met and activity should stop.

These principles are documented for educational purposes and applied only within authorised training environments.

## Methodology

My general workflow is:

1. Confirm the authorised scope, target IP address and `tun0` IP address.
2. Review the stated learning objective and expected engagement stage.
3. Verify VPN connectivity and name resolution.
4. Conduct passive reconnaissance where appropriate.
5. Perform active host, port, service and application enumeration.
6. Identify potential initial access routes.
7. Validate assumptions carefully and avoid unnecessary disruption.
8. Establish and manage an initial foothold.
9. Enumerate the local host, users, privileges, services and defensive controls.
10. Escalate privileges where permitted by the room.
11. Establish persistence only when required by the learning objective.
12. Harvest credentials and authentication material where authorised.
13. Move laterally or pivot through the environment one stage at a time.
14. Test relevant host or network security evasion techniques.
15. Complete the defined objective and preserve sanitised evidence.
16. Record failed approaches, troubleshooting steps and lessons learned.
17. Map significant activity to relevant MITRE ATT&CK techniques where useful.
18. Document defensive detection and remediation opportunities.

The emphasis is on repeatable methodology, clear reasoning and controlled exploitation. Finding the bug is useful; proving the impact safely is where the learning lands properly.

## Content and Spoiler Policy

These notes may contain spoilers, command output, vulnerability details and complete attack or investigation paths. Anyone actively completing a room should attempt it independently before reading the associated writeup.

This repository will not intentionally publish:

- TryHackMe flags or answer strings;
- passwords or cracked credentials;
- reusable session tokens;
- private keys or sensitive certificates;
- certification examination content;
- copied room instructions or substantial portions of TryHackMe material;
- exploit material aimed at real-world unauthorised targets; or
- material that TryHackMe or a room author has asked learners not to share.

> [!NOTE]
> Some values in this writeup have been intentionally redacted to protect the integrity of the challenge and prevent unintended spoilers. Placeholders such as `<TARGET_IP>` and `<TUN0_IP>` are used where IP addresses were required to explain the methodology without exposing environment-specific details. Other sensitive or challenge-revealing information has been replaced with `<REDACTED>`. Any flags have also been redacted, either as `THM{...}` for TryHackMe-style flags or as `<REDACTED>` where the flag format differs.
>
> These redactions allow the process to be explained clearly while ensuring the final answer, challenge secrets, and key identifying details are not disclosed.

If restricted or sensitive information is included accidentally, please report it through the repository's GitHub [Discussions](https://github.com/Valikahn/TryHackMe-Web-Application-Red-Teaming/discussions) area so it can be reviewed and removed.

## Ethical Use Disclaimer

These writeups are for educational purposes only and are based on authorised TryHackMe lab environments.

All tools, commands, techniques, and methodologies referenced in these writeups were used within controlled training environments where permission was provided by the owner and/or operator of the lab platform. The systems discussed are intentionally vulnerable machines designed for cybersecurity learning, practice, and assessment.

Do not use these techniques, tools, or methods against systems, networks, applications, or services that you do not own or do not have explicit written permission to test. Unauthorised access, scanning, exploitation, or disruption of systems is illegal and unethical.

The tools and methods listed in this repository are examples of approaches used during specific rooms or learning exercises. They are not the only possible solutions, and other tools, techniques, or workflows may be used depending on the target environment, room design, and individual methodology.

## Moderation Policy for Abusive Exploit Requests

This repository is intended solely for authorised cybersecurity education, controlled laboratory exercises, Capture the Flag challenges, and legitimate defensive research.

Requests for assistance that appear to involve unauthorised access, real-world exploitation, credential theft, malware deployment, data theft, service disruption, evasion of security controls, or harm against individuals, organisations, systems, or networks will not be supported.

This includes, but is not limited to:

- Requests to attack systems without clear authorisation
- Attempts to obtain or misuse passwords, tokens, session cookies, API keys, or other credentials
- Requests involving ransomware, destructive malware, persistence, botnets, phishing, or data exfiltration
- Instructions intended to conceal malicious activity or evade detection
- Threats, harassment, extortion, doxxing, or targeted abuse
- Attempts to adapt educational material for use against real-world targets

Abusive or suspicious requests may be documented, preserved, blocked, and reported to the relevant platform, service provider, repository host, organisation, or lawful authority where appropriate.

By accessing or interacting with this repository, you agree to use its content only within environments that you own or are explicitly authorised to test.

Educational context does not excuse unlawful or harmful activity.

***No authorisation means no testing.***

## Accuracy and Maintenance

TryHackMe periodically updates, replaces or retires rooms and learning paths. Links, room sequences and path content may therefore change after a writeup is published.

Each writeup should be treated as a record of the room as it appeared on the date documented. Where a material change is identified, the relevant page may be updated or marked as archived.

If you notice a broken link, outdated instruction, formatting problem, technical error or any other noticeable issue within a writeup, please report it through the GitHub repository's **[Discussions](https://github.com/Valikahn/TryHackMe-Web-Application-Red-Teaming/discussions)** tab. When providing feedback, include the name of the affected writeup, a brief description of the problem and, where possible, the relevant section or line.

Constructive corrections are welcome and help keep the repository accurate, useful and maintainable.

## Connect With Me

Thanks for checking out my TryHackMe writeups. These notes form part of my ongoing cybersecurity learning journey, where I document rooms, techniques, tools, mistakes and lessons learned while working through different challenges.

You can view my TryHackMe profile here:

[TryHackMe Profile - V4L1K4HN](https://tryhackme.com/p/V4L1K4HN)

I am also active within cybersecurity learning communities, including Discord, where I discuss labs, tools, methodologies and general security topics with other learners and practitioners.

Feel free to follow my progress, compare approaches or get in touch if you are working through similar rooms.

Walkthrough requests are always welcome, although publication will depend on my availability and whether sharing the content complies with the platform's rules.

Created by V4L1K4HN as part of my cybersecurity learning journey through TryHackMe.

## License

Unless otherwise stated, the original written content in this repository is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/legalcode.en).

Copyright © 2026 V4L1K4HN.

You may share and adapt the licensed material for any purpose, including commercially, provided that:

- appropriate credit is given to V4L1K4HN;
- a link to the license is provided; and
- any changes made to the original material are clearly indicated.

This license applies only to original material created by the repository author. TryHackMe content, branding, room materials, third-party software, trademarks, externally sourced material, and any other third-party intellectual property remain subject to their respective owners' terms and licenses.

See the [LICENSE](./LICENSE) file for the complete legal terms.

---
[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://buymeacoffee.com/v4l1k4hn)  

**Powered on ☕ made with ❤️ by [V4L1K4HN](https://tryhackme.com/p/V4L1K4HN)**  
⭐ If this project is useful, consider starring it on GitHub.

<!-- ================================================== -->
<!-- DIFFICULTY BADGES                                  -->
<!-- ================================================== -->

[badge-easy]: https://img.shields.io/badge/Easy-brightgreen
[badge-medium]: https://img.shields.io/badge/Medium-orange
[badge-hard]: https://img.shields.io/badge/Hard-red
[badge-insane]: https://img.shields.io/badge/Insane-purple

<!-- ================================================== -->
<!-- PROGRESS BADGES                                    -->
<!-- ================================================== -->

[badge-planned]: https://img.shields.io/badge/Planned-lightgrey
[badge-in-progress]: https://img.shields.io/badge/In_Progress-blue
[badge-complete]: https://img.shields.io/badge/Complete-brightgreen

<!-- ================================================== -->
<!-- TRYHACKME ROOM LINKS                               -->
<!-- ================================================== -->

[room-capture]: https://tryhackme.com/room/capture
[room-anthem]: https://tryhackme.com/room/anthem
[room-goldeneye]: https://tryhackme.com/room/goldeneye
[room-relevant]: https://tryhackme.com/room/relevant
[room-retro]: https://tryhackme.com/room/retro
[room-blueprint]: https://tryhackme.com/room/blueprint
[room-enterprise]: https://tryhackme.com/room/enterprise
[room-hackback]: https://tryhackme.com/room/hackback
[room-razorblack]: https://tryhackme.com/room/raz0rblack
[room-fusioncorp]: https://tryhackme.com/room/fusioncorp
[room-reset]: https://tryhackme.com/room/resetui
[room-operation-endgame]: https://tryhackme.com/room/operationendgame
[room-attacktive-directory]: https://tryhackme.com/room/attacktivedirectory

<!-- ================================================== -->
<!-- GITHUB WRITEUP LINKS                               -->
<!-- ================================================== -->

[writeup-reset]: https://github.com/Valikahn/TryHackMe-Standalone-Challenge/blob/main/WRITEUPS/reset_challenge.md
[writeup-operation-endgame]: https://github.com/Valikahn/TryHackMe-Standalone-Challenge/blob/main/WRITEUPS/operation_endgame_challenge.md
[writeup-attacktive-directory]: https://github.com/Valikahn/TryHackMe-Standalone-Challenge/blob/main/WRITEUPS/attacktive_directory_challenge.md
