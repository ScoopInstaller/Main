# Scoop Main [![Tests](https://github.com/ScoopInstaller/Main/actions/workflows/ci.yml/badge.svg)](https://github.com/ScoopInstaller/Main/actions/workflows/ci.yml) [![Excavator](https://github.com/ScoopInstaller/Main/actions/workflows/excavator.yml/badge.svg)](https://github.com/ScoopInstaller/Main/actions/workflows/excavator.yml)

Core manifests for [Scoop](https://scoop.sh), the Windows command-line installer. For manifests that fit the [Main criteria](https://github.com/ScoopInstaller/Scoop/wiki/Criteria-for-including-apps-in-the-main-bucket).

Main criteria
---------------------------------

For a manifest to be included in the Main bucket, the application must meet **all** of the following essential criteria:

- a reasonably well-known and widely used developer tool (e.g. if it's a GitHub project, it should have at least 500 stars or 150 forks)
- the latest stable version of the program
- the full version, i.e. not a trial version
- a fairly standard install (e.g. uses a version-specific download URL, no elaborate pre/post-install scripts)
- a non-GUI tool

How do I install these manifests?
---------------------------------

Just do `scoop install <manifest>`. This is the default bucket for Scoop and is added by default.

How do I contribute new manifests?
----------------------------------

To make a new manifest contribution, please read the [Contributing Guide](https://github.com/ScoopInstaller/.github/blob/main/.github/CONTRIBUTING.md).
