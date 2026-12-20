**English** · [Español](Code-signing-policy-es)

# Code signing policy

CyberWall is not signed yet. No app in the CyberGems suite currently qualifies for free open-source signing and no code-signing certificate has been obtained. If the project receives donations, they would go toward acquiring one.

## What is signed

No files are code signed today. The table below lists the files that would be signed if signing is ever introduced:

| File | Description |
|---|---|
| `CyberWall.exe` | Application |
| `CyberWall.Service.exe` | Background service |
| `CyberWall-Setup-vX.Y.Z.exe` | Inno Setup installer |

The portable archive would contain the same signed application and service binaries.

## Team roles

- **Committers and reviewers:** [CyberGems](https://github.com/CyberGems), owner and sole maintainer of the repository.
- **Approvers:** [CyberGems](https://github.com/CyberGems).

Releases are built by GitHub Actions from a tag in [CyberGems/CyberWall](https://github.com/CyberGems/CyberWall). The approver creates the tag. No signing request exists today because signing is not active. If it is introduced, no binary would be signed from a developer machine or from untagged code.

## Signing order

The installer embeds the published files, so the order matters:

1. GitHub Actions builds and tests the tagged commit.
2. `CyberWall.exe` and `CyberWall.Service.exe` are signed.
3. The installer is compiled from the signed binaries and then signed.
4. The portable archive is packaged from the signed binaries.
5. The release publishes the signed files together with their SHA256.

## Artifact metadata

If signing is introduced, signed binaries would declare the product name `CyberWall` and the product version from `Directory.Build.props`. SignPath would enforce these attributes through metadata restrictions, and the release pipeline would fail when they do not match.

## Privacy policy

The project's privacy policy is the CyberGems [Privacy](https://cybergems.org/privacy) page. In addition, this program will not transfer any information to other networked systems unless specifically requested by the user or the person installing or operating it.

CyberWall has no accounts, no analytics, no crash reporting and no usage data sent off your PC. Its speed graphs and activity indicators are local metrics read from your PC. It contacts the network only for these features:

- **Update checks:** `api.github.com` (the public GitHub Releases API), enabled by default and can be turned off in *Settings*.
- **Country flags:** a public IP-to-country table downloaded from the jsDelivr or unpkg CDN. Only the public IP addresses already shown in the connection lists are looked up, locally against that table.
- **Connection status:** reachability probes to `msftconnecttest.com`, `google.com` and `1.1.1.1`, used by the online indicator.
- **Star:** an authenticated `github.com` request through your GitHub CLI session when you press Star in About, More or the tray menu. If the CLI is unavailable, the repository page opens in your browser.
- **Update download:** a `github.com` download from the release you accept when you choose Update now.

Beyond ordinary HTTP request metadata (source IP and the `CyberWall` user agent), no information about you or your system is transmitted, and the project does not collect or store any of it. Update packages are downloaded from GitHub Releases only when the user accepts an update.

### Privacy policy

The full per-app statement, including the list of automatic connections and how to disable them, is in [PRIVACY.md](https://github.com/CyberGems/CyberWall/blob/master/PRIVACY.md). The suite-wide statement is at [cybergems.org/privacy](https://cybergems.org/privacy).

## Verification

```powershell
Get-AuthenticodeSignature .\CyberWall-Setup-vX.Y.Z.exe | Format-List Status, SignerCertificate
```

A signed build would report `Status: Valid`, a signer certificate issued to SignPath Foundation, and a timestamp counter-signature. Every release publishes the SHA256 of each file so downloads can be verified independently today.

## Current status

CyberWall does not currently meet the requirements for free open-source signing. Every release published so far is unsigned and relies on the SHA256 published in the release notes; the antivirus and SmartScreen warnings caused by that are documented in [Installation & Setup](Installation-and-Setup).

