Let's assume you have a data type called 'Project'.

```swift
struct Project {
    let name: String
}
```

The above project type will need to conform to four protocols.





## Disk Location

Now that the `project` type conforms to all the necessary protocols, you may want to add the following convenience to your project to make the call site clean and tidy.

First, establish where your parent directory will be for your projects.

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

Ensure the parent directory is set in both of the following locations.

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
    
    // Passing `true` results in `in memory only`, meaning no write activity will take place.

    convenience init(isPreview: Bool = false) throws {
        let folder = try Project.loadProjectsFolder()
        try self.init(parent: folder, fileName: "filename.json", isPreview: isPreview)
    }
}
```

## All Done!

The directory structure becomes.

```swift
// root: /ApplicationSupportDirectory/Data/
// root/Projects/Project_name1 <- unique foldername for each instance of project
// root/Projects/Project_name2 <- unique foldername for each instance of project

// The foldername is provided by your implementation of the `Container` protocol.
```

Each folder acts as a root directory for other items you may want to store against instances of `Project`, such as photos (see [photos](https://github.com/nashysolutions/Directory/wiki/Photos) page).