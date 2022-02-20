# Getting text from PDFs

- Instructive: [How to OCR or re OCR PDFs or create PDFs · Issue #9](https://github.com/ragynotes/ragynotes.github.io/issues/9)

# `YAML`

[How do you do block comments in YAML?](https://stackoverflow.com/questions/2276572/how-do-you-do-block-comments-in-yaml): has this [interesting approach](https://stackoverflow.com/a/50037498)

# Including images

see [instructions at theme repo](https://github.com/frjo/hugo-theme-zen#figure-and-img)

# obtaining files from zotero (experimental)

This ought to be faster: [make zotero do most of the work generating the page components · Issue #19](https://github.com/ragynotes/ragynotes.github.io/issues/19)

![export-item-contextual](https://user-images.githubusercontent.com/88959296/154835111-9edbcc38-f34c-4b9f-b86a-b24a5f1110c3.png)

![export-bibtex-dialogue](https://user-images.githubusercontent.com/88959296/154835134-60d9ab23-1e50-4ec0-a6e1-be95f72e98e4.png)

this produced:

```sh
├── bib.bib
└── files
    ├── 792
    │   └── proceedingsofame4318amer_0860.jpg
    ├── 793
    │   └── proceedingsofame4318amer_0860-pg822.pdf
    └── 794
        └── 1895americanpharmaceuticalassociation.meeting.txt
```

remove files and rename them per template convention
