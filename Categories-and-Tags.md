**Categories** and **Tags** are two of the most used features to group, sort and filter objects. In BEdita, they are treated as associated entities through the `Categories` or `Tags` association.

Since filtering categories is not as easy as one thinks, Frontend Kit provides a `CategoriesComponent` and a `TagsComponent` that can be used to enrich loading queries.

## Usage

First, load the component in the controller `initialize` method:

**src/Controller/AppController.php**
```php
/**
 * @inheritDoc
 */
public function initialize(): void
{
    parent::initialize();

    $this->loadComponent('Chialab/FrontendKit.Categories');
    $this->loadComponent('Chialab/FrontendKit.Tags');
}
```

### Categories

You can fetch a category entity using the `loadByName` method:

```php
$category = $this->Categories->loadByName('music', 'events');
```

The `load` method can be used to get all categories for a given type:

```php
$categories = $this->Categories->load('events');

$this->set(compact('categories'));
```

It is also possibile to specify a parent category:

```php
$parentCategory = $this->Categories->loadByName('music', 'events');
$categories = $this->Categories->load('events', $parentCategory->id);

$this->set(compact('categories'));
```

### Tags

The `load` method can be used to fetch tags:

```php
$tags = $this->Categories->load('events');

$this->set(compact('tags'));
```

### Filters

#### Filter children by category

```php
$query = $this->Objects->loadObjects(['parent' => 'parent-uname']);
$query = $this->Categories->filterByCategories($query, ['music']);
```

#### Exclude some categorized objects

```php
$query = $this->Objects->loadObjects();
$query = $this->Categories->filterExcludeByCategories($query, ['soccer']);
```

#### Filter children by tag

```php
$query = $this->Objects->loadObjects(['parent' => 'parent-uname']);
$query = $this->Tags->filterByTags($query, ['music']);
```

#### Exclude some tagged objects

```php
$query = $this->Objects->loadObjects(['parent' => 'parent-uname']);
$query = $this->Tags->filterExcludeByTags($query, ['soccer']);
```

### Strategies

Basically, there are two methods to filter/filter out objects using categories:

* `in`: collect all object ids that have the requested category and check if the current object (in the query) is in the list
* `exists`: check the existence of a record in the linking table between object and category

Each method can have a significant impact in loading times, depending on the quantity of objects to filter out. If the parent query already applies a filter, the `exists` strategy could be more efficient.

```php
$query = $this->Objects->loadObjects(['id' => [1, 14, 27, 40]]);
$query = $this->Categories->filterByCategories($query, ['music'], 'exists');
```