# VirtualMaster archive

Private archive of the two original VirtualMaster 3.2.91 APKS packages.
The binary packages are stored as GitHub Release assets.
This archive preserves the original files without rebuilding or modifying them.

Release: archive-2026-12-02

| File | Size (bytes) | SHA-256 |
| --- | ---: | --- |
| VirtualMaster-3.2.91-noads.apks | 472180106 | dc938fcab90310bcf8e80885d33d160ee2e367f9d07c1e499c4a342f781319b5 |
| VirtualMaster-3.2.91-noads-r2.apks | 472278546 | f6b063687ddc143987ede58f6cae7d9f1c215c8975281dd39df89e8940d3a3c6 |

## Download and verify

Sign in to GitHub CLI with an account that can access this private repository, then run:

    gh release download archive-2026-12-02 --repo hoafff/virtual-master-archive
    sha256sum -c SHA256SUMS.txt

The two APKS files are the archive scope. Source code, separate APK files and local work directories are not included.
