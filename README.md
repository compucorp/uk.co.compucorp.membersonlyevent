# Members Only Event

## Overview
Allow some events to be accessible only by users with CiviCRM Memberships, and you can also allow users with certain membership types to access certain events.

## Requirements
CiviCRM 5.51 or later. The automated tests run on CiviCRM 6.4.1 with PHP 8.3.

## Running the tests
The PHPUnit tests are under `tests/phpunit` and need an installed CiviCRM site with `cv` on the `PATH`, this extension enabled, and a separate empty test database set as `$GLOBALS['_CV']['TEST_DB_DSN']` in `civicrm.settings.php`. From the extension directory, run:

```bash
phpunit9
```

The GitHub Actions workflow in `.github/workflows/tests.yml` builds such a site (CiviCRM 6.4.1 on the `compucorp/php-fpm.civicrm:8.3` image, MySQL 8.0) and runs this suite with PHPUnit 9 on every pull request.
