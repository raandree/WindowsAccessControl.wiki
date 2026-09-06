## SYNOPSIS
Gets the DACL security descriptor from local SMB shares.

## SYNTAX

```
Get-SmbShareSecurityDescriptor [-Name] <Object[]> [-ThrottleLimit <Int32>] 
 [<CommonParameters>]
```

## DESCRIPTION
Resolves unqualified ordinary local share names and returns their DACL
as portable SDDL plus the exact binary and native descriptor forms.

## EXAMPLES

### EXAMPLE 1
```
Get-SmbShareSecurityDescriptor -Name 'Data$'
```

Gets the DACL descriptor for the local hidden Data share.

## PARAMETERS

### -Name
One or more unqualified local SMB share names.

```yaml
Type: Object[]
Parameter Sets: (All)
Aliases: ShareName

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -ThrottleLimit
Limits concurrently processed canonical share targets from 1 through 64.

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
## OUTPUTS

### WindowsAccessControl.SmbShareSecurityDescriptor
## NOTES

## RELATED LINKS




