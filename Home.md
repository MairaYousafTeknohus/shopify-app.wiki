Then use Composer to grab the new package:

`composer require kyon147/laravel-shopify`

Note: You must install a laravel project first. I am working on laravel 11

# Configuration
**Package**:
> php artisan vendor:publish --tag=shopify-config

**Shopify App**:
In your app's settings on your Shopify Partner dashboard, you need to set the callback URL to be:
> https://(your-domain).com/

And the redirect_uri to be:
> https://(your-domain).com/authenticate

**Routing**:
To enable it, you will need to open routes/web.php