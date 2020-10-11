To setup and depend on Arclight API:

```groovy
repositories {
  maven { url 'https://maven.izzel.io/releases' }
  // or manually released snapshot versions
  // maven { url 'https://maven.izzel.io/snapshots' }
}
dependencies {
  compile 'io.izzel.arclight:arclight-forge-1.15:1.0.12:srg'
  // or using spigot mappings, or snapshot versions
  // compile 'io.izzel.arclight:arclight-forge-1.15:1.0.12-SNAPSHOT:spigot'
}
```
