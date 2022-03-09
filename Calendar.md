Events-rich frontends may require a lot of views for you objects: a calendar grid, a list of weekend events, sorting and filtering by date. All of those results can be achieved using the `CalendarComponent`.

The Calendar component can be used to load events, filter by date ranges and grouping by dates.

## Usage

First, make sure the controller correctly loads the Component:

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
        $query = $this->Objects->loadObjects([], 'events');
        $query = $this->Calendar->findGroupedByDay($query, ...$this->Calendar->today());
        $events = $this->paginate($query);

        $this->set(compact('events'));
    }
}
```

### Filtering

You can combine Calendar methods with other components. For example, a common use case is to filter events by category using the [`CategoryComponent`](./Categories):

```php
$query = $this->Objects->loadObjects([], 'events');
$query = $this->Calendar->findGroupedByDay($query, ...$this->Calendar->today());
$query = $this->Categories->filterByCategories($query, ['music']);
$events = $this->paginate($query);
```

A more complex filter can involve custom properties. In this case, you can refer to the [CakePHP documentation](https://book.cakephp.org/3/en/orm/query-builder.html) for building the query you need:

```php
$query = $this->Objects->loadObjects([], 'events');
$query = $this->Calendar->findGroupedByDay($query, ...$this->Calendar->today());
$query = $query->where(fn (QueryExpression $exp, Query $query) => $exp->notEq(
    new FunctionExpression('JSON_EXTRACT', [
        new IdentifierExpression($query->getRepository()->aliasField('custom_props')),
        '$.priority',
    ]),
    'low'
));
$events = $this->paginate($query);
```

### Range methods

The component exposes a list of methods useful to generate filter date ranges. You can pass the result to Calendar methods spreading arguments like in the examples above.

**whole day**
```php
[$start, $end] = $this->Calendar->today();
```

**Starting from now**
```php
[$start, $end] = $this->Calendar->today(false);
```

**Tomorrow**
```php
[$start, $end] = $this->Calendar->tomorrow();
```

**Whole week**
```php
[$start, $end] = $this->Calendar->thisWeek();
```

**Remaining week**
```php
[$start, $end] = $this->Calendar->thisWeek(false);
```

**Whole weekend**
```php
[$start, $end] = $this->Calendar->thisWeekend();
```

**Remaining weekend**
```php
[$start, $end] = $this->Calendar->thisWeekend(false);
```

**Whole month**
```php
[$start, $end] = $this->Calendar->thisMonth();
```

**Remaining month**
```php
[$start, $end] = $this->Calendar->thisMonth(false);
```
