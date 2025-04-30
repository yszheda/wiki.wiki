* https://docs.getpelican.com/en/latest/index.html
* https://github.com/getpelican/pelican-plugins

# Migration
## octopress

* [Migrating from Octopress to Pelican](http://jhshi.me/2015/10/11/migrating-from-octopress-to-pelican/index.html)
* [Migrating from Octopress to Pelican](https://obriencj.preoccupied.net/blog/2023/09/27/migrating-from-octopress-to-pelican/)

## wordpress

* [从Wordpress到Pelican](https://findhao.net/easycoding/2560.html)

# URL pattern

```
FILENAME_METADATA = '(?P<date>\d{4}-\d{2}-\d{2})-(?P<slug>.*)
ARTICLE_URL = '{date:%Y}/{date:%m}/{date:%d}/{slug}/'
ARTICLE_SAVE_AS = '{date:%Y}/{date:%m}/{date:%d}/{slug}/index.html'
```


# Trouble-shooting
## LiquidTags.extendMarkdown() missing 1 required positional argument: 'md_globals'
