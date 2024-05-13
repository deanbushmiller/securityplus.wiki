# These cases are reviewed in class briefly.
Your goal is to identify whether this is primarily a problem of confidentiality, integrity, availability, or non-repudiation.
## CASE 1

<p>All content is the property of the original sourced author – Case concept is Property of ExpandingSecurity.com please see VMLT.com website for input of case data and analysis techniques.</p>
<p>These articles have been snipped- Pleas read to stop point for class<br></p>

<li>With the past noise about SOX compliance one of the few things that would make sense was the implementation of RBAC under the sauce of SOX compliance.  Most of SOX activity resembled Y2K craze and also was equally useless,   expensive and superficial effort that benefited mainly large auditing firms and (to a lesser extent) companies with semi-useless or harmful security products. But good managers have has a unique opportunity to play their cards more intelligently and persuade upper-level PHBs to implement RBAC as panacea against all SOX-defined ills.  Persuading higher level managers to implement RBAC under SOX-compliance sauce was actually relatively easy as  SOX did not even specify what are "adequate internal control", nor which solutions organizations must implement in order to meet this particular requirement. In this case using RMAC as "adequate integral control" solution makes a lot of sense.
</li><li>This opportunity to implement RBAC is now a water under the bridge but that does not mean that such opportunities will never arise again. This page tries to point you to the relevant resources. Solaris 10 and 11 has RBAC built-in, but other commercial Unixes have now implementation too (AIX 6 is one example).
</li><li>Role-based access control (RBAC) was introduced in 1992 by David Ferraiolo and Rick Kuhn of the NIST. In April of 2004 the American National Standards Institute approved Standard 359-2004: American National Standard for Information Technology—Role Based Access Control. NIST maintains a Web site dedicated to RBAC at http://csrc.nist.gov/rbac. There are two key principles of role-based access control:
</li><li>Granting of access is based on the user’s role rather than his or her identity. A user has access rights and privileges based on the assigned role.
</li><li>Roles define  access rights and privileges based on job authority and responsibilities within a job function. Permissions are grouped by role name.
</li>
<br>
</p>

## CASE 2

<p>
<p>Source: https://www.theregister.com/2020/01/08/travelex_update/<br></p>

<ol>  
<li>The Six Million Dollar Scam: London cops probe Travelex cyber-ransacking amid reports of £m ransomware demand, wide-open VPN server holes.	
</li><li>More than a week after its website and online services were taken offline by malware, foreign currency super-exchange Travelex continues to battle through what has become an increasingly damaging outage that may have unpatched VPN servers at its heart.
</li><li>London's Metropolitan Police confirmed to El Reg on Tuesday its officers are probing the cyber-break-in. While the capital's cops declined to name a specific victim, a spokesperson told us: "On Thursday, 2 January the Met’s Cyber Crime Team were contacted with regards to a reported ransomware attack involving a foreign currency exchange. Enquiries into the circumstances are ongoing."
</li><li>Earlier, we learned the identity of the software nasty that infected the UK-headquartered biz and encrypted its files: the Sodinokibi Windows ransomware. And its criminal masterminds have demanded $6m (£4.6m) from Travelex to restore the scrambled data, according to the Beeb.
</li><li>Travelex's UK website has been offline since New Year's Eve dealing with the ransomware infection. The exchange is also unable to provide services to British banks and organizations as a result of the IT shutdown.	
</li><li>In a statement to the media, Travelex confirmed it had fallen to a Sodikinobi ransomware infection, though claimed no data had been siphoned off and stolen.
</li><li>"Whilst Travelex does not yet have a complete picture of all the data that has been encrypted, there is still no evidence to date that any data has been exfiltrated," we're told.
</li><li>This, however, is contradicted by claims from the extortionists that the personal data of customers was indeed swiped from the exchange's systems, though these boasts have yet to be confirmed. Travelex declined to comment beyond its public statements.
</li><li>It also emerged that Sodinokibi's entry point may already be known and related to another ongoing security SNAFU.
</li><li>Bug-hunter Kevin Beaumont, and Troy Mursch of Bad Packets Report, have chronicled a string of cyber-attacks in which miscreants have exploited a well-known security hole in Pulse Secure's VPN software to compromise and infiltrate enterprise networks.
</li><li>Beaumont said he has found evidence of the Pulse Secure VPN authentication-bypass flaw being used as an entry point in multiple Sodinokibi ransomware infections. Meanwhile, Mursch, who estimates more than 3,000 such vulnerable servers remain exposed to the public internet, said as recently as September he warned Travelex that it had seven vulnerable internet-facing Pulse Secure VPN servers on its network that it had yet to patch – to no response.
</li><li>Should this month's infection indeed have begun with exploitation of a bug that has had a patch available since April 2019, Travelex's ongoing headache is likely to go from bad to much, much, worse.

</li>
</p>

## CASE 3

