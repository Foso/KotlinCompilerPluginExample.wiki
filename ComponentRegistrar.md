This is an entry point for the compiler plugin. Extend the class and override registerProjectComponents

```kotlin
open class CommonComponentRegistrar : ComponentRegistrar {

    override fun registerProjectComponents(
        project: MockProject,
        configuration: CompilerConfiguration
    ) {
}

}
