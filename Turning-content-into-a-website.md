# adding and editing content

## markdown

- do not open these markdown files in typora or other WYSIWYG editor as it screws them up. See [hugo vs typora yaml · Issue #23](https://github.com/ragynotes/ragynotes.github.io/issues/23)

# create page 

- use `hugo new` for generic

```bash
hugo new About/site-development.md
```

## create page with special document template

uses archetypes ([docs](https://gohugo.io/content-management/archetypes/)) to create the entire folder required

```sh
hugo new --kind document content/Collected-Documents/document-title
```

- the folder "JunkPages" is never built with the site, so use for experiments [is this true?]
- archetype is defined in `ragynotes.github.io/archetypes/document`

See: [make zotero do most of the work generating the page components · Issue #19 · ragynotes/ragynotes.github.io](https://github.com/ragynotes/ragynotes.github.io/issues/19)