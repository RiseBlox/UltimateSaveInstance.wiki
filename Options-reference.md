> [!NOTE]
> - Names are case-insensitive.
> - Defaults here follow the current script. Some compatibility defaults depend on your executor.
> - Change compatibility settings only when they address a specific failing path.

## Output and format

| Option | Default | Notes |
|---|---|---|
| `mode` | `"optimized"` | `"full"`, `"optimized"`, `"scripts"`, or any invalid value to save only `ExtraInstances` |
| `Binary` | `true` | Inverse alias: `XML` |
| `CompressionMode` | `"zstd"` | `"zstd"`, `"lz4"`, or `false`. Inverse alias: `DisableCompression` |
| `CompressionLevel` | `9` | zstd level |
| `FilePath` | `false` | Aliases: `FileName`, `Path` |
| `AvoidFileOverwrite` | `true` | Adds `(1)`, `(2)`… when no `FilePath` is set |
| `Object` | `false` | Saves one instance; becomes a model unless `IsModel = false` |
| `IsModel` | `false` | `Object` turns this on automatically |
| `ExtraInstances` | `{}` | Extra instances to include in the save |
| `Callback` | `false` | Receives the output instead of writing a file |
| `CopyToClipboard` | `false` | Alias: `Clipboard` |
| `AlternativeWritefile` | `true` | Writes in segments with `appendfile` |
| `SaveCacheInterval` | `0x1600 * 10` | Buffer size before flushing |

## Decompilation and scripts

| Option | Default | Notes |
|---|---|---|
| `Decompile` | `true` | Alias: `DecompileScripts`. Inverse aliases: `noscripts`, `NullifyScripts` |
| `DecompileTimeout` | `10` | Alias: `timeout` |
| `DecompileJobless` | `false` | Uses only cached decompiles; turns on `scriptcache` |
| `DecompileIgnore` | `{ "TextChatService" }` | Instances or classes to skip decompiling |
| `scriptcache` | `true` | Caches decompiled output |
| `SaveBytecode` | `false` | Alias: `EmbedBytecode` |
| `BytecodeTimeout` | `3` | |
| `RecoverScriptsFromAssets` | `true` | Recovers original source from published assets |
| `SourceCache` | `false` | |
| `IgnoreDefaultPlayerScripts` | `false` | |

## Properties

| Option | Default | Notes |
|---|---|---|
| `IgnoreDefaultProperties` | `true` | Alias: `IgnoreDefaultProps` |
| `IgnoreNotArchivable` | `true` | Alias: `IgnoreArchivable` |
| `IgnorePropertiesOfNotScriptsOnScriptsMode` | `false` | |
| `IgnoreProperties` | `{}` | Property names to skip |
| `IgnoreSpecialProperties` | `true` for Fluxus, Delta, Solara; `false` otherwise **(auto-default changed)** | Disables `gethiddenproperty`. Turning it on also auto-enables `TreatUnionsAsParts` unless set manually |
| `UseUGCValidationService` | `true` **(new)** | `false` stops UGC from being used as a hidden-property fallback. `gethiddenproperty` still runs |
| `SharedBinaryStrings` | `false` | |

## Unions

| Option | Default | Notes |
|---|---|---|
| `TreatUnionsAsParts` | `true` if `gethiddenproperty` is missing; otherwise `true` for Fluxus, Delta, Solara; otherwise `false` | Saves unions as visible bounding-box Parts |

## Players and nil instances

| Option | Default | Notes |
|---|---|---|
| `IsolateLocalPlayer` | `false` | Aliases: `SaveLocalPlayer`, `IsolatePlayerGui`, `SavePlayerGui` |
| `IsolateLocalPlayerCharacter` | `false` | |
| `IsolatePlayers` | `false` | Alias: `SavePlayers`. Inverse alias: `RemovePlayers` |
| `IsolateStarterPlayer` | `false` | |
| `SavePlayerCharacters` | `false` | Alias: `SaveCharacters`. Inverse alias: `RemovePlayerCharacters` |
| `SaveNotCreatable` | `false` | Alias: `SaveNonCreatable` |
| `NotCreatableFixes` | built-in list | Class replacements such as `Platform → Part` |
| `NilInstances` | `false` | Alias: `SaveNilInstances` |
| `NilInstancesFixes` | `{}` | Built-in fixes for Animator, AdPortal, Attachment, BaseWrap, PackageLink |

## Safety, UI, and misc

| Option | Default | Notes |
|---|---|---|
| `SafeMode` | `false` | Kicks the player before saving |
| `KillAllScripts` | `false` | |
| `BoostFPS` | `false` | |
| `ShutdownWhenDone` | `false` | |
| `AntiIdle` | `true` | |
| `Anonymous` | `false` | Strips your name and UserId from output |
| `ReadMe` | `true` | Adds a README script |
| `ShowStatus` | `true` | Aliases: `ShowProgress`, `StatusText` |
| `Debug` | `false` **(new)** | Writes `saveinstance-debug.txt` |
| `__DEBUG_MODE` | `false` | Existing USSI option, separate from `Debug` |
| `IgnoreList` | `{ "CoreGui", "CorePackages", Packages = false }` | |
| `RiskyServicesDisabled` | `{ UGC = true, Encoding = false, Reflection = false }` | |