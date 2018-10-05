## Rules

1. Separate out configuration files and framework files.
2. Separate out content from above.
3. Keep directories at the top level short (terse, not descriptive).
4. Currently, numbers are used for _content_, (single) letters for everything else.
5. Separate out PHP from non-PHP (CSS, JS, images, docs, pdfs, etc.).
6. Use whole words, not abbreviations.
7. Place the more general on the left, the more specific towards the right.
8. Instead of hyphen "-", create a directory (to separate words).
9. Do not create a structure more than four (4) levels deep.
10. Use words at higher levels that are expected.
11. Work with it to ensure it works.
12. Adjust until working well under different scenarios.

## Configuration

1. Separate out the various levels of functions.
2. Separate out site specific values like site title and description from development and production values.
3. Keep the main switching mechanism separate from all lower level constant values.

## Frameworks

1. Have at _least_ one simple and one complex framework.
2. Fall back gracefully.
3. Keep the interface and URL consistent for each.
4. Have each inherit the same configuration.
5. No non-PHP browser retrievable files may be in the framework directory.

##  Working with Multiple Frameworks From the Same Domain Name

1. A top level directory in the URL can be used to determine which framework is being called.
2. The top level directory should ALWAYS refer to the same framework, for consistency.
3. An exception may be when the minimal framework is needed for a fallback, or during development.

###  Question

4. Should all frameworks be in the `/e` directory?
5. If a framework is in the `/1` directory, then it breaks Rule #2 (above).
6. If a framework is in the `/e` directory, then it is more difficult to work with for different developers.
7. If a framework is in the `/e` directory AND needs plugins to match, these plugins and themes _could_ be in the `/e` directory. If not, then they need to be in the `/p` directory BUT then the `/p` directory needs a directory structure to MATCH the `/e` directory. It currently does not have this.
8. Following another rule, the top level category does not need a separate name. Therefore could keep the `/p` directory at the top level and as a peer of `/e`, BUT make the plugins and themes needed for all other ADDITIONAL frameworks a part of their respective directory in the `/e` directory. Thus, `/store` would have a plugins, theme and core directory within it. (It would need to load its own constant set as a result!).