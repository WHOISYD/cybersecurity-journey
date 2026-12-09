# SC-900: Microsoft Entra ID (In Depth)

*Notes from my Entra ID deep dive on December 8, 2026. Written in my own words.*

[← Back to Cybersecurity Journey](../README.md) · [Previous: Core Security Concepts](01-security-concepts.md)

---

## 1. Entra ID Basics

**Microsoft Entra ID** (formerly Azure Active Directory) is Microsoft's cloud-based **identity and access management** service. It decides who can sign in and what they can access.

### Tenant
- A **tenant** is your organization's own dedicated instance of Microsoft Entra ID. It holds your users, groups, devices, and registered apps.
- When an organization signs up for a Microsoft cloud service like Microsoft 365 or Azure, it gets a tenant.

### Licenses
The exam likes to ask which license a feature needs.

| License | What it adds |
|---------|--------------|
| **Entra ID Free** | Included with Microsoft cloud subscriptions. Basic user and group management, device registration, and **security defaults** |
| **Entra ID P1** | Adds **Conditional Access**, self-service password reset with **password writeback**, and dynamic groups |
| **Entra ID P2** | Includes everything in P1, plus **Entra ID Protection** (risk-based Conditional Access) and **Privileged Identity Management (PIM)** |

> Easy way to remember: **P1 = Conditional Access. P2 = ID Protection + PIM.**

### Hybrid: Entra Connect
- Many companies still run **on-premises Active Directory (AD)**.
- **Microsoft Entra Connect** syncs users, groups, and passwords from on-prem AD up to Entra ID, so people can use the same identity in both places. This is called a **hybrid identity**.
- (Microsoft also offers a lighter tool called **Entra Cloud Sync** that does the same job.)

---

## 2. Identities

### Users
- **Members:** your own employees and staff.
- **Guests:** people from outside the organization, like partners, who are invited in (usually through B2B collaboration).

### Groups
**By purpose:**
- **Security groups:** used to control access to resources, like apps, files, or Azure resources.
- **Microsoft 365 groups:** made for collaboration. They come with a shared mailbox, calendar, SharePoint site, and a Teams team.

**By membership:**
- **Assigned:** members are added and removed by hand.
- **Dynamic:** members are added or removed automatically based on rules about user attributes, like "Department = IT." (Dynamic membership requires P1.)

### Service principals
- An **app registration** defines an application in Entra ID.
- A **service principal** is the identity that app gets **inside your tenant**, so the app can sign in and be given permissions.
- Think of the app registration as the blueprint and the service principal as the local identity created from it.

### Managed identities
- A **managed identity** is a special kind of service principal that **Azure manages for you**.
- The big benefit: **no password or secret to store or rotate.** Credentials are handled by Azure behind the scenes.

| Type | How it works |
|------|--------------|
| **System-assigned** | Tied to one Azure resource. It's created with the resource and **deleted when the resource is deleted** |
| **User-assigned** | Created as its own standalone Azure resource. It can be **shared across multiple resources** and lives independently of them |

### Devices
| State | What it means |
|-------|---------------|
| **Registered** | Usually a **personal device (BYOD)**. The user signs in with a personal account, and the device is registered in Entra ID so it can be managed. |
| **Joined** | A **company-owned device joined only to Entra ID** (cloud only), signed in with a work or school account. |
| **Hybrid joined** | A company-owned device joined to **both** on-premises Active Directory **and** Entra ID. |

---

## 3. External Identities

**Microsoft Entra External ID** is the umbrella name for Microsoft's external identity features.

- **B2B collaboration:** invite **partners and guests** into your (workforce) tenant. They sign in with **their own** work, school, or personal account and show up in your directory as **guest users**. You don't manage their passwords.
- **B2B direct connect:** a **mutual trust** between two Microsoft Entra organizations, used for **Teams shared channels**. Users work in the shared channel with their home credentials, and **no guest account is created** in your tenant.
- **Entra External ID for customers (formerly Azure AD B2C):** sign-in for **customer-facing apps**, in a separate **external tenant** set up for consumers and business customers. It can include social logins like Google and Facebook.

---

## 4. Authentication Methods

### MFA factors
MFA needs two or more factors from different categories:
- **Something you know:** password
- **Something you have:** phone, security key
- **Something you are:** fingerprint, face

### Ranked weakest to strongest
1. **Passwords alone:** can be guessed, reused, phished, or leaked
2. **SMS or voice call codes:** better than a password alone, but vulnerable to **SIM swapping** and interception
3. **Microsoft Authenticator push notifications or OATH tokens:** app-based codes and approvals
4. **Passwordless methods:** the strongest, because there's no password to steal

