`munki-mscp-generator` supports the following command-line arguments:

|	Argument	| Default Value | Description	|
|-----------------------|--------|----------------------|
| `--baseline-path`, `-b` | n/a | Optional flag. Path to your baseline file. |
| `--baseline-name`, `-n` | n/a | Optional flag. Name of your baseline file (with or without the extension). When set in combination with `--folder`, `munki-mscp-generator` will attempt to find a match within that folders `baselines` directory. |
| `--custom`, `-c` | n/a | Optional flag. Path to a directory containing your `custom` rules and Organizationally Defined Values (ODVs). |
| `--rules`, `-r` | n/a | Optional flag. Path to a directory containing rules. |
| `--folder`, `-f` | n/a | Optional flag. Path to a copy of the macOS Security Compliance repository (or one structured just like it). Provides a source for baselines, rules, and more. |
| `--config`, `-y` | `$PWD/config.yaml` | Optional flag. Specifies a path to a YAML config file for `munki-mscp-generator`. Example configuration files can be found [here](Example-Configurations) |
| `--munki`, `-m` | `$PWD/munki` | Optional flag. Specifies a directory within which the pkginfo files should be created. If this directory does not exist, it will be created. |
| `--prefix` | n/a | Optional flag. Specifies a prefix string to be appended to the beginning of the Munki item (file)name. If used at the same time as the `prefix` configuration key, both prefixes will be used. The prefix configured here will appear first. |
| `--suffix` | n/a | Optional flag. Specifies a suffix string to be appended to the end of the Munki item (file)name. If used at the same time as the `suffix` configuration key, both suffixes will be used. The suffix configured here will appear last. |
| `--version`, `-v` | n/a | Optional flag. Specifies the version to be set in every Munki item, and appended to the filename of every generated munki item. The version string appended to the filename will be appended _after_ any suffixes. If set at the same time as the `version` configuration key, this flag will be used. |
| `--separate`, `-s` | false | Optional flag. If set, will break the audit and fix scripts up into the `installcheck_script` and `preinstall_script` fields in the Munki item. |
| `--markdown` | `$PWD/munki-mscp-generation-summary.md` | Optional flag. Specifies the file name to print markdown summary of how the rules were processed by this script to. |

