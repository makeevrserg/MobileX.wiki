# ktx-core
## Architecture
Architecture module conatins tools which will help you to implement "lazy DI"

### Adapter
EasyAdapter allows you to use sealed classes to implement recyclerView easily(at least)
#### Header
```kotlin
// Header
class ExampleHeaderViewHolder :
    SealedViewHolder<ExampleHeaderBinding, ExampleList, ExampleList.Header>() {

    override val inflater: (LayoutInflater, ViewGroup, Boolean) -> ExampleHeaderBinding =
        ExampleHeaderBinding::inflate

    override fun onBind(binding: ExampleHeaderBinding, item: ExampleList.Header) {
        binding.tv.text = item.message
    }

    override val clazz: Class<ExampleList.Header> = ExampleList.Header::class.java
    override val viewType: Int
        get() = 0

}
```
#### Item
```kotlin
// Item
class ExampleItemViewHolder :
    SealedViewHolder<ExampleItemBinding, ExampleList, ExampleList.Item>() {
    override val inflater: (LayoutInflater, ViewGroup, Boolean) -> ExampleItemBinding =
        ExampleItemBinding::inflate

    override fun onBind(binding: ExampleItemBinding, item: ExampleList.Item) {
        binding.tvDescription.text = item.description
        binding.tvTitle.text = item.title
    }

    override val clazz: Class<ExampleList.Item> = ExampleList.Item::class.java
    override val viewType: Int
        get() = 1

}
```
#### Adapter
```kotlin
// Adapter
class ExampleAdapter : IEasyAdapter<ExampleList, Int, ExampleList>(
    ExampleHeaderViewHolder(),
    ExampleItemViewHolder()
)
```
#### Sealed class
```kotlin
sealed interface ExampleList : IDiffItem<Int, ExampleList> {

    data class Header(
        override val id: Int = com.makeevrserg.mobilex.ktx_core.Randomization.randomize(),
        val message: String = com.makeevrserg.mobilex.ktx_core.Randomization.randomize()
    ) : ExampleList {

        override val instance: ExampleList
            get() = this

        override fun isEquals(newItem: IDiffItem<Int, ExampleList>): Boolean = this == instance

    }

    data class Item(
        override val id: Int = com.makeevrserg.mobilex.ktx_core.Randomization.randomize(),
        val groupItem: Int = Random.nextInt(20),
        val title: String = com.makeevrserg.mobilex.ktx_core.Randomization.randomize(),
        val description: String = com.makeevrserg.mobilex.ktx_core.Randomization.randomize()
    ) : ExampleList {

        override val instance: ExampleList
            get() = this

        override fun isEquals(newItem: IDiffItem<Int, ExampleList>): Boolean = this == instance

    }
}
```