### Build locally

* Install [GoReleaser](https://goreleaser.com/install/)
* Create Tag (e.g. `git tag v0.7.15-tc -m ''`)
* Run `goreleaser build`. Builds will be created in `dist` directory in project's root.

### Setup GitHub Actions for release

* Setup GPG key
	* Install [GnuPG1](https://formulae.brew.sh/formula/gnupg@1.4) on your local machine. **NOTE**: ~~GPG key must be generated via GPG1. The sign will not work with GPG2!~~
    * [Generate GPG Key with Passphrase](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-gpg-key). Be sure to copy Passphrase somewhere.
	* [Copy private GPG Key to clipboard](https://github.com/crazy-max/ghaction-import-gpg#prerequisites)
	* Set `GPG_PRIVATE_KEY` secret in GitHub repository.
	* Set `PASSPHRASE` secret in GitHub repository

### Release

* Create tag with `v` prefix ( `git tag v0.7.15-tc -m ''` )
* Push tag to origin ( `git push origin v0.7.15-tc` )
