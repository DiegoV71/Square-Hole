# Publishing a Square-Hole release

Set `version` in `SquareHole.manifest` to the version you want to publish.
Keep the existing add-in ID. Commit the manifest, then create and push a
matching numeric tag such as `v1.0.0` for manifest version `1.0.0`.

From the repository root, build the installation archive from that tag.
Run these commands in Bash or Git Bash.

```sh
tag=v1.0.0
git archive --format=zip --prefix=SquareHole/ \
  --output="SquareHole-${tag#v}-windows.zip" "$tag" -- \
  SquareHole.manifest SquareHole.py config.py SquareHole lib \
  ':(exclude,glob)**/__pycache__/**'
```

Publish a stable GitHub Release for the tag. Upload the ZIP under **Assets**
so Community Store can verify and install it. The automatically generated
**Source code (zip)** archive is for source downloads.

The ZIP should contain one top-level `SquareHole/` folder with
`SquareHole.manifest`, `SquareHole.py`, `config.py`, the `SquareHole/` Python
package and resources, and `lib/`. Keep `supportedOS` set to `windows` while
Windows is the only supported platform.

[Community Store packaging requirements](https://github.com/4FusionLab/CommunityStore/blob/main/docs/PUBLISHER_GUIDE.md#package-and-publish-a-release)
