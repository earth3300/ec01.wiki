Separating out functionality, while providing for the capability to version is tricky. In general, versioning could be likened to having a separate drawer in a cabinet that would have similar, but updated components. In order to allow an update to occur in an atomic fashion (similar to pushing a chute or auger over to another bin), the next one needs to be ready or close by. Thus, the general structure could look like this:

```
-main
  -sub
    -sub-1
    -sub-2
```

The directory `sub` would then act like a cabinet for the two drawers, `sub-1` and `sub-2`. Nothing would happen in the `sub` directory, except those two subdirectories. In order to keep the total directory depth to a minimum, the `-main` directory could be then restricted to the `engine` (or framework) files OR the `config` files, but not both.

In the case of WordPress, the `config` is placed within the `engine` cabinet, and the plugin files are also placed within the the `engine` cabinet. To apply this rule, we would separate out both the `config` and `plugin` files, but then place them each within their own cabinets. This means we can still switch between config folders or plugin folders, by simply incrementing the values of these folders by an integer.

For example:

```
-p (cabinet)
  -plugins (drawer)
```

could then become:

```
-p (cabinet)
  -plugins-1 (drawer-1)
  -plugins-2 (drawer-2)
```

and all we would need to do is to switch between the one plugin folder and the other. This could be very handy for different configurations. To make it clear what we are doing, we would need to definitely separate the plugins cabinet from the engine cabinet. This works out to a general rule to "wrap" a directory containing a set of functionality with another directory, much like a block of code is wrapped by a `div`. This then allows it to be modified or moved around at a later time in a much easier fashion than otherwise.
