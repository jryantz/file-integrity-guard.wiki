The settings file contains all of the configuration needed for running File Integrity Guard.  This documentation describes the various settings and how they are defined.

## Basics

The settings file is a Python module with variables that can be used throughout the project.

## Defining Settings

Each setting has a default value that can be overridden in the settings file.  All available settings are outlined below.

### BASE_DIR

The base directory setting provides an absolute path to the root folder of the application. This directory can be used to generate relative paths for directories that should be guarded.

### SECRET_KEY

Default: ‘’ (Empty string)

### DEBUG

Default: False

### GUARDIAN_CACHE_FILENAME

Default: '.guardian'

The name of the local file that stores the file hashes.  This file should never be edited by the user.

### GUARDED_DIRS

Default: [] (Empty list)

### ADMINS

Default: [] (Empty list)

### DEFAULT_FROM_EMAIL

Default: ‘’ (Empty string)