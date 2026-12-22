# Okta IAM Lab

A hands-on identity and access management (IAM) project built in Okta's free Integrator plan. I set up a small fictional company with HR, IT and Finance departments and practiced the core IAM tasks: organizing users into groups, requiring multi-factor authentication (MFA), controlling who can see an application, and handling employee transfers and departures.

## What I Built

- **6 users** organized into **3 department groups** (HR, IT, Finance)
- An **MFA enrollment policy** requiring a password and Google Authenticator, with Okta Verify and passkeys optional
- A **bookmark application ("HR Portal")** assigned to the HR group only
- **User lifecycle changes:** a department transfer and an account deactivation, both verified

## Tools

- Okta Integrator Free Plan (Admin Console and end-user dashboard)
- Google Authenticator

## Walkthrough

### 1. Groups, users and MFA

I created HR, IT and Finance groups and added two users to each. I then built an enrollment policy for those groups requiring a password plus Google Authenticator, and tested it by signing in as a new user. The first sign-in forced a password change and authenticator setup.

### 2. Application access by group

Before the app was assigned, the HR user's dashboard was empty.

![Before app assignment](01-before-app-assignment.png)

After assigning the HR Portal app to the HR group, it appeared on her dashboard.

![After app assignment](02-after-app-assignment.png)

### 3. Least privilege

A Finance user signed in and could not see the HR Portal, confirming access is limited to the group that needs it.

![Finance user denied access](03-finance-access-denied.png)

### 4. Department transfer

I moved a user from Finance to HR by changing his group membership. I never touched the app assignment.

![Group membership after transfer](04-kevin-group-transfer.png)

His dashboard then showed the HR Portal automatically.

![Access updated after transfer](05-kevin-access-updated.png)

### 5. Offboarding

I deactivated a departing employee's account instead of deleting it, which blocks access while keeping the record for auditing.

![Account deactivated](06-priya-deactivated.png)

Her sign-in attempt was blocked.

![Sign-in blocked](07-signin-blocked.png)

The System Log recorded the deactivation as a successful action.

![Audit log entry](08-audit-log.png)

## Challenges and Fixes

- **Email domain restriction:** the free org only accepts user emails on the same domain as the org creator. I used plus-addressing (for example `name+user@domain.edu`) so each fake user had a unique address that delivered to my inbox.
- **Fixing profile mistakes:** I entered some incorrect emails at first and corrected them by editing each user's profile.
- **MFA policy behavior:** at first, a test user was asked for more authenticators than I intended. I adjusted the enrollment policy (Okta Verify and passkey set to optional) and confirmed the policy order.
- **Admin lockout risk:** I left the Default Policy unchanged so I wouldn't lock myself out of the admin account.

## What I Learned

- **Group-based access:** assigning access to groups instead of individuals makes changes fast and consistent. Moving a user between groups updated their access with no other work.
- **Least privilege:** users should only see the applications their role requires. Testing as a user from a different department proved it works.
- **MFA:** a password alone is not enough. I also learned that one-time codes can be phished, so passkeys or security keys are stronger for sensitive accounts.
- **Lifecycle management:** transfers and departures are where access problems build up if they are not handled. Deactivating instead of deleting preserves an audit trail.
- **Auditing:** the System Log records administrative actions, which is what security teams and auditors rely on.

## Next Steps

- Connect a real SSO application using SAML or OIDC
- Add a conditional access or sign-on policy
- Automate user provisioning and deprovisioning

## Note

All users, emails and the company in this lab are fictional and were created only for practice. Identifying details have been removed from the screenshots.
