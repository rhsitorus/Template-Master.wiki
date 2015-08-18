##Assetic
Register the template bundle into `config.yml` by adding code as follows:
```
...
assetic:
   bundles: ["RofilTemplateMasterBundle"]
```
##Assetic Dump and Asset Install
After the configuration done, run the codes as follow:

1. `php app/console assets:install`

2. `php app/console assetic:dump`

Those two commands are used to output the CSS or Javascript produces by the bundle. In `prod` environment, we need using `--env=prod` flag.