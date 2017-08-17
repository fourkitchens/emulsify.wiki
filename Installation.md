## Requirements

  1. [Node (we recommend NVM)](https://github.com/creationix/nvm)
  2. [Gulp](http://gulpjs.com/)
  3. [Composer](https://getcomposer.org/)
  4. Optional: [Yarn](https://github.com/yarnpkg/yarn)

## Quickstart (Emulsify Standalone)

  1. `composer create-project fourkitchens/emulsify --stability dev --no-interaction emulsify`
  2. `cd emulsify`
  3. `npm install` or `yarn install`

## Drupal-specific installation

### In a Composer-based Drupal install (recommended)

  1. `composer require fourkitchens/emulsify`
  2. `cd web/themes/contrib/emulsify/`
  3. `npm install` or `yarn install`
  4. Optional (but recommended): Create "child" theme `drush emulsify "Theme Name"` (more details below)
  5. Enable the theme in Drupal

### In a non-Composer Drupal install (e.g. tarball download from drupal.org)

  1. `cd themes/custom` (You may need to create this directory)
  2. `composer create-project fourkitchens/emulsify --stability dev --no-interaction emulsify`
  3. `cd emulsify`
  4. `npm install` or `yarn install`
  5. Optional (but recommended): Create "child" theme `drush emulsify "Theme Name"` (more details below)
  6. Enable the theme in Drupal
