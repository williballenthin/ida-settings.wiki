# The Problem
When writing and using IDA plugins, configurations tend to be quite a mess. With each plugin having it's own:

1. Color scheme
2. Hotkeys
3. Configuration file format
4. Configuration location

(And that's when you have a seprtate configuration, and not some variables in the plugin itself).

In the current situation, each developer works as he sees fit, and the users usually end up with the unmodified defaults, 
as well as a large number of `.some-plugin-confuguration` files.

# The Solution
To solve this, we need to create standards for plugin configuration, as well as C and Python libraries that follow them.

## Key Features

1. Configurations should be easily exportable and modifiable (a YAML file might be a good solution)
2. Should allow user/project based heirarcy:
  1. Global configuration, stored in the IDA directory
  2. User configuration, in the user directory
  3. Per-directory config, stored in the same directory as the `.idb` itself
  4. Per-IDB config, stored as net-nodes in the IDB itself.
3. Should allow global-defaults, and per-plugin modifications (like default color schemes for highlighting).

# C&C Welcome
If you feel this is relevant to you, please comment so that we can improve on those ideas before going ahead an implementing them.

many original comments found [here](https://gist.github.com/tmr232/d1f4d31e174d2cbcca19)