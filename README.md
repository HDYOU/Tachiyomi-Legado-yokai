# TachiyomiSYPreview
A download host for TachiyomiSY Preview builds

TachiyomiSY: https://github.com/null2264/yokai/

## actions variables
- app_name: Yokai
- clone_repository: null2264/yokai
- api_repo: null2264/yokai-nightly

## actions secrets variables
- MY_TOKEN: 

## 工具链版本与产物命名

- `build-tools` / JDK / Java 发行版 一律从上游仓库自己的 CI 解析（`Detect upstream versions` 步骤）：
  `build-tools;X` 取自上游 `.github/workflows/*.yml`，JDK 取自 `java: X` / `distro: X`。
  解析不到直接失败，不保留写死的兜底版本。
- APK 版本名取自上游 `app/build.gradle.kts` 的 `val _versionName`，
  产物命名为 `APP_NAME-<versionName>.<tag号>.apk`，例如 `Yokai-1.10.3.6437.apk`。

## gradle init scripts

`data/init-d/*.init.gradle` 会在构建前由 `Install Gradle Init Scripts` 步骤
拷贝到 `$GRADLE_USER_HOME/init.d/`，由 Gradle 自己加载。
一个脚本一个文件，尽量在构建层解决，而不是 sed 改上游代码。

| 文件 | 替代的旧实现 | 做的事 |
| --- | --- | --- |
| `00-exclude-google.init.gradle` | `ci-sh/remove-firebase.sh`、`ci-sh/remove-gms.sh`、`self-sh/001` 中"删依赖行"部分 | 用 configuration.exclude 排除 firebase / gms 依赖 |
| `10-include-legado.init.gradle` | `ci-sh/append-Legado-lib.sh` | include `:mangaLegado`、注入 app 依赖、关库混淆、追加 proguard |
| `20-signing.init.gradle` | `ci-sh/write-signing-conf.sh` | 用 AGP API 建 `keyStore` 签名配置并绑定到 buildTypes |
| `30-r8-off.init.gradle` | workflow 里的 `Remove R8` | 关闭 minify / shrinkResources（受 `IS_REMOVE_R8` 控制） |
| `40-format-kotlin-off.init.gradle` | `self-sh/000-test.sh` | 禁用 kotlinter 的 `formatKotlin*` 任务 |
| `50-legado-version-align.init.gradle` | `ci-sh/replace-Legado-lib-version.sh`、`self-sh/002` 中"写死版本号"部分 | 从 yokai 版本目录读版本，把 `:mangaLegado` 的 compileOnly 版本对齐到 app 运行时版本；并修 `org.jetbrains:annotations` 的 compile/runtime 一致性解析冲突 |

开关：下列环境变量置 `false` 即可停用对应脚本，无需删文件。

- `LEGADO_INIT_EXCLUDE_GOOGLE`
- `LEGADO_INIT_APPEND`
- `LEGADO_INIT_SIGNING`（另可配 `KEYSTORE_PATH` / `KEY_ALIAS` / `KEY_STORE_PASSWORD` / `KEY_PASSWORD`）
- `IS_REMOVE_R8`（`true` 才生效）
- `LEGADO_INIT_FORMAT_KOTLIN_OFF`
- `LEGADO_INIT_VERSION_ALIGN`（另可配 `LEGADO_ALIGN_PROJECT`，默认 `:mangaLegado`）
- `LEGADO_ANNOTATIONS_MODE`（`rewrite` 默认 / `exclude` / `off`，另可配 `LEGADO_ANNOTATIONS_VERSION`）

仍必须留在 sed 里的部分：Kotlin 源码行为改动、`AndroidManifest.xml`、
`strings.xml` 已有条目、`buildSrc` 内部代码。
