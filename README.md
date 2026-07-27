# magpie-privacy

The published privacy policy for **Magpie**, an iOS app by Torus LLC.

It lives at <https://akeldgord.github.io/magpie-privacy/> and is served by GitHub Pages from
`index.md` on `main`. That URL is the one filed with App Store Connect, so it has to keep
resolving for as long as the app is on the store: do not rename this repo, do not make it
private, do not delete `index.md`.

This repo holds no application code and no configuration. It exists to be public, and
nothing that is not the policy should ever be committed to it.

## Editing it

`index.md` is generated, not written here. The source is `docs/PRIVACY.md` in the app repo,
where it sits next to the code it describes and gets reviewed when that code changes.
Editing this copy directly means the next publish silently reverts you.

To change the policy: edit `docs/PRIVACY.md` in the app repo, then run
`./scripts/publish-privacy.sh` from there. Pages rebuilds within a minute or so.

Privacy questions: torusllcbiz@gmail.com
