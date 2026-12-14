# Identity Lifecycle Automation Lab (midPoint)

A hands-on identity management (IDM) lab built with [midPoint](https://evolveum.com/midpoint/).
Employees are read from an HR source (CSV), created as users in midPoint, and access to target
systems (ERP, VPN) is provisioned automatically based on department.

## What this project demonstrates

- HR system as the **authoritative source** of identities
- **Role-based access control (RBAC)**: a base role plus department-based roles
- **Automatic provisioning** of accounts to target systems
- **Joiner / Mover** lifecycle scenarios, verified in the target systems

## Architecture

```
HR (CSV)  ──►  midPoint  ──►  ERP (CSV)
                         └──►  VPN (CSV)
```

| Component | Role |
|---|---|
| HR System | Authoritative source of identities (`hr.csv`) |
| midPoint | Identity lifecycle, roles, provisioning |
| ERP / VPN | Target systems (CSV connector) |

## Role model

| Department | Roles assigned | Access |
|---|---|---|
| Everyone | Employee | VPN |
| Finance | Finance User | ERP (`finance`) |
| IT | IT Admin | ERP (`admin`) + VPN |

Roles are assigned automatically by inbound mappings on the HR resource, based on the
`department` attribute.

### Example: IT Admin role
The role grants an ERP account (access level `admin`) and a VPN account.

![IT Admin role](midpoint-lab/screenshots/16-role-it-admin.png)

## Configuration

Three CSV resources, all active, with correlation, mappings and synchronization configured.

![Resources](midpoint-lab/screenshots/01-resources.png)
![Roles](midpoint-lab/screenshots/02-roles.png)
![HR resource configuration](midpoint-lab/screenshots/03-hr-config.png)

## Scenarios

### Baseline
Initial state: 8 employees in the HR source, with accounts provisioned in ERP and VPN.

![Baseline files](midpoint-lab/screenshots/04-baseline-files.png)
![Baseline users](midpoint-lab/screenshots/05-baseline-users.png)

### Joiner
A new employee is added to `hr.csv`. After the import task runs, the user is created in
midPoint, the roles are assigned, and accounts appear in ERP and VPN.

![Joiner: HR file](midpoint-lab/screenshots/06-joiner-hr.png)
![Joiner: result in ERP and VPN](midpoint-lab/screenshots/07-joiner-result.png)
![Joiner: assigned roles](midpoint-lab/screenshots/08-joiner-roles.png)

### Mover
An employee is moved from Sales to Finance in `hr.csv`. After the import, the Finance role
is assigned and an ERP account appears. Moving the employee back to Sales removes the ERP
account again.

![Mover: HR file](midpoint-lab/screenshots/09-mover-hr.png)
![Mover: ERP account added](midpoint-lab/screenshots/10-mover-erp-added.png)
![Mover: assigned roles](midpoint-lab/screenshots/11-mover-roles.png)
![Mover: moved back to Sales](midpoint-lab/screenshots/12-mover-back-hr.png)
![Mover: ERP account removed](midpoint-lab/screenshots/13-mover-erp-removed.png)

### Import and provisioning
The import task processes all HR records without errors. Each user has projections
(accounts) in the HR, ERP and VPN resources.

![Import task](midpoint-lab/screenshots/14-import-task-success.png)
![User projections](midpoint-lab/screenshots/15-user-projections.png)

### Leaver (not implemented)
Automatic deactivation by HR status and revocation of target-system access is **not
implemented**. My attempt used script expressions in the activation mapping, but Groovy
scripts are disabled by default in midPoint for security reasons, so the mapping failed.
A possible next step is a different mechanism that avoids scripts, or a properly
configured expression profile.

## Stack

midPoint, Docker Compose, PostgreSQL, CSV connector (ConnId)

## Repository structure

```
midpoint-lab/
├── docker-compose.yml   midPoint + PostgreSQL environment
├── data/                hr.csv, erp_accounts.csv, vpn_accounts.csv
├── config/              exported resources and roles (XML)
└── screenshots/
```

## How to run

1. `cd midpoint-lab`
2. In `docker-compose.yml`, replace `<password>` with a password of your choice
   (the same value in all three places).
3. `docker compose up -d`
4. Open http://localhost:8080/midpoint (the default administrator credentials are in the
   official midPoint Quick Start documentation).
5. Create the three CSV resources (file paths `/data/hr.csv`, `/data/erp_accounts.csv`,
   `/data/vpn_accounts.csv`), or import the files from `config/` via
   *Configuration → Import object*. The resource OIDs in `config/roles.xml` must be
   replaced with the OIDs of your own resources.
6. Run the import task on the HR resource.

## What I would add next

- Leaver automation (deactivation and revocation of access)
- Access reviews (certification campaigns)
- Integration with Microsoft Entra ID
