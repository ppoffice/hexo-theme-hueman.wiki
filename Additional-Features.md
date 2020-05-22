Optional features:

## Multi author

Install [hexo-multiauthor](https://github.com/bob983/hexo-multiauthor) `npm i --save hexo-multiauthor`

Support:

  - id of author in post
  - author page
  - author index

See [how to create](https://github.com/bob983/hexo-multiauthor#description) author files.

## Index for tags, categories, authors

Create those files.

`source/author/index.md`

```md
---
title: Authors
layout: "authors"
---
```

`source/tags/index.md`

```md
---
title: Tags
layout: "tags"
---
```

`source/categories/index.md`

```md
---
title: Categories
layout: "categories"
---
```