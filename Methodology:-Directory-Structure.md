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

## Framework

1. Have at _least_ one simple and one complex framework.
2. Fall back gracefully.
3. Keep the interface and URL consistent for each.
4. Have each inherit the same configuration.
5. No non-PHP browser retrievable files may be in the framework directory.

## Configuration

1. Separate out the various levels of functions.
2. Separate out site specific values like site title and description from development and production values.
3. Keep the main switching mechanism separate from all lower level constant values.
 