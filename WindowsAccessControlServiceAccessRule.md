## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **AccessControlType** | Key | System.Security.AccessControl.AccessControlType | Whether the entry is an allow or a deny entry. | `Allow`, `Deny` |
| **Account** | Key | System.String | The principal the rule applies to. An alias is normalized by security identifier, so any spelling that resolves to the same principal matches. | |
| **Name** | Key | System.String | The service name, not the display name. | |
| **ServiceRights** | Key | WindowsServiceRights | The exact service rights the entry grants or denies. | `QueryConfig`, `ChangeConfig`, `QueryStatus`, `EnumerateDependents`, `Start`, `Stop`, `PauseContinue`, `Interrogate`, `UserDefinedControl`, `Delete`, `ReadControl`, `WriteDac`, `WriteOwner`, `AllAccess`, `Synchronize`, `AccessSystemSecurity`, `GenericAll`, `GenericExecute`, `GenericWrite`, `GenericRead` |
| **Ensure** | Write | WindowsAccessControlDscEnsure | Whether the exact entry must be present or absent. Defaults to Present. | `Absent`, `Present` |
| **Reasons** | Read | WindowsAccessControlDscReason[] | Returns why the resource is not in the desired state. Not configurable. | |

## Description

The composite key identifies exactly one explicit access control entry
on a service by service name, account, rights, and qualifier. Absent
removes every duplicate of that exact entry without purging unrelated
rights or the opposite qualifier.


