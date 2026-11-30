For setting custom Nile launcher config path you can use following variables:
* `{PlayniteDir}` - Playnite path (might be removed after update, so not recommended to use)
* `{PluginDataDir}` - Plugin data dir path

By default if Nile launcher config path wasn't never created, then `{PluginDataDir}/nile_config` is used, unless `NILE_CONFIG_PATH` environment variable is set. In other cases, Nile's or Heroic's default paths might be used. Anyway, you can check currently used config path at Troubleshooting Info tab at plugin settings.