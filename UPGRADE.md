# Upgrade guide

Versions not listed here need no action. Back up the database before upgrading.

## Upgrading To 1.0.0

Requires October CMS 4.x and PHP 8.4 (8.2 from 1.0.4). Run `php artisan october:migrate`. Enforcement is off by
default; review **Settings → System → Two-Factor Authentication** and decide whether to enforce 2FA for super users
or for everyone.

## Upgrading To 1.0.3

Run `php artisan october:migrate`. TOTP codes are now single use within the validation window, and the new
**Verification window** setting on the Enforcement tab defaults to 1 (±30 seconds).

## Upgrading To 1.0.4

The minimum PHP version drops from 8.4 to 8.2.

## Upgrading To 1.0.5

**Security release. Upgrade every installation running 1.0.0 – 1.0.4.** Two flaws let anyone who knew a backend
user's password bypass 2FA entirely; both are fixed.

The plugin now requires the GD extension (`ext-gd`), so run `composer update`. Run `php artisan october:migrate` to
record the version. Open the plugin settings once and confirm the **Verification window** value, which now has a
stored default.

## Upgrading To 1.0.6

Run `php artisan october:migrate`.

Settings are validated on save against the ranges the form shows. A value outside them is reported on the first
save of the settings page; correct it and save again.

Trusted-device cookies are now issued per user. Existing cookies are moved to the new name on first use, so nobody
has to re-trust a browser.

After signing in with a recovery code, disabling 2FA and rotating recovery codes in **My Account** accept the
account password instead of the authenticator code, so a user who lost their device can re-enrol.
`php artisan tfa:disable <login>` (or `--all`) disables 2FA from the console.

## Upgrading To 1.1.0

Run `php artisan october:migrate` to record the version. The plugin now fires `renatio.tfa.*` events (see the
**Events** section of the README); nothing changes unless you listen to them.
