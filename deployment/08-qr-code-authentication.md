# 08 - QR Code Authentication (2FA)

## Objective
Configure multi-factor authentication (MFA) using QR codes and authenticator apps (such as Google Authenticator) to secure VPN user connections[cite: 2].

## Prerequisites
- Pritunl VPN server running with configured organizations and users.
- A mobile device with a TOTP authenticator app installed (e.g., Google Authenticator, Authy).

## Implementation Steps

1. **Enable Two-Factor Authentication:**
   - Access the Pritunl Web UI and verify that Two-Step Authentication / PIN requirements are enabled for user profiles within the organization.

2. **Profile Generation & QR Code Access:**
   - Access the user profile or management link from the Pritunl web portal.
   - Generate the dynamic enrollment QR code for the specific user account.

3. **Client Enrollment:**
   - Open the authenticator app on the mobile device and scan the displayed QR code to link the VPN account securely.

## Verification
- Attempt to connect to the VPN using the Pritunl Client.
- Verify that the client prompts for the time-based one-time password (TOTP) authenticator code upon connection.

## Result
Multi-factor authentication via QR code is successfully enforced, significantly strengthening security against unauthorized remote access[cite: 2].

## Evidence
![QR Authentication](../screenshots/08-qr-authentication.png)
