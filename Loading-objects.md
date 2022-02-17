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