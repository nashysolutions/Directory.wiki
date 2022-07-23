Let's assume you have a data type called 'Project'. 

```swift
struct Project {
    let name: String
}
```

Your type will need to conform to a few protocols. 
You will also need to specify the database filename by extending `Directory`.

```swift
import Files

private func projectsFolder() -> Folder {
    let folder = try! loadRootFolder() // whatever you like
    return try! folder.createSubfolderIfNeeded(withName: "Projects")
}

private let databaseFilename = "filename.json"

struct Project: Container, Codable, Equatable {

    let name: String

    var folderName: String {
        "Project_" + name.alphanumericsOnly
    }

    var parent: Folder {
        projectsFolder()
    }

    static func == (lhs: Project, rhs: Project) -> Bool {
        lhs.name == rhs.name
    }
}

extension Directory where Item == Project {
    
    // Errors throws: WriteError
    convenience init() throws {
        try self.init(parent: projectsFolder(), fileName: databaseFilename)
    }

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