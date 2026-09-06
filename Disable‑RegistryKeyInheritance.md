## SYNOPSIS
Disables access or audit inheritance on local registry keys.

## SYNTAX

### SecurityDescriptor (Default)
```
Disable-RegistryKeyInheritance -SecurityDescriptor <PSObject> [-Section <String>]
 [-PreserveInherited <Boolean>] [-RegistryView <WindowsRegistryView>] [-ThrottleLimit <Int32>] [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Path
```
Disable-RegistryKeyInheritance [-Path] <Object[]> [-Section <String>] [-PreserveInherited <Boolean>]
 [-RegistryView <WindowsRegistryView>] [-ThrottleLimit <Int32>] [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Protects selected registry ACLs from parent changes and preserves
inherited ACEs as explicit entries by default before section-scoped persistence.

## EXAMPLES

### EXAMPLE 1
```
Disable-RegistryKeyInheritance -Path HKCU:\Software -Section Access -WhatIf
```

Previews protecting the Software key DACL.

## PARAMETERS

### -PassThru
Returns the updated registry inheritance state after persistence.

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

### -PreserveInherited
Converts inherited ACEs to explicit entries when true or discards them when false.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: True
Accept pipeline input: False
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

### -Section
Selects access inheritance, audit inheritance, or both ACLs.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: Access
Accept pipeline input: False
Accept wildcard characters: False
```

### -SecurityDescriptor
A WindowsAccessControl.RegistryKeySecurityDescriptor object returned by
Get-RegistryKeySecurityDescriptor with the selected sections loaded.
When supplied, inheritance is disabled on the descriptor in memory and
the descriptor is returned; nothing is written until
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
### WindowsAccessControl.RegistryKeyInheritance
### WindowsAccessControl.RegistryKeySecurityDescriptor
## NOTES

## RELATED LINKS




