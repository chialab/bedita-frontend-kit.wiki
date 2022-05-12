Topbars, footer links, sidenav lists can host page menu. Menu in a BEdita project are often portions of the website tree. Those data can be fetched using a dedicated `Menu` component that uses its own objects loader (menu need different hydration from other page sections).

## Usage

First, make sure the component is loaded in the controller:

```php
$this->loadComponent('Chialab/FrontendKit.Menu');
```

Then, you can use it to load portions of the tree:

```php
public function beforeRender()
{
  $menu = $this->Menu->load($this->Publication->getPublication()->id);
  $footer = $this->Menu->load('footer');

  $this->set(compact('menu', 'footer'));
}
```

Please note that the `Menu` component only loads branches with the `menu = true` param in the tree.

### Configuration

By the default, the `Menu` objects loader is configured to load hydrate children and to not include any other relation. You can change loader configuration when loading the component:

```php
$this->loadComponent('Chialab/FrontendKit.Menu', [
  'menuLoader' => [
     // load branches poster images
     'objectTypesConfig' => ['folders' => ['include' => 'poster']],
   ],
]);
```

You can also configure the depth of the loading:

```php
$this->loadComponent('Chialab/FrontendKit.Menu', [
  'depth' => 2,
]);
```
Furthermore, each `Menu::load()` invocation can pass its own loader configuration as well as the depth:

```php
$menu = $this->Menu->load($this->Publication->getPublication()->id);
$footer = $this->Menu->load('footer', ['include' => 'has_links'], ['has_links' => 2], 2);
```

