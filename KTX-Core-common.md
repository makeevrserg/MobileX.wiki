# ktx-core
## Architecture
Architecture module conatins tools which will help you to implement "lazy DI"

### IFactory
```kotlin
class ViewModel(private val myService: Service)
// Can be created in two ways
object MyViewModel:IFactory<ViewModel>{
    override fun provide(): ViewModel {
        val myServiceInstance = ...
        return ViewModel(myServiceInstance)
    }
}
val MyViewModel = IFactory { ViewModel(getMyServiceInstance()) }
```

### IModule
```kotlin
class MyRepository
// Can be created in two ways
object MyRepositoryModule:IModule<MyRepository>() {
    override fun initializer(): MyRepository {
        return MyRepository()
    }
}
val MyRepositoryModule = module { MyRepository() }

// Injected    
val repo by MyRepositoryModule
// Or
val repo = MyRepositoryModule.value
```

### IMapper
```kotlin
class Person(
    val name: String,
    val lastName: String
)

class PersonDTO(val fullName: String)

interface IPersonMapper : IMapper<Person, PersonDTO>

class PersonMapper : IPersonMapper {
    override fun toDTO(it: Person): PersonDTO {
        return PersonDTO("${it.name} ${it.lastName}")
    }

    override fun fromDTO(it: PersonDTO): Person {
        val splitted = it.fullName.split(" ")
        return Person(splitted.first(), splitted.last())
    }

```
### IUseCase
```kotlin
class IsEvenUseCase : 
IUseCase<IsEvenUseCase.Response, IsEvenUseCase.Param> {
    class Param(val number: Int)
    class Response(val isEven: Boolean)

    override suspend fun run(params: Param): Response {
        return Response(params.number % 2 == 0)
    }
}
```

### PagingCollector
```kotlin
class Character
class Api {
    suspend fun getCharacters(): List<Character> = listOf()
}

class CharacterPager(val api: Api) : IPager<Character> {
    override suspend fun getList(pagingState: PagingState): List<Character>? {
        return api.getCharacters()
    }
}
val api = Api()

val myListPaging = PagingCollector<Character>(
    initialPage = 0,
    pager = CharacterPager(api)
)
init{
    myListPaging.loadNextPage()
}
```
#### Compose extension
```koltin
val collector: PagingCollector<Int> = viewModel.pagingCollector
val lazyListState = rememberLazyListState()
coll.collect(lazyListState)
MyButton(
    onClick = {
        coll.reset()
    }
)
```
### ILocalStorate
This class will help you to implement reactive key-value storage
If you are using an android - of course you are able to use SharedPreferences for example. Code below is just a demonstration
```kotlin
class MyStorageImpl(
    override val key: String,
    override val default: Boolean
) :
    ILocalStorage<Boolean>() {
    override val _mutableStateFlow: MutableStateFlow<Boolean> = MutableStateFlow(default)
    private val localRememberValues = mutableMapOf<String, Boolean>()
    override fun loadValue(): Boolean {
        return localRememberValues[key] ?: default
    }

    override fun setValue(it: Boolean) {
        super.setValue(it)
        localRememberValues[key] = it
    }
}
```
### SingleLiveEvent
```kotlin
val messageEvent = SingleLiveEvent<String>()
// As Flow
val flowEvent:MutableStateFlow<SingleLiveEvent<String>> by emptyLiveEvent()
// Or even easily
val flowEvent2 by emptyLiveEvent<String>()
// Can be converted
"Hello from viewModel".singleLiveEvent()
```

### UiText(seen from PhilippLackner)
It contains android and nonAndroid modules
```kotlin
// Android
UiText(R.string.my_string)
// Android and other platform
UiText("DynamicString")
// All platforms
UiText("String").asString()
// Android only
UiText(R.string.my_string).asString(context)
// Also for composables - android and other platforms
@Composable
fun MyString(){
  UiText(R.string.my_string).asString()
}
```

### UI Events
ViewModel:
```kotlin
class ViewModel:
    IUILoadingAction by UILoadingAction(),
    IUIMessageAction by UIMessageAction(),
    IUIDialogAction by UIDialogAction()
{
    // IUILoadingAction
    fun onLoading() = viewModelScope.launch {
        setLoading(true)
        delay(100)
        setLoading(false)
    }
    // IUIMessageAction
    fun onError(){
        UiText("Error").sendToast()
        UiText("Error").sendSnackbar()
    }
    // IUiDialog
    fun onResult(){
        UIDialogMessage(
            UiText("Title"),
            UiText("Description"),
            isCancellable = false,
            positiveButton = UIDialogButton(UiText("Yes")){
                clearUiDialog()
            },
            negativeButton = UIDialogButton(UiText("No")){
                clearUiDialog()
            }
        ).send()
    }

}
```
Composable:
```kotlin
@Composable
fun MyScreen(){
  UiMessageListener(viewModel)
  UIDialogListener(viewModel){ it:UiDialogMessage ->
    MyDialogImpl(it)
  }
  UiLoadingListener(viewModel){
    MyLoadingImpl(it)            
  }
}
```