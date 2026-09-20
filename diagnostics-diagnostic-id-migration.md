<!-- Generated from RonSijm.AnaalIJzer repository docs. Do not edit in the wiki; edit docs/ and let the publish-wiki workflow sync it. -->

## Diagnostic ID migration

Version `0.4.0` replaces chronological IDs such as `ARCH001` with semantic IDs in the form `ARCH_<CONCERN>_<REASON>`. The concern identifies the policy family; the three-digit reason has the same meaning across families. For example, `_001` means that an observed item is not allowed, while `_006` means a cycle.

This is an intentional pre-1.0 breaking change. AnaalIJzer does not emit duplicate legacy diagnostics or aliases. Update warning suppressions, `.editorconfig` entries, `NoWarn`, rulesets, SARIF baselines, CI filters, and documentation that names an old ID.

### Mapping

| Old ID | New ID | Meaning |
| --- | --- | --- |
| `ARCH001` | `ARCH_DEP_001` | Dependency is not allowed |
| `ARCH002` | `ARCH_DEP_002` | Required dependency classification is missing |
| `ARCH003` | `ARCH_TYPE_001` | Type is not allowed |
| `ARCH004` | `ARCH_DEP_004` | Dependency uses the reverse direction |
| `ARCH005` | `ARCH_DEP_005` | Dependency stays within a prohibited peer scope |
| `ARCH006` | `ARCH_CONF_003` | Configuration definition is invalid |
| `ARCH007` | `ARCH_CONF_006` | Configured dependency graph contains a cycle |
| `ARCH008` | `ARCH_NAME_008` | Declaration name does not match the configured shape |
| `ARCH009` | `ARCH_API_001` | API exposure is not allowed |
| `ARCH010` | `ARCH_PROJ_001` | Project reference is not allowed |
| `ARCH011` | `ARCH_PKG_001` | Package reference is not allowed |
| `ARCH012` | `ARCH_VIS_001` | Visibility is not allowed |
| `ARCH013` | `ARCH_CONT_008` | Contract shape does not match |
| `ARCH014` | `ARCH_API_010` | API exposes a forbidden type transitively |
| `ARCH015` | `ARCH_SRC_007` | Source declaration is outside its boundary |
| `ARCH016` | `ARCH_BOUND_007` | Dependency enters through the wrong boundary |
| `ARCH017` | `ARCH_EXC_009` | Exception needs review |
| `ARCH018` | `ARCH_DEP_006` | Observed dependency graph contains a cycle |
| `ARCH019` | `ARCH_INH_001` | Inheritance is not allowed |
| `ARCH020` | `ARCH_RET_001` | Return value is not allowed |
| `ARCH021` | `ARCH_OPER_001` | Operation is not allowed |
| `ARCH022` | `ARCH_OPER_002`, `ARCH_OPER_011`, or `ARCH_OPER_012` | Required operation missing, cardinality, or ordering |
| `ARCH023` | `ARCH_OPCT_001`, `ARCH_OPCT_002`, or `ARCH_OPCT_008` | Participant not allowed, required participant missing, or contract shape mismatch |
| `ARCH024` | `ARCH_ASSM_001` | Assembly attribute is not allowed |
| `ARCH025` | `ARCH_NS_007` | Namespace crosses a configured hierarchy boundary |
| `TOPO001` | `ARCH_SOL_001` | Solution reference is not allowed |
| `TOPO002` | `ARCH_SOL_006` | Solution graph contains a cycle |

`ARCH022` and `ARCH023` require a deliberate choice because each old umbrella diagnostic represented several different failures. Use the concrete diagnostic emitted by the new analyzer rather than suppressing every possible replacement.

### Suppression examples

Update source pragmas:

```csharp
#pragma warning disable ARCH_DEP_001
```

Update `.editorconfig` keys:

```ini
dotnet_diagnostic.ARCH_DEP_001.severity = none
```

Update project-level `NoWarn` values:

```xml
<PropertyGroup>
  <NoWarn>$(NoWarn);ARCH_DEP_001</NoWarn>
</PropertyGroup>
```

### Find affected files with Arse

Arse can scan a project or solution directory and write a read-only migration report:

```cmd
arse migrate-diagnostic-ids --solution MyApplication.slnx --output diagnostic-id-migration.md --force
```

The command scans common source, project, build, ruleset, configuration, script, and Markdown files while ignoring generated `bin`, `obj`, `.git`, and artifact directories. It reports exact file and line locations. It never rewrites files; one-to-many mappings need human review, and even direct replacements should be reviewed alongside the updated analyzer output.

