Let's assume you have a data type called 'Project'.

```swift
struct Project {
    let name: String
}
```

`Directory` offers a means of saving encoded image data to disk. This requires an additional extension.

```swift
extension Project: PhotoStore {
    
    var photos: PhotosDirectory<Project> {
        try! PhotosDirectory<Project>(item: self)
    }
}
```

See [Useful API](https://github.com/nashysolutions/Directory/wiki/Useful-API#photos).