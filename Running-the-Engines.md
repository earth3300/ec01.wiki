1. In order for each "engine" to operate independently, each "engine" MUST have its own set of configuration files.
2. These configuration files MAY be inherited from the main set of configuration files.
3. These configuration files SHOULD have a consistent format with the main set of configuration files.
2. Each engine MAY have a different operator.
3. This would be a good way to learn how to operate the "engine".
4. Each engine should be self contained in its own directory.
5. This directory MUST be in the `/e` directory.
6. The `/e` directory MUST have additional protection such as `.htaccess` level password protection.
7. An additional operator may only have access to their own engine (not the `/e` directory).