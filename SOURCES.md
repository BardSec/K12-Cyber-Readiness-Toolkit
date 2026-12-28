# Sources

This toolkit says it is grounded in documented K12 incidents and public guidance. This page shows the basis for that. Links were checked in December 2026. If you find an error or a better source, please open an issue.

## Guidance the Checklists Follow

- **CISA, *Protecting Our Future: Partnering to Safeguard K-12 Organizations from Cybersecurity Threats* (January 2023).** Recommends that K12 organizations begin with a small number of prioritized investments: deploy multifactor authentication, mitigate known exploited vulnerabilities, implement and test backups, regularly exercise an incident response plan, and implement a strong cybersecurity training program. The executive checklist is organized around these.
  https://www.cisa.gov/protecting-our-future-cybersecurity-k-12
- **K12 SIX, Essentials Series.** Baseline protections, implementation rubrics, a district self-assessment, an incident response runbook, and vendor risk management guidance, developed by K12 IT practitioners. A good next step when a district is ready for more technical depth than this toolkit provides.
  https://www.k12six.org/essentials-series
- **CISA, #StopRansomware Guide.** Prevention practices and a response checklist.
  https://www.cisa.gov/stopransomware/ransomware-guide
- **CISA Tabletop Exercise Packages.** Free, customizable exercise materials, including ransomware scenarios.
  https://www.cisa.gov/resources-tools/services/cisa-tabletop-exercise-packages
- **CISA Known Exploited Vulnerabilities Catalog.** The list behind "apply critical updates within a defined window".
  https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- **U.S. Department of Education, Privacy Technical Assistance Center.** FERPA guidance and a data breach response checklist for education agencies.
  https://studentprivacy.ed.gov/
- **U.S. Treasury (OFAC), *Updated Advisory on Potential Sanctions Risks for Facilitating Ransomware Payments* (September 21, 2021).** The basis for the note that a ransom payment can carry federal legal risk.
  https://ofac.treasury.gov/media/912981/download?inline

## Evidence Behind Specific Statements

| Statement in this toolkit | Basis |
|---|---|
| Stolen or misused credentials are one of the most common ways K12 incidents begin (02) | CISA's K12 report lists MFA first among its priority steps. PowerSchool's own incident page reports that the attacker reached its support portal "using a single compromised credential". |
| One vendor incident can expose records from many districts at once (04) | PowerSchool became aware on December 28, 2024 that personal information had been taken from Student Information System environments through its PowerSource support portal. Affected individuals were in the U.S. and Canada, and in May 2025 the company reported that an attacker was attempting to extort multiple school district customers with the stolen data. https://www.powerschool.com/security/sis-incident/ |
| Paying does not guarantee stolen data is deleted (03) | Same source: PowerSchool states that it paid a ransom, and that districts were later contacted with extortion attempts using the same data. |
| Learning loss ranged from 3 days to 3 weeks, and recovery took 2 to 9 months (03) | U.S. Government Accountability Office, GAO-23-105480, *Critical Infrastructure Protection: Additional Federal Coordination Is Needed to Enhance K-12 Cybersecurity* (October 2022). These figures come from state and local officials GAO interviewed, not a national measurement. GAO also notes that the precise national scale of attacks on K12 schools is unknown. https://www.gao.gov/products/gao-23-105480 |
| Academic records, including special education records, were the type of information most often compromised (06) | GAO-20-644, *Data Security: Recent K-12 Data Breaches Show That Students Are Vulnerable to Harm* (September 2020), reviewing 99 reported breaches from July 2016 to May 2020. https://www.gao.gov/products/gao-20-644 |
| Outages hit hardest the students who rely on school for meals, counseling, and special education (06) | Center for Internet Security, *2025 CIS MS-ISAC K-12 Cybersecurity Report: Where Education Meets Community Resilience* (March 2025), which describes how disruptions to these services ripple through the community. https://www.cisecurity.org/insights/white-papers/2025-k12-cybersecurity-report |

A note on equity: GAO-20-644 found that larger, wealthier, and suburban districts were more likely to have a *reported* breach. This toolkit therefore does not claim that incidents happen more often in high-need districts. The claim is about impact: when systems go down, students who depend on school services have the most to lose.

## Figures You Can Cite in a Board Briefing

- 82% of reporting K12 organizations experienced cyber threat impacts between July 2023 and December 2024, across more than 5,000 organizations analyzed (CIS MS-ISAC 2025 report, above).
- 1,619 publicly reported cyber incidents at U.S. K12 public schools and districts from 2016 through 2022 (K12 SIX, K-12 Cyber Incident Map). https://www.k12six.org/map
- Learning loss of 3 days to 3 weeks and recovery of 2 to 9 months after a cyberattack, as reported by officials GAO interviewed (GAO-23-105480, above).

## Where to Report an Incident

- CISA: report@cisa.gov or 1-844-Say-CISA
- FBI: your local field office, or the Internet Crime Complaint Center at https://www.ic3.gov/
- Your state education agency and any state reporting channel your law requires

## What Is Not Sourced

The specific thresholds in the checklists (for example, a 14-day patch window, an annual restore test, a 72-hour vendor notification clause) are starting points based on common practice. They are not requirements from any of the sources above. Adjust them to your district's size, state law, and insurance policy.
