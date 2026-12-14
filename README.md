Enterprise Zero Trust & Identity Defense
Organization: CamTech Solutions
Platform: Microsoft Entra ID
Tenant licensing: Microsoft Entra ID Free
Project type: Hands-on identity security assessment and configuration lab
Project overview
This project documents a hands-on review of identity security controls in a Microsoft Entra ID tenant. The goal was to assess how identity access is governed, review authentication protections, investigate sign-in activity, strengthen application-consent controls, and identify where licensing limits the implementation of a broader Zero Trust strategy.

The work was performed in a lab tenant. Screenshots throughout this repository provide evidence of the configuration review and changes.
Objectives
- Review directory users and privileged role assignments.
- Establish a secondary emergency Global Administrator account.
- Review Security Defaults and authentication-method policies.
- Inspect sign-in events, authentication details, device signals, and Conditional Access evaluation.
- Review Identity Secure Score recommendations.
- Configure safer user-consent settings and an administrator-consent request workflow.
- Review Identity Protection and risk-related reporting.
- Identify controls that could not be deployed with the tenant's available licensing.
- Design practical Conditional Access policies as recommendations rather than representing them as deployed controls.
Environment
Item	Details
Identity platform	Microsoft Entra ID
Tenant	CamTech Solutions
License	Microsoft Entra ID Free
Directory users	12 observed during the lab
Baseline protection	Security Defaults enabled
Custom Conditional Access	Not deployed; premium licensing required in this tenant


1. Directory administration and privileged access
The directory contained 12 users at the time of review. Existing administrative access was reviewed, and role assignments were examined using least-privilege principles.

The lab included:
- Reviewing the existing Global Administrator assignment.
- Assigning Authentication Administrator to Michael Brooks.
- Assigning User Administrator to James Carter.
- Creating a separate CamTech Emergency Access Admin account and assigning it the Global Administrator role.
The emergency account demonstrates a separate recovery path for administrative access. In a production environment, emergency access accounts should be tightly controlled, monitored, protected with strong authentication where supported, and periodically tested.
Evidence	Screenshot
User directory	
Existing Global Administrator review	
Authentication Administrator assignment	
User Administrator review	
Emergency Global Administrator account	


2. Baseline security and authentication methods
Security Defaults were enabled in the tenant. Security Defaults provide baseline identity protections, including multifactor authentication requirements in supported scenarios. They are not the same as individually designed Conditional Access policies.

The authentication-method policies were reviewed for:
- Passkey (FIDO2)
- Microsoft Authenticator
- Temporary Access Pass (TAP)
- Software OATH
- Password
- Email OTP
The policy overview showed several methods enabled for all users, while SMS, hardware OATH tokens, voice call, and certificate-based authentication were disabled in the reviewed configuration.
Passkeys (FIDO2)
Passkeys were enabled for all users. Self-service setup was enabled. The reviewed default profile allowed device-bound and synced passkeys; attestation and target-specific AAGUID restrictions were not enabled.
Microsoft Authenticator
Microsoft Authenticator was enabled for all users. Number matching was enabled, and Authenticator OTP use was allowed. The configuration was reviewed as part of the authentication-hardening assessment.
Temporary Access Pass
TAP was enabled for all users. The reviewed lifetime configuration was:
- Minimum lifetime: 1 hour
- Maximum lifetime: 8 hours
- Default lifetime: 1 hour
- Length: 8 characters
Lab improvement: The TAP policy was changed to require one-time use. This reduces the opportunity for a temporary pass to be reused after its intended onboarding or recovery purpose.
Evidence	Screenshot
Security Defaults enabled	
Authentication methods overview	
Authentication method policy overview	
Passkey FIDO2 settings	
Passkey profile configuration	
Default passkey profile	
Microsoft Authenticator configuration	
Authenticator security configuration	
TAP policy configuration	
TAP lifetime settings	
TAP advanced settings before change	
TAP one-time use enabled	


3. Sign-in investigation and device context
Interactive sign-in logs were reviewed to understand how authentication and access decisions appeared in the tenant.

The reviewed log view showed two successful interactive Azure Portal sign-ins in the selected 24-hour period. In the event details:
- The authentication requirement was displayed as single-factor authentication.
- Additional details stated that the MFA requirement was satisfied by a claim in the token.
- The Conditional Access details listed Security Defaults as successful.
- The device information showed Windows 10 and Edge, with the device marked not compliant and not managed.
This is an example of why sign-in investigations should consider the full event context rather than relying on the success status alone. The event was successful; the device fields indicate that device compliance and management were not available as positive signals in this event. The event details do not, by themselves, establish that the account or device was compromised.
Evidence	Screenshot
Sign-in log overview	
Sign-in basic details	
Sign-in location	
Sign-in device information	
Conditional Access evaluation in sign-in details	


4. Conditional Access and licensing boundary
The Conditional Access area was reviewed, but the tenant did not have the premium licensing required to create and deploy custom Conditional Access policies. Therefore, no custom Conditional Access policies were deployed as part of this lab.

Security Defaults remained enabled. Security Defaults should not be described as a custom Conditional Access policy.

