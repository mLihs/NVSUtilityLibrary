# NVSUtilityLibrary

Version **1.0.1**. `NVSConfigBus` stores one JSON document per module id in a shared NVS namespace (default `"appcfg"`).

`saveModuleConfig` / `loadModuleConfig` prefer MessagePack (key suffix `:mp`) and migrate a legacy JSON blob on load. `NVS_CFG_ENABLE_LOGGING` defaults to 1. Module ids used with the `:mp` key must fit NVS's 15-character key limit (12 characters plus `:mp`). 
