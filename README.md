<!-- omit in toc -->

# Laravel Cookie Guard - Make your Laravel app compliant with the EU GDPR cookie law

The **last** Cookies Consent Plugin your **Laravel app** will ever need!

![logo](readme-images/Laravel_Cookie_Guard.png)

<hr>

[![Latest Version on Packagist](https://img.shields.io/packagist/v/scify/laravel-cookie-guard.svg)](https://packagist.org/packages/scify/laravel-cookie-guard)
[![Tests](https://img.shields.io/github/actions/workflow/status/scify/laravel-cookie-guard/ci.yml?branch=main&label=tests)](https://github.com/scify/laravel-cookie-guard/actions/workflows/ci.yml?query=branch%3Amain)
[![codecov](https://codecov.io/gh/scify/laravel-cookie-guard/graph/badge.svg)](https://codecov.io/gh/scify/laravel-cookie-guard)
[![PHP Version](https://img.shields.io/packagist/dependency-v/scify/laravel-cookie-guard/php)](composer.json)
[![Total Downloads](https://img.shields.io/packagist/dt/scify/laravel-cookie-guard.svg)](https://packagist.org/packages/scify/laravel-cookie-guard)
[![License](https://img.shields.io/packagist/l/scify/laravel-cookie-guard.svg)](LICENCE.md)

<!-- omit in toc -->

## Table of Contents

- [Laravel Cookie Guard - Make your Laravel app compliant with the EU GDPR cookie law](#laravel-cookie-guard---make-your-laravel-app-compliant-with-the-eu-gdpr-cookie-law)
  - [Table of Contents](#table-of-contents)
  - [Upgrading to a new major version](#upgrading-to-a-new-major-version)
  - [About the plugin](#about-the-plugin)
  - [Features](#features)
  - [Installation](#installation)
    - [SEO](#seo)
    - [Explanation of the configuration file](#explanation-of-the-configuration-file)
  - [Usage](#usage)
    - [Option 1: All-in-one dialog (default)](#option-1-all-in-one-dialog-default)
    - [Option 2: Simple dialog, with a link to the default separate internal page](#option-2-simple-dialog-with-a-link-to-the-default-separate-internal-page)
    - [Option 3: Simple dialog, with a link to a customized separate internal page with navbars, footers, etc.](#option-3-simple-dialog-with-a-link-to-a-customized-separate-internal-page-with-navbars-footers-etc)
    - [Option 4: Simple dialog, with a link to an external (off-the-app) page](#option-4-simple-dialog-with-a-link-to-an-external-off-the-app-page)
  - [How to override the CSS styles](#how-to-override-the-css-styles)
  - [How to add a new cookie category](#how-to-add-a-new-cookie-category)
  - [How to check if a cookie category is allowed](#how-to-check-if-a-cookie-category-is-allowed)
    - [Backend code](#backend-code)
    - [Frontend code](#frontend-code)
  - [Customization](#customization)
    - [Customizing the component texts](#customizing-the-component-texts)
    - [Customizing the component contents](#customizing-the-component-contents)
  - [Development](#development)
    - [Testing](#testing)
  - [FAQ](#faq)
  - [Changelog](#changelog)
  - [Contributing](#contributing)
    - [PHP code style - Laravel Pint](#php-code-style---laravel-pint)
    - [Releasing a new version](#releasing-a-new-version)
  - [Credits](#credits)
  - [License](#license)

## Upgrading to a new major version

**Important:**

If you are upgrading to a new major version, make sure to check the [CHANGELOG](CHANGELOG.md) file for the breaking changes, and follow the instructions below.

If you have published the public assets already and have customized the `variables.css` file, make sure to copy the customized file before running the commands below, and then paste it back after running the commands.

```bash
rm -rf public/vendor/scify && rm -rf vendor/scify

composer remove scify/laravel-cookies-consent

composer require scify/laravel-cookie-guard

php artisan vendor:publish --provider="SciFY\LaravelCookiesConsent\LaravelCookiesConsentServiceProvider" --tag="cookies-consent-public" --force
```

Then, make sure to check the configuration file `config/cookies_consent.php` and update it according
to [the new one](config/cookies_consent.php).

Then, make sure that the Laravel components you use are the new ones:

Intead of using:

```html

<x-laravel-cookies-consent></x-laravel-cookies-consent>
```

Use:

```html

<x-laravel-cookie-guard-scripts></x-laravel-cookie-guard-scripts>
<x-laravel-cookie-guard></x-laravel-cookie-guard>
```

In order to upgrade to `v4`, please follow the instructions in the [CHANGELOG](CHANGELOG.md) file, and consult also
the [How To Upgrade to a New Major Version](UPGRADING.md) file.

Then, make sure to publish the assets, the translations, and the configuration file, and update your Blade files

## About the plugin

According to the [GDPR law](https://gdpr-info.eu/), every platform is required to allow the users to decide which cookie
categories they will allow,
and, if a cookie category is not allowed, the application should not use the functionality tied to that cookie.

This plugin provides a simple cookie consent window through which the user can specify the cookies they would like to
allow.

After the user submission, the page reloads and the relevant cookies are set on the browser, and can then be used in the
front-end.

## Features

- Customizable cookie categories
- 3 Different integration options: All-in-one dialog, internal page, external separate page,
- A clean and intuitive UI for the cookies consent modal.
- A sticky cookies button and footer link that allows users to change their cookies preferences at any time. This button
  is optional, and
  it's existence can be tweaked in the configuration file.
- A separate page for the cookies preferences, where users can read more about each cookie category and change their
  preferences.
- Multilingual support. The plugin comes with 24 built-in languages; see the `lang/` directory for the list. You can
  add your own language by publishing the translations and editing/adding your own translations.

## Installation

1. You can install the package via composer:

```bash
composer require scify/laravel-cookie-guard
```

2. Then, **Make sure to manually publish** the cookie image file, by running:

```bash
php artisan vendor:publish \
--provider="SciFY\LaravelCookiesConsent\LaravelCookiesConsentServiceProvider" \
--tag="cookies-consent-public"
```

**Notice:** if a new version of the plugin has been released, and you want to update the front-end files, please make
sure to
use `--force` option, to overwrite the file.

By doing so, the image file will be copied to `public/vendor/scify/laravel-cookie-guard`.

**IMPORTANT:**

You can then either decide to include the `public/vendor/scify/laravel-cookie-guard/*` files to git (especially if
you
want
to edit it first), or add it to `.gitignore`, and make sure to also run this command on the staging/production server.

Next, you need to publish the config file:

```bash
php artisan vendor:publish \
--provider="SciFY\LaravelCookiesConsent\LaravelCookiesConsentServiceProvider" \
--tag="cookies-consent-config"
```

The configuration file will be published to `config/cookies_consent.php`.

3. Use the provided Laravel View Components

In order to use the plugin, you need to include the Laravel View Components in your Blade files, where you want the
cookies to appear (typically just before the closing `</body>` tag):

```html

<x-laravel-cookie-guard></x-laravel-cookie-guard>
<x-laravel-cookie-guard-scripts></x-laravel-cookie-guard-scripts>
```

### SEO

Tip: Depending on the HTML structure of your app, you can specify the `heading` and `accordion-heading` attributes, so that the SEO rules are respected:

```html
<x-laravel-cookie-guard heading="h2" accordion-heading="h5" />
```

This will impact the heading level of the "We value your privacy" dialog title, and the "Read More" accordion titles.

### Explanation of the configuration file

In the config file, you can change the cookie categories of your application, set the required and pre-selected
categories, as well as add new categories.

This is the contents of the published config file:

```bash
return [
    /**
     * This prefix will be applied when setting and getting all cookies.
     * If not set, the cookies will not be prefixed.
     * If set, a good strategy is to also add a trailing underscore "_", that will be added between the field value, and each cookie.
     * For example, if `cookie_prefix` is set to `my_app_`, then the targeting cookie will have a value of `my_app_cookies_consent_targeting`.
     * When using this plugin for multiple apps, it is a good strategy to set a prefix that is relevant to the app
     * (for example "my_app_", in order for the cookies not to be mingled when running locally.
     */
    'cookie_prefix' => '',
    'display_floating_button' => true, // Set to false to display the footer link instead
    'hide_floating_button_on_mobile' => false, // Set to true to hide the floating button on mobile
    'use_separate_page' => false, // Set to true to use a separate page for cookies explanation
    'categories_collapsed_by_default' => true, // Set to false to initially collapse the optional categories
    'use_show_modal' => true, // Set to false to disable the use of showModal() on the dialog HTML element
    /*
    |--------------------------------------------------------------------------
    | Editor
    |--------------------------------------------------------------------------
    |
    | Choose your preferred cookies to be shown. You can add more cookies as desired.
    | If, for example you add another cookie with the name "marketing", then you should also
    | publish the translation files and add a "cookie_marketing" key in the translation file,
    | since the plugin will try to display the cookie name by this convention.
    |
    | Built-in: "strictly_necessary"
    |
    */
    'cookies' => [
        'strictly_necessary' => [
            [
                // you need to change this in order to reflect the cookie_prefix from above
                'name' => 'my_app_cookies_consent',
                'description' => 'cookies_consent::messages.cookie_cookies_consent_description',
                'duration' => 'cookies_consent::messages.years',
                'duration_count' => 2,
                'policy_external_link' => null,
            ],
            [
                'name' => 'XSRF-TOKEN',
                'description' => 'cookies_consent::messages.cookie_xsrf_token_description',
                'duration' => 'cookies_consent::messages.hours',
                'duration_count' => 2,
                'policy_external_link' => null,
            ],
            [
                'name' => 'laravel_session',
                'description' => 'cookies_consent::messages.cookie_laravel_session_description',
                'duration' => 'cookies_consent::messages.hours',
                'duration_count' => 2,
                'policy_external_link' => null,
            ],
        ],
    ],
    'required' => ['strictly_necessary'],
    /*
     * Lifetime, in days, of the `{cookie_prefix}cookies_consent` cookie that stores the visitor's choices.
     * Default is 365 days. Set it to 0 to keep the consent for the browser session only.
     * If you change it, also update the `duration` / `duration_count` declared for that cookie
     * under `strictly_necessary` above, so that the banner tells the visitor the truth.
     */
    'cookie_lifetime' => 365,
];
```

The `cookie_prefix` is optional and, if set, will be applied to every cookie.

If set, a good strategy is to also add a trailing underscore "_", that will be added between the field value, and each
cookie.

For example, if `cookie_prefix` is set to `my_app_`, then the targeting cookie will have a value
of `my_app_cookies_consent_targeting`.

The `display_floating_button` field is optional and, if set to `true`, will display a floating button in the bottom
right corner of the page.
If set to `false`, then you will need to add a relevant link in your footer, in order to show the cookies preferences
dialog:

```html
<a href="javascript:void(0);" onclick="toggleCookieBanner()" onkeyup="if (event.key === 'Enter') toggleCookieBanner()"
   role="button" aria-label="{{ __('cookies_consent::messages.cookies_settings') }}">
  {{ __('cookies_consent::messages.cookies_settings') }}
</a>
```

If you prefer opening the dialog by hash, you can use:

```html
<a href="#consent-settings"
   role="button" aria-label="{{ __('cookies_consent::messages.cookies_settings') }}">
  {{ __('cookies_consent::messages.cookies_settings') }}
</a>
```

The `hide_floating_button_on_mobile` field is optional and, if set to `true`, will hide the floating button on mobile

The `use_separate_page` field is optional and, if set to `true`, will display the cookies preferences in a separate
page.

The `categories_collapsed_by_default` field is optional and, if set to `false`, will initially collapse the optional
categories.
If set to `true`, all categories will be collapsed by default.

The `use_floating_modal` field is optional and, if set to `true`, will disable the use of `showModal()` on the dialog HTML,
and the fully-accessible modal. It will show a floating window on the left, instead.

You can add as many cookie categories as you like, simply by adding values to the `cookies` array.

If you want to remove a cookie category, simply remove it from the array.

You can use the `required` array to set the cookie categories that the user won't be able to deselect. They render
checked and locked; every other category starts unchecked.

If you want to change how long the visitor's consent is remembered, edit the `cookie_lifetime` variable (in days).
A value of `0` keeps the consent for the browser session only.
It sets the lifetime of the `{cookie_prefix}cookies_consent` cookie the browser stores. If you change it, also
update the `duration` / `duration_count` declared for that cookie in the `strictly_necessary` category, so that
the banner tells the visitor the truth.

When the visitor rejects a category, or later withdraws consent for it, the JavaScript erases the cookies declared
by `name` in that category, on the current host and on its parent domains (third-party cookies such as Google
Analytics live on the registrable domain). Only the names you list are touched, so declare the real cookie names of
each category. Required categories are never erased.

The package registers its routes in the `web` middleware group. The consent is saved with a `POST` request to
`/guard-settings/save`, which is protected by the CSRF middleware like any other web route. The JavaScript sends the
`XSRF-TOKEN` cookie Laravel sets (or the `data-csrf-token` rendered on the banner root), so nothing else is required.
If you post to that route from your own code, send the token as well. The request accepts one boolean per configured
cookie category plus a `locale`; anything else is ignored, and the required categories are always stored as accepted.

## Usage

### Option 1: All-in-one dialog (default)

**Suitable for**: Apps that would like to show a single dialog with all the cookie categories.

When the plugin is installed, a `laravel-cookie-guard`
custom [Laravel View Component](https://laravel.com/docs/9.x/blade#components) is automatically registered.

This will render the following cookies consent that, will look very much like this one.

![dialog 1](readme-images/dialog_1.png)

When the user cliks on "Customise", they will see the following dialog:

![dialog 2](readme-images/dialog_2.png)

They then can open each cookies category and see the cookies:

![dialog 3](readme-images/dialog_3.png)

You can then use this component in order to display the cookies consent window, wherever you'd like.

Typically, a good strategy is to put the component just before the closing `<body>` tag:

```html

<body>
...
...
...
<x-laravel-cookie-guard></x-laravel-cookie-guard>
<x-laravel-cookie-guard-scripts></x-laravel-cookie-guard-scripts>
</body>
```

(Or you can put the scripts in the `<head>` tag, if you prefer).

### Option 2: Simple dialog, with a link to the default separate internal page

**Suitable for**: Apps that would like to show a simple "Accept all/Reject Optional" dialog with a link to a separate
page for customizing the cookies preferences.

Edit the `config/cookies_consent.php` file, and set the `use_separate_page` field to `true`.

```php
    'use_separate_page' => true,
```

When the plugin is installed, a `/cookie-policy/{locale}` route is automatically registered.
So, you can edit the `config/cookies_consent.php` file, and set the `use_separate_page` field to `true`.

Now, the user will see a simple dialog, with a link to the `/cookie-policy/{locale}` page, where they can customize
their cookies preferences.
This page is managed by the plugin, and it will show the cookies categories, descriptions, and the ability to accept or
reject them.

### Option 3: Simple dialog, with a link to a customized separate internal page with navbars, footers, etc.

**Suitable for**: Apps that would like to show a simple "Accept all/Reject Optional" dialog with a link to a customized
page, with the app's own content (navigation, footer, etc).

If you would like to show a simple "Accept all/Reject Optional" dialog with a link to a separate page for customizing
the cookies preferences, you can set the following in the `config/cookies_consent.php` file:

```php
'use_separate_page' => true,
'cookie_policy_page_custom_url' => '/my-custom-cookies-policy',
```

```php
Route::get('/my-custom-cookies-policy', function () {
    return view('my-custom-cookies-policy');
});
```

Or you can declare your route to override the default one:

```php
'use_separate_page' => true,
'cookie_policy_page_custom_url' => null,
```

And then create a new route in your `routes/web.php` file:

```php
Route::get('/cookie-policy/{locale}', function () {
    return view('my-custom-cookies-policy');
});
```

Then, you can create a new route in your `routes/web.php` file:

Now, in the `resources/views/my-custom-cookies-policy.blade.php` file, you will need to render the
`x-laravel-cookie-guard-page` component, in order to show the cookies preferences dialog.

Here is a usage example:

```bladehtml
@extends('layouts.app')
@section('head)
<x-laravel-cookie-guard-scripts></x-laravel-cookie-guard-scripts>
@endsection
@section('content')
<x-laravel-cookie-guard-page></x-laravel-cookie-guard-page>
@endsection
```

Then, the user will see an appropriate dialog, with a link to the `/my-custom-cookies-policy` page:

![dialog 4](readme-images/dialog_4.png)

### Option 4: Simple dialog, with a link to an external (off-the-app) page

**Suitable for**: Apps that would like to show a simple "Accept all/Reject Optional" dialog, with a link to an external
URL.

If you would like to show a simple "Accept all/Reject Optional" dialog with a link to an external URL, you can set the
following in the `config/cookies_consent.php` file:

```php
    'use_separate_page' => true,
    'cookie_policy_page_custom_url' => 'https://www.example.com/cookies-policy',
```

Then, the user will see an appropriate dialog, with a link to the external page.

## How to override the CSS styles

If you want to override the CSS styles of the cookies consent dialog, you can do this:

```html

<x-laravel-cookie-guard></x-laravel-cookie-guard>
<x-laravel-cookie-guard-scripts></x-laravel-cookie-guard-scripts>
```

Then, you can add a `<style>` tag in your Blade file, in order to override the CSS styles:

```html

<style>
  #scify-cookies-consent, #scify-cookie-policy-page, #scify-cookie-consent-floating-button {
    --scify-cookies-primary-color: #ff5722; /* Override primary color */

    ...

    /* Add more override rules here */
  }
</style>
```

The full list of CSS variables that can be overridden can be found in the
`public/vendor/scify/laravel-cookie-guard/_variables.css` file.

## How to add a new cookie category

In order to add a new cookie category, you need to add a new entry in the `cookies` array in the configuration file:

```php
        'strictly_necessary' => [
            ...
            ...
        ],
        'targeting' => [
            [
                'name' => '_ga',
                'description' => 'This cookie is installed by Google Analytics. The cookie is used to calculate visitor, session, campaign data and keep track of site usage for the site\'s analytics report. The cookies store information anonymously and assign a randomly generated number to identify unique visitors.',
                'duration' => 'cookies_consent::messages.years',
                'duration_count' => 2,
                'policy_external_link' => 'https://policies.google.com/privacy?hl=en-US',
            ],
            [
                'name' => '_gid',
                'description' => 'This cookie is installed by Google Analytics. The cookie is used to store information of how visitors use a website and helps in creating an analytics report of how the website is doing. The data collected including the number visitors, the source where they have come from, and the pages visited in an anonymous form.',
                'duration' => 'cookies_consent::messages.days',
                'duration_count' => 1,
                'policy_external_link' => 'https://policies.google.com/privacy?hl=en-US',
            ],
            [
                'name' => '_gat',
                'description' => 'This cookies is installed by Google Universal Analytics to throttle the request rate to limit the colllection of data on high traffic sites.',
                'duration' => 'cookies_consent::messages.minutes',
                'duration_count' => 1,
                'policy_external_link' => 'https://policies.google.com/privacy?hl=en-US',
            ],
        ],
```

Or, you can set the `description` to be null (or an empty string), or set a translation key directly, like so:

1. Create a cookies-specific translation file:

```bash
 touch lang/en/cookies.php
```

Contents:

```php
<?php

return [
    'google_analytics' => [
        '_ga_description' => 'This cookie is installed by Google Analytics. The cookie is used to calculate visitor, session, campaign data and keep track of site usage for the site\'s analytics report. The cookies store information anonymously and assign a randomly generated number to identify unique visitors.',
        '_gid_description' => 'This cookie is installed by Google Analytics. The cookie is used to store information of how visitors use a website and helps in creating an analytics report of how the website is doing. The data collected including the number visitors, the source where they have come from, and the pages visited in an anonymous form.',
        '_gat_description' => 'This cookies is installed by Google Universal Analytics to throttle the request rate to limit the colllection of data on high traffic sites.',
    ]
];
```

Then, in your `config/cookies_consent.php` file, you can set the `description` fields to be the translation keys.
Notice that the `description` fields have `cookies.google_analytics.*` values: (from the `cookies.php` file we just
created).

```php
        'strictly_necessary' => [
            ...
            ...
        ],
        'targeting' => [
            [
                'name' => '_ga',
                'description' => 'cookies.google_analytics._ga_description',
                'duration' => 'cookies_consent::messages.years',
                'duration_count' => 2,
                'policy_external_link' => 'https://policies.google.com/privacy?hl=en-US',
            ],
            [
                'name' => '_gid',
                'description' => 'cookies.google_analytics._gid_description',
                'duration' => 'cookies_consent::messages.days',
                'duration_count' => 1,
                'policy_external_link' => 'https://policies.google.com/privacy?hl=en-US',
            ],
            [
                'name' => '_gat',
                'description' => 'cookies.google_analytics._gat_description',
                'duration' => 'cookies_consent::messages.minutes',
                'duration_count' => 1,
                'policy_external_link' => 'https://policies.google.com/privacy?hl=en-US',
            ],
        ],

```

## How to check if a cookie category is allowed

### Backend code

You can use the `$_COOKIE` global object, in order to check for the appropriate cookie.

Now you can use this object in your Blade files like this:

```bash
$_COOKIE[config('cookies_consent.cookie_prefix') . {{ COOKIE_NAME }}]
```

For example, An application that wants to load the Google Analytics script only if the user has given their consent to
the `targeting` cookie category,
might do the following:

```php
<!-- Check the 'targeting' cookie: -->
@if(isset($_COOKIE[config('cookies_consent.cookie_prefix') . 'cookies_consent']))
    @php
        $cookiesConsent = json_decode($_COOKIE[config('cookies_consent.cookie_prefix') . 'cookies_consent'], true);
    @endphp
    @if(isset($cookiesConsent['targeting']) && $cookiesConsent['targeting'] && config('app.google_analytics_id'))
        <!-- Google Analytics -->
        <script defer async>
            (function (i, s, o, g, r, a, m) {
                i['GoogleAnalyticsObject'] = r;
                i[r] = i[r] || function () {
                    (i[r].q = i[r].q || []).push(arguments)
                }, i[r].l = 1 * new Date();
                a = s.createElement(o),
                    m = s.getElementsByTagName(o)[0];
                a.async = 1;
                a.src = g;
                m.parentNode.insertBefore(a, m)
            })(window, document, 'script', 'https://www.google-analytics.com/analytics.js', 'ga');

            window.ga('create', '{{ config('app.google_analytics_id') }}', 'auto');
            window.ga('set', 'anonymizeIp', true);
            window.ga('send', 'pageview');
        </script>
    @endif
@endif
```

In this example, we checked whether
the `$_COOKIE[config('cookies_consent.cookie_prefix') . 'cookies_consent_targeting']` key exists or not.

### Frontend code

In the browser, read the `{cookie_prefix}cookies_consent` cookie from `document.cookie` and parse its JSON value:
one boolean per cookie category, keyed by the category name.

## Customization

### Customizing the component texts

The package registers its translations under the `cookies_consent` namespace, so you override them the way Laravel
documents for any package: create `lang/vendor/cookies_consent/{locale}/messages.php` and define only the keys you
want to change. Everything you do not define keeps coming from the package, including future fixes.

```php
// lang/vendor/cookies_consent/en/messages.php
<?php

return [
    'title' => 'Cookies on this site',
    'description' => 'We use cookies to ...',
];
```

If you prefer to start from the full files, publish them:

```bash
php artisan vendor:publish \
--provider="SciFY\LaravelCookiesConsent\LaravelCookiesConsentServiceProvider" \
--tag="cookies-consent-translations"
```

This copies every locale to `lang/vendor/cookies_consent/`. Keep only the locales and keys you change and delete the
rest, otherwise your copies shadow the package strings and you will not receive translation fixes.

The plugin comes with many built-in languages. To add a language, create `lang/vendor/cookies_consent/{locale}/messages.php`
with all the keys of `lang/en/messages.php`.

**Upgrading from a version before 5.1:** translations published earlier live in `lang/vendor/scify/laravel-cookie-guard/`
and replace the package files completely. That directory is still read, with a warning in the log, but support for it
is removed in v6. Move the strings you changed to `lang/vendor/cookies_consent/{locale}/messages.php` and delete the old
directory.

### Customizing the component contents

If you need full control over the contents of the cookies dialog, you can publish the views of the package:

```bash
php artisan vendor:publish \
--provider="SciFY\LaravelCookiesConsent\LaravelCookiesConsentServiceProvider" \
--tag="cookies-consent-components"
```

This will copy the view files over to `resources/views/components/vendor/scify/laravel-cookie-guard` directory.

## Development

In order to locally run the package, you should use a local Laravel application, in which you are going to install it.

Make sure that the `composer.json` file of the Laravel app has the following entry:

```text

"require": {
    "scify/laravel-cookie-guard": "@dev",
}
...
...
"repositories": [
        {
            "type": "path",
            "url": "../path/to/laravel-cookie-guard/",
            "options": {
                "symlink": true
            }
        }
    ],
"minimum-stability": "dev",
```

This will tell composer that the code for the package is of the `"@dev"` version and that it exists in the specified
path.

Then run:

```bash
composer update scify/laravel-cookie-guard --prefer-source
```

To fetch the local package.

Or, to prune everything and re-install:

```bash
rm -rf public/vendor/scify && \
rm -rf vendor/scify && \
composer require scify/laravel-cookie-guard && \
php artisan vendor:publish --provider="SciFY\LaravelCookiesConsent\LaravelCookiesConsentServiceProvider" --tag="cookies-consent-public" --force
```

### Testing

This project uses [Pest](https://pestphp.com/) for testing. To execute the test suite, run:

```bash
composer test
```

## FAQ

**Question:** Is this plugin free to use?

**Answer:** Yes. This plugin is totally free and developed as
an [Open-Source project](https://github.com/scify/laravel-cookie-guard).

---

**Question:** How long do the cookies last?

**Answer:** The duration is set in days, in `config/cookies_consent.php` file. In order to publish this file, run

```bash
php artisan vendor:publish \
--provider="SciFY\LaravelCookiesConsent\LaravelCookiesConsentServiceProvider" \
--tag="cookies-consent-config"
```

The configuration file will be published to `config/cookies_consent.php`.

Then, edit the `cookie_lifetime` field (in days), and update the duration declared for the
`{cookie_prefix}cookies_consent` cookie in the `strictly_necessary` category to match.

---

**Question:** Will the cookie consent window show every time?

**Answer:** No. As soon as the user clicks one of the "Accept all", "Accept selection", or "Decline all", the selection
will be stored in another cookie, and the window won't pop up again, until this cookie expires, or is deleted.

---

**Question:** In which languages is the plugin available?

**Answer:** The plugin has 24 built-in languages; see the `lang/` directory of the package for the list. If you would
like to add a language, create `lang/vendor/cookies_consent/{locale}/messages.php` in your application with all the
keys of the package's `lang/en/messages.php` (see [Customizing the component texts](#customizing-the-component-texts)).
If you add a new language, consider also opening
a [pull request](https://github.com/scify/laravel-cookie-guard/pulls), in order for this language to be included in
the plugin.

---

**Question:** Does this plugin work with all Laravel versions?

**Answer:** The package requires PHP 8.2 or newer and Laravel 12 or 13. We test it against Laravel 12 on PHP 8.2,
8.3 and 8.4, and against Laravel 13 on PHP 8.3 and 8.4. The plugin's
simplicity allows it to work with other Laravel versions, but if you try it with a version other than the tested ones and
it does not work, please open an issue on [GitHub](https://github.com/scify/laravel-cookie-guard/issues).

---

**Question:** If I install later a new cookie category, how can I force the plugin to "reset" and show again?

**Answer:** The easiest way is to publish the configuration file, and change the `cookie_prefix` field. This will force
the plugin to show again.

## Changelog

Please see [CHANGELOG](CHANGELOG.md) for more information on what has changed recently.

## Contributing

Please see [CONTRIBUTING](CONTRIBUTING.md) for general details.

### PHP code style - Laravel Pint

This application uses [Laravel Pint](https://laravel.com/docs/9.x/pint) in order to perform code-style.

In order to run the styler, run :

```bash
./vendor/bin/pint --test -v # the --test will not do any changes, it will just output the changes needed

./vendor/bin/pint -v # this command will actually perform the code style changes
```

### Releasing a new version

Releases follow [Semantic Versioning](https://semver.org/): increase the **major** version for changes that break the
apps that use the package, the **minor** version for new features and compatible changes, and the **patch** version
for bug fixes only. Packagist reads the version from the git tag `vX.Y.Z`; `package.json` carries the same number.
Every change gets an entry under `## Unreleased` in [CHANGELOG.md](CHANGELOG.md) in the pull request that makes it.

`main` accepts changes only through pull requests with passing status checks, so a release goes through a pull
request. To release version `X.Y.Z` from an up-to-date `main`:

1. Create a branch, for example `git switch -c release/vX.Y.Z`. In `CHANGELOG.md`, rename `## Unreleased` to
   `## vX.Y.Z - <short title>`. Start the section with one paragraph that says what kind of release it is, and whether
   the apps must re-publish the assets (`php artisan vendor:publish --tag=cookies-consent-public --force`).
2. If the release changes the JavaScript or the styles, run `npm run build` and commit the files in `public/`.
3. Set the version. This updates `package.json` and `package-lock.json`, without a commit or a tag:

   ```bash
   npm version X.Y.Z --no-git-tag-version
   ```

4. Commit, push and open a pull request. Merge it when CI passes:

   ```bash
   git add CHANGELOG.md package.json package-lock.json public
   git commit -m "Release vX.Y.Z"
   git push -u origin release/vX.Y.Z
   gh pr create --title "Release vX.Y.Z" --body "Release vX.Y.Z. See CHANGELOG.md."
   ```

5. Tag the merge commit on `main` and push the tag. Packagist picks up the tag automatically:

   ```bash
   git switch main && git pull --ff-only
   git tag -a vX.Y.Z -m "vX.Y.Z"
   git push origin vX.Y.Z
   ```

6. Create the GitHub release, with the changelog section as the release notes:

   ```bash
   awk '/^## vX\.Y\.Z /{found=1; next} /^## /{found=0} found' CHANGELOG.md > release-notes.md
   gh release create vX.Y.Z --title "vX.Y.Z - <short title>" --notes-file release-notes.md --verify-tag
   rm release-notes.md
   ```

## Credits

- [SciFY Dev Team](https://github.com/scify)

## License

The MIT Licence. Please see the [Licence File](LICENCE.md) for more information.
