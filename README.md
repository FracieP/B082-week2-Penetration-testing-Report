# Penetration Testing Report

## Footprinting & Network Scanning

**W2-PM-FINAL | CYBERSECURITY | NETWORKWALKS**

| **Field**                                       | **Details**                                                                                      |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Pentester Name (Cybersecurity Professional)** | **Fracie Princes Puyot**                                                                         |
| **Program/Batch**                               | **B082-Networkwalks**                                                                            |
| **Date**                                        | **21 August 2026**                                                                               |
| **Modules Completed**                           | **W2-PM1: Footprinting with Multiple Kali Tools**<br>**W2-PM5: Zenmap Based Network Scanning**   |
| **Client/Target**                               | **Networkwalks (`networkwalks.com`) with authorized permission**<br>**My own local LAN network** |
| **Permission Secured from Client?**             | **Yes**                                                                                          |
| **Phases Covered**                              | **Phase 1:** Reconnaissance & Footprinting<br>**Phase 2:** Scanning & Network Discovery          |

---

# 1. Liability Disclaimer

I have performed these activities only on the systems & devices where I had secured written permission or the devices/systems that I own myself. All these materials are for education and research purpose only. Do not use anything from here to break the law. The instructor, the authors and Networkwalks are not responsible for what you do with this knowledge. Every action you take is your own responsibility. Misuse can lead to criminal charges, heavy fines, loss of your job and a permanent record. In most countries unauthorised access is a crime even when nothing is damaged.

---

# 2. Introduction

This report documents the activities I completed during Week 2 of the Networkwalks Cybersecurity Internship.

For this week, I completed the required **W2-PM5: Zenmap Based Network Scanning** module and selected **W2-PM1: Footprinting with Multiple Kali Tools** as my elective.

For W2-PM1, I performed footprinting and reconnaissance on the authorized `networkwalks.com` domain using six Kali Linux tools:

* WHOIS
* WhatWeb
* Nslookup
* Curl
* Wafw00f
* DNSRecon

Each tool provided a different type of information about the target.

For W2-PM5, I used Zenmap to discover active devices on my own local network, identify network information, and create a network topology.

The activities focused on information gathering and network discovery. No exploitation was performed.

---

# 3. Scope of Activities

## W2-PM1: Footprinting with Multiple Kali Tools

**Target:** `networkwalks.com`

The following tasks were completed:

1. Find domain information using WHOIS
2. Identify web technologies using WhatWeb
3. Resolve the domain using Nslookup
4. Inspect HTTP headers using Curl
5. Detect a Web Application Firewall using Wafw00f
6. Enumerate DNS records using DNSRecon

## W2-PM5: Zenmap Network Scanning

**Target:** My own local LAN network

The following tasks were completed:

1. Identify my local network configuration
2. Identify the local subnet
3. Perform a Ping Scan using Zenmap
4. Discover active hosts
5. Review IP and MAC address information
6. Create a network topology

---

# 4. Tools Used

| **Tool**        | **Purpose**                                             |
| --------------- | ------------------------------------------------------- |
| **Kali Linux**  | Environment used for the footprinting activities        |
| **WHOIS**       | Used to retrieve publicly available domain information  |
| **WhatWeb**     | Used to identify web technologies                       |
| **Nslookup**    | Used to resolve the domain through DNS                  |
| **Curl**        | Used to inspect HTTP response headers                   |
| **Wafw00f**     | Used to identify whether a WAF was present              |
| **DNSRecon**    | Used to gather DNS information                          |
| **Zenmap**      | Used to discover active hosts and view network topology |
| **Windows CMD** | Used to identify local network configuration            |

---

# 5. W2-PM1: Footprinting & Reconnaissance

## 5.1 WHOIS

### Objective

The first task was to use WHOIS to find publicly available domain registration information.

### Command

```bash
whois networkwalks.com
```

### Observation

WHOIS returned publicly available information about the domain, including registration-related information and nameserver details.

### Security Relevance

WHOIS information can help someone understand basic information about a domain and its infrastructure. It can be useful during the early stages of reconnaissance.

### Evidence

See **Evidence #1** in the Evidence section.

---

## 5.2 WhatWeb

### Objective

The second task was to identify the technologies used by the target website.

### Command

```bash
whatweb networkwalks.com
```

### Observation

WhatWeb identified several technologies used by the website, including its web platform and other technologies exposed by the site.

### Security Relevance

Knowing what technologies a website uses can help a security professional identify areas that may need further security review.

### Evidence

See **Evidence #2** in the Evidence section.

---

## 5.3 Nslookup

### Objective

The third task was to resolve the target domain using DNS.

### Command

