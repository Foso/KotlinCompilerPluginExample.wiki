This is an entry point for the compiler plugin. Extend the class and override reg

```kotlin
open class CommonComponentRegistrar : ComponentRegistrar {

    var generator: MyAnnotationProcessor? = null

    override fun registerProjectComponents(
        project: MockProject,
        configuration: CompilerConfiguration
    ) {
```kotlin