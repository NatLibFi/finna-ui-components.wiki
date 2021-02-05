All components should be documented in component-specific Markdown documentation files. If a component has variations (see [[Data Files]] and [[Demo Folders]]), they should also be documented in separate variation-specific documentation files.

Documentation files should have the following sections:

1. [[Front Matter|Documentation Files#Front matter]]
2. [[Description|Documentation Files#Description]]
3. [[Properties|Documentation Files#Properties]]
4. [[Notes|Documentation Files#Notes]]
5. [[Variations|Documentation Files#Variations]]
5. [[Less variables|Documentation Files#Less variables]]

The only compulsory section is the Front Matter section. Other sections should be added where applicable.

## Front matter

All documentation files must begin a block of YAML set between triple-dashed lines.

Example:

```markdown
---
title: Panel
state: complete
---
```

This block is called front matter, and it is used in building the component library website and in some Gulp tasks.

| Key     | Allowed values                                       |
| ------- | ---------------------------------------------------- |
| `title` | Human readable component or component variation name |
| `state` | `inprogress`, `inreview`, `complete`                 |

## Description

Description of the component or component variation. Component variations may leave this section out if the variation name is explanatory enough.

## Properties

All properties (`$this->render()` parameters) exposed by the component should be documented in a table with columns for parameter name, type and possible default value.

Example:

| Property       | Type    | Default value |
| -------------- | ------- | ------------- |
| `attributes`   | array   |               |
| `collapsed`    | boolean | `true`        |
| `collapseId`   | string  |               |
| `content`      | string  |               |
| `heading`      | string  |               |
| `headingId`    | string  |               |
| `headingLevel` | integer |               |
| `headingTag`   | boolean | `true`        |

## Notes

This section should contain notes on using the properties and anything else that is good to know about the functionality of the component.

Example:

> Setting `collapseId`, `heading` and `headingId` will make the panel collapsible.
> 
>`collapsed` has no effect unless the panel is collapsible.
> 
> ARIA `role` and `aria-level` attributes will be added to the heading `div` if a `headingLevel` is set and `headingTag` is set to `false`.

## Variations

Possible component variations should be documented in this section.

Example:

| Class                    | Description          |
| ------------------------ | -------------------- |
| `finna-panel-default`    | Default variation    |
| `finna-panel-borderless` | Borderless variation |

## Less variables

All global and component-specific Less variables used by the component should be documented in this section.
