## SYNOPSIS
Clears selected explicit audit rules from local registry keys.

## SYNTAX

### SecurityDescriptor (Default)
```
Clear-RegistryKeyAuditRule -SecurityDescriptor <PSObject> [-Account <Object[]>]
 [-RegistryView <WindowsRegistryView>] [-ThrottleLimit <Int32>] [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Path
```
Clear-RegistryKeyAuditRule [-Path] <Object[]> [-Account <Object[]>] [-RegistryView <WindowsRegistryView>]
 [-ThrottleLimit <Int32>] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Removes explicit registry SACL entries for selected accounts, or every
explicit audit rule when Account is omitted, without changing inherited ACEs.

## EXAMPLES

### EXAMPLE 1
```
Clear-RegistryKeyAuditRule -Path HKCU:\Software -Account Everyone -WhatIf
```

Previews removing explicit Everyone audit rules.

## PARAMETERS

### -Account
Optional account names or SIDs whose explicit audit rules are removed.

```yaml
Type: Object[]
Parameter Sets: (All)
Aliases: IdentityReference, ID

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Returns the rules selected for removal after successful persistence.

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
One or more local registry key paths or RegistryKey pipeline objects.

```yaml
Type: Object[]
Parameter Sets: Path
Aliases: PSPath

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -RegistryView
Selects the default, 32-bit, or 64-bit registry view explicitly.

```yaml
Type: WindowsRegistryView
Parameter Sets: (All)
Aliases:
Accepted values: Default, Registry32, Registry64

Required: False
Position: Named
Default value: Default
Accept pipeline input: False
Accept wildcard characters: False
```

### -SecurityDescriptor
A WindowsAccessControl.RegistryKeySecurityDescriptor object returned by
Get-RegistryKeySecurityDescriptor with the Audit section loaded.
When
supplied, the selected explicit rules are cleared on the descriptor in
memory and the descriptor is returned; nothing is written until
Set-RegistryKeySecurityDescriptor persists it.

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
Limits concurrently processed canonical targets.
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

### System.String
### Microsoft.Win32.RegistryKey
### WindowsAccessControl.RegistryKeySecurityDescriptor
## OUTPUTS

### None
### WindowsAccessControl.RegistryKeyAuditRule
### WindowsAccessControl.RegistryKeySecurityDescriptor
## NOTES

## RELATED LINKS




