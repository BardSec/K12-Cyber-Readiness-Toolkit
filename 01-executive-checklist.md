# Executive Cyber Readiness Checklist (K12)

This checklist is designed for district leadership, not security specialists.

Answer each item **Yes**, **No**, or **Don't know**. If you cannot confidently answer a question, it identifies a governance gap, not a technical failure. Count "Don't know" as "No", and give every "No" an owner and a date.

## Identity & Access (Highest Priority)
- [ ] Multi-factor authentication (MFA) is enforced for all staff email, with no standing exceptions for senior leaders
- [ ] MFA is enforced for finance, HR, and student information systems
- [ ] Remote access to the district network requires MFA, and remote desktop (RDP) is not reachable directly from the internet
- [ ] Staff accounts are disabled the same day a person leaves
- [ ] Administrator accounts are separate from everyday accounts and limited to the people who need them

## Patching & Exposure
- [ ] Someone is named as responsible for security updates on internet-facing systems (firewalls, VPN, email, web servers)
- [ ] Critical updates on those systems are applied within a defined window (for example, 14 days), and leadership sees exceptions
- [ ] Systems the vendor no longer supports are inventoried, with a plan to replace or isolate them

## Ransomware Readiness
- [ ] Backups exist for critical systems (SIS, finance, HR, and the systems that run identity and login)
- [ ] At least one backup copy is offline or cannot be altered, and is out of reach of the accounts used on the main network
- [ ] A full restore of at least one critical system has been tested in the last 12 months, and leadership knows how long it took
- [ ] Incident response roles are defined before an incident, with backups for each role
- [ ] Leadership has walked through a ransomware scenario (a tabletop exercise) in the last 12 months

## Vendor Risk
- [ ] The vendors holding the most sensitive student and staff data are identified (start with the top 10)
- [ ] Contracts require breach notification within a defined timeframe
- [ ] Vendors are required to use MFA for administrative and support access
- [ ] Data retention and deletion terms are documented, including what happens when the contract ends

## Instructional Continuity
- [ ] Attendance can be taken if the SIS is unavailable
- [ ] Families can be contacted if email and the mass notification system are down
- [ ] Special education services and records are addressed in outage planning
- [ ] Meals, transportation, and payroll can continue for at least two weeks without core systems

## Leadership & Governance
- [ ] Incident communication lead is identified
- [ ] Ransom decision authority is defined, with legal counsel and the insurance carrier involved in advance
- [ ] Cyber insurance requirements are understood: what must be in place, who must be called, and how quickly
- [ ] The district knows its breach notification duties under state law and who decides when they are triggered
- [ ] The board receives a cyber readiness briefing at least once a year

> Goal: Reduce chaos, not achieve perfection.

The first three sections mirror the steps CISA asks K12 organizations to prioritize: MFA, fixing known exploited vulnerabilities, tested backups, an exercised incident response plan, and staff training. See [SOURCES.md](SOURCES.md).
