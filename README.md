# IAM Lab: Role-Based Access Control (RBAC) & Least Privilege

## Overview
This hands-on Identity and Access Management (IAM) lab demonstrates how to design and enforce **Role-Based Access Control (RBAC)** and the **Principle of Least Privilege** using a cloud Identity Provider (Auth0) alongside Microsoft Entra ID (SC-300) architecture principles.

## Architecture & Objectives
- **Directory Hardening:** Disabled public self-service sign-ups so only authorized IAM administrators can provision accounts.
- **Custom Resource & Scopes:** Registered a custom internal application API (`Company Portal API`) with granular permissions (`read:users`, `reset:passwords`, `delete:users`).
- **Role Separation:**
  - `IAM_Admin`: Full lifecycle permissions (`read:users`, `reset:passwords`, `delete:users`).
  - `Helpdesk_Support`: Restricted Tier-1 operational permissions (`read:users`, `reset:passwords` only—blocked from deleting accounts).
- **User Provisioning & Inheritance:** Provisioned test identities and verified automatic permission inheritance through role assignments.

## Lab Verification Screenshots

### 1. Granular API Permissions (Scopes)
![API Permissions](01-api-permissions.png.jpg)

### 2. RBAC Role Definitions
![RBAC Roles](02-rbac-roles.png.jpg)

### 3. Least-Privilege Permission Inheritance
![User Inheritance](03-user-inheritance.png.jpg)

## Key IAM Takeaways
- Assigning permissions to **roles** rather than directly to individual users simplifies onboarding, offboarding (Joiner-Mover-Leaver), and periodic access reviews.
- Separating destructive actions (`delete:users`) from routine support tasks (`reset:passwords`) reduces insider risk and accidental data loss.
