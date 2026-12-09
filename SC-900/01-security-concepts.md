# SC-900: Core Security Concepts

*Notes from my SC-900 study sessions. Written in my own words.*

[← Back to Cybersecurity Journey](../README.md)

---

## 1. Zero Trust

Zero Trust is a security model built on one idea: **never trust, always verify**. Being inside the company network doesn't automatically make a user, device, or app trustworthy. Every request has to be checked before access is granted.

Zero Trust rests on **three principles**:

1. **Verify explicitly.** Always authenticate and authorize based on every available signal: who the user is, their location, the device they're using, the app they're trying to reach, and any signs of risk.
2. **Use least privilege access.** Give people and systems only the access they need to do their job, and only for as long as they need it. Tools like just-in-time (JIT) and just-enough-access (JEA) help with this.
3. **Assume breach.** Plan as if an attacker is already inside. Limit how far they can move (segmentation), encrypt everything end to end, use analytics to spot threats, and keep improving defenses.

Microsoft organizes Zero Trust across six areas: identities, endpoints, applications, data, infrastructure, and networks.

## 2. CIA Triad

The CIA triad is the foundation of information security. It has three goals:

| Letter | Stands for | What it means | Example protection |
|--------|-----------|---------------|--------------------|
| **C** | **Confidentiality** | Only authorized people can see the data | Encryption, access controls, MFA |
| **I** | **Integrity** | Data is accurate and hasn't been changed without permission | Hashing, digital signatures, version control |
| **A** | **Availability** | Systems and data are up and reachable when needed | Backups, redundancy, DDoS protection |

On the CIA triad, the "I" stands for **Integrity**, not identity or intelligence.

## 3. Defense in Depth

Defense in depth means using **layers of security** so that if one layer fails, the next one still protects you. It's like having a fence, a locked door, an alarm, and a safe instead of just one lock.

From the outside in, the layers are usually:

1. **Physical security:** locks, cameras, badges, secure buildings and data centers
2. **Identity and access:** who can sign in (MFA, Conditional Access)
3. **Perimeter:** firewalls, DDoS protection
4. **Network:** segmentation, network security groups
5. **Compute:** securing servers, VMs, and endpoints
6. **Application:** secure coding, app-level controls
7. **Data:** encryption, sensitivity labels, data loss prevention (in the center, because it's what you're protecting)

## 4. Shared Responsibility

In the cloud, security is **shared between the cloud provider (Microsoft) and the customer**. Who handles what depends on the type of cloud service:

| Responsibility | On-premises | IaaS | PaaS | SaaS |
|----------------|:-----------:|:----:|:----:|:----:|
| Information and data | Customer | Customer | Customer | Customer |
| Devices (mobile and PCs) | Customer | Customer | Customer | Customer |
| Accounts and identities | Customer | Customer | Customer | Customer |
| Identity and directory infrastructure | Customer | Customer | Shared | Shared |
| Applications | Customer | Customer | Shared | Shared |
| Network controls | Customer | Customer | Shared | Microsoft |
| Operating system | Customer | Customer | Microsoft | Microsoft |
| Physical hosts, network, data center | Customer | Microsoft | Microsoft | Microsoft |

**The key point:** some things are **always the customer's responsibility**, no matter the cloud model. Those are **information and data, devices, and accounts and identities**. Some things are **always the provider's responsibility**, like the physical data center, the physical network, and the physical hosts.

- **IaaS** (Infrastructure as a Service), like Azure VMs: the customer manages the most, including the operating system.
- **PaaS** (Platform as a Service): Microsoft manages the OS and hardware, and responsibilities are split.
- **SaaS** (Software as a Service), like Microsoft 365: Microsoft manages the most.

## 5. Authentication vs. Authorization

These two are easy to mix up, so here's the difference:

- **Authentication (AuthN):** proving **who you are**. Examples: entering a password, approving a phone prompt, using a fingerprint.
- **Authorization (AuthZ):** deciding **what you're allowed to do** once you're signed in. Examples: a Reader role that lets you view resources but not change them.

Authentication always comes **before** authorization. First you prove who you are, then the system decides what you can access.

> Related term: **Auditing** is recording who did what and when, so actions can be reviewed later.

## 6. Multifactor Authentication (MFA)

MFA requires **two or more** different types of proof before you get access. The three factor types are:

| Factor type | Meaning | Examples |
|-------------|---------|----------|
| **Something you know** | Knowledge | Password, PIN |
| **Something you have** | Possession | Phone, Authenticator app, security key, smart card |
| **Something you are** | Inherence (biometrics) | Fingerprint, face scan |

**Important:** two passwords are **not** MFA, because they're both "something you know." MFA needs factors from **different** categories, like a password (know) plus a phone prompt (have).

**Why it matters:** even if someone steals your password, they still can't get in without the second factor. Microsoft says MFA can block most identity-based attacks.

**Other terms:**
- **SSO (single sign-on):** sign in once and access many apps. It makes sign-in easier, but it's not the same as MFA.
- **Passwordless:** signing in without a password at all, for example with Windows Hello for Business or a FIDO2 key. I cover these in the [Entra ID notes](02-entra-id.md).

---

## Quick review

- Zero Trust = never trust, always verify → verify explicitly, least privilege, assume breach
- CIA = Confidentiality, **Integrity**, Availability
- Defense in depth = layers of protection
- Shared responsibility: data, devices, and identities are always the customer's job
- AuthN = who you are; AuthZ = what you can do
- MFA = 2+ factors from **different** categories
