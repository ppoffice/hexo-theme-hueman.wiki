1. Go to your blog's root folder and clone Hueman into `themes/hueman`:

  ```bash
  $ git clone https://github.com/ppoffice/hexo-theme-hueman.git themes/hueman
  ```

2. Edit your blog's `_config.yml`, change the `theme` field to `hueman` to enable this theme:
  
  ```yaml
  theme: hueman
  ```

3. Rename `_config.yml.example` in the theme folder to `_config.yml`. If you need to upload the `_config.yml` to your git repository, please remove `_config.yml` from the `.gitignore` file.

4. (Optional) Don't forget to checkout the latest version once in a while:

  ```
  $ cd themes/hueman
  $ git pull
  ```

5. (Optional) To enable [Insight Search](https://github.com/ppoffice/hexo-theme-hueman/wiki/Search#insight-search) as your default search engine, you should also install `hexo-generator-json-content` from npm.

  ```
  $ npm install -S hexo-generator-json-content
  ```