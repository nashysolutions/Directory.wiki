# Welcome to the Directory wiki!

### Intro 

Let's assume you have a data type called 'Project'.

```swift
struct Project {
    let name: String
}
```

The following API is available on instances of `PhotosDirectory<Project>`.

```swift
func readFirst() -> UIImage?
func insert(_ data: Data) throws // WriteError
func insert(_ datas: [Data]) throws // WriteError
```

This requires an additional extension.

```swift
extension Project: PhotoStore {
    
    var photos: PhotosDirectory<Project> {
        try! PhotosDirectory<Project>(item: self)
    }
}
```

You may also find situations where the user captures several images in a scene, then wishes to discard those images and leave the scene. It would be inappropriate, in a reactive environment, to call `delete` on each photo. 

So instead, `Directory` offers a means of storing images in the [temp directory](https://developer.apple.com/documentation/foundation/filemanager/1642996-temporarydirectory).

```swift

let temp = TempPhoto(id: UUID(), date: Date())
try temp.write(data) // WriteError

@StateObject var photoStore: PhotosDirectory<Project>

// Additional API on photoStore
// func insert(temp: TempPhoto) throws // LocationError, WriteError
// func insert(temps: [TempPhoto]) throws // LocationError, WriteError
// func append(temp: TempPhoto) throws // LocationError, WriteError
// func append(temps: [TempPhoto]) throws // LocationError, WriteError

// The above functions migrate the data from the temp dir, to a non-temp dir (root/Projects/Project_nameX/photos/UUID.string).
```