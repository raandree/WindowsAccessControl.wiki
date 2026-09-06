## SYNOPSIS
Gets portable NTFS security descriptors.

## SYNTAX

### Path (Default)
```
Get-NTFSItemSecurityDescriptor [[-Path] <String[]>] [-Sections <AccessControlSections>]
 [-ThrottleLimit <Int32>] [<CommonParameters>]
```

### LiteralPath
```
Get-NTFSItemSecurityDescriptor -LiteralPath <String[]> [-Sections <AccessControlSections>]
 [-ThrottleLimit <Int32>] [<CommonParameters>]
```

## DESCRIPTION
Returns selected security descriptor sections as SDDL together with
structured metadata and the native FileSecurity or DirectorySecurity object.
A junction, a symbolic link, or a volume mount point carries its own
descriptor and is reported as itself, not as its destination.

## EXAMPLES

### EXAMPLE 1
```
Get-ChildItem -LiteralPath C:\Data | Get-NTFSItemSecurityDescriptor -Sections Access
```

Gets a portable DACL descriptor for each child item in C:\Data.

## PARAMETERS

### -LiteralPath
One or more filesystem paths used exactly as supplied.
FileSystem
objects bind to this parameter through their PSPath property.

```yaml
Type: String[]
Parameter Sets: LiteralPath
Aliases: PSPath

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Path
One or more filesystem paths.
Wildcards are expanded by the FileSystem
provider, and path strings can be supplied through the pipeline.

```yaml
Type: String[]
Parameter Sets: Path
Aliases: FullName

Required: False
Position: 1
Default value: .
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: True
```

### -Sections
Selects owner, primary group, DACL, SACL, or any combination to return.
Reading the Audit section can require SeSecurityPrivilege.

```yaml
Type: AccessControlSections
Parameter Sets: (All)
Aliases:
Accepted values: None, Audit, Access, Owner, Group, All

Required: False
Position: Named
Default value: Access, Owner, Group
Accept pipeline input: False
Accept wildcard characters: False
```

### -ThrottleLimit
Limits concurrently processed canonical paths.
One requests
deterministic sequential execution.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: [Math]::Max(1, [Math]::Min(8, [Environment]::ProcessorCount))
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.String
### System.IO.FileSystemInfo
## OUTPUTS

### WindowsAccessControl.SecurityDescriptor
## NOTES

## RELATED LINKS




