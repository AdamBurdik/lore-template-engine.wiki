To use the Lore Template Engine API, add it to your build script.

The project is not in a public Maven repository, so use JitPack.

### 1. Add JitPack to your repositories
```kotlin
repositories {
    maven { url = uri("https://jitpack.io") }
}
```

### 2. Add LTE as a compile-only dependency
```kotlin
dependencies {
    compileOnly("com.github.AdamBurdik:lore-template-engine:<version>")
}
```

Get the newest version from [GitHub releases](https://github.com/AdamBurdik/lore-template-engine/releases/).

### 3. Add LTE as a dependency in your plugin config

For `plugin.yml`:
```yml
# plugin.yml
depend: [LoreTemplateEngine]
```

Or for `paper-plugin.yml`:
```yml
# paper-plugin.yml
dependencies:
  server:
    LoreTemplateEngine:
      load: BEFORE
      required: true
      join-classpath: true
```
