FrontendKit extends the base `TwigView` with new twig filters and a bunch of helpful helpers.

## Usage

**src/View/AppView.php**
```php
<?php

namespace App\View;

use Cake\Core\Configure;
use Chialab\FrontendKit\View\AppView as BaseAppView;

/**
 * Application View
 *
 * Your application's default view class
 *
 * @link https://book.cakephp.org/3/en/views.html#the-app-view
 */
class AppView extends BaseAppView
{
    /**
     * @inheritDoc
     */
    public function initialize(): void
    {
        parent::initialize();

        if (!empty(Configure::read('FrontendPlugin'))) {
            $this->setTheme(Configure::read('FrontendPlugin'));
        }
    }
}
```

## Methods

* `__`, `__d`, `__n`, `__x`, `__dn` for localization

## Filters

* `localize` for localization (deprecated)
* `sort_by`: sort items by field
* `sort_by_multi`: sort items by multiple fields

## Third party helpers

* [`I18n`](https://github.com/bedita/i18n)
* [`Rna`](https://github.com/chialab/rna-cakephp)
* [`Identity`](https://github.com/cakephp/authentication) (for staging sites)

## Custom helpers

### `DateRanges`

##### `function formatRange($range)`

Format event's date ranges.

**Example**

```twig
<ul>
    {% for range in object.date_ranges %}
        <li>{{ DateRanges.formatRange(range) }}</li>
    {% endfor %}
</ul>
```

##### `function getClosestRange(array $ranges)`

Get the closest date to the current time in a list of ranges.

### `Thumb`, `Media` and `Poster`

See the [Images](./Images) section.

### `Manager`

##### `function isEnabled()`

Check if staging features are enabled.


##### `function getViewUrl()`

Get the CMS url to edit the current page main content.
