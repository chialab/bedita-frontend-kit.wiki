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
        $events = $this->Calendar->groupByDay($query, ...$this->Calendar->today());
        $events = $this->paginate($query);

        $this->set(compact('events'));
    }
}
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