> [!NOTE]
> - Names are case-insensitive.
> - Defaults here follow the current script. Some compatibility defaults depend on your executor.
> - Change compatibility settings only when they address a specific failing path.

| Option | Default | Description |
|---|---|---|
| `mode` | `"optimized"` | What to save: `optimized` (main services), `full` (everything under `game`), `scripts` (only script containers), any other value saves only `ExtraInstances`. |
| `Binary` | `true` | Save `.rbxl`/`.rbxm` binary instead of XML `.rbxlx`/`.rbxmx`. Auto-falls back to XML if the executor can't write binary. Alias: `XML` (inverse). |
| `CompressionMode` | `"zstd"` | Binary compression: `"zstd"`, `"lz4"`, or `false`. Alias: `DisableCompression` (inverse). |
| `CompressionLevel` | `9` | Zstd level (-7 to 22). Higher = smaller, slower. |
| `Decompile` | `true` | Decompile scripts to source. Alias: `DecompileScripts`, `noscripts` / `NullifyScripts` (inverse). |
| `DecompileTimeout` | `10` | Seconds before a decompile call is abandoned. Alias: `timeout`. |
| `DecompileJobless` | `false` | Use only already-cached decompiles; never decompile new scripts. |
| `RecoverScriptsFromAssets` | `true` | Recover original source for scripts published as assets. |
| `scriptcache` | `true` | Cache decompiled output by bytecode hash. |
| `SaveBytecode` | `false` | Embed script bytecode as a comment for later decompiling. Alias: `EmbedBytecode`. |
| `BytecodeTimeout` | `3` | Seconds before a `getscriptbytecode` call is abandoned. |
| `SourceCache` | `false` | Table of `{[Instance] = source}` to use instead of decompiling. |
| `__DEBUG_MODE` | `false` | Print unusual-case warnings to console (or pass a function). |
| `Debug` | `false` | Write detailed run log to `saveinstance-debug.txt`. |
| `UseUGCValidationService` | `true` | Allow UGCValidationService as a hidden-property fallback. `false` = never use it (`gethiddenproperty` still works). |
| `Callback` | `false` | Receive the serialized output via function instead of writing a file. |
| `CopyToClipboard` | `false` | Copy output to clipboard instead of writing a file. Alias: `Clipboard`. |
| `DecompileIgnore` | `{ "TextChatService" }` | Skip decompiling matching instances and their children. Accepts instance, class name, or `ClassName = {Names}`. Set `= false` to skip only that node. |
| `IgnoreDefaultPlayerScripts` | `false` | Skip Roblox default player scripts (PlayerModule, BubbleChat, etc.). |
| `IgnoreProperties` | `{}` | List of property names to skip on every object. |
| `IgnoreList` | `{ "CoreGui", "CorePackages", Packages = false }` | Objects to skip. Accepts instance, class name, `ClassName = false` (skip children only), or `ClassName = {Names}`. Alias: `InstancesBlacklist`. |
| `ExtraInstances` | `{}` | Extra instances added to the save. Passing a plain array of instances sets this automatically. |
| `NilInstances` | `false` | Also save instances with no parent. Requires `getnilinstances`. |
| `NilInstancesFixes` | `{}` | Custom parent-fix functions for nil instances, keyed by class name. |
| `SaveCacheInterval` | `0x1600 * 10` | Serialization buffer flush threshold. Lower = more frequent status updates, slower. |
| `ShowStatus` | `true` | Show on-screen status and progress bar. Aliases: `ShowProgress`, `StatusText`. |
| `KillAllScripts` | `false` | Stop other running scripts before saving. Turned on by `SafeMode`. |
| `SafeMode` | `false` | Kick the local player before saving (disconnects from game). Turns on `KillAllScripts` and `BoostFPS`. |
| `BoostFPS` | `false` | Disable 3D rendering while saving. |
| `ShutdownWhenDone` | `false` | Close the game after a successful save. |
| `AntiIdle` | `true` | Prevent the 20-minute idle kick. |
| `Anonymous` | `false` | Replace your name/UserId in output. `true` → `"Roblox"` / `1`, or pass `{Name=..., UserId=...}`. Risky: may alter other matching text. |
| `ReadMe` | `true` | Add a README script with save details and troubleshooting tips. |
| `FilePath` | `false` | Output file name (folder allowed). Alias: `FileName`, `Path`. |
| `AvoidFileOverwrite` | `true` | Append `(1)`, `(2)`… instead of overwriting when `FilePath` isn't set. |
| `Object` | `false` | Save only this instance (saved as model unless `IsModel = false`). Passing `game` saves the full place. |
| `IsModel` | `false` | Save as model (`.rbxm`/`.rbxmx`). Auto-true when `Object` is set. |
| `IgnoreDefaultProperties` | `true` | Skip properties that equal the class default. Alias: `IgnoreDefaultProps`. |
| `IgnoreNotArchivable` | `true` | Skip instances with `Archivable = false`. Alias: `IgnoreArchivable`. |
| `IgnorePropertiesOfNotScriptsOnScriptsMode` | `false` | In `scripts` mode, only save properties of script containers. |
| `IgnoreSpecialProperties` | `true` on Fluxus/Delta/Solara, else `false` | Disable `gethiddenproperty`. Unions become visible Parts. Use if the executor crashes on hidden-property reads. |
| `IsolateLocalPlayer` | `false` | Save LocalPlayer as a folder named `LocalPlayer`. |
| `IsolateLocalPlayerCharacter` | `false` | Save LocalPlayer.Character as a folder. |
| `IsolatePlayers` | `false` | Put all Players under a top-level `Players` folder. Alias: `SavePlayers`. |
| `IsolateStarterPlayer` | `false` | Put StarterPlayer children under a top-level folder. |
| `SavePlayerCharacters` | `false` | Save player characters (also saves non-archivable objects). Inverse alias: `RemovePlayerCharacters`. |
| `SaveNotCreatable` | `false` | Save non-creatable classes as Folders. Alias: `SaveNonCreatable`. |
| `NotCreatableFixes` | built-in list | Class → replacement class map (default `Folder`). Set a class to `false` to skip its replacement. |
| `SharedBinaryStrings` | `false` | Store repeated binary data once (smaller files; not an official format). |
| `TreatUnionsAsParts` | `true` if `gethiddenproperty` is missing, else `false` (`true` on Fluxus/Delta/Solara) | Convert unions to visible Parts (bounding box). Loses merged shape. |
| `AlternativeWritefile` | `true` (`false` on WRD/Xeno/Zorara) | Write in ~4MB `appendfile` segments instead of one `writefile`. |