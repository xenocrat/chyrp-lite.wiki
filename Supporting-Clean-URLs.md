If you want to give your blog prettier URLs, you can enable "Clean URLs" on the Route Settings page of the administration console. Chyrp Lite supports clean URLs on the Apache, Caddy 2, Lighttpd, and Nginx web servers.

## Enabling Clean URLs
Before enabling clean URLs, download a Zip archive containing the necessary rewrite files using the link on the __Route Settings__ page of the administration console. Unzip the files and then install the relevant rewrite support for your web server before you enable clean URLs:

### Apache Web Server
If you are using Apache, [mod_rewrite](http://httpd.apache.org/docs/current/mod/mod_rewrite.html) and [.htaccess](https://httpd.apache.org/docs/current/howto/htaccess.html) capability is required for clean URLs. The configuration file named _\_htaccess_ contains the directives necessary to support clean URLs when Chyrp Lite is running on the Apache web server. Copy the file into your installation directory with the name _.htaccess_ (replace underscore with period).

### Caddy 2 Web Server
The configuration snippet named _caddyfile_ contains the directives necessary to support clean URLs when Chyrp Lite is running on the Caddy 2 web server. You must add this file to your Caddy configuration, either by copying and pasting the contents or by using the [`import`](https://caddyserver.com/docs/caddyfile#import) directive:

    example.com {
        #...
        import filesystem/path/to/caddyfile
        #...
    }

### Lighttpd Web Server
The configuration snippet named _lighttpd.conf_ contains the directives necessary to support clean URLs when Chyrp Lite is running on the Lighttpd web server. You must add this file to your Lighttpd configuration, by copying and pasting the contents.

### Nginx Web Server
The configuration snippet named _nginx.conf_ contains the directives necessary to support clean URLs when Chyrp Lite is running on the Nginx web server. You must add this file to your Nginx configuration, inside the [`server`](https://nginx.org/en/docs/http/ngx_http_core_module.html#server) directive, either by copying and pasting the contents or by using the [`include`](https://nginx.org/en/docs/ngx_core_module.html#include) directive:

    server {
        #...
        include filesystem/path/to/include.conf;
        #...
    }

## Disabling Clean URLs
It is not necessary to delete the configuration snippets if you decide to disable clean URLs.