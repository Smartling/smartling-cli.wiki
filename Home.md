**Table of content**
<!-- TOC -->
* [Smartling CLI 2.0](#smartling-cli-20)
  * [Installation](#installation)
  * [Version Information](#version-information)
    * [What's New in 2.0](#whats-new-in-20)
  * [Basic Help / Documentation](#basic-help--documentation)
  * [Initial Configuration](#initial-configuration)
  * [Example Usages](#example-usages)
* [Migration from 1.7](#migration-from-17)
* [Errors](#errors)
<!-- TOC -->

# Smartling CLI 2.1

A CLI interface for the [Smartling Translation Management Platform's APIs](https://api-reference.smartling.com/) in Go.

## Installation

Refer to the [Installation](Installation) page for complete options and detailed instructions.

## Version Information

**Current Version: 2.0** - This version features a significantly refactored codebase with improved architecture and updated command syntax.

### What's New in 2.0
- Updated versions of dependencies
- Refactored codebase for better maintainability and future extensibility
- Improved error handling and logging
- Foundation for upcoming new commands and features

## Basic Help / Documentation

Documentation is built-in. Use the --help option with any command to get detailed help for that specific command.

Examples:

```
smartling-cli --help
smartling-cli files push --help
```

## Initial Configuration

First, create a configuration file that stores the Smartling API authentication parameters for your project or account. Use the interactive `init` command to create the file in your current directory:

```
smartling-cli init
```

After completing the initialization process, a smartling.yml file will be created in your current directory.
Note that if you run init again when a smartling.yml file already exists, it will *overwrite* the existing file.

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

Find more [example usages here](Examples).

# Migration from 1.7

If you're upgrading from version 1.7, we recommend that you:
1. Test your existing workflows to ensure compatibility
2. Review the updated help documentation for any significant changes

# Errors

The CLI tool uses standard output and standard error (stdout/stderr) to log its actions and report error conditions.
