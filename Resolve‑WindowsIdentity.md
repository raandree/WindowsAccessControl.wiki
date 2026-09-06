## SYNOPSIS
Resolves Windows account names and security identifiers.

## SYNTAX

```
Resolve-WindowsIdentity [-Identity] <Object[]> [<CommonParameters>]
```

## DESCRIPTION
Converts account names or SID strings into structured identity objects
containing both forms where Windows can translate them.
A valid but
orphaned SID is returned with IsResolved set to false.

## EXAMPLES

### EXAMPLE 1
```
'BUILTIN\Users', 'S-1-1-0' | Resolve-WindowsIdentity
```

Resolves the built-in Users and Everyone identities.

## PARAMETERS

### -Identity
One or more account names, identity references, or SID strings to
resolve.
Values can be supplied through the pipeline.

```yaml
Type: Object[]
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.String
### System.Security.Principal.IdentityReference
## OUTPUTS

### WindowsAccessControl.Identity
## NOTES

## RELATED LINKS




