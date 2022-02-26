Placeholders are used to inline or embed resources, such as images and media, in objects' text fields.

This references are expressed as HTML comments like `<!-- BE-PLACEHOLDER.<id>.<base64 params> -->` that can be replaced with custom embed cards. Related items can be found under the `placeholders` relation of the main object.

> Please note that this feature requires the [`BEdita/Placeholder`](https://github.com/bedita/placeholders) plugin, follow the link for installation instructions.

## Usage

The Frontend Kit `Placeholders` helper simplify replacements by parsing text fields and trying to render a template element. Custom templates must be located under the `Element/Placeholders` path, using the object type as filename. The helper will try to fallback to the `Element/Placeholder/objects.twig` template if the specific type cannot be found.

### Example

A BEdita document with media placeholders will look like:

```json
{
    "id": "4",
    "type": "documents",
    "body": "<p>Look a this image <!-- BE-PLACEHOLDER.2 --></p><p>Then watch the the video</p><!-- BE-PLACEHOLDER.3 -->",
    "placeholder": [
        {
            "id": "2",
            "type": "image",
            "media_url": "...",
            "param": {
                "body": [
                    {
                        "offset": 21,
                        "length": 25
                    }
                ]
            }
        },
        {
            "id": "3",
            "type": "video",
            "media_url": "...",
            "param": {
                "body": [
                    {
                        "offset": 81,
                        "length": 25
                    }
                ]
            }
        }
    ]
}
```

Use the `Placeholders` helper to render the document's body replacing comments with template elements:

**Template/Pages/documents.twig**
```twig
<div class="body">
    {{ Placeholders.template(object, 'body') }}
</div>
```

**Template/Element/Placeholders/images.twig**
```twig
{{ Thumb.image(object, 'default', { 'alt': object.title })|raw }}
```
> The `object` variable in the template above represents the media entity, use `parent` to refer to the main document.

**Template/Element/Placeholders/videos.twig**
```twig
<video id="{{ parent.id }}-{{ object.id }}">
    <source src="{{ object.media_url }}">
</video>
```