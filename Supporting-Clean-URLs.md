If you want to give your blog prettier URLs, you can enable "Clean URLs" in the administration console. Chyrp Lite fully and transparently supports clean URLs on the Apache web server, and as of the 2019.04 release it also includes experimental support for clean URLs on the Nginx and Caddy web servers.

## Enabling clean URLs
Depending on your choice of web server software, you may need to take further action after you enable clean URLs in the administration console:

### Apache web server
If using Apache with [mod_rewrite](http://httpd.apache.org/docs/current/mod/mod_rewrite.html) and [.htaccess](https://httpd.apache.org/docs/current/howto/htaccess.html) support enabled, no further action is required. A configuration file named _.htaccess_ will be created in your installation directory. This file contains the directives necessary to support clean URLs when Chyrp Lite is running on the Apache web server.

### Nginx web server
When you enable clean URLs, a configuration snippet named _include.conf_ will be created in your installation directory. This file contains the directives necessary to support clean URLs when Chyrp Lite is running on the Nginx web server. You must edit your Nginx configuration to include this file using the [`include`](https://nginx.org/en/docs/ngx_core_module.html#include) directive:

    include filesystem/path/to/chyrp/include.conf;

### Caddy web server
When you enable clean URLs, a configuration snippet named _caddyfile_ will be created in your installation directory. This file contains the directives necessary to support clean URLs when Chyrp Lite is running on the Caddy web server. You must edit your Caddy configuration to import this file using the [`import`](https://caddyserver.com/docs/caddyfile#import) directive:

    import filesystem/path/to/chyrp/caddyfile

## Disabling clean URLs
It is not necessary to delete the configuration snippets if you decide to disable clean URLs.