You can configure some of the behaviour of `munki-mscp-generator` with a YAML-formatted configuration file. By default, `munki-mscp-generator` will look for a configuration file named `config.yaml` in the current working directory, and failing this uses hard coded defaults. You can alternatively use the `-y` or `--config` flag to pass the path to a configuration file.

## Top-level keys
|	Name	| Type | Required | Description	|
|-----------|------|----------------|-------------|
| `fields_from_rule` | dict | no | Maps fields in the mSCP rule to fields in the Munki pkginfo. Useful for populating the pkginfo. The Munki `name` field is always mapped to the rule `id` field. If the specified field does not exist in the rule, the Munki pkginfo key will not be created. |
| `static_fields` | dict | no | Specifies values to set in the generated Munki pkginfo. Useful for fields that should be common across all generated Munki items. |
| `metadata` | dict | no | Specifies values to set in the `_metadata` dict in the generated Munki pkginfo. Using the special value "today" will set the value of the specified key to be the timestamp of the `munki-mscp-generator` run. If unset, the `_metadata` dict will not be created. |
| `odv_default` | string | no | Specifies the default Organization Defined Value (ODV) to use for rules, if otherwise unspecified by your custom ODVs. If unset, will default to the value of `parent_values` in your baseline. |
| `odv_level` | dict | no | Specifies deviations from `odv_default`. Each key of this dict should be an ODV level, with a list of rules to apply it to as the value. |
| `prefix` | string | no | Specifies a prefix string to be appended to the beginning of the Munki item (file)name. If used at the same time as the `--prefix` command-line flag, both prefixes will be used. The prefix configured here will appear last. |
| `suffix` | string | no | Specifies a suffix string to be appended to the end of the Munki item (file)name. If used at the same time as the `--suffix` command-line flag, both suffixes will be used. The suffix configured here will appear first. Note that if a `version` is set, the version will be appended _after_ the suffix(es). |
| `version` | string/int/float | no | Specifies a version to use for the generated Munki items. Will be cast to a string in the generated pkginfo files. If used in conjunction with the `--version` command-line flag, the value provided with the flag will take precedence. |
| `delimiter` | string | no | Specifies a delimiter to use for Munki item (file)names. e.g. a rule may be named `audit-folder-group-configure`. Each hyphen is considered a delimiter, and the character used may be configured. |
