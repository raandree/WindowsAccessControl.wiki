## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Sections** | Key | WindowsSecurityDescriptorSection | The security descriptor sections this resource owns. Only these sections are compared and written. | `Owner`, `Group`, `Access`, `Audit`, `All` |
| **Sddl** | Required | System.String | The desired security descriptor for the selected sections, in SDDL form. Capture it from Get-ServiceSecurityDescriptor -ServiceControlManager. | |
| **Reasons** | Read | WindowsAccessControlDscReason[] | Returns why the resource is not in the desired state. Not configurable. | |

## Description

Compares the selected sections of the Service Control Manager security
descriptor against the desired SDDL and rewrites only those sections.
The Service Control Manager is a single node-wide object, so declare at
most one instance of this resource per node.


