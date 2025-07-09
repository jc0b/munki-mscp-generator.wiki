`munki-mscp-generator` supports the following command-line arguments:

|	Argument	| Default Value | Description	|
|-----------------------|--------|----------------------|
| `--baseline-path`, `-b` | n/a | Optional flag. Path to your baseline file. |
| `--baseline-name`, `-n` | n/a | Optional flag. Name of your baseline file (with or without the extension). Will be ignored if path is set with `--baseline-path`. When set in combination with `--folder`, `munki-mscp-generator` will attempt to find a match within that folders `baselines` directory. If `--folder` is not set, `munki-mscp-generator` will attempt to find a match in the `baselines` folder of the current directory. If no such folder exists, it will search for a match in the current directory. |
| `--custom`, `-c` | n/a | Optional flag. Path to a directory containing your `custom` rules and Organizationally Defined Values (ODVs). |
| `--rules`, `-r` | n/a | Optional flag. Path to a directory containing rules. This flag can be pointed at a copy of the macOS Security Compliance repository (or one structured just like it), and will navigate to the relevant `rules` folder. |
| `--folder`, `-f` | n/a | Optional flag. Path to a copy of the macOS Security Compliance repository (or one structured just like it). Provides a source for baselines, rules, and customs, if these are not given directly with their own flags. |
| `--config`, `-y` | `$PWD/config.yaml` | Optional flag. Specifies a path to a YAML config file for `munki-mscp-generator`. Example configuration files can be found [here](Example-Configurations). |
| `--config-profile-list-file` | n/a | Optional path to the file where munki items will write to if their fix can only be implemented by a configuration profile. Specifying a file path here will override a file given in the configuration yaml file. If no file is set no Munki items will be generated for these rules. |
| `--munki`, `-m` | `$PWD/munki` | Optional flag. Specifies a directory within which the pkginfo files should be created. If this directory does not exist, it will be created.|
| `--prefix` | n/a | Optional flag. Specifies a prefix string to be appended to the beginning of the Munki item (file)name. If used at the same time as the `prefix` configuration key, both prefixes will be used and the prefix configured here will appear first. |
| `--suffix` | n/a | Optional flag. Specifies a suffix string to be appended to the end of the Munki item (file)name. If used at the same time as the `suffix` configuration key, both suffixes will be used and the suffix configured here will appear last. |
| `--version`, `-v` | n/a | Optional flag. Specifies the version to be set in every Munki item, and appended to the filename of every generated munki item. The version string appended to the filename will be appended _after_ any suffixes. If set at the same time as the `version` configuration key, only this flag will be used. |
| `--separate`, `-s` | false | Optional flag. If set, will break the audit and fix scripts up into the `installcheck_script` and `preinstall_script` fields in the Munki item. |
| `--markdown` | `$PWD/munki-mscp-generation-summary.md` | Optional flag. Specifies the file name to print markdown summary of how the rules were processed by this script to. |

Default behaviours:

If no baseline path is specified, `munki-mscp-generator` will attempt to find the baseline file. If `--baseline-name` is set, `munki-mscp-generator` will attempt to find a match firstly within the `--folder`'s `baselines` folder, then in current directory's `baselines` folder and finally in the current directory itself. The first found match is used. If no `--baseline-name` is set, `munki-mscp-generator` will attempt to find a `baselines` folder in the `--folder` directory, or the current directory's `baselines` folder. If such a folder is found and contains only one `.yaml` or `.yml` file, this is used as the baseline. If these folders are empty, or no such folder can be found `munki-mscp-generator` will generate a munki item for every rule it finds.

If `--custom` and `--rules` is not set, the `custom` and `rules` folders will be searched for in the `--folder` directory if set, and otherwise in the current directory. The rules folder must be found for `munki-mscp-generator` to run. 
