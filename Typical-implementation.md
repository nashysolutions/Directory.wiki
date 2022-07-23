Let's assume you have a data type called 'Project'. 

```swift
struct Project {
    let name: String
}
```

### Steps

1. Conform to `Codable`, `Equatable` and `Container`.
2. Specify the database filename by extending `Directory`.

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
    
    // Passing `true` results in `in memory only`, meaning no write activity will take place.
    convenience init(isPreview: Bool = false) throws {
        try self.init(parent: projectsFolder(), fileName: databaseFilename, isPreview: isPreview)
    }
}
```

The directory structure becomes.

```swift
// root: /whatever/you/like
// root/Projects/Project_name1 <- unique foldername for each instance of project
// root/Projects/Project_name2 <- unique foldername for each instance of project

// The foldername is provided by your implementation of the `Container` protocol.
```

Each folder acts as a root directory for other items you may want to store against instances of `Project`, such as photos (see [photos](https://github.com/nashysolutions/Directory/wiki/Photos) page).

### Parent / Child Relationships

If you want to establish a parent / child relationship with other objects then you may not want to use a computed property.

```swift
struct Person: Container, Codable, Equatable {

    let name: String

    var folderName: String {
        "Person_" + name.alphanumericsOnly
    }

    var parent: Folder {
        personsFolder()
    }

    static func == (lhs: Project, rhs: Project) -> Bool {
        lhs.name == rhs.name
    }
}

struct Project: Container, Codable, Equatable {

    let name: String
    let person: Person

    var folderName: String {
        "Project_" + name.alphanumericsOnly
    }

    var parent: Folder {
        person.folder.createSubfolderIfNeeded(withName: "Projects")
    }

    static func == (lhs: Project, rhs: Project) -> Bool {
        lhs.name == rhs.name
    }
}
```