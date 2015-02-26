Integrating Postmark with Laravel 5+ is incredibly easy:

1. Install this package in your Laravel Project:

`composer require wildbit/swiftmailer`

2. Add your server token to your `config/services.php` file:

`'postmark' => '<YOUR_SERVER_TOKEN>',

3. Update your application's MailProvider in your `config/app.php` file:

Find this line `'Illuminate\Mail\MailServiceProvider',` and **replace** it with: `'Postmark\Adapters\LaravelMailProvider',`

That's it! You've integrated Postmark into your Laravel Application.