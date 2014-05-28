`info.yaml` files accompany themes, feathers, and modules, to provide attribution, version, and other information. For a general overview of YAML syntax, head over to [YAML.org](http://www.yaml.org/) or the [Wikipedia page](http://en.wikipedia.org/wiki/YAML).

## Modules

    name: My Module
    url: http://example.com/
    version: 2.0.1
    description: Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
    author:
      name: Anonymous Coward
      url: http://myhomepage.com/
    conflicts:
      - his_module
    notifications:
      - This is shown when they enable my module.
      - So is this.
    confirm: Do you want to delete all the whatnot that My Module created?

`notifications`, `conflicts`, and `confirm` are all optional. `conflicts` is a list of modules (based on their directory name) that this module conflicts with. The user will be warned on the Extend page about conflicts a module has with any enabled modules.

## Feathers

    name: Snufflupugus
    url: http://example.com/
    version: 1.1
    description: Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
    author:
      name: Anonymous Coward
      url: http://myhomepage.com/
    notifications:
      - This is shown when they enable my module.
      - So is this.
    confirm: Do you want to delete all the whatnot that My Module created?
    plural: snufflupugii

`notifications`, `confirm`, and `plural` are all optional. `plural` is the plural form of the feather's name, specified here if the pluralize() function gets it wrong. For example, the plural of a feather named “audio” is still “audio”.

## Themes

    name: Chyrp Theme
      url: http://example.com/
      version: 1.0
    author:
      name: Anonymous Coward
      url: http://myhomepage.com/