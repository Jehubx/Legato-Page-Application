# Legato Framework Documentation

> Maintained by **[iXluda-Tech](https://github.com/iXluda-Tech)**

This is the official documentation site for the **Legato PHP Framework** — a simple, powerful, and high-performance PHP framework built for rapid application development. Legato integrates the best of Symfony Components, Illuminate (Laravel), and other battle-tested packages into a clean, zero-configuration toolkit.

## Features

- **Zero configuration** — Get started in seconds, not hours
- **Flexible templating** — Twig and Blade engine support out of the box
- **Eloquent ORM** — Laravel's powerful database layer
- **Expressive routing** — AltoRouter-based with support for closures, controllers, groups, and RESTful resources
- **Validation toolkit** — Declarative validation rules with clean error handling
- **Mail delivery** — SMTP and Mailgun drivers via Swiftmailer
- **Console commands** — Symfony Console integration for artisan-like CLI tools
- **Dependency injection** — Simple DI container with shared, bind, and singleton support
- **Middleware** — Auto-registered middleware pipeline
- **Built-in server** — `php legato start` for instant development

## Quick Start

```bash
composer create-project legato/legato my-app
cd my-app
php legato start
```

Visit `http://localhost:8000` in your browser.

## Requirements

- PHP 7.1+
- Composer
- Apache mod_rewrite or Nginx (for production)

## Documentation

Browse the full documentation at the site root:

- [Installation](./installation/)
- [Routing](./routing/)
- [Controllers](./controller/)
- [Views](./views/)
- [Database](./database/)
- [Models](./models/)
- [Validation](./validation/)
- [Sending Mail](./mail/)
- [Console Commands](./console/)

## Project Structure

```
legato-pages/
├── index.html              # Homepage
├── installation/           # Installation guide
├── routing/               # Routing documentation
├── controller/            # Controllers documentation
├── views/                 # Views & templating
├── database/              # Database queries
├── models/                # Eloquent ORM
├── validation/            # Validation rules
├── mail/                  # Mail delivery
├── console/               # Console commands
├── UPGRADE-1.1.2/         # Upgrade guide
├── 1.1.1/                 # Legacy v1.1.1 docs
├── css/                   # Theme styles
├── js/                    # Scripts (jQuery, Modernizr, highlight.js)
├── fonts/                 # FontAwesome icons
├── img/                   # Favicon & app icons
├── search/                # Client-side search (Lunr.js, RequireJS)
├── sitemap.xml            # XML sitemap
└── 404.html               # Custom error page
```

## Stack

Built with [MkDocs](https://www.mkdocs.org/) v0.17.3 using the [Read the Docs](https://github.com/snide/sphinx_rtd_theme) theme. Client-side search powered by [Lunr.js](https://lunrjs.com/).

## License

© 2026 iXluda-Tech. All rights reserved.

Legato Framework is open-source software originally created by the Legato team and now maintained by iXluda-Tech.
