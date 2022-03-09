Categories are one of the most used features to group, sort and filter objects. In BEdita, they are treated as associated entities through the `Categories` (or `Tags`) association.

Since filtering categories is not as easy as one thinks, Frontend Kit provides a `CategoriesComponent` that can be used to enrich loading queries.

## Usage

**src/Controller/AppController.php**
```php
/**
 * @inheritDoc
 */
public function initialize(): void
{
    parent::initialize();

    $this->loadComponent('Chialab/FrontendKit.Categories');
}
```

### Strategies

Basically, there are two methods to filter/filter out objects using categories:

* `in`: collect all object ids that have the requested category and check if the current object (in the query) is in the list
* `exists`: check the existence of a record in the linking table between object and category

Each method can have a significant impact in loading times, depending on the quantity of objects to filter out. If the parent query already applies a filter, the `exists` strategy could be more efficient.