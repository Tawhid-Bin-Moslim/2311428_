# Manual Login Retest Report

**Project:** ApartmentCare

**Retest Date:** December 2, 2026

**Environment:** Live Deployment

**Purpose:** Verify login functionality for Admin, Building Manager, and Resident roles after the automated retest could not sign in with the submitted accounts.

## 1. Login Requirements

The application requires the following information:

| Role | Login Identifier | Additional Information |
|---|---|---|
| Admin | Admin User ID | Email and Password |
| Building Manager | Manager User ID | Email and Password |
| Resident | Flat Number | Email and Password |

## 2. Manual Retest Results

| Role | Test Account | User ID / Flat Number | Result |
|---|---|---|---|
| Admin | Alif | 00 | PASS |
| Admin | System Administrator | 01 | PASS |
| Building Manager | Test Building Manager | 1001 | PASS |
| Resident | Nawfil | 202 | PASS |

## 3. Testing Procedure

1. Opened the live ApartmentCare website.

2. Selected the appropriate user role.

3. Entered the corresponding User ID or Flat Number.

4. Entered the registered email address and password.

5. Submitted the login form.

6. Confirmed that login succeeded and the application opened.

## 4. Conclusion

Manual login testing was successful for all three supported roles: Admin, Building Manager, and Resident.

All four tested login attempts were successful.

The original automated retest failure has not yet been explained. Further investigation may be required to determine why the accounts submitted for automated testing could not sign in.

**Note:** Passwords and other secret credentials are intentionally excluded from this report.
