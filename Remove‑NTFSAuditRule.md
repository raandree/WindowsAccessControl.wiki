## SYNOPSIS
Removes NTFS audit rules from files or directories.

## SYNTAX

### Rule (Default)
```
Remove-NTFSAuditRule -InputObject <PSObject> [-RemovalMode <String>] [-ThrottleLimit <Int32>] [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Path
```
Remove-NTFSAuditRule [-Path] <String[]> -Account <String> [-AccessRights <Object>] [-AuditFlags <AuditFlags>]
 [-AppliesTo <String>] [-RemovalMode <String>] [-ThrottleLimit <Int32>] [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### LiteralPath
```
Remove-NTFSAuditRule -LiteralPath <String[]> -Account <String> [-AccessRights <Object>]
 [-AuditFlags <AuditFlags>] [-AppliesTo <String>] [-RemovalMode <String>] [-ThrottleLimit <Int32>] [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### SecurityDescriptor
```
Remove-NTFSAuditRule -SecurityDescriptor <PSObject> -Account <String> [-AccessRights <Object>]
 [-AuditFlags <AuditFlags>] [-AppliesTo <String>] [-RemovalMode <String>] [-ThrottleLimit <Int32>] [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Removes an exact piped audit rule by default.
Path-based calls can
remove an exact rule, subtract rights, or purge an account from a SACL.

## EXAMPLES

### EXAMPLE 1
```
Get-NTFSAuditRule -LiteralPath C:\Data -ExcludeInherited | Remove-NTFSAuditRule
```

Removes each explicit audit rule returned for C:\Data.

## PARAMETERS

### -AccessRights
The rights used for Exact or Rights removal modes.
A raw access mask is
also accepted as a decimal number or a hexadecimal string, which is how
an entry carrying generic rights is removed.

```yaml
Type: Object
Parameter Sets: Path, LiteralPath, SecurityDescriptor
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Account
The account name or SID whose audit rule is removed.

```yaml
Type: String
Parameter Sets: Path, LiteralPath, SecurityDescriptor
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -AppliesTo
Selects inheritance and propagation flags matched by Exact mode.

```yaml
Type: String
Parameter Sets: Path, LiteralPath, SecurityDescriptor
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -AuditFlags
Selects the success or failure audit rule to remove.

```yaml
Type: AuditFlags
Parameter Sets: Path, LiteralPath, SecurityDescriptor
Aliases:
Accepted values: None, Success, Failure

Required: False
Position: Named
Default value: Success
Accept pipeline input: False
Accept wildcard characters: False
```

### -InputObject
An audit-rule object returned by Get-NTFSAuditRule with a target path.

```yaml
Type: PSObject
Parameter Sets: Rule
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -LiteralPath
One or more filesystem paths used exactly as supplied.

```yaml
Type: String[]
Parameter Sets: LiteralPath
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Returns the audit rule object representing the requested removal.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Path
One or more filesystem paths.
Wildcards are expanded by the FileSystem provider.

```yaml
Type: String[]
Parameter Sets: Path
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: True
```

### -RemovalMode
Exact removes an identical ACE, Rights subtracts rights, and All purges the account.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: Exact
Accept pipeline input: False
Accept wildcard characters: False
```

### -SecurityDescriptor
A WindowsAccessControl.SecurityDescriptor object returned by
Get-NTFSItemSecurityDescriptor with the Audit section loaded.
When
supplied, the removal is staged on the descriptor in memory and the
descriptor is returned; nothing is written until
Set-NTFSItemSecurityDescriptor persists it.

```yaml
Type: PSObject
Parameter Sets: SecurityDescriptor
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -ThrottleLimit
Limits concurrently processed canonical paths for path-based calls.
One requests deterministic sequential execution.
Piped rule objects
remain scalar.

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

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### WindowsAccessControl.AuditRule
### WindowsAccessControl.SecurityDescriptor
## OUTPUTS

### None
### WindowsAccessControl.AuditRule
### WindowsAccessControl.SecurityDescriptor
## NOTES

## RELATED LINKS