<p>
<p>SOURCE: https://www.crn.com/news/security/connectwise-tool-used-as-entry-point-in-texas-ransomware-attack<br></p>
<p>These articles have been snipped- Pleas read to stop point for class<br></p>
    <li>An on-premises version of ConnectWise Control was used to seed the endpoints in a ransomware attack in Texas last month, and ConnectWise is working with law enforcement as it investigates how the attack happened and who carried it out, ConnectWise
        Chief Information and Security Officer John Ford told CRN.</li>
    <li>In the case of the Aug. 16 Lone Star State ransomware attack—which resulted in portions of 22 town and county networks being locked behind encryption keys—Ford said that because the MSP partner used an on-premises version of ConnectWise Control he
        isn’t sure if it had the most up-to-date version of the product, if it had multifactor authentication turned on, or if it was vigilant with patches.</li>
    <li>“We literally don’t have any access to the logs or the configuration,” Ford said. “Unless they call us and ask us for support, we don’t have the ability to see that. I wasn’t trying to be intentionally vague. I’m sure that in the investigation that
        is going on those logs will be collected. It’s possible at some point that ConnectWise will have availability to that. We just don’t have the data, unfortunately.”</li>
    <li>With an increasing number of attackers using the power of remote access tools, ConnectWise—which has been leading an industrywide effort to educate and secure MSPs from the scourge of ransomware—has opted as of Oct. 1 to implement multifactor authentication
        by default.</li>
    <li>Ford said while requiring multifactor authentication (MFA) by default as opposed to sitting on the system as an option could create some “abrasion” among customers, it’s “the right thing to do.”</li>
</p>

## CASE 4

<p>
<p>Source: http://www.networkworld.com/article/3030028/security/dhs-einstein-firewall-fails-to-detect-94-of-threatsdoesnt-monitor-web-traffic.html<br></p>
<ol>  
</li><li>When you think “Einstein,” something along the lines of smart probably comes to mind. But the Department of Homeland Security's $6 billion EINSTEIN intrusion detection system is closer to dumb than smart, as the firewall fails to scan for 94% of common security vulnerabilities; it doesn’t even monitor web traffic for malicious content! That is supposed to be coming in 2016, with wireless network protection coming in 2018.
</li><li>The newest failings of EINSTEIN, aka the National Cybersecurity Protection System (NCPS), came after an audit and are highlighted in a harsh U.S. Government Accountability Office (GAO) report (pdf) which outlines a plethora of changes that need to be implemented.
</li><li>The GAO tested the EINSTEIN system by trying to exploit 489 known vulnerabilities in the apps most commonly used on government computers: Adobe Acrobat, Adobe Flash, Internet Explorer, Java and Microsoft Office; EINSTEIN detected only 29, or 6%, meaning it didn’t stop 94%. That’s particularly depressing when you consider the system, which was first deployed in 2004, will cost about $5.7 billion by the time it reaches its full upgraded potential.
</li><li>The system is signature-based and can detect malicious behaviors, or signatures, but only previously known patterns of malicious traffic. While it does scan email for potentially malicious activity, the system is “limited” and cannot detect “threats embedded in certain types of network traffic” – not malicious content in the cloud or web traffic. It is also limited in regards to detecting advanced persistent threats (APTs) by nation-state cyber-espionage hackers, although “the overall intent of the system was to protect against nation-state level threat actors.”
</li><li>There are 228 intrusion detection sensors to detect malicious activity on .gov networks and 9,000 signatures in EINSTEIN, even though only about 2,300 of the signatures are enabled. DHS said EINSTEIN was only supposed to be signature-based and even agreed that some commercial intrusion detection systems used by federal agencies have more signatures than Einstein. DHS claimed “it is the responsibility of each agency to ensure their networks and information systems are secure while it is the responsibility of DHS to provide a baseline set of protections and government-wide situational awareness, as part of a defense-in-depth information security strategy.”
</li><li>Four years ago, when Mark Weatherford was the first deputy under secretary for cybersecurity at DHS, he talked about how EINSTEIN was re-engineered so it wouldn’t be falling behind the tech curve, and was pushed out “more broadly where all federal agencies can participate in it almost immediately.”
</li><li>Except that it wasn’t really; the GAO found that of the 23 agencies which are required to implement EINSTEIN, only five trust it enough to use the system to detect possible intrusions. Additionally, the system was originally supposed to include “more robust” capabilities, but those were scaled back when EINSTEIN was re-engineered in 2012.
</li>
</p>

## CASE 5

<p>
Source: https://fcw.com/Articles/2009/05/13/DHS-data-centers-at-risks-says-IG.aspx <br>

