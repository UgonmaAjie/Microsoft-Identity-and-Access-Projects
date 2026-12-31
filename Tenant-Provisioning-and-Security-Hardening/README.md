
# Microsoft Entra ID Tenant Provisioning and Security Hardening

## Project Overview

This project demonstrates the provisioning and initial security configuration of a new Microsoft 365 tenant using Microsoft Entra ID P2.

The objective was to establish a secure identity environment while minimising the risk of administrative lockout and unauthorised access.

## Tools and Technologies

- Microsoft 365 Admin Center
- Microsoft Entra ID P2
- Microsoft Authenticator
- Conditional Access
- Role-Based Access Control (RBAC)
- Self-Service Password Reset (SSPR)

## Implementation

### 1. Tenant Creation and Licence Management

- Created an independent Microsoft 365 tenant.
- Activated an Entra ID P2 trial with 25 licences.
- Assigned a P2 licence to my administrator account.
---
![](https://github.com/UgonmaAjie/Microsoft-Identity-and-Access-Projects/blob/05db4a6426954c94e027aee55c53646a8ae72f5d/Tenant-Provisioning-and-Security-Hardening/Screenshot%20(156).png)
---
![](https://github.com/UgonmaAjie/Microsoft-Identity-and-Access-Projects/blob/05db4a6426954c94e027aee55c53646a8ae72f5d/Tenant-Provisioning-and-Security-Hardening/Screenshot%20(157).png)
---
![](https://github.com/UgonmaAjie/Microsoft-Identity-and-Access-Projects/blob/05db4a6426954c94e027aee55c53646a8ae72f5d/Tenant-Provisioning-and-Security-Hardening/Screenshot%20(158).png)
---

### 2. Administrator Account Protection

- Registered Microsoft Authenticator
---
![](https://github.com/UgonmaAjie/Microsoft-Identity-and-Access-Projects/blob/05db4a6426954c94e027aee55c53646a8ae72f5d/Tenant-Provisioning-and-Security-Hardening/Screenshot%20(159).png)
---
![](https://github.com/UgonmaAjie/Microsoft-Identity-and-Access-Projects/blob/7fcd9dfd9cd0c9bb58dd3d77a637e4d68ffcb58c/Tenant-Provisioning-and-Security-Hardening/Screenshot%20(161).png)
---
![](https://github.com/UgonmaAjie/Microsoft-Identity-and-Access-Projects/blob/7fcd9dfd9cd0c9bb58dd3d77a637e4d68ffcb58c/Tenant-Provisioning-and-Security-Hardening/Screenshot%20(162).png)
---
![](https://github.com/UgonmaAjie/Microsoft-Identity-and-Access-Projects/blob/7fcd9dfd9cd0c9bb58dd3d77a637e4d68ffcb58c/Tenant-Provisioning-and-Security-Hardening/Screenshot%20(164).png)

- Reviewed available authentication methods.
![](https://github.com/UgonmaAjie/Microsoft-Identity-and-Access-Projects/blob/bb1aeec41bc4809012eb09c735a07f6d50e2ba9d/Tenant-Provisioning-and-Security-Hardening/Screenshot%20(174).png)
---

- Created one emergency access (Break-Glass) account.
![](https://github.com/UgonmaAjie/Microsoft-Identity-and-Access-Projects/blob/7fcd9dfd9cd0c9bb58dd3d77a637e4d68ffcb58c/Tenant-Provisioning-and-Security-Hardening/Screenshot%20(167).png)

- Assigned the Global Administrator role to the emergency account
![](https://github.com/UgonmaAjie/Microsoft-Identity-and-Access-Projects/blob/7fcd9dfd9cd0c9bb58dd3d77a637e4d68ffcb58c/Tenant-Provisioning-and-Security-Hardening/Screenshot%20(171).png)

### 3. Security Defaults

I verified that Security Defaults was disabled while preparing custom Conditional Access policies
![](https://github.com/UgonmaAjie/Microsoft-Identity-and-Access-Projects/blob/7fcd9dfd9cd0c9bb58dd3d77a637e4d68ffcb58c/Tenant-Provisioning-and-Security-Hardening/Screenshot%20(177).png)

### 4. Conditional Access Policies

| Policy | Purpose | Status |
|---|---|---|
| Require MFA for All Users | Strengthen user authentication | Off |
![](https://github.com/UgonmaAjie/Microsoft-Identity-and-Access-Projects/blob/7fcd9dfd9cd0c9bb58dd3d77a637e4d68ffcb58c/Tenant-Provisioning-and-Security-Hardening/Screenshot%20(181).png)
---
![](https://github.com/UgonmaAjie/Microsoft-Identity-and-Access-Projects/blob/7fcd9dfd9cd0c9bb58dd3d77a637e4d68ffcb58c/Tenant-Provisioning-and-Security-Hardening/Screenshot%20(182).png)
---
![](https://github.com/UgonmaAjie/Microsoft-Identity-and-Access-Projects/blob/7fcd9dfd9cd0c9bb58dd3d77a637e4d68ffcb58c/Tenant-Provisioning-and-Security-Hardening/Screenshot%20(183).png)
---
Since this was a newly created tenant, I kept the policy disabled pending testing to prevent administrative lockout
![](https://github.com/UgonmaAjie/Microsoft-Identity-and-Access-Projects/blob/7fcd9dfd9cd0c9bb58dd3d77a637e4d68ffcb58c/Tenant-Provisioning-and-Security-Hardening/Screenshot%20(185).png)

### 5. Self-Service Password Reset (SSPR)

I reviewed the SSPR configuration but deferred implementation for standard users because employee groups had not yet been created.

Administrator accounts have a separate password reset policy that generally requires two authentication methods, subject to Microsoft's trial and tenant exceptions.

## Challenges Faced

### Payment Verification

During tenant registration, my bank cards were repeatedly rejected, and I encountered billing-address verification errors.

I eventually accessed the Microsoft 365 Admin Center and successfully activated the Entra ID P2 trial through the Marketplace.

### Risk of Administrative Lockout

Configuring Conditional Access in a new tenant required caution. Incorrect policy enforcement could restrict administrative access.

To mitigate this risk, I created emergency access accounts, retained Security Defaults and prepared the custom policies without enforcing them prematurely.

## Skills Demonstrated

- Microsoft 365 tenant administration
- Licence management
- Identity and access management
- MFA registration
- Privileged account management
- Conditional Access policy design
- Security risk assessment
- Technical troubleshooting
- Security change management

## Conclusion

This project strengthened my practical understanding of Microsoft Entra ID administration and Identity Security.

I learned that securing a cloud environment requires not only configuring security policies but also considering account recovery, licensing, policy testing and the potential impact of security changes before enforcement.
