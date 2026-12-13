# ledgerline-releases

Installers and update feed for Ledgerline, a desktop spreadsheet and
relational database for Windows. Download the latest installer from
[Releases](https://github.com/RobertWalterJ/ledgerline-releases/releases/latest).

Installed copies check `releases/latest/download/latest.json` for updates;
updates are signed and verified before they install.

The Build workflow in `.github/workflows/` builds each version from the
private source repository, tests it on Windows (install, engine self-test,
interface test, Microsoft Defender scan), and publishes it here only when
every check passes. The source code is not in this repository.
