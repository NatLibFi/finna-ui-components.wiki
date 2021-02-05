This is the current basic workflow when developing components in the component library. Note that it is also possible to develop components in VuFind only.

## Set up branches

First check out an issue-specific branch in your local component library clone.

If you are also working on a related NDL-VuFind issue, as usually is the case, you need to check out an issue-specific branch in your local NDL-VuFind clone.

## Symlink component folders

If you have a working local NDL-VuFind installation, it is convenient to create component folder symlinks from NDL-VuFind to the component library. This can be done by running the Gulp `symLinkTheme` task and answering `y` when prompted:

```sh
gulp symLinkTheme
```

Now all modifications to component files in the component library are instantly visible and testable in both Pattern Lab and NDL-VuFind.

Note that you should not commit any component library file related changes to your NDL-VuFind branch when in symlinked mode.

## Run the Gulp `watch` task

Before starting work on component files you can run the Gulp `watch` task, which will open Pattern Lab in your browser:

```sh
gulp watch
```

While the `watch` task is running, all changes to component files will be automatically processed and updated in your browser by the Gulp task and [Browsersync](https://browsersync.io/).

## Commit changes to component library branch

When you have finished working on component files, add and commit your changes to the issue-specific branch in your local component library clone.

## Copy files to NDL-VuFind

Next the changed component files should be copied to NDL-VuFind. This can be done by running the Gulp `copyTheme` task and answering `y` when prompted:

```sh
gulp copyTheme
```

Possible component folder symlinks will be automatically removed before copying.

## Commit relevant changes to NDL-VuFind branch

First check that the automatically generated `components.less` and `components.config.php` files only contain new entries relevant to the current issue. Delete unrelated new entries.

Add and and commit all relevant files to your local NDL-VuFind branch. 

## Clean up any uncommitted files from NDL-VuFind directory

Finally you might need to remove uncommitted files that were copied over but are unrelated to the issue you are working on. This can be done using a single Git command. 

If you are unsure about what will be deleted, you can first check what would be removed by running:

```sh
git clean -n -d
```

To actually delete the files, run:

```sh
git clean -f -d
```
