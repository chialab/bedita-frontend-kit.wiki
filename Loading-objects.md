## Objects

The `ObjectsComponent` is the component to use to fetch data from the database using BEdita models and actions. Since some associations are type agnostic, the component is in charge to hydrate properties and configured relations in order to collect needed data.

<details>
  <summary><strong>Why we needed this?</strong></summary>

  BEdita relations are defined using *left* and *right* types. When the *right* type is an abstract type (`objects` in general) BEdita loads data using the generic `Table` (`ObjectsTable` in general). It means that the loader is not aware of properties defined for concrete types such as events with their date ranges.

  The `ObjectsComponent` hydrate missing properties for fetched objects using their object type.
</details>

Hydration uses lazy loading. It means that objects are not actually fetched until they are iterated or required by the controller or the view. For example, you can't use indexes to access the result of a `->loadObjects()` but you still use a `foreach` to iterate the result and  fetch data.

Even if objects are lazy loaded, it is **strongly** recommended to not pollute the `Objects` component configuration.

### Usage and configuration

**src/Controller/AppController.php**
```php
<?php
declare(strict_types=1);

namespace App\Controller;

use Cake\Controller\Controller;

/**
 * Base controller.
 *
 * @property \Chialab\FrontendKit\Controller\Component\ObjectsComponent $Objects
 */
class AppController extends Controller
{
    /**
     * Name of base folder.
     *
     * @var string
     */
    protected const BASE_FOLDER = 'my-publication-folder';

    /**
     * @inheritDoc
     */
    public function initialize(): void
    {
        parent::initialize();

        $this->loadComponent('Chialab/FrontendKit.Objects', [
            // defines the relations to ALWAYS include for each type (`objects` is the general fallback)
            'objectTypesConfig' => [
                'objects' => ['include' => 'poster'],
                'folders' => ['include' => 'poster,see_also'],
                'events' => ['include' => 'poster,has_locations'],
            ],
            // the hydration depth level for each association
            'autoHydrateAssociations' => [
                'children' => 3,
            ],
        ]);
    }
}
```

### Examples

#### Load folder children

```php
$children = $this->Objects->loadObjects(['parent' => 'parent-uname']);

#### Load an object by uname

```php
$object = $this->Objects->loadObject('uname');
```

#### Load an object with all hydrated relations

```php
$object = $this->Objects->loadFullObject('uname');
```

#### Load an object with specific relations

```php
$object = $this->Objects->loadObject('uname', ['include' => 'relationName']);
```

## Calendar

The `CalendarComponent` can be use to filter and group events list in order to create calendar views.  
First, make sure the Controller correctly loads the `Calendar` Component:

```php
class AppController extends Controller {
    public function initialize(): void
    {
        parent::initialize();

        $this->loadComponent('Chialab/FrontendKit.Calendar');
    }
}

```

Then, you can use it to manipulate the load query:

```php
class AppController extends Controller {
    public function today()
    {
        $today = FrozenDate::today();
        $events = $this->Calendar->groupByDay($this->Objects->loadObjects([], 'events'), $today, $today->addDay(1))
            ->toArray();

        $this->set(compact('events'));
    }
}
```