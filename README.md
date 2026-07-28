# MD102-intune-lab
MS365 Intune lab - Enterprise Endpoint Management Sandbox for MD-102
# Microsoft Intune & Endpoint Management Portfolio Lab
A hands-on sandbox environment built to master Microsoft 365, Entra ID, and Microsoft Intune deployment architectures in preparation for the **MD-102: Endpoint Administrator** certification.

## 📚 Credits & Learning Resources
This lab environment and its configurations are built following the curriculum of:
* **Course:** [Intune for Windows Training - FULLY UPDATED FOR 2025!](https://www.udemy.com/course/learn-intune/)
* **Instructor:** [Dean Ellerby]

---

## 🛠️ Project Objective
The goal of this project is to build, configure, and maintain a secure enterprise endpoint testing environment. This portfolio serves as visual and technical proof of my ability to manage user identities, deploy device compliance policies, manage applications, and simulate real-world IT enterprise scenarios using Microsoft Intune.

---

## 👥 Phase 1: Identity & Tenant Architecture
Following security best practices and the principle of least privilege, I established an isolated test tenant using a default routing domain. I separated administrative duties from regular daily workflows by creating distinct user personas.

### Implementation Details:
* **Tenant Domain:** Isolated via a dedicated test routing domain (`@://onmicrosoft.com`).
* **Privilege Separation:** Configured two dedicated Global Administrator accounts strictly for environment configuration and policy creation.
* **Testing Identities:** Created a standard, non-privileged regular user account to simulate endpoint device enrollment.
* **Scope Validation Account:** Configured a secondary placeholder account to validate policy exclusions, targeting, and dynamic group scoping.

### Proof of Implementation:
Below is the verified structure of the active directory users within the tenant:

![Active Users Directory](./active-users_b.png)

---

## 💳 Phase 2: Licensing & Group Architecture *(In Progress)*
To ensure test devices can enroll successfully into Microsoft Intune, identities must be backed by the appropriate service licensing and organized logically into security groups.

### Implementation Details:
* **Subscription:** Utilized Microsoft 365 Business Premium features (including Entra ID P1 and Microsoft Intune).
* **Licensing Strategy:** Verifying seat allocations to ensure standard testing accounts have the required endpoint management capabilities.

### Proof of Implementation:
The screenshot below confirms that all 3 users are successfully assigned a Microsoft 365 Business Premium license, authorizing them for Intune testing 
![Assigned Testing Licenses](./active-users_b.png)

---

## 🚀 Next Milestones
- [ ] Create dynamic and static security groups for targeted policy deployment.
- [ ] Configure Windows Autopilot deployment profiles.
- [ ] Build and deploy basic Device Compliance Policies and Configuration Profiles.
- [ ] Test corporate data protection using Mobile Application Management (MAM) strategies.
