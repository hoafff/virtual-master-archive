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

The initial archive-2026-12-02 release contains the two APKS files. The workspace-2026-12-02 release below additionally preserves source code, separate APK files and local work directories.

<!-- archive:virtualmaster:begin -->
## virtualmaster

Release: https://github.com/hoafff/virtual-master-archive/releases/tag/workspace-2026-12-02

Archive: `virtualmaster-2026-12-02.tar.zst`
SHA-256: `45fa9d14bdfbb1a871d9928bd6adb4afd4ac438521e740ddde27bcc76453355a`

Archived paths, relative to `/home/hoaff`:

- `Documents/ChatGPT/brocook/work/virtual-master-r2`
- `Documents/ChatGPT/brocook/outputs/VirtualMaster-3.2.91-noads`
- `Documents/ChatGPT/brocook/outputs/VirtualMaster-3.2.91-noads-r2`

The archive includes hidden files, Git data inside these paths, file permissions, ACLs, extended attributes and symbolic links.
External targets of symbolic links are not copied. All file contents were checked against the embedded manifest before upload.

Download and verify:

    gh release download workspace-2026-12-02 --repo hoafff/virtual-master-archive --pattern 'virtualmaster-2026-12-02.tar.zst*'
    sha256sum -c virtualmaster-2026-12-02.tar.zst.sha256

Restore into a review directory:

    mkdir -p restored
    tar --zstd --acls --xattrs -xpf virtualmaster-2026-12-02.tar.zst -C restored

<!-- archive:virtualmaster:end -->
