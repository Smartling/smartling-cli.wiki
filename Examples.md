All examples assume that you have already used the `init` command to configure your credentials, project ID, and account ID. However, you can use "global options" to override any configuration parameters. For example:

```
-c --config <file>      Config file in YAML format.
                         [default: smartling.yml]
-p --project <project>  Project ID to operate on.
                         This option overrides config value "project_id".
-a --account <account>  Account ID to operate on.
                         This option overrides config value "account_id".
--user <user>           User ID which will be used for authentication.
                         This option overrides config value "user_id".
--secret <secret>       Token Secret which will be used for authentication.
                         This option overrides config value "secret".
-s --short              Use short list output, usually outputs only first
                         column, e.g. file URI in case of files list.
-d --directory <dir>    Sets directory to operate on, usually, to store or to
                         read files.  Depends on command.  [default: .]
```

We also recommend reviewing the template for the configuration file [smartling.yml.example](https://github.com/Smartling/smartling-cli/blob/master/smartling.yml.example). This is particularly useful if you already have a "localization project" that needs to be synchronized with Smartling TMS.

**Examples**

Links to detailed examples of each command:
* [`projects` command](Projects-command-examples)
* [`files` command](Files-command-examples)
