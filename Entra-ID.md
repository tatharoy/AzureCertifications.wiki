* Entra ID is a separate service beyond only Azure scope
* Features include
  * Identity as a Service
  * Single Sign on Capabilities
  * Identity Security 
  * Enterprise capabilities
  * Hybrid and Cloud
  * Flexible OS
* The fundamentals of Entra ID is securing resources be it in Azure or on prem or any other system for access from users or applications or systems. This whole concept is driven by Entra Id tenants
* users or apps authenticates against the same identities in the tenant, which is _**Authentication**_
* The end resources authorizes user or app identities which lies within Entra ID Tenant and that is _**Authorization**_
* A tenant can have multiple subscriptions like one for dev , prod etc, but a subscription can only b e associated with one tenant

### User Identities

* User Identity are objects within Entra Id, that uniquely identifies a user via username password and MFA or tokens, and those identities are given access to resources
* an User identity may have properties and values like name, office, city etc just like LDAP which can further be used for dynamic or conditional access
* The identity if first created in Entra Id, is called _**Cloud Identity**_. if the identity is already present in on prem AD, it can be synced to Entra and is called _**Syncronized Identity**_. Other identities from other 3rd party systems like Google, Facebook etc can be in Entra Id and called _**Guest Identity**_  

### Application Identities  

* Applications should be first registered in Entra Id, that creates a client Id and a secret.
* Certificates are more secured form of authentication than secrets 
* Applications can be used to access resources in Azure or access the entraId tenant in itself, if the need is to create an app to manage objects within the tenant
* the Applications can be on prem or anywhere in other cloud providers. For applications hosted in Azure which needs access to other Azure resources application identities can be used but managed identities are prefered 

### Managed Identities 

* this is used in the case the applications are hosted in Azure and they will be accessing resources in Azure. In that case instead of registering app and maintaining client id secret, certs in a secured manner is too much work. With managed  identities , Azure maintains the creds for us
* There can be a) _**System Assigned**_ an identity assigned to only one app instance, may be one VM or one function, once the App VM is destroyed so is the identity b) **User Assigned**- to a groups of apps like a VMSS 

### Identity Groups

* Groups help in simplifying permission access , apps configurations and licensing
* Improved security by reducing incorrect assignment and also helps in automating
* Identities can be added to the identity/security groups

