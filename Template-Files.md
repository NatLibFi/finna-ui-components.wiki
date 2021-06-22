- implement a single reusable UI element
- contain only UI-related code
- may only use vanilla PHP (with a few exceptions)
- may be made up of other components
- can expect all provided data to be translated, escaped and otherwise valid for output.

## Allowed PHP code

Component templates should only contain reusable UI-related code written in vanilla PHP. 

Using vanilla PHP

- helps in keeping application logic out
- makes component templates more portable, so they can be used with tools like Pattern Lab
- makes onboarding easier for frontend developers not familiar with VuFind and PHP.

However, there are a few exceptions, listed below.

### `$this->render()`

Component templates may include other components using the laminas-view [`PhpRenderer::render($nameOrModel, $values = null)`](https://docs.laminas.dev/laminas-view/php-renderer/#render) method.

The file name should contain the full path starting from the `components` folder.

Example:

```php
<?= $this->render('components/molecules/navigation/finna-nav-item/finna-nav-item.phtml', $__item); ?>
```

### `$this->htmlAttributes()`

Component templates may use the `HtmlAttributes` view helper to create new `HtmlAttributesSet` objects. 

Templates should support an `$attributes` parameter variable for the outermost HTML element, adding the component's [[machine name|File Paths and Names#componentName]] as a class or setting it as an id.

Example:

```php
<div<?= $this->htmlAttributes($attributes ?? [])->add('class', ['finna-panel', 'panel']) ?>>
```

`HtmlAttributes` and `HtmlAttributesSet` are likely to be added to laminas-view in the near future.

### `$this->headLink()->appendStylesheet()` and `$this->headLink()->prependStylesheet()`

Component templates should include additional CSS files using the `HeadLink` helper.

### `$this->imageLink()`

Component templates should create image paths using the `ImageLink` helper.

### `$this->headScript()` and `$this->inlineScript()`

Component templates should include JavaScript files using either the `HeadScript` or the `InlineScript` view helper.

The file name should contain the full path starting from the `components` folder.

Example:

```php
<?php $this->headScript()->appendFile('components/organisms/navigation/finna-tabs-nav/finna-tabs-nav.js'); ?>
```

### `$this->jsTranslations()->addStrings()`

Component templates should add translated strings for JavaScript using the `JsTranslations` helper.

## Variables

Component templates may have two kinds of variables: **parameter variables**, which are passed to the template in the `render()` call, and **local variables**.

All parameter variables (exposed component properties) should be documented in the component's [[documentation file|Documentation Files#Properties]].

A double underscore prefix should be used for local variable names to differentiate them from parameter variables.

Example: `$parameterVariable`, `$__localVariable`.
