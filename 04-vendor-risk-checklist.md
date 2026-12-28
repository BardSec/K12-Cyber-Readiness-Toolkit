# Vendor Risk Management Checklist (K12)

A district's student data is only as protected as the least careful vendor holding it. One vendor incident can expose records from many districts at once, as the December 2024 PowerSchool incident showed. Districts remain responsible to families for that data even when the failure is the vendor's. See [SOURCES.md](SOURCES.md).

## High-Impact Vendor Identification
- [ ] Vendors storing student or staff personal information are identified
- [ ] Mission-critical vendors are flagged (the district cannot operate normally without them)
- [ ] Vendor access to district systems is documented, including remote support tools and data integrations
- [ ] Free tools and apps adopted by individual teachers or schools are included in the inventory
- [ ] Each high-impact vendor has a named district owner

## Contract Basics
- [ ] Breach notification timeline is defined (for example, within 72 hours of discovery) and names who will be notified
- [ ] The contract says who pays for notification, credit monitoring, and response costs after a vendor breach
- [ ] MFA is required for vendor administrator and support access
- [ ] Data use is limited to providing the service: no selling data, no advertising, no unrelated product development
- [ ] Data retention limits are specified, with deletion on request and at contract end, confirmed in writing
- [ ] Subprocessors are disclosed, and the district is told when they change
- [ ] The vendor provides evidence of an independent security review (for example, a SOC 2 Type II report or ISO 27001 certificate)
- [ ] The district can get its data back in a usable format if the contract ends or the vendor fails

## Vendor Access
- [ ] Vendor accounts in district systems are individual, time-limited, and removed when work ends
- [ ] Integrations share only the data fields the service needs
- [ ] The district can cut off a vendor's access quickly and knows who would do it

## Governance
- [ ] Security and privacy input is included in procurement before a contract is signed
- [ ] Exceptions are documented and approved by a named leader
- [ ] Renewal reviews include a security check and a look at whether the data is still needed
- [ ] The district has a plan for a mission-critical vendor being unavailable for two weeks
- [ ] When a vendor reports a breach, someone is responsible for confirming what district data was involved rather than relying on the vendor's summary

Use [templates/vendor-security-questions.md](templates/vendor-security-questions.md) to start the conversation with a vendor.
