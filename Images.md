Images are often uploaded with the CMS using high resolutions. When used in the frontend, they probably need to correctly resized, compressed or trimmed.

## Thumbnails

In order to create the correct file to use in the frontend, you need to use the `Thumb` helper.

### Render `<img />` blocks

The `Thumb` helper can be used to generate an `<img>` tag with the generated source:

```twig
{{ Thumb.image(image, 'default', { 'alt': img.title })|raw }}
```

Otherwise, you can use the `url` method to only generate the source url:

```twig
<img src="{{ Thumb.url(image) }}" />
```

### Presets

Both `Thumb.image` and `Thumb.url` accept as second argument the preset name to use. Presets are useful to define a common set of rules that the thumb generator should use. They can be defined in the global app configuration:

**config/app.php**
```php
return [
    /*
     * Thumbnails configuration.
     *
     * - `allowAny`: set this to `true` to allow clients to pass thumbnail options in request.
     *      Should be set to `false` on production systems, where only presets are allowed.
     * - `presets`: list of named presets. Presets are set of options that allow clients to
     *      generate thumbnails of different formats without giving them full power over thumbnail
     *      options, which might lead to DoS attacks.
     * - `generators`: configured generators. Different generators will generate thumbnails using
     *      different systems. For instance, you may have a default generator that generates the
     *      thumbnails using GD or Imagik, an asynchronous generator that enqueues thumbnail jobs,
     *      an external generator that invokes a remote API, ...
     */
    'Thumbnails' => [
        'allowAny' => filter_var(env('THUMBNAILS_ALLOW_ANY', true), FILTER_VALIDATE_BOOLEAN),
        'presets' => [
            'default' => [
                // 'generator' => 'async',
                'w' => 768,
                'h' => 576,
                'fm' => 'webp',
            ],
            'cover' => [
                'h' => 256,
                'fm' => 'webp',
            ],
            'avatar' => [
                'w' => 256,
                'h' => 256,
                'fm' => 'webp',
                'fit' => 'crop',
            ],
        ],
        'generators' => [
            'default' => [
                'className' => 'BEdita/Core.Glide',
                // 'cache' => 'thumbnails',
                'url' => env('THUMBNAILS_DEFAULT_URL', null),
            ],
            'async' => [
                'className' => 'BEdita/Core.Async',
                // 'baseGenerator' => 'default',
                'url' => env('THUMBNAILS_ASYNC_URL', null),
            ],
        ],
    ],
];
```

Please refer to the Glide documentation for [presets specifications](https://glide.thephpleague.com/2.0/config/defaults-and-presets/).

## Poster

The `Thumb` helper can be used to images only and it is specifically designed to generate thumbs.

A more general helper is `Poster`, that can generate source URLs for plain `images` objects and images that are bound to a generic object using the `poster` relation.  
This helper automatically detects the correct entity to render and exposes some other methods to control the output.

### Render a poster image

```twig
{% if Poster.exists(object) %}
    {{ Poster.image(object)|raw }}
{% endif %}
```

or 

```twig
<img src="{{ Poster.url(object) }}" />
```

### Exists and fallback

When the helper can't find an image candidate, it will render a fallback image if configured:

**config/app.php**
```php
return [
    'FallbackImage' => 'fallback-image.png',
];
```

**With fallback**

```twig
{{ Poster.image(object)|raw }}
```

**Without fallback**
```twig
{% if Poster.exists(object) %}
    {{ Poster.image(object)|raw }}
{% endif %}
```

### Aspect and orientation

Sometimes, using presets is not enough and you need to handle images metadata in order to correctly render them. For example, it can be useful to know the orientation of the image if it affects the page layout.

```twig
{% if Poster.exists(object) %}
    <img src="{{ Poster.url(object) }}" data-orientation="{{ Poster.orientation(object) }}" />
{% endif %}
```

### Position

Some projects define two custom properties for `images`: `position_x` and `position_y`. Those properties can be used to detect the main area of the image in order to crop it correctly using the CSS rules `object-fit` and `object-position`.

```twig
<img
    src="{{ Poster.url(object) }}"
    style="object-fit: cover; object-position: {{ Poster.position(object) }}"
/>
```

### Variants

Editors can provide more of one poster image for an object. For example, the first one may be used for desktop viewports, while the second one for phones and tablets.

Using the `Poster` helper you can access to a specific image using its index:

```twig
{% if Poster.exists(object, { 'variant': 1 }) %}
    {{ Poster.image(object, 'default', { 'alt': img.title }, { 'variant': 1 })|raw }}
{% endif %}
```
