# Smartling CLI 2.0

A CLI interface for the [Smartling Translation Management Platform's APIs](https://api-reference.smartling.com/) in Go.

## Installation

See the [Installation](https://github.com/Smartling/smartling-cli/wiki/Installation) page for all options and instructions.

## Version Information

**Current Version: 2.0** - Features a significantly refactored codebase with improved architecture and updated command syntax.

### What's New in 2.0
- Updated versions of dependencies
- Refactored codebase for better maintainability and future extensibility
- Updated command parameter syntax (see Breaking Changes below)
- Improved error handling and logging
- Foundation for upcoming new commands and features

### Breaking Changes from 1.7
- **Parameter quoting**: Single quotes in parameters must be replaced with double quotes
    - Old: `smartling-cli files push '**.txt'`
    - New: `smartling-cli files push "**.txt"`

## Basic Help / Documentation

Documentation is built-in. Use the --help option with any command to get detailed help for that specific command.

Examples:

```
smartling-cli --help
smartling-cli files push --help
```

## Initial Configuration

First, create a configuration file that stores the Smartling API authentication parameters for your project or Account. Use the interactive `init` command to create the file in the current directory:

```
smartling-cli init
```

After running through the init, a smartling.yml file will be created in the current directory.
If you run init again when there is already a smartling.yml file present, it will *overwrite* the current file.

## Example Usages

Display all target locales along with their description, for the currently configured project:
```
smartling-cli projects locales
```

List the source files in the currently configured project:
```
smartling-cli files list
```

Upload a source language file as-is for translation, to the currently configured project, with automatic file type detection:
```
smartling-cli files push my-file.txt
```

Upload multiple files using pattern matching (note the double quotes):
```
smartling-cli files push "**.txt"
```

Find more [example usages here](examples).

## Migration from 1.7

Existing users upgrading from version 1.7 should:
1. Update any scripts or commands that use single quotes around parameters to use double quotes instead
2. Test existing workflows to ensure compatibility
3. Review the updated help documentation for any additional changes

## Errors

The CLI Tool uses standard out and standard error (stdout / stderr) to log its actions and error conditions.
