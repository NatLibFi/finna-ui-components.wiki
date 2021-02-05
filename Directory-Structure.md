Simplified directory structure showing the most important directories and files:

```
├── NDL-VuFind-ui-components/
│   ├── public/
│   └── source/
│       ├── components/
│       │   └── [componentType]/
│       │       └── [componentSubtype]/
│       │           └── [componentName]/
│       │               ├── demo/
│       │               ├── [componentName].js
│       │               ├── [componentName].json
│       │               ├── [componentName].less
│       │               ├── [componentName].md
│       │               └── [componentName].phtml
│       ├── fonts/
│       ├── icons/
│       ├── images/
│       ├── js/
│       └── styles/
│
└── NDL-VuFind2/
    └── themes/
        ├── bootstrap3/
        │   └── less/
        └── finna2/
            ├── js/
            │   └── components/
            │       └── [componentType]/
            │           └── [componentSubtype]/
            │               └── [componentName]/
            │                   └── [componentName].js
            ├── less/
            │   ├── components/
            │   │   └── [componentType]/
            │   │       └── [componentSubtype]/
            │   │           └── [componentName]/
            │   │               └── [componentName].less
            │   ├── finna/
            │   ├── global/
            │   ├── components.less
            │   ├── finna.less
            │   ├── finna-other.less
            │   └── global.less
            ├── templates/
            │   └── components/
            │       └── [componentType]/
            │           └── [componentSubtype]/
            │               └── [componentName]/
            │                   └── [componentName].phtml
            ├── components.config.php
            └── theme.config.php
```
