# How to Install Emulsify without Composer
Authored by [Amazing Rando](https://github.com/amazingrando).

_It isn't recommended to install Emulsify without composer. Instructions provided for reference only._

## Legend
- `$ROOT` is the root of your Drupal installation.
- `$THEME_NAME` is the folder name for your theme, e.g. "emulsify"

## Instructions
1. Download Emulsify as `$ROOT/themes/custom/$THEME_NAME`
2. Download [Pattern Lab Twig Edition](https://github.com/pattern-lab/edition-php-twig-standard/releases/download/v2.2.1/twig-standard.zip) as `$ROOT/themes/custom/$THEME_NAME/pattern-lab`
3. Remove `$ROOT/themes/custom/$THEME_NAME/pattern-lab/source`
4. Create a symbolic link from `$ROOT/themes/custom/$THEME_NAME/components` to `$ROOT/themes/custom/$THEME_NAME/pattern-lab/source`
5. Download https://github.com/drupal-pattern-lab/add-attributes-twig-extension and copy `add_attributes.function.php` to `$ROOT/themes/custom/$THEME_NAME/components/_twig-components/functions/`
6. Download https://github.com/drupal-pattern-lab/bem-twig-extension and copy `bem.function.php` to `$ROOT/themes/custom/$THEME_NAME/components/_twig-components/functions/`
7. Download https://github.com/drupal-pattern-lab/attach-library-twig-extension and copy `pl_attach-library.function.php` to `$ROOT/themes/custom/$THEME_NAME/components/_twig-components/functions/`
8. Install the [Component Libraries module](https://www.drupal.org/project/components)
9. Install the [Unified Twig Extensions module](https://github.com/drupal-pattern-lab/unified-twig-extensions)
10. In `$ROOT/themes/custom/$THEME_NAME/package.json` remove `"postinstall": "./scripts/pattern_lab.sh && ./scripts/twig_functions.sh"`.
11. `cd $ROOT/themes/custom/$THEME_NAME`
12. Run `yarn` or `npm install`
13. Run `yarn start` or `npm start` (edited)