# SC-900 Review: CIA Triad and Shared Responsibility

A quick refresher on two core ideas from [01-security-concepts.md](01-security-concepts.md).

## The CIA triad

The three things security protects:

| Pillar | What it means | Examples of controls |
|--------|---------------|----------------------|
| **Confidentiality** | Only the right people can see the data | Encryption, permissions, passwords, MFA |
| **Integrity** | Data isn't changed or tampered with | Hashing, digital signatures, change logs |
| **Availability** | Systems and data are up when needed | Backups, redundancy, DDoS protection |

**Real-world examples**
- Someone changes the amount on a bank transfer → **Integrity** attack
- A DDoS attack knocks a website offline → **Availability** attack
- Encrypting a laptop's hard drive → protects **Confidentiality**

> **Memory trick (pizza order):** Only you should see your address and card (Confidentiality). Nobody should swap your toppings (Integrity). The store has to be open when you're hungry (Availability).

## Shared responsibility model

In the cloud, the provider and the customer split the security work. The split depends on the service type.

| Responsibility | On-premises | IaaS | PaaS | SaaS |
|----------------|:-----------:|:----:|:----:|:----:|
| Physical datacenter, network, hosts | Customer | Microsoft | Microsoft | Microsoft |
| Operating system (patching, config) | Customer | **Customer** | Microsoft | Microsoft |
| Applications | Customer | Customer | Shared | Microsoft |
| Data, devices, accounts, identities | Customer | Customer | Customer | Customer |

**Key points**
- **IaaS** (rented virtual machines): Microsoft handles the physical layer. The customer handles everything from the operating system up, including patching, antivirus, and firewall settings.
- **PaaS**: Microsoft also takes over the operating system.
- **SaaS** (like Microsoft 365): Microsoft handles almost everything.
- The customer **always** owns their data, devices, accounts, and identities, in every model.

> **Memory tricks:** "Microsoft owns the building, you own the stuff." And **IaaS = "I patch"** (the customer patches the OS).
