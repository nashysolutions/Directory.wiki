# Welcome to the Directory wiki!

### Intro 

Let's assume you have a data type called 'Project'.

```swift
struct Project {
    let name: String
}
```

`Directory` offers persistence for instances of `Project`.

```swift
@StateObject var store: Directory<Project>
```

### Write

Each of the following functions write data synchronously to disk. 

```swift
var isEmpty: Bool
func insert(_ candidates: [Project])
func append(_ candidates: [Project])
func move(from source: IndexSet, to destination: Int)
func delete(index: Int) throws
```

### Read

Each of the following functions read data from disk, in a thread concious manner.

```swift
// func fetch(_ operation: DispatchOperation, errorHandler: ErrorConsumer? = nil) // DecodingError
```

However, there is one caveat to be aware of here. 

Under the hood, we are using a shared singleton instance of [FileManager](https://developer.apple.com/documentation/foundation/filemanager), which means there is a risk (albeit small risk) of race conditions and data corruption. 

This issue is eliminated if you choose the option `.sync`.

A future release will provide a means of passing in an instance of the `FileManager`, which will mitigate this issue.

### Setup

In order to achieve this, `Project` needs to conform to a few protocols. 

* [Container](#Container)
* [Codable](#Codable)
* `Identifiable`
* `Equatable`

### Container

```swift
import Files

struct Project: Container {

    let name: String
    let parent: Folder

    var folderName: String {
        "Project_" + name.alphanumericsOnly
    }
}
```

### Codable

Make sure to ignore the `parent` property, in your implementation.

```swift
extension Project: Codable {
    
    private enum CodingKeys: String, CodingKey {
        case id, name
    }
    
    init(from decoder: Decoder) throws {
        let container = try decoder.container(keyedBy: CodingKeys.self)
        let id = try container.decode(UUID.self, forKey: .id)
        let name = try container.decode(String.self, forKey: .name)
        try self.init(id: id, name: name)
    }
    
    func encode(to encoder: Encoder) throws {
        var container = encoder.container(keyedBy: CodingKeys.self)
        try container.encode(id, forKey: .id)
        try container.encode(name, forKey: .name)
    }
}
```

### Disk Location

You will need to provide a parent directory.

```swift
import Files

private struct FolderStorage {
    
    // Errors throws: WriteError
    static func loadProjectsFolder() throws -> Folder {
        let folder = try loadRootFolder()
        return try folder.createSubfolderIfNeeded(withName: "Projects")
    }

    private static func loadRootFolder() throws -> Folder {
        let folder = try applicationSupportDirectory()
        return try folder.createSubfolderIfNeeded(withName: "Data")
    }
    
    private static func applicationSupportDirectory() throws -> Folder {
        let url = try FileManager.default.url(
            for: .applicationSupportDirectory,
            in: .userDomainMask,
            appropriateFor: nil,
            create: true
        )
        return try Folder(path: url.path)
    }
}

extension Project {

    static func loadProjectsFolder() throws -> Folder {
        return try FolderStorage.loadProjectsFolder()
    }
}
```

It is recommended that you implement the following, to ensure the parent folder on `Directory` matches the parent folder on `Project`.

```swift
extension Project {
    
    init(id: UUID = .init(), name: String) throws {
        let folder = try Project.loadProjectsFolder()
        self.init(id: id, name: name, parent: folder)
    }
}

extension Directory where Item == Project {
    
    // Errors throws: WriteError
    convenience init() throws {
        let folder = try Project.loadProjectsFolder()
        try self.init(parent: folder, fileName: "filename.json")
    }
}
```

You may also want to implement [PreviewProvider](https://developer.apple.com/documentation/swiftui/previewprovider) for your scene, so you may want to consider that here.

```swift
extension Directory where Item == Project {
    
    // Passing `true`, instances of your store will now be `in memory only`, meaning no write activity will take place.

    convenience init(isPreview: Bool = false) throws {
        let folder = try Project.loadProjectsFolder()
        try self.init(parent: folder, fileName: "filename.json", isPreview: isPreview)
    }
}
```

The directory structure becomes.

```swift
// root: /ApplicationSupportDirectory/Data/
// root/Projects/Project_name1 <- unique foldername for each instance of project
// root/Projects/Project_name2 <- unique foldername for each instance of project

// The foldername is provided by your implementation of the `Container` protocol.
```

Each folder acts as a root directory for other items you may want to store against instances of `Project`, such as photos (see [photos](https://github.com/nashysolutions/Directory/wiki/Photos) page).