### How do I change the site's language?
Edit your blog's `_config.yml`(not your theme's), change the following field:

```diff
- language: en
+ language: zh-CN
```

You can find available translation under `hueman/languages` folder.

### How to add excerpt for a post?
Add `<!-- more -->` tag in your post. Post content before this tag will be marked as excerpt.