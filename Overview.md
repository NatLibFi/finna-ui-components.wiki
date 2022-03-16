## Components

The components in this component library are regular VuFind theme templates, Less and JavaScript files that are developed in a specific way.

### [[Template files]]

- implement a single reusable UI element
- contain only UI-related code
- may only use vanilla PHP and allowed view helpers
- may be made up of other components
- will handle all HTML escaping in leaf components (components that do not render other components).

### [[Less files]] and [[JavaScript files]]

- contain Less and JavaScript code related to a single reusable UI element
- may use specific global Less and JavaScript code.

### All components
- are documented using component-specific [[documentation files]]
- may have [[data files]] used in building the component library website.

### All component files

- have specified [[file paths and names]].

## Component library website

[Pattern Lab](https://patternlab.io/) is used to generate a static [component library website](https://natlibfi.github.io/finna-ui-components/) for viewing the components including their source code and documentation. The website also includes viewport resizer tools useful for ensuring that the components are fully responsive.

## [[Automated tasks]]

The `package.json` file contains scripts for automation of common tasks.

## Dependencies

Although tools, technologies and methodologies such as Pattern Lab, Less, Bootstrap and [[Atomic Design]] are currently used, **they are not hard dependencies and may be replaced, modified or left out**.
