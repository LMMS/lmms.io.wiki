> 💡 **Note:** This page is a work-in-progress, please make it better by [adding to](./Architecture/_edit) it!

### Overview
| Hosting | Operating System | Language(s) | Web Server |
|-----------|------------|-------------|----------------|
| <a href="https://digitalocean.com"><img width="100px" src="https://user-images.githubusercontent.com/6345473/93264021-8c47bc80-f774-11ea-981c-b5cdfdcefe45.png"/></a> | <a href="https://ubuntu.com/"><img width="100px" src="https://user-images.githubusercontent.com/6345473/93264688-7c7ca800-f775-11ea-9780-82b8398eb232.png"/></a> | <a href="https://www.php.net"><img width="100px" src="https://user-images.githubusercontent.com/6345473/93264210-c6b15980-f774-11ea-8502-3754b71b984d.png"/></a> | <a href="https://www.nginx.com/"><img width="100px" src="https://user-images.githubusercontent.com/6345473/93264385-09733180-f775-11ea-9278-8beb75e6d141.png" /></a> |

<a href="https://www.openhub.net/p/lmmsio/analyses/latest/languages_summary"><img width="1024px" src="https://user-images.githubusercontent.com/6345473/93356359-13e10a00-f80d-11ea-9f35-7fdb0c8af060.png"/></a>
* **Note:** Configuration and translation files may disproportionately skew percentages.


### Components
* Main Site: PHP (custom)
   * [Silex/Symfony](https://silex.symfony.com/) (routing)
   * [Twig/Symfony](https://twig.symfony.com/) (templating/rendering)
   * [Bootstrap](https://getbootstrap.com/) (layout)
   * JavaScript/jQuery (interface)
   * [git-deploy](https://github.com/git-deploy/git-deploy) (webhooks)
   * [Transiflex](https://www.transifex.com/) (translation services)
* Forums:
   * [phpbb](https://www.phpbb.com/) (main forums)
   * [comboot](https://comboot.io/) (bootstrap theme)
   * [mysql](https://www.mysql.com/) (database)
* LSP:
   * [PHP](https://www.php.net) (main lsp)
   * [mysql](https://www.mysql.com/) (database)
   * 💡 **Note:** Technologies subject to change: [#287](https://github.com/LMMS/lmms.io/pull/287)
* Wiki:
   * [MediaWiki](https://www.mediawiki.org/) (main wiki, ⚠️ deprecated, read-only)
   * [GitBook](https://app.gitbook.com/@lmms/s/user-manual/)) (3rd party hosted replacement to MediaWiki, active)