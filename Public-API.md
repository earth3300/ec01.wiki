The _public api_ of a community is that which could be accessed external to the
community to find information relevant to the entity interacting with the
community. For example, if the community produced widgets, and had extra widgets
available, a query could be `echo ec01->available_widgets();`. This could output
the number of widgets available from the community `ec01`. It should be immediately
apparent that this could be an extremely powerful and useful ability.

In contrast, since the community is producing widgets, it will likely require
some for internal use. This could then be a "protected" function, as the number
of widgets available that the community needs to function is not relevant outside
of its defined zone.
