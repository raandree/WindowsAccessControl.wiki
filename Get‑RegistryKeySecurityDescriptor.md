## SYNOPSIS
Gets selected security descriptor sections from local registry keys.

## SYNTAX

```
Get-RegistryKeySecurityDescriptor [-Path] <Object[]> [-RegistryView <WindowsRegistryView>]
 [-Sections <WindowsSecurityDescriptorSection>] [-ThrottleLimit <Int32>] 
 [<CommonParameters>]
```

## DESCRIPTION
Resolves local registry provider or native key paths, reads only the
selected owner, group, DACL, or SACL sections, and emits portable SDDL
with the original binary descriptor.
A registry symbolic link is
followed, so the descriptor is the one of the key the link names.

## EXAMPLES

### EXAMPLE 1
```
Get-Item HKCU:\Software | Get-RegistryKeySecurityDescriptor
```

Gets all security descriptor sections for the Software key.

## PARAMETERS

### -Path
One or more local registry key paths or RegistryKey objects supplied
directly or through the pipeline.

```yaml
Type: Object[]
Parameter Sets: (All)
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

### -Sections
Selects owner, group, access, audit, or any combination to retrieve.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.String
### Microsoft.Win32.RegistryKey
## OUTPUTS

### WindowsAccessControl.RegistryKeySecurityDescriptor
## NOTES

## RELATED LINKS




