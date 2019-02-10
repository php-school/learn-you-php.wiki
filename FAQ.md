Welcome to the learn-you-php wiki!
This is FAQ(Frequently Asked Questions) section.

- There was a problem installing dependencies for "learnyouphp". This workshop requires some extra PHP extensions. Please install them and try again. Required extensions are pdo_sqlite. Try running in verbose mode to see more details: /usr/local/bin/workshop-manager install -v

Probable solution: 

1. Install php-sqlite
2. Run `php --ini` to find your `php.ini` file, deleted the `;` in line `;extension=pdo_sqlite` .