```bash
nslookup networkwalks.com
```

### Observation

Nslookup successfully resolved the domain and returned DNS information.

### Security Relevance

DNS information can help provide an understanding of the public infrastructure associated with a domain.

### Evidence

See **Evidence #3** in the Evidence section.

---

## 5.4 Curl

### Objective

The fourth task was to inspect the HTTP response headers of the website.

### Command

```bash
curl -I https://networkwalks.com
```

### Observation

Curl returned HTTP response headers from the website.

### Security Relevance

HTTP headers can sometimes provide information about the web server and other technologies. This information can help with web technology fingerprinting.

### Evidence

See **Evidence #4** in the Evidence section.

---

## 5.5 Wafw00f

### Objective

The fifth task was to check whether a Web Application Firewall was protecting the website.

### Command

```bash
wafw00f networkwalks.com
```

### Observation

Wafw00f detected a Web Application Firewall protecting the website.

### Security Relevance

Knowing that a WAF is present gives a security professional information about the security controls being used by the website.

### Evidence

See **Evidence #5** in the Evidence section.

---

## 5.6 DNSRecon

### Objective

The sixth task was to enumerate available DNS records.

### Command

```bash
dnsrecon -d networkwalks.com
```

### Observation

DNSRecon returned different types of DNS information related to the domain.

### Security Relevance

DNS records can provide information about an organization's public infrastructure. This information can be useful during reconnaissance.

### Evidence

See **Evidence #6** in the Evidence section.

---

# 6. W2-PM5: Zenmap Network Scanning

## 6.1 Identify Local Network Information

Before performing the scan, I used Windows Command Prompt to identify my local network configuration.

### Command

```cmd
ipconfig
```

I used the information from `ipconfig` to identify my local subnet and determine the network range to scan.

For privacy and security reasons, my actual local IP address and network information are not included in this public repository.

---

## 6.2 Zenmap Ping Scan

### Objective

The purpose of the scan was to identify active devices on my own local network.

I entered my local subnet into Zenmap and performed a **Ping Scan**.

### Observation

Zenmap identified multiple active hosts on my local network.

The actual IP addresses and MAC addresses are not included in this public repository because they belong to my local network.

### Security Relevance

Network scanning can help identify which devices are currently connected to a network. It can also help administrators notice devices that are unknown or not supposed to be connected.

### Evidence

See **Evidence #7** in the Evidence section.

---

# 7. Zenmap Network Topology

After completing the scan, I used the **Topology** feature in Zenmap to create a visual representation of the discovered network.

### Observation

The topology displayed the active hosts discovered during the scan and provided a simple view of the network.

### Security Relevance

A network topology can make it easier to understand the devices connected to a network. It can also help identify devices that may need further investigation.

### Evidence

See **Evidence #8** in the Evidence section.

---

# 8. Findings and Risk Analysis

The activities mainly involved reconnaissance and network discovery. Therefore, these findings are observations and not confirmed vulnerabilities.

| **#** | **Finding**                                      | **Observation**                                      | **Potential Impact**                                                                 | **Risk Level** |
| ----- | ------------------------------------------------ | ---------------------------------------------------- | ------------------------------------------------------------------------------------ | -------------- |
| **1** | Public domain information is available           | WHOIS provided publicly available domain information | This can help someone create an initial profile of the organization                  | **Low**        |
| **2** | Web technologies can be identified               | WhatWeb identified technologies used by the website  | Technology information may help identify software that needs further security review | **Medium**     |
| **3** | Domain information can be resolved through DNS   | Nslookup successfully resolved the domain            | DNS information can help identify parts of the public infrastructure                 | **Low**        |
| **4** | HTTP information is available                    | Curl returned HTTP response headers                  | Technical information may help with web technology fingerprinting                    | **Low**        |
| **5** | WAF presence can be detected                     | Wafw00f detected a Web Application Firewall          | This provides information about the security controls being used                     | **Low**        |
| **6** | DNS records are publicly available               | DNSRecon returned different DNS record types         | DNS information can help someone understand parts of the public infrastructure       | **Medium**     |
| **7** | Multiple devices were found on the local network | Zenmap identified active hosts on my own LAN         | Unknown devices may need to be checked and verified                                  | **Medium**     |

### Risk Level Key

* **Critical:** Serious security concern requiring immediate attention
* **Medium:** May create additional security risk and should be reviewed
* **Low:** Limited risk by itself but may provide useful information when combined with other findings

These findings do not mean that the target is vulnerable. Additional authorized testing would be needed to confirm an actual vulnerability.

---

# 9. Recommendations

Based on the activities I completed, I would recommend the following:

