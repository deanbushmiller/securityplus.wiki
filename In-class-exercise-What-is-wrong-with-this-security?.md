# These cases are reviewed in class briefly.
Your goal is to identify whether this is primarily a problem of confidentiality, integrity, availability, or non-repudiation.
## CASE 1
<ol> 
<p>All content is the property of the original sourced author – Case concept is Property of ExpandingSecurity.com please see VMLT.com website for input of case data and analysis techniques.</p>
<p>These articles have been snipped- Pleas read to stop point for class<br></p>
<p>SPECIAL – Something is wrong- Can you figure it out? <br></p>
<li>With the past noise about SOX compliance one of the few things that would make sense was the implementation of RBAC under the sauce of SOX compliance.  Most of SOX activity resembled Y2K craze and also was equally useless,   expensive and superficial effort that benefited mainly large auditing firms and (to a lesser extent) companies with semi-useless or harmful security products. But good managers have has a unique opportunity to play their cards more intelligently and persuade upper-level PHBs to implement RBAC as panacea against all SOX-defined ills.  Persuading higher level managers to implement RBAC under SOX-compliance sauce was actually relatively easy as  SOX did not even specify what are "adequate internal control", nor which solutions organizations must implement in order to meet this particular requirement. In this case using RMAC as "adequate integral control" solution makes a lot of sense.
</li><li>This opportunity to implement RBAC is now a water under the bridge but that does not mean that such opportunities will never arise again. This page tries to point you to the relevant resources. Solaris 10 and 11 has RBAC built-in, but other commercial Unixes have now implementation too (AIX 6 is one example).
</li><li>Role-based access control (RBAC) was introduced in 1992 by David Ferraiolo and Rick Kuhn of the NIST. In April of 2004 the American National Standards Institute approved Standard 359-2004: American National Standard for Information Technology—Role Based Access Control. NIST maintains a Web site dedicated to RBAC at http://csrc.nist.gov/rbac. There are two key principles of role-based access control:
</li><li>Granting of access is based on the user’s role rather than his or her identity. A user has access rights and privileges based on the assigned role.
</li><li>Roles define  access rights and privileges based on job authority and responsibilities within a job function. Permissions are grouped by role name.
</li><li>From the point of view of security theory RBAC bases access control decisions on the functions a user is allowed to perform within an organization. The users cannot pass access permissions on to other users at their discretion. This is a fundamental difference between RBAC and DAC. That means that RBAC is in fact a form of mandatory access control, but unlike a typical MAC environment it is not based on multilevel security requirements (clearances and security labels). As defined in the TCSEC, MAC is:
</li><li>A means of restricting access to objects based on the sensitivity (as represented by a label) of the information contained in the objects and the formal authorization (i.e. clearance) of subjects to access information of such sensitivity. [Orangebook]
</li><li>RBAC can lower the cost and complexity of security administration of large servers. RBAC organize privileges into roles.
</li><li>In large organizations, the application owners do not  "own'' the information of the application for which he/she is responsible. For these organizations, the corporation itself or even some government agency is the actual "owner'' of system objects and application owner is simply a custodian.
</li><li>The act of granting membership and specifying transactions for a role is loosely analogous to the process of clearing users (granting membership) and the labeling (association of operational sensitivities) of objects.
</li><li>Unlike MAC where the main focus is on capability: who can read what information within a role-based system, the principal concern in RBAC is protecting the integrity of information: "who can perform what actions on what information''
</li><li>A role can be thought of as a set of transactions that a user or set of users can perform within the context of an organization. Membership in a role is granted and revoked by a system administrator.
</li><li>Roles are group oriented; the simplest model of roles is probably Unix groups implementation
</li><li>The key questions here are:
</li><li>Can roles be hierarchical (in Unix groups the answer is no).
</li><li>What privileges can be assigned or revoked (in Unix group only regular RWX privileges.
</li><li>What is the logging mechanism used for switching into the role and switching back to your original identity.
</li><li>
</ol>
## CASE 2
xx 20200107
<p>All content is the property of the original sourced author – Case concept is Property of ExpandingSecurity.com please see VMLT.com website for input of case data and analysis techniques.
<br></p>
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
</ol>