The following are proposed policy designs for a suitably licensed production environment. They are recommendations only, not active policies in this lab:
1. Require MFA for employees accessing cloud applications. Apply an appropriate MFA requirement to workforce users and cloud app access, with carefully designed emergency-account exclusions and monitoring.
2. Require managed or compliant devices for sensitive access. Use device compliance signals for selected applications and user populations, with staged rollout and break-glass planning.
3. Restrict access from untrusted locations where justified. Use named locations and risk-aware controls based on business requirements, avoiding broad geographic blocks that could disrupt legitimate users.
A production rollout should begin in report-only or pilot mode where available, validate exclusions and emergency access, and monitor sign-in impact before enforcement.

5. Identity Secure Score review
The Identity Secure Score dashboard showed 73.68% during the review. The dashboard displayed five recommendations: three completed and two active at the time of capture.

The review included:
- Least-privileged administrative roles.
- The recommendation to designate more than one Global Administrator.
- Password-related recommendations.
- The recommendation to restrict user consent to applications from verified publishers and selected permissions.
A secondary Global Administrator was created during the lab. However, the recommendation view continued to show the recommendation as active at the time of the screenshots. The displayed score and recommendation status should therefore be treated as the captured state, not as proof that the score had recalculated after the configuration change.
Evidence	Screenshot
Identity Secure Score overview	
Global Administrator recommendation	
Secure Score after review	


6. Application consent governance
Application consent settings were reviewed to reduce the risk of users granting permissions to untrusted applications.

The user-consent setting was changed from Microsoft-managed consent settings to:

Allow user consent for apps from verified publishers, for selected permissions.

The low-impact delegated permission classifications configured in the tenant were:
- User.Read
- offline_access
- openid
- profile
- email
An administrator-consent request workflow was also configured:
- Users can request administrator consent for apps they cannot consent to themselves.
- One user was selected as a reviewer.
- Email notifications for requests were enabled.
- Request expiration was set to 30 days.
- Expiration reminders were left disabled.
This provides a review path for permission requests while limiting user consent to the configured verified-publisher and low-impact-permission criteria.
Evidence	Screenshot
Application consent security recommendation	
User consent settings before change	
Verified-publisher consent configuration	
Permission classifications before adding permissions	
Configured low-impact permissions	
Admin consent settings before workflow configuration	
Admin consent workflow configuration	


7. Identity Protection and risk review
Identity Protection reporting areas were reviewed for risky sign-ins, risky users, and overall dashboard activity.

The captured views showed:
- No results in the reviewed risky sign-ins view.
- The risky users overview displayed 13 users in the no-risk category.
- The dashboard displayed zero attacks blocked, zero users protected, zero agents flagged for risk, zero high-risk users, and no recent activity.
These are observations from the captured dashboard and filtered views. They should not be interpreted as proof that the tenant has never experienced an attack or that all identities are risk-free.

The multifactor authentication registration policy was also inspected. The page indicated that the view was intended for Entra ID P2 customers and that other customers could only disable policies. The policy was assigned to all users, but enforcement was shown as disabled. No enforcement change was made.
Evidence	Screenshot
Risky sign-ins view	
Risky users view	
Identity Protection dashboard	
MFA registration policy and licensing notice	


8. Key findings and improvements
Changes made
- Created a separate emergency Global Administrator account.
- Assigned Authentication Administrator and User Administrator roles to separate lab users to demonstrate role separation.
- Restricted user consent to verified-publisher applications and selected low-impact permissions.
- Classified selected Microsoft Graph delegated permissions as low impact.
- Enabled an administrator-consent request workflow with a designated reviewer and email notifications.
- Changed Temporary Access Pass configuration to require one-time use.
Findings and limitations
- Security Defaults were enabled and appeared in the reviewed sign-in evaluation.
- The sign-in event included a token claim indicating the MFA requirement was satisfied; the event itself displayed a single-factor authentication requirement.
- The reviewed device was not marked managed or compliant.
- Custom Conditional Access policies could not be deployed with the available tenant license.
- The MFA registration policy showed a P2 licensing limitation and disabled enforcement.
- Identity Protection views showed no risky sign-ins in the reviewed filter and no risky users in the captured overview; these are point-in-time observations only.
- Identity Secure Score remained at 73.68% in the captured review, and some recommendations remained active.
9. Recommended next steps
For a production environment or a future lab with suitable licensing:
1. Validate the emergency access account and document secure storage, monitoring, and recovery procedures.
2. Review privileged role assignments regularly and use just-in-time privileged access where licensing supports it.
3. Pilot Conditional Access policies for MFA, device compliance, and location/risk conditions.
4. Review sign-in and audit logs on a recurring schedule.
5. Periodically review application consent grants and administrator-consent requests.
6. Revisit Identity Secure Score recommendations after Microsoft has refreshed the assessment.
7. Expand device identity and compliance controls where endpoint-management capabilities are available.
Skills demonstrated
- Microsoft Entra ID administration
- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Least privilege and privileged identity review
- Emergency access account planning
- Authentication methods and passwordless authentication
- Passkeys (FIDO2), Microsoft Authenticator, and Temporary Access Pass
- Sign-in log investigation
- Conditional Access concepts and licensing awareness
- Application consent governance
- Identity Protection and risk reporting
- Security posture assessment and technical documentation
Conclusion
This lab provided practical experience reviewing and improving identity security controls in Microsoft Entra ID. It combined hands-on configuration changes with sign-in investigation, consent governance, privileged access review, and an assessment of licensing-dependent Zero Trust capabilities.

The project also distinguishes between controls that were actually configured, controls that were only reviewed, and policy designs that remain recommendations. This distinction is essential when documenting security work accurately.
Lab environment: CamTech Solutions. This is a learning and portfolio project, not a production security assessment.
