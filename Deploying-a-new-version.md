## Ready to release a new version of vk-x? Follow this checklist:

### Prepare a release draft

- Merge everything needed to `master`.
- [Draft a new empty GitHub release](https://github.com/vk-x/vk-x/releases/new) with the version name in the title.
- Create a draft of the changelog using [git-changelog](https://github.com/rafinskipg/git-changelog), add it as a description for the GitHub release draft.
- Increment version in `package.json`. Use [semver](http://semver.org/).
- Reset local repo, build the extensions.
- Check that the extensions work in all browsers without any obvious errors.
- Edit the GitHub release description: check grammar, remove changelog misc details.
- Write a short changelog, replace the previous changelog in `source/i18n/*/changelog.jade` with it.
- Create a commit with the new version and changelog on `master` with message: `chore(release): v<version>`.
- Create a tag on that commit named `v<version>`.
- Reset local repo, build the extensions.
- Attach the built extensions as binaries to the GitHub release draft.

### Change update URLs

In `vk-x.github.io`:

- In files: `index.html`, `ru/index.html`, `update/firefox.xml`, `update/opera.xml`.
- Commit to `master`.
- Push to GitHub. It'll deploy automatically to GitHub Pages.

In `vk-x.herokuapp.com`:

- In files: `index.js`.
- Commit to `master`.
- Push to GitHub. It'll deploy automatically to Heroku.

### Upload the new extensions to the extension catalogs

- [Maxthon Extensions Center](http://extension.maxthon.com/create-share/index.php?upd_id=2461) (enable Flash to upload the new file)
- [Chrome Web Store](https://chrome.google.com/webstore/developer/edit/moicnldnafmkejcghffkhhnidjfhllcl)

Firefox and Opera extensions are distributed via GitHub.

### Complete the release

- Check that the extensions were automatically updated in all 4 browsers.
- Publish the GitHub release.