### Passwordless methods
- **Windows Hello for Business:** uses a **PIN or biometric** (fingerprint or face) tied to **that one device**, protected by the device's TPM chip.
- **FIDO2 security keys:** physical keys (USB, NFC, or Bluetooth) that prove who you are without a password. They're phishing-resistant.
- **Microsoft Authenticator phone sign-in:** approve a number-matching prompt in the app instead of typing a password.
- **Certificate-based authentication:** uses a digital certificate, often on a smart card.

### Security defaults
- A **free on/off switch** that turns on basic security for everyone: it requires users to register for MFA, requires MFA for admins, and blocks legacy authentication.
- Organizations that use **Conditional Access** turn security defaults **off**, because the two can't be used together.

---

## 5. SSPR (Self-Service Password Reset)

- **SSPR** lets users **reset or unlock their own accounts** without calling the help desk.
- Users first **register authentication methods**, like a phone, email, the Authenticator app, or security questions.
- Admins choose whether a reset requires **one or two** methods.
- **Password writeback (P1):** pushes the new password back to **on-premises Active Directory**, so hybrid users have the same password in both places.
- **Benefit:** fewer help desk calls and lower support costs.

---

## 6. Conditional Access (P1)

Conditional Access is the core of Zero Trust in Entra ID. It works like **if-then rules**: **if** certain signals are present, **then** apply a decision.

> **Signals → Decision → Enforcement**

### Signals (conditions)
- The **user or group**
- **Location** (IP address or country/region)
- **Device** platform and whether the device is **compliant**
- The **application** being accessed
- **Risk level** from Entra ID Protection (needs P2)

### Decisions
- **Block** access
- **Grant** access, with or without requirements
- Allow (no extra requirements)

### Grant controls
When granting access, the policy can require one or all of:
- **MFA**
- A **compliant device** (checked by Microsoft Intune)
- A **Microsoft Entra hybrid joined device**
- An **approved client app** or **app protection policy**
- Accepting the **terms of use**

### Session controls
Session controls limit what happens **after** sign-in, for example:
- **Sign-in frequency:** how often users have to sign in again
- **Persistent browser session:** whether the browser stays signed in after it's closed
- App-enforced restrictions, like blocking downloads on unmanaged devices

**Example:** "If a user signs in from outside the US, block access." That's a Conditional Access policy.

---

## 7. Microsoft Entra ID Protection (P2)

ID Protection uses machine learning to detect signs that an identity is compromised.

### Sign-in risk vs. user risk
- **Sign-in risk:** the chance that **this particular sign-in** isn't really the user.
- **User risk:** the chance that **the account itself** is compromised.

### Example detections
- Sign-ins from **anonymous IP addresses**, like Tor
- **Atypical travel**
- **Impossible travel** (sign-ins from two places too far apart in too little time)
- IP addresses linked to **malware**
- **Leaked credentials** found on the dark web (this raises user risk)

### Responses: risk-based Conditional Access
- A **risky sign-in** can be required to complete **MFA**.
- A **risky user** can be forced to do a **secure password change**, or access can be **blocked**.
- Admins investigate using the **risky users** and **risky sign-ins** reports.

---

## 8. PIM (Privileged Identity Management, P2)

PIM manages **admin and privileged roles** so people don't hold powerful access all the time.

### Eligible vs. active
- **Eligible:** the user **can** get the role, but has to **activate** it first.
- **Active:** the user holds the role **all the time**.
- The goal is **eligible assignments** and **no standing (permanent) admin access**.

### Just-in-time (JIT) activation
When an eligible admin activates a role, PIM can require:
- **MFA**
- A **written justification** (reason)
- **Approval** from someone else
- A **time limit**, like 2 hours, after which the role is removed automatically

### Audit
- PIM sends **alerts** and keeps an **audit history** of who activated what and when.
- PIM works for both **Entra roles** and **Azure resource roles**.

---

## 9. Identity Governance: Access Reviews, Entitlement Management, Lifecycle

### Access reviews
- Reviewers, like **managers, resource owners, or the users themselves**, regularly confirm whether people still need their access to groups, apps, or roles.
- The results can be **applied automatically**, which removes access that nobody approved.

### Entitlement management
- Bundles access to groups, apps, and SharePoint sites into **access packages** that users can **request**.
- Approval workflows decide who gets them, and they can **expire automatically**.

### Joiner-mover-leaver
The **identity lifecycle**:
- **Joiner:** someone is hired and gets the access they need.
- **Mover:** someone changes roles and gets new access, and old access is removed.
- **Leaver:** someone leaves and their access is removed.

