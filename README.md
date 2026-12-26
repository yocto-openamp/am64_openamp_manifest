# am64_openamp_manifest

`repo` manifest for the OpenAMP evaluation on the PHYTEC phyCORE-AM64x.
Documentation: https://github.com/yocto-openamp/am64_openamp

| File | Content |
|---|---|
| `default.xml` | The manifest: PHYTEC BSP-Yocto-Ampliphy-AM64x-PD26.1.0 plus `meta-productxy` |
| `upstream/BSP-Yocto-Ampliphy-AM64x-PD26.1.0.xml` | Unchanged copy from `git://git.phytec.de/phy2octo`, branch `am64x` |
| `releasenotes/BSP-Yocto-Ampliphy-AM64x-PD26.1.0` | PHYTEC release notes, `tools/init` copies them to `ReleaseNotes` |

```bash
repo init -u https://github.com/yocto-openamp/am64_openamp_manifest.git -b main \
          --repo-url=https://git.phytec.de/git/git-repo --repo-branch=stable
repo sync
```

## Upgrade to a new BSP release

1. Copy the new release manifest from phy2octo (branch `am64x`) to `upstream/`, and its release notes to `releasenotes/`.
2. `diff` it against the old file in `upstream/` and apply the changes to `default.xml`.
3. Keep the `yocto-openamp` remote and the `am64_openamp_productxy` project.
