# User Offboarding - Microsoft 365 & IT Infrastructure

This project demonstrates the complete IT administrative workflow for offboarding a departing employee in Microsoft 365, covering account security, sign-in blocking, group membership removal, and license reclamation.

## Environments and Technologies Used
- Microsoft 365 admin center

## Operating Systems Used
- Windows 11 (21H2)

---

## Account Securing & Directory Offboarding

### Step 1: Account Security & Sign-In Block
- **Account Review:** Locate the departing employee's profile in the Microsoft 365 Admin Center (`Users > Active users`) and review assigned licenses, groups, and contact details.
  <img width="915" height="577" alt="Screenshot 2026-12-03 061815" src="https://github.com/user-attachments/assets/1814ac83-fcff-49da-87dc-277041a61ee6" />


- **Block Sign-In:** Immediately block sign-in access for the departing employee to cut off active sessions and prevent unauthorized access to corporate data. *(Note: Depending on your tenant configuration, active session tokens are revoked automatically or can be managed via Entra ID ID/Graph if immediate forced sign-out is required.)*

  <img width="925" height="544" alt="Screenshot 2026-12-03 062030" src="https://github.com/user-attachments/assets/4337bd73-28bc-4c27-af06-191002f991bc" />
  <img width="923" height="546" alt="Screenshot 2026-12-03 062138" src="https://github.com/user-attachments/assets/a6f32818-8660-46d8-ad12-fa75c1430daa" />

---

### Step 2: Group Membership & Access Removal
- **Departmental Groups:** Remove the user from role-based security and Microsoft 365 groups ("HR" in this case) to revoke internal file share and Teams channel access. **Mailing Lists:** Remove the user from all company-wide and departmental distribution lists to stop internal mail routing.
  <img width="923" height="538" alt="Screenshot 2026-12-03 062948" src="https://github.com/user-attachments/assets/9b307fc7-5ba1-4dff-bd3d-c862aa256085" />
  <img width="923" height="538" alt="Screenshot 2026-12-03 063039" src="https://github.com/user-attachments/assets/f53b9246-e843-4a83-9a95-b742c0f26827" />

- **Mailing Lists & Distribution Groups:** (Optional/Production Note) Remove the departing user from any company-wide or departmental distribution lists to ensure internal mail routing stops immediately upon departure

---

### Step 3: License Reclamation & Resource Management
- **License Unassignment:** Navigate to Billing > Licenses and unassign the departing employee's license tier ("Microsoft 365 Business Premium with Copilot" in this case) to reclaim paid seats for future hires.
  <img width="923" height="548" alt="Screenshot 2026-12-03 064132" src="https://github.com/user-attachments/assets/0057ad4b-7c3d-43d7-af1c-141997095ad3" />
  <img width="921" height="541" alt="Screenshot 2026-12-03 064431" src="https://github.com/user-attachments/assets/314068f6-839f-465f-b66e-43822eb4a0ed" />
  <img width="926" height="565" alt="Screenshot 2026-12-03 064541" src="https://github.com/user-attachments/assets/fdef78bc-a9c0-41cd-af43-0f43edb47879" />
  <img width="923" height="569" alt="Screenshot 2026-12-03 064621" src="https://github.com/user-attachments/assets/5f9d99b1-867c-4063-ad08-37b40806c05b" />

- **Mailbox Retention & Compliance:** In a production environment, ensure OneDrive and Exchange mailbox data are preserved according to corporate retention policies (such as converting the account to a shared mailbox or placing a legal hold) before unassigning licenses or deleting the user account to prevent data loss.

---

## Expected Outcome
At the end of this offboarding process:
- The employee account is reviewed and secured in Entra ID
- Sign-in access is permanently blocked
- Group memberships are stripped and access is revoked
- Licenses are reclaimed for future provisioning
- The account can no longer be used to access Microsoft 365 services
