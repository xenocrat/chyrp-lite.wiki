If you want to give your blog prettier URLs, you can enable "Clean URLs" on the Route Settings page of the administration console. Chyrp Lite supports clean URLs on the Apache, Nginx, and Caddy web servers.

## Enabling Clean URLs
Before enabling clean URLs, download a Zip archive containing the necessary rewrite files using the link on the __Route Settings__ page of the administration console. Unzip the files and then install the relevant rewrite support for your web server before you enable clean URLs:

### Apache Web Server
If you are using Apache, [mod_rewrite](http://httpd.apache.org/docs/current/mod/mod_rewrite.html) and [.htaccess](https://httpd.apache.org/docs/current/howto/htaccess.html) support is required. The configuration file named _.htaccess_ contains the directives necessary to support clean URLs when Chyrp Lite is running on the Apache web server. Copy the file into your installation directory.

### Nginx Web Server
The the configuration snippet named _include.conf_ contains the directives necessary to support clean URLs when Chyrp Lite is running on the Nginx web server. You must edit your Nginx configuration to include the file inside your [`server`](https://nginx.org/en/docs/http/ngx_http_core_module.html#server) directive, either by copying and pasting the contents or by using the [`include`](https://nginx.org/en/docs/ngx_core_module.html#include) directive:

    server {
        #...
        include filesystem/path/to/chyrp/include.conf;
        #...
    }

### Caddy 2 Web Server
The the configuration snippet named _caddyfile_ contains the directives necessary to support clean URLs when Chyrp Lite is running on the Caddy 2 web server. You must edit your Caddy configuration to include the file, either by copying and pasting the contents or by using the [`import`](https://caddyserver.com/docs/caddyfile#import) directive:

    example.com {
        #...
        import filesystem/path/to/chyrp/caddyfile
        #...
    }

## Disabling Clean URLs
It is not necessary to delete the configuration snippets if you decide to disable clean URLs.