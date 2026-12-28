# Entra SMS/Voice Policy Scanner

Checks your Entra ID tenant's SMS and Voice authentication method policy scope and shows guidance for the retirement of Microsoft-provided SMS and Voice delivery. The [Microsoft Learn retirement guidance](https://learn.microsoft.com/entra/identity/authentication/concept-sms-voice-retirement) is the source of truth for the timeline.

## What it does

- Shows the **registration campaign** state (enabled / disabled / Microsoft managed)
- Reports SMS and Voice policy **state** and enabled **scope** (included/excluded groups and explicit user targets)
- Exports policy targets to CSV, including exclusions
- Shows **authentication methods migration state** and warns when legacy MFA/SSPR coverage is unverified
- Displays an **impact summary** based on the [SMS/Voice retirement timeline](#retirement-timeline)

### Coverage and limitations

- This is a read-only **policy scope scanner**, not a user inventory or usage report. It does not expand group membership, calculate effective user counts after exclusions, inspect registered methods, or read sign-in activity. An `AllUsers` CSV row is a policy target, not an enumerated list of users.
- Targets retained on a **disabled** method configuration are not reported as enabled scope. They do not establish which users can use SMS/Voice through legacy policies.
- Only `policyMigrationState = migrationComplete` establishes that legacy MFA/SSPR policies are ignored. For incomplete, missing, or unknown migration states, the scanner warns that its assessment is incomplete. Verify legacy settings in the Entra admin center and follow the [authentication methods migration guide](https://learn.microsoft.com/entra/identity/authentication/how-to-authentication-methods-manage).
- A result of "No enabled SMS/Voice targets detected in the Authentication Methods Policy" is limited to that policy. It is not a general certification of migration readiness.
- The scanner does not inspect the temporary opt-out setting, customer-managed telecom provider configuration, or whether automatic passkey rollout has occurred in your tenant. It does not determine users' retirement cohorts (such as Global Administrator role membership or external versus internal guest classification).
- The published timeline applies to **public cloud** environments. Azure AD B2C and External ID external tenants are outside this announcement; B2B and internal guest users are included. See the [retirement FAQ](https://learn.microsoft.com/entra/identity/authentication/concept-sms-voice-retirement-faq) for scope details, including SSPR.

## Prerequisites

```powershell
Install-Module Microsoft.Graph.Authentication -Scope CurrentUser
Install-Module Microsoft.Graph.Identity.SignIns -Scope CurrentUser
Install-Module Microsoft.Graph.Groups -Scope CurrentUser
```

## Usage

```powershell
.\Get-SmsVoicePolicyUsers.ps1 -TenantId "contoso.onmicrosoft.com"
```

Or if you're already connected to Graph:

```powershell
.\Get-SmsVoicePolicyUsers.ps1
```

## Required permissions

| Scope | Purpose |
|-------|---------|
| `Policy.Read.All` | Read authentication method policies |
| `Group.Read.All` | Resolve group display names |

**Minimum Entra role:** Global Reader, Authentication Policy Administrator, or Security Reader.

## Example output

```
Registration campaign: Microsoft managed

SMS state: disabled
Voice state: enabled

  Voice scope:
    Include: ALL USERS
    Exclude group: Service Accounts (abc-123-def)

Exported to: .\SmsVoicePolicyTargets_20260624_100000.csv

===== IMPACT SUMMARY =====
  Authentication methods migration state: migrationComplete
  Enabled SMS/Voice policy targets found. Targets are not user counts or evidence of actual usage.
  Public cloud retirement guidance (not a verification of tenant rollout or provider configuration):
  From Sep 1, 2026: SMS/Voice-enabled users in AMP or legacy MFA are auto-enabled for passkeys and nudged after MFA.
  A temporary opt-out can delay automatic passkey and registration campaign enablement until Feb 1, 2027.
  Feb 1, 2027: Microsoft-provided SMS/Voice delivery retires for users other than Global Administrators and external users. Internal guests remain in this February cohort.
  Jul 1, 2027: Retirement applies to Global Administrators and external users (not internal guests).
  No opt-out from retirement enforcement on the applicable cohort date; this scanner does not classify users into cohorts.
  After the applicable date, users with only SMS/Voice available for MFA must register a passkey at sign-in unless migrated to a customer-managed provider.
  Customer-managed telephony does not support SMS single-factor sign-in; migrate those users to another supported method.
  Guide: https://aka.ms/passkeydeploymentguide
  Retirement and opt-out: https://learn.microsoft.com/entra/identity/authentication/concept-sms-voice-retirement
```

## Retirement timeline

| Date | Milestone |
|------|-----------|
| **Sep 1, 2026** | Automatic passkey enablement and registration campaign rollout begins for users enabled for SMS/Voice in AMP or legacy MFA, subject to the temporary opt-out. |
| **Sep 18, 2026** | Telecom provider information becomes available through the Microsoft Security Store. |
| **Oct 30, 2026** | Customers can begin selecting and configuring a telecom provider through the Microsoft Security Store. |
| **Feb 1, 2027** | Microsoft-provided SMS and Voice delivery retires for users other than Global Administrators and external users; internal guest users remain in scope. The temporary opt-out ends. |
| **Jul 1, 2027** | Retirement applies to Global Administrators and external users, excluding internal guests. |

### What this means

- From Sep 1, 2026, users enabled for SMS or Voice in AMP or legacy MFA are nudged for a passkey, unless subject to the temporary opt-out.
- The **registration campaign** is set to Microsoft Managed targeting passkeys. In-scope users are nudged after completing MFA, with unlimited snoozes by default.
- The registration campaign will support the passkey profiles as documented [here](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-mfa-registration-campaign#passkey-profile-eligibility-for-microsoft-managed-registration-campaign). Where a user is not scoped to a passkey profile, they will be able to register any type of passkey.
- A **temporary opt-out** can delay automatic passkey and campaign enablement until Feb 1, 2027. The [documented procedure](https://learn.microsoft.com/entra/identity/authentication/concept-sms-voice-retirement#temporarily-opt-out-of-the-automatic-passkey-enablement) sets `optOutSettings.passkeyDynamicMigration` to `true` using Microsoft Graph beta and requires `Policy.ReadWrite.AuthenticationMethod`. This scanner neither requests that write permission nor changes the setting. The opt-out does not postpone retirement enforcement for either cohort.
- Migrate users to phishing-resistant methods before their applicable retirement date. Where SMS/Voice MFA remains necessary, configure a **customer-managed telecom provider** through the Security Store and migrate the affected users before retirement. This provider option does not support SMS single-factor sign-in; users of that method need to move to another supported authentication method.
- After their applicable retirement date, users whose only available MFA method is SMS/Voice must complete **blocking passkey registration** at sign-in unless migrated to a customer-managed provider. This prompt cannot be snoozed.
- Existing phishing-resistant methods remain usable, but users still enabled for SMS/Voice may receive passkey registration prompts even if they already use another method.

## Resources

- [Passkey deployment guide](https://aka.ms/passkeydeploymentguide)
- [SMS and Voice retirement guidance](https://learn.microsoft.com/entra/identity/authentication/concept-sms-voice-retirement)
- [Microsoft Entra authentication methods policy](https://learn.microsoft.com/entra/identity/authentication/concept-authentication-methods-manage)
