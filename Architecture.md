> 💡 **Note:** This page is a work-in-progress, please make it better by [adding to](./Architecture/_edit) it!

### Overview
| Hosting | Operating System | Language(s) | Web Server |
|-----------|------------|-------------|----------------|
| <a href="https://digitalocean.com"><img width="100px" src="https://user-images.githubusercontent.com/6345473/93264021-8c47bc80-f774-11ea-981c-b5cdfdcefe45.png"/></a> | <a href="https://ubuntu.com/"><img src="https://user-images.githubusercontent.com/6345473/93264688-7c7ca800-f775-11ea-9780-82b8398eb232.png"/></a> | <a href="https://www.php.net"><img width="100px" src="https://user-images.githubusercontent.com/6345473/93264210-c6b15980-f774-11ea-8502-3754b71b984d.png"/></a> | <a href="https://www.nginx.com/"><img width="100px" src="https://user-images.githubusercontent.com/6345473/93264385-09733180-f775-11ea-9278-8beb75e6d141.png" /></a> |

<a href="https://www.openhub.net/p/lmmsio/analyses/latest/languages_summary"><img width="1024px" src="https://user-images.githubusercontent.com/6345473/93356359-13e10a00-f80d-11ea-9f35-7fdb0c8af060.png"/></a>


### Components
* Main Site: PHP (custom)
   * Silex (routing)
   * Twig (templating/rendering)
   * Bootstrap (layout)
   * JavaScript/jQuery (interface)
   * Webhooks (PHP via [git-deploy](https://github.com/git-deploy/git-deploy))
* Forums: PHP ([phpbb](https://www.phpbb.com/))
   * Bootstrap theme provided by [comboot](https://comboot.io/)
* LSP: PHP
   * Spaghetti code, custom
   * Pending migration: [#287](https://github.com/LMMS/lmms.io/pull/287)
* ~~Wiki PHP~~ (deprecated, moved to [GitBook](https://app.gitbook.com/@lmms/s/user-manual/))