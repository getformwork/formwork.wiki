Formwork has a lightweight approach to templating just using PHP scripts stored in `/templates/` directory. 

## Schemes
Schemes are YAML files containing metadata about templates such as the title and the fields displayed in the administration panel. For example the `page.yml` file which comes with fresh Formwork installations is the following:

```yaml
title: Page # Template title
default: true # Whether this is the default template when creating a new page
fields: # Template fields displayed in administration panel
    published: # Field identifier
        type: checkbox # Field type
        default: true # Default value
        label: '{{pages.status.published}}' # Field label, the value between {{ and }} is a translation string
    publish-date:
        type: date
        default: null
        label: '{{pages.page.publish-date}}'
        placeholder: '{{pages.page.no-date}}' # Field placeholder when value is empty
    unpublish-date:
        type: date
        default: null
        label: '{{pages.page.unpublish-date}}'
        placeholder: '{{pages.page.no-date}}'
    routable:
        type: checkbox
        default: true
        label: '{{pages.status.routable}}'
    visible:
        type: checkbox
        default: true
        label: '{{pages.page.visible}}'
    cacheable:
        type: checkbox
        default: true
        label: '{{pages.page.cacheable}}'
```

## Layouts
Layouts are useful when defining page structures. They allow to write only once the code for page head and footer, indicating where to inject the template contents. For example, we can define the `site` layout:

`templates/layouts/site.php`
```html+php
<!DOCTYPE html>
<html>
<head>
    <title><?= $page->title() ?> | <?= $site->title() ?></title>
    <?= $this->insert('_meta') ?>
    <link rel="stylesheet" href="<?= $this->assets()->uri('css/style.css', true) ?>">
</head>
<body>
<?= $this->insert('_menu') ?>
<?= $this->content() ?>
</body>
</html>
```

Now, in our templates we can call the defined layout by using `<?= $this->layout('site') ?>` so the engine will put the template contents in place of `<?= $this->content() ?>` called in the layout.

## Assets
The `$this->assets()` method gives a handy way to link template assets optionally followed by a `?v=` parameter. This is useful to invalidate the browser cache when the asset is modified:
```html+php
<link rel="stylesheet" href="<?= $this->assets()->uri('css/style.css', true) ?>">
```
Renders to (e.g.):
```html
<link rel="stylesheet" href="/templates/assets/css/style.css?v=5cf05ab8">
```

## Reference
### Global Variables

| Variable | Description |
|----------|-------------|
|`$this`   | Current template instance |
|`$site`   | Site instance |
|`$languages`| Languages instance |
|`$page`   | Current page |
|`$params` | Current route params |

### Functions

|    Function    | Description |
|----------------|-------------|
|`$this->name()` | Get template name |
|`$this->scheme()` | Get template scheme |
|`$this->assets()` | Assets helper instance |
|`$this->layout($name)` | Uses a given layout for the template |
|`$this->insert($name, $vars = array())` | Insert a template |
|`$this->content()` | **Only in layouts.** Inserts the template contents |
