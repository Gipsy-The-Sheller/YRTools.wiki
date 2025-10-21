This page simply states the standard of YRTools plugin.

Till now, the YRTools main program supports 2 type of plugin: module-based pyplug / site-package-based pyplug. Each plugin includes a configuration file (.ini / .json), a .svg icon (optional), a *.py python module file / site-package as the plugin itself, and its other dependencies (data or binaries). All dependancies should be placed in a same folder, or pre-assigned in the runtime environment (see the basic plugin [YR Runtime manager]()) , and the folder should be placed in ./plugins to support plugin search mechanism to find it.

```
# module-based plugin

plugins/
└── your_plugin_name/
    ├── settings.ini/json    # Required: Plugin configuration
    ├── kernel.py            # Required: Plugin implementation
    ├── icon.svg             # Optional: Plugin favicon
    └── additional_files/    # Optional: Plugin-specific resources

# site-package-base plugin

plugins/
└── your_plugin_name/
    ├── settings.ini/json    # Required: Plugin configuration
    ├── plugin               # Required: Plugin site-package implementation
    |   ├── __init__.py
    |   └── additional_functions.py
    ├── icon.svg             # Optional: Plugin favicon
    └── additional_files/    # Optional: Plugin-specific resources
```

---