![image](https://github.com/user-attachments/assets/533e1c63-f334-45d8-a9b4-705cd42e38b2)

* **assigned user group** - individual identities are assigned to the group
* **dynamic user group** - members are managed by the platform, users are automatically assigned groups. These are done via rules
  * Dynamic User groups - Based on the user properties in whether source like LDAP, AD, they are auto assigned groups. When creating groups, it is     configured to look for properties with some value  
  * Dynamic Device Groups - Same as dynamic user groups but for device properties like OS, type, etc
  * Dynamic M365 Groups - Same as dynamic user groups but specifically for MS 365 roles and groups like viewing calendars, emails, teams.
    
* There is a type of group , Microsoft 365 group which maintains accesses to MS 365 resources like calendars, mails etc. Allows an owner to be specified, providing self service capabilities. Provides additional capabilities like expiry, labels       

### Administrative Units (AU)

* The purpose of AUs is to provide more granular admin rights to admins within a Entra ID tenant. A tenant may have large number user identities, security groups, device identities which can be split based on geography, resources, environments. So instead of having admins managing all, AUs can be smaller groups for small areas to democratize admin work to smaller chunks
* Object in Entra ID can exist in multiple AUs if needed
* There can and should be global admins that can manage all AUs. but global Admin shoulkd be able to manage C level executive details
* From managing VIP profiles like C level users there is _**Restricted-ExecLeadership**_ AU 
* AU needs P1 licensing
* there cannot be nested AUs

<img width="1105" height="479" alt="image" src="https://github.com/user-attachments/assets/4ed5a9a4-945b-417d-94d0-b74cb3bd2e73" />

# EntraID – Authentication and Authorization

EntraID handles all authentication (authn) and authorization (authz) work, similar to AWS IAM, which has policies in place to add to roles, access to given services, force MFA, etc.

## RBAC and Policies

EntraID contains Role-Based Access Control (RBAC) and policies. Policies include, for example, database access only through a private link. Using RBAC, grant only the amount of access users need to perform their duties. The following are roles within RBAC, broadly classified under Subscription Administrator, Azure Roles, and Azure AD Roles.

A typical RBAC contains of 3 key players

* Security Principal - it can be a user, security group, app and managed. All under identities in EntraID
* Role definitions - The permissions to be granted, can be built in or custom. the built in can be broadly classified under
  * owner - has full rights, can CRUD and resource and also change permissions of other users
  * contributor - same as owner just cannot update others' rights and permissions. also does not have permission to the data plane. e.g if you have contributor role to key vault, can change key vault configurations but cannot see the see the secrets
  * reader  - read only
  * data - All the above are at the management plane , this is the only role at the data plane, where the user with the permission can view data
* scope - can be at management group, subscription, resource group, or resource level 

<img width="1105" height="479" alt="image" src="https://github.com/user-attachments/assets/5c5b5e3d-6a55-482c-b8d6-dc25ba394df2" />

## EntraID Roles
   
These are roles that are used to access EntraId tenant and not other resources. There are scenarios where IT Helpdesk needs to add/update/remove  EID objects within the EID tenant, or research teams that need permissions to add devices to EID and give them permissions. Follows the same principle

* Security Principal - it can be a user, security group, app and managed. All under identities in EID
* Role definitions - The permissions to be granted, can be built in or custom. the built in are same as normal RBAC 
* scope - scope for EID roles are different than normal RBAC. Here it can be at tenant, AU or app level 

<img width="1105" height="479" alt="image" src="https://github.com/user-attachments/assets/234a7f93-c094-47a4-a0fb-b6b5132282d7" />

## Custom Roles

As the name suggests, these are custom roles that can be configured using json templates which are not provided in built in roles.A custom role is split between 3 sections
* Metadata - Name, description 
* Permissions at both control and data plane. As usual Azure follows least restrictive policy, i.e permissions are not given unless not specified
* Scope - have to be mentioned at the management groups, subscription or resource grp    

<img width="1105" height="479" alt="image" src="https://github.com/user-attachments/assets/234482a6-06a0-4d54-ae88-dc8975be27b3" />

In the above, 

* _**Actions**_ - are what you give to the user. again if not specified permissions are not given
* _**NotActions**_ - are to be subtracted from Actions. e.g if /virtualMachines/*  is given, NotActions /virtualMachines/delete will subtract from the Actions
* _**DataActions**_ - permissions to be granted at data plane level
* _**NotDataActions**_ - permissions to be subtracted  
  
to configure RBAC custom roles , owner or User Admin permissions are required 

### EntraId Custom Roles

Custom Roles for Permissions EID Tenant. Almost all features are similar to custom roles, just the permissions look different, which follows the format

_microsoft.directory/users/contactInfo/update_
_microsoft.directory/users/usageLocation/update_
   


### Subscription Administrators

- **Account Admin**: Only one admin per account, billing owner of the subscription, create and cancel subscriptions.
- **Service Admin**: Only one admin per subscription, can assign users with co-admin.
- **Co-admin**: Up to 200 co-admins can be created per subscription, can also assign co-admins, same privileges as service admin but cannot assign subscriptions to Azure directories.

### Azure Roles

- **Owner Role**: Full access to resources, including everything from the contributor plus allowing access to roles.
- **Contributor Role**: Grants full access to create/manage all resources but does not allow assigning roles to others.
- **Reader Role**: Only view access, no changes allowed.
- **User Access Admin**: Permissions to manage user access to all resources.

### Azure AD Roles

- **Global Admin**: Manage access to all admin features for Azure AD, assign admin roles to users in the organization, reset passwords.
- **User Admin**: Creates and manages users and groups in Azure, monitors service health, resets passwords.
- **Billing Admin**: Make purchases in Azure, monitor service health, manage subscriptions.


## Azure Policies

Policies are applied at the resource level to help enforce organizational standards and compliance. Policies are only applied at the subscription level; for multiple subscriptions, Management Groups can be used.


|                         | Azure Policy                                                    | Role-based Access Control (RBAC)                                  |
|-------------------------|-----------------------------------------------------------------|-------------------------------------------------------------------|
| **Description**         | Ensure resources are compliant with a set of rules.             | Authorization system to provide fine-grained access controls.     |
| **Focus**               | Policy is focused on the properties of resources.               | RBAC focuses on what resources the users can access.              |
| **Implementation**      | You specify a set of rules to prevent over-provisioning of resources. | You grant permission on what users can create.                    |
| **Default access**      | By default, rules are set to Allow.                             | By default, all access is denied.                                 |
| **Scope**               | Policy within the resource group or subscription.               | Grant access to users or groups within a subscription.            |
| **Integration**         | Both services work hand-in-hand to provide governance around your environment. |                                                                   |

### Compliance Dashboard

The compliance dashboard provides a view of the state of the environment of all resources, whether they are compliant or not. The following types of effects are allowed:

- **Append**: Adds the defined set of fields to the request.
- **Audit**: Generates a warning in the logs but does not fail the request.
- **Deny**: Logs an event and fails the request.
- **DeployIfNotExists**: Deploys a related resource if it does not exist.
- **Disabled**: The rule/policy is disabled.

Though policies affect a resource when it is created, based on the above types, it does not delete any existing resource if not compliant but will simply tag it as noncompliant.

## Conditional Access

Conditional Access is a tool that Azure AD uses to allow or deny resources based on identity signals such as the device being used. MFA is an example of conditional access.

# EntraId Connect

EID connect is mainly used to sync user identity and creds from on prem systems to cloud. Instead of maintaining 2 creds for on prem and cloud when enterprises are moving to cloud, EID Connect syncs user creds from on prem AD to EID and then that id can be used to set up SSO withall Azure services, SSO with SaaS systems.

<img width="1105" height="479" alt="image" src="https://github.com/user-attachments/assets/ef142e12-1f05-406c-9d11-9204e113b745" />

There are 2 types of sync tools 

* Connect Sync - deployed on prem 
* Connect Cloud Sync - deployed in cloud

<img width="1105" height="479" alt="image" src="https://github.com/user-attachments/assets/36c04b67-8df1-4da1-8453-030deb8e8552" />

# Entra Domain Services
   
in many enterpises, there are legacy applications that depend on legacy identity protocols like kerberos, ldap or features like Active Directory joins or AD group policies. EID does not support these as it is meant for modern security protocols. To support that, Entra domain services is introduced which acts as an adapter in Azure Vnet which connects with EID to support these protocols. The domain service resides in an vnet, so resources which needs LDAP or kerberos features with EID must be in the same vnet as the domain service 

A typical architecture

<img width="1105" height="479" alt="image" src="https://github.com/user-attachments/assets/360dec25-5bd0-472a-887a-496ed182848f" />

# Entra External Identities

External identities solves the problem of collaborating with other businesses or consumers which/who needs accesses to our apps or services in Azure but they may have their own AD or other identity providers which support SAML. This can be categorized as B2B or B2C. How this works is, an invite is sent to the consumer which creates a _guest identity_ in the EID tenant  

<img width="1105" height="479" alt="image" src="https://github.com/user-attachments/assets/c012afde-e0d1-4895-b283-bdc1fe98088c" />

## B2B Direct Connect

This is a special form of B2B connect where two orgs both having Entra Id can collaborate , by adding each other's domain as a _trusted Org_ in EID. In this scenario no invite emails are sent, no guest identities are created. Just a trust is established between two orgs and as of July 25 only Shared teams channel is available

## B2C Direct Connect   

This is for apps hosted in Azure which needs users based, which can leverage EID tenant, where a separate tenant is created for the app, configurations for sign up, reset passwords and other profile ending  

# EID Governance

A service that makes adding managing, users,teams easier. Key features to govern, include

* entitlement management - How to provide access management, how to delegate the Access to support teams (teams for a given department) at enterprise level, this can be teams within or outside the organization
* Privilege identity management (PIM)- Provide JIT Access with short duration tokens based on very key resources, the approval process behind it. THis is similar to p ids within Azure cloud
* Access reviews - regular reviews to check whether some access which are no longer needed can be revoked
* lifecycle workflows - based on workflow, when a user joins, moves teams, leaves org. Helps adding workflows that helps in managing the lifecycle of org users
* Terms of use - usage policies   

<img width="1105" height="479" alt="image" src="https://github.com/user-attachments/assets/5b1a8bd2-acfc-4754-a128-2ac13e8eaeed" />

All are based on different licensing

<img width="1105" height="479" alt="image" src="https://github.com/user-attachments/assets/7b8794e4-ba1a-4fc9-bb02-055f7ecffbd6" />

## Entitlement Management

For a large organization, it can be very tough to manage accesses for users, across many applications, teams, accesses to sharepoint, office 365, Teams etc. Entitlement Management simplifies this for the organization but comes with separate licensing. This is something large orgs do where users requests accesses, which are approved by non admin users (leads or resources owners) , which are then auto approved. Two fundamental objects for Entitlement Management are _**Access Package**_ and _**Role**_. Access package is grouping of resources together for a role and assigning an owner(approver) for it. Entitlement Management provides rules for granting/denying access requests, like what details should be provided. Also provides auditing like who approved. ON top of Access Management is Collection, which is based on which department it belongs to

* Licenses are required for those who review, approve , request or assign a package
* Access Packages are created in Portal , user access managed through myaccess.microsoft.com
* Permissions : Full Access (Identity Gov Admin), Granular (Access Package Manager, Catalog Owner, etc)    
 
<img width="1048" height="355" alt="image" src="https://github.com/user-attachments/assets/10cb5521-99a5-489a-8e36-6df2ae0553bc" />

## PIM - Privilege Identity Management

PIM is used to provide additional security controls to a given user roles. This is usually to address concerns of privileges given to a specific identity which can be compromised. Features includes

* Just in Time Access - permissions are only activated for a given time, may be 1 hour
* Time bound access - Define start and end dates for access to resources, from 9 AM to 5 PM on weekdays
* Activation approval - require request justification, for leaders 
* Activation with MFA 
* Audit trail - download audit history and receive notification
* Access Reviews : Review access are still required 

<img width="1105" height="479" alt="image" src="https://github.com/user-attachments/assets/c29fec08-5477-4894-b1b9-26be3f46ffeb" />

PIM can be an alternative to give a user privilege roles , roles are permanent until revoked, but with PIM a user can be given a time bound assignment, with MFA and going through justification approval 

## Access Reviews

Access reviews talk about regular checks on all accesses and privileges given to teams and members , i.e various identities to various resources . Various types of access reviews can be 

* Teams and Groups (type of Identity Governance)- review the memberships of guests for groups like M365 and teams
* Applications : Review internal and guest access to applications
* Azure RBAC (PIM) : Review active and eligible assignments for Azure RBAC roles
* Entra ID Roles : Review active and eligible assignments for Entra ID roles 

The process to create an access review is same, either use the PIM (P2 licensing) or Governance portal, when to create the review, the frequency, start and end dates. and who should review? like the Role owner 

## EID Protection

EID protection is the process of identifying any risky login from identities, which are governed by policies. Suppose your org most days logins are for a given time and from known ips , but suddenly on a given day , logins are from masked IPs , or from outside the country. There are primarily 3 kind of polcies. EID protection is at the tenant level

* Sign In Risk Policy - Checks where the sign in request originated from. based on rules it labels as high, medium or low risk and then decides to allow or deny requests
* User Policy Risk - This happens all the time to scan identities and can force password changes, or can block the user. This policy is not triggered during log in , but all the time, background process
* MFA Policy - to enforce MFA for identities   

<img width="1105" height="479" alt="image" src="https://github.com/user-attachments/assets/394ba04d-6b2e-4850-b528-ca31dad1d97c" />

 Only one policy of a type can be configured per tenant, e.g only one sign in policy per tenant or only one user-risk policy

## Conditional Access Policy (CAP)

CAP provides most flexibility when applying security policies. A Cap will have the following sections

* Identity - user, group , roles, - policy can be set to allow a particular person , or group
* Target resource - to an app, or action (CRUD) etc
* Condition - can be various conditions like Protection policies discussed above (P1/P2 license), or which location (geographies), which device, OS
* Access Control - what we want to do , GRANT / Allow or Deny. For grant we can also force MFA, or password reset

## Self Service Password Reset - SSPR

Makes things easier for user to reset passowords by the user. This is tenant wide setting, do they need security questions, or 2ndary email or text/ authentication app. Can be set for all users of the tenant, or a group of users  

## App proxy

IT is a way for remote users to access on prem resources via EID on Azure. App proxies supports SSO with on prem app. It Improves security by taking advantages of EID's internal security features like conditional access. There is a App Proxy Connector which needs ot be set up in on prem network which holds on the on prem app. The connector also link the on prem AD with EID for SSO . App proxy does not need VPNs or inbound firewall rules or dedicated network

To make this work, an identity service needs to be created in Azure with a domain name which the user will access first, which will return a user token which the user will be calling **_app proxy service_** hosted in Azure, which will route calls/ acts a a proxy for the user when calling on prem services via the _**proxy connector**_ hosted on prem  

<img width="1105" height="479" alt="image" src="https://github.com/user-attachments/assets/90a654da-e76e-4401-93a3-5a8b42ad283e" />
  



 

 
