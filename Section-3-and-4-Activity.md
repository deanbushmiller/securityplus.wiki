# The big IF, if we have time
## if not do after class
## Part 1 - Confirm scores 
1. Use the vulnerability calculator: https://nvd.nist.gov/vuln-metrics/cvss/v3-calculator
1. Vulnerability A: Look up and confirm by calculating:
1. Use Vector: from  https://nvd.nist.gov/vuln/detail/CVE-2021-39352
1. Enter data in NVD CVSS version 3.1
1. Confirm base score calculated matches base score from CVE-2021-39352 
## Look up and verify scores for Vuln B.
1. CVE-2022-0847
1. Your organization is running Redhat
1. Review CVE to identify if a patch exists from Redhat by following the necessary links in the reference section of:
1. https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2022-0847
### Part 2 CWE
1. You have been tasked with researching the organization’s weaknesses.
1. Your ultimate goal is to advise the organization on a plan of action that goes beyond patching. 
1. You start with researching one system using https://nvd.nist.gov/vuln/search set to advanced search V3
1. You should collect all related CVEs for the time period, NVD base score, and CWE-ID. 
1. You will get at least one data point for each component of the system.
1. You arrive at your new job on January 31, 2022. The last person who was patching this system completed all updates on December 31,2021.
1. Your job is to identify the current threats from the gap time and prioritize patching activities for the following system:
* DELL EMC
* ---AppSync versions 3.9
* ---System Update, version 1.3
* DEBIAN using USBView 2.1 
* ADOdb version 5.1
* PeerTube
### QUESTIONS to answer
* Based upon your research in NVD, which of the 5 components below has the most and worst flaws?
> * PeerTube
> * AppSync
> * System Update
> * ADOdb 

* Based upon your research in NVD, which of the 5 components should be patched first?
> * USBView
> * AppSync
> * System Update
> * ADOdb 

* Based solely on CWE ID's, which weakness causes the most problems for the most components of the system?
> * 284
> * 287
> * 78
> * 384

* Based upon your research in NVD, which of the 5 components should be patched last?
> * USBView
> * System Update
> * AppSync
> * ADOdb 

* Setting aside patching, based upon all CWE ID's encounted in the organization, which control should they strengthen first?
> * Access Control / Permissions
> * Authentication 
> * Encryption
> * Backups

### Count CVE's per CWE
* You have a sense of repeating patterns of attacks by
* Look up the # of CVE's per CWE that pertain to your organization 
* Determine where to start planning your long-term changes to the environment
* Count the # of CVE's per CWE: 
> * 284
> * 269
> * 287
> * 522
> * 80
> * 307
> * 285
> * 706
### Questions
* You have controls in place, but you know they are not working well enough
* Do you see a trend?
* What control would you place first?
* What control would you place second?