Lifecycle Workflows and access reviews help automate this.

---

## 10. RBAC (Role-Based Access Control)

RBAC gives permissions based on a **role** instead of assigning them to each person one by one.

### Entra roles vs. Azure RBAC roles
| | Entra roles | Azure RBAC roles |
|---|-------------|------------------|
| **What they manage** | The **directory** itself: users, groups, apps | **Azure resources**: VMs, storage, networks |
| **Examples** | Global Administrator, User Administrator, Helpdesk Administrator | Owner, Contributor, Reader |
| **Where** | Microsoft Entra admin center | Azure portal / Azure Resource Manager |

### Scopes (Azure RBAC)
From broadest to narrowest:
1. **Management group**
2. **Subscription**
3. **Resource group**
4. **Resource**

### Inheritance
- Permissions **inherit downward**. A role assigned at the subscription level applies to every resource group and resource under it.

### Custom roles
- If the built-in roles give **too much** access, you can create a **custom role** with only the permissions you need.

### Least privilege
- The rule behind all of this: give **only the access that's needed**, for **only as long as it's needed**. That's exactly what PIM helps with.

---

## Memory Tricks

- **Partner company employee → B2B** (B2B = business to business)
- **Customer of an app → B2C** (B2C = business to customer; now Entra External ID for customers)
- **Code or app that needs to sign in → managed identity** (never for people)
- **P1 = Conditional Access**, **P2 = ID Protection + PIM**
- **Sign-in risk = this sign-in**, **user risk = the whole account**
- **Eligible = has to activate**, **Active = has it all the time**
- **AuthN = who you are**, **AuthZ = what you can do**

---

## Review: B2B Guest Access vs. Managed Identities

*Short review from my study session on December 8, 2026.*

| | B2B guest access | Managed identities |
|---|------------------|--------------------|
| **Who it's for** | **People** from outside the organization | **Apps and Azure resources** |
| **Example** | A vendor's employee who needs access to one of your SharePoint sites or Teams | An Azure Function that needs to read secrets from Key Vault or data from a storage account |
| **How they sign in** | With **their own** work, school, or personal account | Azure gives the resource its own identity, so **no credentials are stored in code** |
| **Who manages the password/credentials** | The guest's **home organization or provider** | **Azure**, which manages and rotates them automatically |
| **What you control** | **What the guest can access** in your tenant | Which Azure resources the identity can access |

- There are two kinds of managed identity: **system-assigned** (tied to one resource) and **user-assigned** (standalone, can be shared across multiple resources).

> **Memory trick:** **Guest = Guy from another company.** **Managed identity = Machine.** If it's a person, think B2B. If it's an app or Azure resource, think managed identity.

---

## Self-Check Quiz

1. A company wants admins to get Global Admin rights for only 2 hours when needed. Which feature does that?
   (A) Conditional Access &nbsp;&nbsp;(B) PIM &nbsp;&nbsp;(C) SSPR

2. What lets a partner company's employee sign in to your Teams as a guest?
   (A) B2B &nbsp;&nbsp;(B) B2C &nbsp;&nbsp;(C) Managed identity

3. A rule says "block sign-ins from outside the US." What is that?
   (A) Access review &nbsp;&nbsp;(B) Conditional Access &nbsp;&nbsp;(C) RBAC

4. Which one is a passwordless method?
   (A) SMS code &nbsp;&nbsp;(B) Windows Hello for Business &nbsp;&nbsp;(C) Security questions

5. Which feature flags a sign-in using a leaked password?
   (A) Entra ID Protection &nbsp;&nbsp;(B) Purview &nbsp;&nbsp;(C) Intune

6. An Azure app needs to reach a database without a stored password. What should it use?
   (A) Guest user &nbsp;&nbsp;(B) Managed identity &nbsp;&nbsp;(C) SSPR

<details>
<summary><b>Answer key</b></summary>

1. **B: PIM.** PIM gives just-in-time admin access with a time limit, like 2 hours.
2. **A: B2B.** A partner is a person from another company, and B2B collaboration brings them in as a guest using their own account. A managed identity is for apps, not people. *(This is the one I missed: 5/6.)*
3. **B: Conditional Access.** It's an if-then rule based on a location signal.
4. **B: Windows Hello for Business.** An SMS code still depends on a second step after a password, and security questions are knowledge-based.
5. **A: Entra ID Protection.** It detects leaked credentials and raises user risk.
6. **B: Managed identity.** Azure manages the credentials, so there's no password to store.

</details>
