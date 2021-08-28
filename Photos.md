This requires an additional extension.

```swift
extension Project: PhotoStore {
    
    var photos: PhotosDirectory<Project> {
        try! PhotosDirectory<Project>(item: self)
    }
}
```