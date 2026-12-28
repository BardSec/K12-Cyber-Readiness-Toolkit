# Identity & Access Control Checklist

Stolen or misused credentials are one of the most common ways K12 incidents begin. The December 2024 PowerSchool incident, which exposed student and teacher records from districts across the U.S. and Canada, started with a single compromised credential on a support portal. CISA lists MFA first among its priority steps for K12 organizations. See [SOURCES.md](SOURCES.md).

## Staff Accounts
- [ ] MFA enforced for all staff, including substitutes, contractors, and board members with district accounts
- [ ] Stronger MFA (an authenticator app or security key, not text messages) used for administrators, finance, and HR
- [ ] Shared accounts eliminated, or each one documented with a named owner
- [ ] Administrator accounts separate from everyday accounts, and their number reviewed at least annually
- [ ] Passwords that appear in known breaches are blocked, and reuse across systems is technically restricted where possible
- [ ] Old sign-in methods that bypass MFA (legacy email protocols) are turned off

## Student Accounts
- [ ] Accounts are created and disabled automatically from SIS enrollment, not by hand
- [ ] Sign-in is age-appropriate (for example, badges or picture passwords for young students) without weakening protection for older students
- [ ] Default passwords are not predictable (not a birthdate, student ID, or lunch number) and are changed at first use
- [ ] Password resets verify the student's identity and are logged
- [ ] Students cannot reach staff-only systems or other students' records

## Access to Student Data
- [ ] Staff access to student records is limited by role and school
- [ ] Access to the most sensitive records (special education, health, discipline, counseling) is granted individually and reviewed annually
- [ ] Bulk exports from the SIS are limited to named roles and logged

## Account Lifecycle
- [ ] New accounts and access changes are approved and documented
- [ ] HR notifies IT of departures and role changes the same day
- [ ] Exit checklist includes account disablement, device return, and transfer of files
- [ ] Vendor and contractor accounts have an expiration date and a district sponsor
- [ ] Access reviews are conducted at least annually, and inactive accounts are disabled

## Monitoring
- [ ] Someone reviews alerts for unusual sign-ins (impossible travel, repeated failures, new forwarding rules)
- [ ] Staff know how to report a suspicious message or a lost device, and reports are acted on

Leadership note: Identity controls are among the **highest return, lowest cost** investments districts can make. Most of the items above use features districts already pay for in Google Workspace or Microsoft 365.
