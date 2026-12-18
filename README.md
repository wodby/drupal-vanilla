# Vanilla Drupal template

Build template for Wodby 2.0 [drupal-php](https://github.com/wodby/service-drupal-php) service with defined pipeline for Wodby CI.

This project is syncing with https://github.com/drupal/recommended-project and also adds the drush/drush package.

On Drupal 12, Drush 15 runs through Drupal's `dr` command, for example `dr cache:rebuild` or `dr updatedb`; it has no
`drush` command and no `site:install`. Drush 15 is a release candidate, and its code generator supports Drupal 12 only
on its 4.x development branch, so both are required with stability flags until stable releases are available.

For Vanilla Drupal docker image see [wodby/drupal](https://github.com/wodby/drupal).
