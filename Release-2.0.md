# Console
The console component is rewritten using `symfony/console`.

## Console commands
The following commands will be available in release 2.0. The cli parameters cannot be backward compatible because version 1 of Magallanes uses a custom syntax for some of the parameters (e.g. `bin/mage deploy to:stage` will be `bin/mage deploy --to="stage"` in version 2.0)

### General
* init

### Environment
* environment:add
* environment:remove
* environment:list
* environment:lock
* environment:unlock