1. **Review publicly available information**

   Organizations should regularly check what information about their domain and website can be found publicly.

2. **Keep web technologies updated**

   Websites, CMS platforms, plugins, and other technologies should be kept updated and reviewed for known security issues.

3. **Review HTTP headers**

   Organizations should check their HTTP headers and avoid exposing unnecessary technical information.

4. **Review DNS records**

   DNS records should be checked regularly to make sure that only necessary information and services are publicly available.

5. **Maintain the WAF**

   The WAF should be properly configured, updated, and monitored. Having a WAF alone does not guarantee that a website is secure.

6. **Monitor network devices**

   Network administrators should regularly check which devices are connected to their network.

7. **Investigate unknown devices**

   Devices that are not recognized should be checked to make sure they are authorized.

8. **Keep network documentation updated**

   Maintaining an updated list and topology of network devices can make it easier to identify changes or unknown devices.

9. **Perform security testing with permission**

   Reconnaissance and scanning should only be performed on systems and networks where permission has been given.

---

# 10. Lessons Learned

This project helped me refresh some of the cybersecurity knowledge I already had while giving me more hands-on practice with other tools.

I already had experience using **WHOIS and Curl**, so these two tools were more of a refresher for me. Instead of learning their basic commands for the first time, I was able to focus more on how their results can be used together with other reconnaissance tools.

I learned that each tool provides a different piece of information. WHOIS provides domain information, WhatWeb identifies web technologies, Nslookup provides DNS resolution, Curl shows HTTP headers, Wafw00f checks for a WAF, and DNSRecon provides additional DNS information.

The Zenmap activity also helped me practice network discovery. I learned how to identify my local subnet, discover active hosts, review network information, and create a network topology.

One important thing I learned is that finding information does not automatically mean that a vulnerability exists. For example, identifying a technology or a WAF is only an observation. More testing would be needed before calling something a vulnerability.

I also learned that cybersecurity reports should be careful about what information they publish. Since this project will be placed on a public GitHub repository, I should avoid exposing unnecessary IP addresses, MAC addresses, contact information, or detailed infrastructure information.

Overall, the project helped me connect the tools I already knew with new tools and understand how they can be used together during the reconnaissance and network discovery phases.

---

# 11. Conclusion

For Week 2 of the Networkwalks Cybersecurity Internship, I completed **W2-PM1: Footprinting with Multiple Kali Tools** and **W2-PM5: Zenmap Based Network Scanning**.

The W2-PM1 activity allowed me to practice using WHOIS, WhatWeb, Nslookup, Curl, Wafw00f, and DNSRecon. Since I already had experience with WHOIS and Curl, using them again helped refresh my knowledge while allowing me to focus more on the other tools.

I also learned how the results from different reconnaissance tools can be combined to create a better understanding of a target. Each tool provides different information, and looking at the results together gives a clearer picture of the environment.

For W2-PM5, I used Zenmap to discover active devices on my own local network and create a network topology. This gave me more practical experience with network discovery and helped me understand how scanning can be used during the early stages of a security assessment.

Overall, this week's activities helped strengthen my existing knowledge while giving me more hands-on experience with reconnaissance, DNS enumeration, web fingerprinting, WAF detection, and network scanning.

Most importantly, I learned that reconnaissance and scanning should always be performed within an authorized scope and that sensitive information collected during testing should be handled carefully, especially when sharing the work publicly.

---

# 12. Evidences Collected

The following screenshots were collected as evidence for the completed activities.

### 1. WHOIS Output

![WHOIS Output](WK2-screenshots/01_whois.png)

### 2. WhatWeb Output

![WhatWeb Output](WK2-screenshots/02_whatweb.png)

### 3. Nslookup Output

![Nslookup Output](WK2-screenshots/03_nslookup.png)

### 4. Curl HTTP Header Output

![Curl Output](WK2-screenshots/04_curl.png)

### 5. Wafw00f Output

![Wafw00f Output](WK2-screenshots/05_wafw00f.png)

### 6. DNSRecon Output

![DNSRecon Output](WK2-screenshots/06_dnsrecon.png)

### 7. Zenmap Network Scan

![Zenmap Scan](WK2-screenshots/07_zenmap_scan(1).png)

### 8. Zenmap Network Topology

![Zenmap Topology](WK2-screenshots/08_zenmap_topology(1).png)

---

# 13. Mentor
Waqas Karim (CCIE)

This laboratory was completed under the technical guidance of Waqas Karim, providing an opportunity to reinforce existing cybersecurity knowledge through practical environment setup and hands-on networking configuration.

Thank you for the guidance and for providing a practical environment to strengthen my cybersecurity skills.

---

**End of Report**
