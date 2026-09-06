## SYNOPSIS
Gets typed access rules from local registered-task DACLs.

## SYNTAX

```
Get-ScheduledTaskAccessRule [-TaskPath] <Object[]> -TaskName <String> [-Account <Object[]>] [-ExcludeInherited]
 [-ExcludeExplicit] [-ThrottleLimit <Int32>] [<CommonParameters>]
```

## DESCRIPTION
Resolves a task by its canonical local parent folder and leaf name,
reads its DACL through the in-box Task Scheduler COM API, and emits
exact typed access rules with Task Scheduler rights.

## EXAMPLES

### EXAMPLE 1
```
Get-ScheduledTaskAccessRule -TaskPath '\Operations' -TaskName 'Cleanup'
```

Gets every access rule on the local Cleanup task.

## PARAMETERS

### -Account
Filters results by account names, SIDs, identity references, or module identities.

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

### -ExcludeExplicit
Excludes ACEs defined directly on the registered task.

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

### -ExcludeInherited
Excludes ACEs inherited from the parent task folder.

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

### -TaskName
The exact leaf name of the registered task in each supplied folder.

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

### -TaskPath
One or more absolute local Task Scheduler parent-folder paths.

```yaml
Type: Object[]
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -ThrottleLimit
Limits concurrently processed canonical task targets from 1 to 64.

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

### WindowsAccessControl.ScheduledTaskAccessRule
## NOTES

## RELATED LINKS




