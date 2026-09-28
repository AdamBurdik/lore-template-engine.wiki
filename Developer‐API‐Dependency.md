To use the Lore Template Engine API you need to include it in your build script.

The project is not hosted anywhere, there-for you need to use jitpack.

### 1. Add jitpack to your repositories
```kotlin
repositories {
    maven { url = uri("https://jitpack.io") }
}
```

### 2. Add LTE to your dependencies as compile only
```kotlin
dependencies {
    compileOnly("com.github.AdamBurdik:lore-template-engine:<version>")
}
```

Get newest version from [github.com/AdamBurdik/lore-template-engine/releases](https://github.com/AdamBurdik/lore-template-engine/releases/)

### 3. Define dependency in your plugin.yml
```yml
# plugin.yml
depend: [LoreTemplateEngine]
```

or paper-plugin.yml
```yml
# paper-plugin.yml
dependencies:
  server:
    LoreTemplateEngine:
      load: BEFORE
      required: true
      join-classpath: true
```
