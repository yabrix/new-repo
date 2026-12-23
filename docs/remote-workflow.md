# Software Certification and Licensing

Software certification is a formal process that checks whether a software product meets defined technical, quality, security, or industry requirements. A certification can give customers evidence that a product has been assessed against a recognized standard.

Licensing describes the legal terms that control how software may be used, copied, changed, and distributed. A proprietary license usually limits access to the source code and restricts copying or modification. Open source licenses allow users to inspect or modify source code, while still setting conditions for use and redistribution.

Before using software, developers and organizations should read its license, follow attribution and redistribution requirements, and check whether third-party components have compatible licenses. Certification and licensing help users understand a product’s quality claims and the permissions attached to the software.

## Example commands

Show license files and related metadata in the current project:

```bash
ls
```

Search project files for license notices (Git Bash):

```bash
grep -R -n -i "license" . --exclude-dir=.git
```

## Sources

- [Open Source Initiative: Open Source Definition](https://opensource.org/osd)
- [GNU: Various Licenses and Comments about Them](https://www.gnu.org/licenses/license-list.html)
- [GitHub Docs: Licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)