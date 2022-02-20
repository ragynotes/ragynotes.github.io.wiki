# how the site runs

the actual site itself uses:

- `hugo` [Install Hugo](https://gohugo.io/getting-started/installing/) - available via package managers
  -  the `zen` theme [requires](https://github.com/frjo/hugo-theme-zen#minimum-hugo-version) v `0.67.1`
  - base theme: [frjo/hugo-theme-zen: A fast and clean Hugo theme with css-grid and Hugo pipes support](https://github.com/frjo/hugo-theme-zen) 
  - customizations tracked in forked repo: [ragynotes/hugo-theme-zen](https://github.com/ragynotes/hugo-theme-zen/)
- `git`
- github.com
- github pages
- github issues

however other software is required to create the content:

- zotero
  - zotero extensions to be explicated later
- `ocrmypdf`
- ....

# set up local development environment

clone repo to local machine

```sh
git clone https://github.com/ragynotes/ragynotes.github.io.git
```

## differences between fresh clone and my local environment

### submodules

- currently this does not include submodule for the theme so site will not build correctly ([add zen theme as submodule · Issue #11](https://github.com/ragynotes/ragynotes.github.io/issues/11))


### PDFs

- all `pdf`s have been added to `.gitignore` to prevent file size issues; this will have to be addressed properly later on ([large files (pdfs) · Issue #12](https://github.com/ragynotes/ragynotes.github.io/issues/12))

### zotero library 

- I have not yet completed information on how to mirror the zotero set up in such a way that anyone but myself can really do this ([create consistent workflow for moving items from zotero to hugo · Issue #8](https://github.com/ragynotes/ragynotes.github.io/issues/8))




# hugo

TBAdded: install, configure

see [hugo documentation](https://gohugo.io/getting-started/usage/#draft-future-and-expired-content) for more options than the below

set up a live reloading server to run locally

```sh
hugo serve --buildDrafts
```

# Publishing: building site to deploy

delete previous `docs/` to avoid problems, then build site to the docs folder (from where it is published)

if you do not have `trash-cli` installed locally, change to `rm -r` or whatever you do to delete stuff 

```sh
trash docs && hugo
```

then push back to github


-------------------

# theming customizations

## templates

making changes to theme, must read: [add zen theme as submodule · Issue #11](https://github.com/ragynotes/ragynotes.github.io/issues/11)
