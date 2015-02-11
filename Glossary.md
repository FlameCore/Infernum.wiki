### Website

A **website** or just **site** is a domain of your application. Each site configuration is represented by a `site.yml` file in `websites/<SITENAME>`, which defines a collection of modules that belong to the site.

### Module

A **module** is an extension that provides a controller. It can be mounted with its base name or an alias. The first segment of the page path is then mapped to the mountpoint names.

**Example**

Our [website](#website) defines this `site.yml` file:

```yml
routes:
    - { module: vendor/module } # auto-generated mountpoint 'module'
    - { module: vendor/another-module, alias: foo } # aliased mountpoint 'foo'
```

The module controllers can then be accessed over the page path as follows:

* `module` points to module `vendor/module`
* `foo` points to module `vendor/another-module`

### Plugin

A **plugin** is an extension that provides additional functionality.