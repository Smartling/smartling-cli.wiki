All examples assume that you have already used the `init` command to configure your credentials, project ID, and account ID. However, you can use "global options" to override any configuration parameters. For example:

```
  -c, --config string                Config file in YAML format.
                                     By default CLI will look for file named
                                     "smartling.yml" in current directory and in all
                                     intermediate parents, emulating git behavior.
  -a, --account string               Account ID to operate on.
                                     This option overrides config value "account_id".
  -p, --project string               Project ID to operate on.
                                     This option overrides config value "project_id".
      --user string                  User ID which will be used for authentication.
                                     This option overrides config value "user_id".
      --secret string                Token Secret which will be used for authentication.
                                     This option overrides config value "secret".
```

We also recommend reviewing the template for the configuration file [smartling.yml.example](https://github.com/Smartling/smartling-cli/blob/master/smartling.yml.example). This is particularly useful if you already have a "localization project" that needs to be synchronized with Smartling TMS.

## Examples

Links to detailed examples of each command:
* [`projects` command](Projects-command-examples)
* [`files` command](Files-command-examples)
* [`mt` command](MT-command-examples)