Author: Alice Lipowicz <br>
<ol>
    <li>The Homeland Security Department set up a huge data center on the Mississippi Gulf Coast in 2006 without considering protections against hurricanes, power outages and perimeter security threats, according to a new report from DHS Inspector General
        Richard Skinner.</li>
    <li>Also, DHS did not consider possible risks to its Data Center 1 from rocket testing vibrations two miles away and from possible environmental contamination at the former weapons plant, the report said.</li>
    <li>A second DHS data center in Clarksville, Va., did not fare much better. The department failed to consider the possible risks of locating Data Center 2 within several feet of two 25,000-gallon diesel fuel storage tanks, the report said.</li>
    <li>The data centers were created to consolidate information technology systems from more than a dozen data centers. The two new centers are to serve as backups for each other to maintain operation of critical departmental IT systems, especially after
        a disaster.</li>
    <li>However, due to shortcomings in risk assessments, the data centers may be vulnerable to breakdown, according to the report, which was posted May 7 on the Web.</li>
    <li>&nbsp;“The DHS risk assessments for Data Center 1 and Data Center 2 are out of date and incomplete," the IG wrote. "Additionally, there are unmitigated threats and vulnerabilities at Data center 1 and Data Center 2 that may impact their ability to
        conduct normal operations."</li>
    <li>Also, the new data centers do not have interconnecting circuits and redundant hardware to establish a capability of actively backing up each other. In addition, DHS has not provided alternative processing sites for all critical departmental information
        systems, and disaster recovery guidance does not conform fully to government standards, the report said.</li>
    <li>In May 2005, the IG identified deficiencies in DHS’ ability to restore its mission-critical IT systems after a service disruption from a disaster. In response, the department established the two new data centers,.</li>
    <li>In 2008, DHS awarded a multiyear contract with a maximum value of $391 million to Computer Sciences Corp. to manage Data Center 1 at the John C. Stennis Space Center.</li>
    <li>DHS also awarded a multiyear contract not to exceed $820 million to Electronic Data Systems to operate the second data center at a contractor-owned and -operated facility in Clarksville, Va.</li>
    <li>DHS officials agreed with the inspector general’s recommendation to perform additional risk assessments for both data centers, and they said those assessments would be performed by the end of 2009, according to a management response attached to the
        report. Departmental officials generally agreed with the other recommendations as well.</li>
</ol>
</p>

## CASE 6

<p>
<p>Original report: http://www.gao.gov/new.items/d10355.pdf</p>


<p>All content is the property of the original sourced author – Case concept is Property of ExpandingSecurity.com please see VMLT.com website for input of case data and analysis techniques.</p>
<p></p>
<p>By Tim Wilson, DarkReading March 22, 2010 </p>

<p></p>
<ol>
    <li>With tax time rapidly approaching, the U.S. Internal Revenue Service still has not sealed up all of the holes that could allow insiders or external hackers to access taxpayer data, according to a new report.</li>
    <li>In a study issued last week, the Government Accountability Office states that the IRS has corrected less than one-third of the 89 security weaknesses identified in its audit of the tax agency last year.</li>
    <li>"While IRS has corrected 28 control weaknesses and program deficiencies, 61 of them -- or about 69 percent -- remain unresolved or unmitigated," the report states. "For example, IRS continued to install patches in an untimely manner and used passwords that were not complex. In addition, IRS did not always verify that remedial actions were implemented, or effectively mitigate the security weaknesses."</li>
    <li>"For example," the report continues, "IRS did not always (1) enforce strong password management for properly identifying and authenticating users; (2) authorize user access to permit only the access needed to perform job functions; (3) log and monitor security events on a key system; and (4) physically protect its computer resources."</li>
    <li>A key reason for the slow resolution of the vulnerabilities is that the IRS has not yet fully implemented its agencywide IT security program to ensure controls are appropriately designed and operating effectively, the GAO says. The agency hasn't been conducting annual reviews of risk assessments, for example, and it hasn't been checking to ensure contractors received security awareness training.</li>
    <li>"Until these control weaknesses and program deficiencies are corrected, the agency remains unnecessarily vulnerable to insider threats related to the unauthorized access to and disclosure, modification, or destruction of financial and taxpayer information, as well as the disruption of system operations and services," the report says.</li>
    <li>The IRS permitted "excessive access" to systems and files by granting rights and permissions that gave users more access than they needed to perform their assigned functions, the GAO states.</li>
    <li>"For example, about 120 IRS employees had access to key documents, including cost data for input to its administrative accounting system and a critical process-control spreadsheet used in IRS's cost allocation process," the report says. "However, fewer than 10 employees needed this access to perform their jobs."</li>
    <li>The IRS also configured 18 of its routers with a protocol that allows unencrypted, plain-text authentication, and the agency did not always effectively log and monitor security events, the GAO says. Outdated and unsupported applications running on IRS systems could also put taxpayer data at risk, according to the report.</li>
    <li>The IRS says it is developing a comprehensive plan that will address all of the vulnerabilities identified in the GAO report.</li>
</ol>
<p><br></p>

</p>

## CASE 7

<p>

</p>




