# Submitting and distributing your plugin

## Codes
Each plugin has two secret codes associated with it.
- The *installation code*, which you can spread around to allow other people to install your plugin in their happenings.
- The *upload code*, which you can use to upload new version of the plugin bundle. This code should only be known by the plugin's developer(s).
Both codes can be found on the plugin settings page, for plugins owned by you.

## Deploying
The template plugin comes with a `deploy` script. When you run it with the *upload code* as its argument, it will try to deploy the code in its directory to the Happening platform. The platform will immediately try to compile and sandbox your plugin code. Errors and warnings may be output to your console. If there are no problems, your plugin will usually be live-updated on devices within a second.

## Distribution
Initially, a plugin is tied to the "My Plugins" happening of its developer. The plugin settings page will show you an _install code_ which can be shared and used by Happening admins to enable the plugin in their Happening.

When a new version of a plugin is submitted, it will immediately update in the plugin in the "My Plugins" happening. Other happenings that use the plugin will be updated within a 15 minute window.

## Manifest
`manifest` holds your app configuration.

- __name__ Group App name.
- __desciption__ Group App description.
- __api__ API version, don't use anything other than `2`
- __icon__ Default icon, [list of available icons](https://happening.im/static/plugicons.html). Alternatively, you can bundle your own `icon.svg`.
## Becoming a Featured plugin
If you think your Plugin is useful for other happenings, and should be included in the Featured list, please [contact us](mailto:team@happening.im).

## See also

- [Your first plugin](Your first plugin)
- [Updating your plugin](Updating)