##Composer

Bundle installation is by adding a line into `composer.json` as follows:
```
...
   "require": {
   ... 
   "rofil/template-master": "dev-master"
   },
...
``` 
and running `composer update` to download the dependency of the package.

## Register the bundle
After the bundle completely downloaded, add the code as shown bellow to `AppKernel.php`. 
```
   ...
   new Rofil\Template\MasterBundle\RofilTemplateMasterBundle(),
```