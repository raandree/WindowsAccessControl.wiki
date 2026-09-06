## SYNOPSIS
Gets NTFS inheritance state for files and directories.

## SYNTAX

### Path (Default)
```
Get-NTFSItemInheritance [[-Path] <String[]>] [-Section <String>] [-ThrottleLimit <Int32>]
 [<CommonParameters>]
```

### LiteralPath
```
Get-NTFSItemInheritance -LiteralPath <String[]> [-Section <String>] [-ThrottleLimit <Int32>]
 [<CommonParameters>]
```

## DESCRIPTION
Reports whether access or audit rule inheritance is enabled, whether
each selected ACL is protected, and whether its ACE order is canonical.

## EXAMPLES

### EXAMPLE 1
```
Get-NTFSItemInheritance -LiteralPath C:\Data -Section Access
```

Reports the DACL inheritance and canonical-order state for C:\Data.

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

### -Section
Selects access inheritance, audit inheritance, or both.
Reading audit
inheritance can require SeSecurityPrivilege.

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

### WindowsAccessControl.Inheritance
## NOTES

## RELATED LINKS




