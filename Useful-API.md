Let's assume you have a data type called 'Project'.

```swift
struct Project {
    let name: String
}
```

The following API is available on instances of `Directory<Project>`

### Write

Each of the following functions writes encoded data synchronously to disk. 

```swift
var isEmpty: Bool
func insert(_ candidates: [Project])
func append(_ candidates: [Project])
func move(from source: IndexSet, to destination: Int)
func delete(index: Int) throws
```

### Read

Each of the following functions read data from disk, in a thread conscious manner.

```swift
func fetch(_ operation: DispatchOperation, errorHandler: ErrorConsumer? = nil) // DecodingError
```

However, there is one caveat to be aware of here. 

Under the hood, we are using a shared singleton instance of [FileManager](https://developer.apple.com/documentation/foundation/filemanager), which means there is a risk (albeit small risk) of race conditions and data corruption. 

This issue is eliminated if you choose the option `.sync`.

A future release will provide a means of passing in an instance of the `FileManager`, which will mitigate this issue.

### Photos

The following API is available on instances of `PhotosDirectory<Project>`.

```swift
func readFirst() -> UIImage?
func insert(_ data: Data) throws // WriteError
func insert(_ datas: [Data]) throws // WriteError
```

You may also find situations where the user captures several images in a scene, then wishes to discard those images and leave the scene. It would be inappropriate, in a reactive environment, to call `delete` on each photo. 

So instead, `Directory` offers a means of storing images in the [temp directory](https://developer.apple.com/documentation/foundation/filemanager/1642996-temporarydirectory).

```swift
let temp = TempPhoto(id: UUID(), date: Date())
try temp.write(data) // WriteError

@StateObject var photoStore: PhotosDirectory<Project>

// Additional API on photoStore
func insert(temp: TempPhoto) throws // LocationError, WriteError
func insert(temps: [TempPhoto]) throws // LocationError, WriteError
func append(temp: TempPhoto) throws // LocationError, WriteError
func append(temps: [TempPhoto]) throws // LocationError, WriteError

// The above functions migrate the data from the temp dir, to a non-temp dir (root/Projects/Project_nameX/photos/UUID.string).
```