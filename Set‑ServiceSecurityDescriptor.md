## SYNOPSIS
Sets selected security descriptor sections on local services or the SCM.

## SYNTAX

### Service (Default)
```
Set-ServiceSecurityDescriptor [-Name] <Object[]> -Sddl <String> [-Sections <WindowsSecurityDescriptorSection>]
 [-ThrottleLimit <Int32>] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### ServiceControlManager
```
Set-ServiceSecurityDescriptor [-ServiceControlManager] -Sddl <String>
 [-Sections <WindowsSecurityDescriptorSection>] [-ThrottleLimit <Int32>] [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Parses SDDL as data and persists only selected sections to local named
services or the explicit local Service Control Manager target.

## EXAMPLES

### EXAMPLE 1
```
Set-ServiceSecurityDescriptor -Name BITS -Sddl 'D:(A;;CC;;;WD)' -Sections Access -WhatIf
```

Previews replacing only the BITS service DACL.

## PARAMETERS

### -Name
One or more local service names, ServiceController objects, or module outputs.

```yaml
Type: Object[]
Parameter Sets: Service
Aliases: ServiceName

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -PassThru
Returns the stored selected descriptor sections after persistence.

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

### -Sddl
A structurally valid SDDL document containing every selected section.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sections
Selects the descriptor sections to persist from the SDDL document.

```yaml
Type: WindowsSecurityDescriptorSection
Parameter Sets: (All)
Aliases:
Accepted values: Owner, Group, Access, Audit, All

Required: False
Position: Named
Default value: All
Accept pipeline input: False
Accept wildcard characters: False
```

### -ServiceControlManager
Selects the local Service Control Manager instead of a named service.

```yaml
Type: SwitchParameter
Parameter Sets: ServiceControlManager
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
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
### System.ServiceProcess.ServiceController
## OUTPUTS

### None
### WindowsAccessControl.ServiceSecurityDescriptor
### WindowsAccessControl.ServiceControlManagerSecurityDescriptor
## NOTES

## RELATED LINKS




