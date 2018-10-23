## Requirements

  1. [Node (we recommend NVM)](https://github.com/creationix/nvm)
  2. [Gulp](http://gulpjs.com/)
  3. [Composer](https://getcomposer.org/)
  4. Optional: [Yarn](https://github.com/yarnpkg/yarn)

## Prototyping (separate from Drupal, Wordpress, etc.)
Emulsify supports both NPM and YARN.

Install with NPM:
`composer create-project fourkitchens/emulsify --stability dev --no-interaction emulsify && cd emulsify && npm install`

Install with Yarn:
`composer create-project fourkitchens/emulsify --stability dev --no-interaction emulsify && cd emulsify && yarn install`

## Committing to Emulsify

1. Clone the repository and cd into the created directory
2. `composer install`
3. `yarn (or npm) install`

## Drupal installation

### In a Composer-based Drupal install (recommended)

1. Require emulsify in your project `composer require fourkitchens/emulsify`
2. Create your new theme by cloning emulsify `php emulsify.php "THEME NAME"` (Run `php emulsify.php -h` for other available options)
3. Move into your theme directory `cd $ROOT/themes/custom/THEME_NAME/`
4. Install the theme dependencies `npm install` or `yarn install`
5. Enable your theme and its dependencies `drush then THEME_NAME -y && drush en components unified_twig_ext -y`
6. Proceed to [the "Starting Pattern Lab"](https://github.com/fourkitchens/emulsify#starting-pattern-lab-and-watch-task) section

If you're not using a Composer-based Drupal install (e.g. tarball download from drupal.org) installation [instructions can be found on the Wiki](https://github.com/fourkitchens/emulsify/wiki/Installation).

Troubleshooting Installation: See [Drupal Installation FAQ](https://github.com/fourkitchens/emulsify/wiki/Installation#drupal-installation-faq).

_Note: Once you're created your custom theme, you can remove Emulsify as a dependency of your project. If you'd like to get updates as we push them, solely for educational/best-practice information, feel free to leave it in and receive the updates. Updating Emulsify will not affect your custom theme in any way._

### In a non-Composer Drupal install (e.g. tarball download from drupal.org)

  1. `cd themes/custom` (You may need to create this directory)
  2. `composer create-project fourkitchens/emulsify --stability dev --no-interaction emulsify`
  3. `cd emulsify`
  4. `npm install` or `yarn install`
  5. Move the Unified Twig Extension module from `themes/custom/emulsify/vendor/drupal-pattern-lab/unified-twig-extensions/` to `modules/unified-twig-extensions`. (You can do this from the Drupal root with `cp -r themes/custom/emulsify/vendor/drupal-pattern-lab/unified-twig-extensions/ modules/unified-twig-extensions`)
  6. Enable Emulsify and its dependencies `drush en emulsify components unified_twig_ext -y`
  7. Optional: Create cloned theme `drush emulsify "Theme Name"` (You may need to run `drush cc drush` to clear the drush cache. Also, you can run `drush help emulsify` for other available options)
  8. Enable your new theme in Drupal

### Drupal installation FAQ

**Do I need to run `npm install` or `yarn install` on Emulsify if I use the drush command to create my own custom clone?**

No. Your new custom theme is not a subtheme of Emulsify, and has no references to the original Emulsify contributed theme. You should do all development on the new cloned theme, including running any npm/gulp tasks or doing any local gulp config.

**Do I have to use the drush command or can I just use Emulsify as-is?**

You can use Emulsify as your theme!

However, any changes you make to the components will be overwritten if you update Emulsify. So, it's recommended that you run the drush command to create a clone, and make your customizations there.

**I enabled Emulsify but I am getting a `Command emulsify needs the following extension(s) enabled to run: emulsify.` message.**

Try running `drush cc drush`. Even though the theme is enabled, you may still receive this error if drush doesn't recognize the command yet.
