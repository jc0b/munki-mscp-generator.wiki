Welcome to the munki-mscp-generator wiki!

This wiki contains information about configuring munki-mscp-generator, via its command-line flags and configuration file.

## Getting started

> [!IMPORTANT]
> Below assumes you have a copy of the macOS Security Compliance Project (mSCP) repository cloned at `~/macos_security`.

The *absolute minimum* amount of work required to generate guidance from a baseline is as follows:
* `python3 -m pip install -r requirements.txt`
* `./generate.py -f ~/macos_security -n cis_lvl2`

This will generate all of the Munki pkginfo for the `cis_lvl2` baseline, and place it in a directory named `munki` in your working directory.

## More
You can read more about the configuration options in:
* [Command-line Arguments](Command-line-Arguments)
* [Supported Configuration Keys](Supported-Configuration-Keys)

You can see example configurations [here](Example-Configurations).