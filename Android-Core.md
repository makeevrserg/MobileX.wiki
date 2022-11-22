### Adapter
EasyAdapter allows you to use sealed classes to implement recyclerView easily(at least)
#### Header
```kotlin
// Header
val ExampleHeaderViewHolder = sealedViewHolder(
    ExampleHeaderBinding::inflate,
    ExampleList.Header::class.java,
    0,
    onBind = { binding, item ->
        binding.tv.text = item.message
    }
)
}
```
#### Item
```kotlin
// Item
val ExampleItemViewHolder = sealedViewHolder(
    ExampleItemBinding::inflate,
    ExampleList.Item::class.java,
    1,
    onBind = { binding, item ->
        binding.tvDescription.text = item.description
        binding.tvTitle.text = item.title
    }
)
}
```
#### Adapter
```kotlin
// Adapter
class ExampleAdapter : IEasyAdapter<ExampleList, Int, ExampleList>(
    ExampleHeaderViewHolder,
    ExampleItemViewHolder
)
```
#### Sealed class
```kotlin
abstract class ExampleList : IDiffItem<Int, ExampleList> {
    override val instance: ExampleList
        get() = this
    override fun isEquals(newItem: IDiffItem<Int, ExampleList>): Boolean = this == newItem.instance

    data class Header(
        override val id: Int = Randomization.randomize(),
        val message: String = Randomization.randomize()
    ) : ExampleList()

    data class Item(
        override val id: Int = Randomization.randomize(),
        val groupItem: Int = Random.nextInt(20),
        val title: String = Randomization.randomize(),
        val description: String = Randomization.randomize()
    ) : ExampleList()
}
```