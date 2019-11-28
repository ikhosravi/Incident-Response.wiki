

### Windows 10, Windows 8, and Windows 7 Audit Settings Recommendations


| Audit Policy Category or Subcategory               | Recommendation  |
|----------------------------------------------------|-----------------|
|                                                    | Success Failure |
| Account Logon                                      |                 |
| Audit Credential Validation                        | YES     YES     |
| Audit Kerberos Authentication Service              | YES     YES     |
| Audit Kerberos Service Ticket Operations           | YES     YES     |
| Audit Other Account Logon Events                   | YES     YES     |
| Account Management                                 |                 |
| Audit Application Group Management                 |                 |
| Audit Computer Account Management                  | YES     YES     |
| Audit Distribution Group Management                |                 |
| Audit Other Account Management Events              | YES     YES     |
| Audit Security Group Management                    | YES     YES     |
| Audit User Account Management                      | YES     YES     |
| Detailed Tracking                                  |                 |
| Audit DPAPI Activity                               | YES     YES     |
| Audit Process Creation                             | YES     YES     |
| Audit Process Termination                          |                 |
| Audit RPC Events                                   |                 |
| DS Access                                          |                 |
| Audit Detailed Directory Service Replication       |                 |
| Audit Directory Service Access                     |                 |
| Audit Directory Service Changes                    |                 |
| Audit Directory Service Replication                |                 |
| Logon and Logoff                                   |                 |
| Audit Account Lockout                              | YES     NO      |
| Audit User/Device Claims                           |                 |
| Audit IPsec Extended Mode                          |                 |
| Audit IPsec Main Mode                              | IF      IF      |
| Audit IPsec Quick Mode                             |                 |
| Audit Logoff                                       | YES     NO      |
| Audit Logon                                        | YES     YES     |
| Audit Network Policy Server                        |                 |
| Audit Other Logon/Logoff Events                    |                 |
| Audit Special Logon                                | YES     YES     |
| object access                                      |                 |
| Audit Application Generated                        |                 |
| Audit Certification Services                       |                 |
| Audit Detailed File Share                          |                 |
| Audit File Share                                   |                 |
| Audit File System                                  |                 |
| Audit Filtering Platform Connection                |                 |
| Audit Filtering Platform Packet Drop               |                 |
| Audit Handle Manipulation                          |                 |
| Audit Kernel Object                                |                 |
| Audit Other Object Access Events                   |                 |
| Audit Registry                                     |                 |
| Audit Removable Storage                            |                 |
| Audit SAM                                          |                 |
| Audit Central Access Policy Staging                |                 |
| Policy Change                                      |                 |
| Audit Audit Policy Change                          | YES     YES     |
| Audit Authentication Policy Change                 | YES     YES     |
| Audit Authorization Policy Change                  |                 |
| Audit Filtering Platform Policy Change             |                 |
| Audit MPSSVC Rule-Level Policy Change              | YES             |
| Audit Other Policy Change Events                   |                 |
| Privilege Use                                      |                 |
| Audit Non Sensitive Privilege Use                  |                 |
| Audit Other Privilege Use Events                   |                 |
| Audit Sensitive Privilege Use                      |                 |
| System                                             |                 |
| Audit IPsec Driver                                 | YES     YES     |
| Audit Other System Events                          | YES     YES     |
| Audit Security State Change                        | YES     YES     |
| Audit Security System Extension                    | YES     YES     |
| Audit System Integrity                             | YES     YES     |
| Global Object Access Auditing                      |                 |
| Audit IPsec Driver                                 |                 |
| Audit Other System Events                          |                 |
| Audit Security State Change                        |                 |
| Audit Security System Extension                    |                 |
| Audit System Integrity                             |                 |


YES	Enable in general scenarios

NO	Do not enable in general scenarios

IF	Enable if needed for a specific scenario, or if a role or feature for which auditing is desired is installed on the machine

[Blank]	No recommendation

Source:
https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/audit-policy-recommendations