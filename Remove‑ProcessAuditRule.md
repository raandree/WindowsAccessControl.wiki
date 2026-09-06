## SYNOPSIS
Removes an exact audit rule from a pinned live process.

## SYNTAX

```
Remove-ProcessAuditRule [-InputObject] <PSObject> [-PassThru] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Accepts a path-bound process audit rule, revalidates its instance,
removes the matching explicit SACL ACE only, and preserves unrelated entries.

## EXAMPLES

### EXAMPLE 1
```
Get-ProcessAuditRule -ProcessId $PID -Account Everyone | Remove-ProcessAuditRule -WhatIf
```

Previews exact removal of the selected current-process audit rule.

## PARAMETERS

### -InputObject
A path-bound rule returned by Get-ProcessAuditRule.

```yaml
Type: PSObject
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -PassThru
Returns the removed audit rule after successful persistence.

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

### WindowsAccessControl.ProcessAuditRule
## OUTPUTS

### None
### WindowsAccessControl.ProcessAuditRule
## NOTES

## RELATED LINKS




