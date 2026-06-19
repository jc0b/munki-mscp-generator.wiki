Welcome to the munki-mscp-generator wiki!

This wiki contains information about configuring `munki-mscp-generator`, via its command-line flags and configuration file.

## Getting started

> [!IMPORTANT]
> Below assumes you have your baseline file at `./my-baseline.yaml`.

The *absolute minimum* amount of work required to generate guidance from a baseline is shown below, using both the locally-cloned mSCP repo, and the `mscp` Python library.

Both of these examples will generate all the Munki pkginfo for the scripted check/fix pairs in your provided baseline, and place it in a directory named `munki` in your working directory.

### Locally-cloned mSCP repo
You can clone the mSCP to your local machine:
* `git clone git@github.com:usnistgov/macos_security.git`
* `python3 -m pip install -r requirements.txt -r ./macos_security/requirements.txt`
* `./generate.py -b ./my-baseline.yaml -m ./macos_security`

### `mscp` library installed via `pip`
You can also use the mSCP as a Python library, installed with the following `pip` command:
```commandline
pip install git+https://github.com/usnistgov/macos_security
```

Once the library is installed, you can run `munki-mscp-generator` like so:
* `python3 -m pip install -r requirements.txt`
* `./generate.py -b ./my-baseline.yaml`

## More
You can read more about the configuration options in:
* [Command-line Arguments](Command-line-Arguments)
* [Supported Configuration Keys](Supported-Configuration-Keys)

You can see example configurations [here](Example-Configurations).