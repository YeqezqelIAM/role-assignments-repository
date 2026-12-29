# Assigning Roles in Microsoft Azure's Entra ID <p align="center">
<img width="600" height="400" alt="image"
src="https://github.com/user-attachments/assets/14806b36-bc52-44a8-a825-615241d884e0" />
</p>
<h1>Role Assignments for Users (Azure)</h1>
This tutorial outlines the process of assigning Roles to user accounts in Entra ID.<br />
<h2>Environments and Technologies Used</h2>
- Microsoft Azure Entra ID
<h2>Operating Systems Used </h2>
- Windows 11
<h2>Assigning Roles </h2>
<p>
<img width="955" height="375" alt="Screenshot 2026-06-25 094322" src="https://github.com/user-attachments/assets/1dcd7bd8-fde9-4962-bab9-a64a5066402f" 
 />
</p>
<p>
Assigned User Administrator Role and Directory Readers Role to user Chris Walker.
</p>
<br />
<p>
<img width="953" height="376" alt="Screenshot 2026-06-25 094550" src="https://github.com/user-attachments/assets/472c90ed-6548-46d2-bd59-c7d85d5fec11" 
 />
</p>
<p>
Assigned User SharePoint Administrator Role and Reports Readers Role to user John Doe.
</p>
<br />


---

## Security objective and validation plan

**Entra directory role administration.** The lab presents an IAM administrative workflow relevant to secure access and identity operations.

### Existing evidence

The original README describes: User Administrator, Directory Readers, SharePoint Administrator and Reports Readers roles documented. The public rendered README contains 3 image element(s). Preserve original evidence after redaction; this addendum does not claim an additional verified result.

### Enhancement

Distinguish directory roles from Azure RBAC; document least privilege and PIM design.

### Proposed reproduction and validation

1. Obtain approval for an isolated lab and disposable test accounts.
2. Map a lab task to the minimum role; check privilege then remove it.
3. Capture pre-change and post-change state and correlate available audit events with the lab test.
4. Test an unapproved or unsupported case and record whether access is denied or routed for review.
5. Remove only temporary lab-created access/resources after approval; document cleanup.

| Control | Expected | Actual |
|---|---|---|
| Authorized test | Approved scope only | Not run |
| Negative test | Unapproved access not granted | Not run |
| Evidence | Relevant change and outcome traceable | Not run |
| Cleanup | Temporary lab access removed | Not run |

Keep screenshots free of personal identifiers, IPs, tenant IDs, phone numbers, credentials, authentication details and system secrets. Use least privilege. Record real outcomes, not illustrative expected results.
