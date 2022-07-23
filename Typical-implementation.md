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

private let databaseFilename = "projects.json"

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

### Parent / Child Relationships

Here are two values that represent a parent child relationship between a Person > Project (a person has many projects).

```swift

// MARK: Person

private func personsFolder() -> Folder {
    let folder = try! loadRootFolder() // whatever you like
    return try! folder.createSubfolderIfNeeded(withName: "Persons")
}

private let databaseFilename = "persons.json"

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

extension Directory where Item == Person {
    
    convenience init(isPreview: Bool = false) throws {
        try self.init(parent: personsFolder(), fileName: databaseFilename, isPreview: isPreview)
    }
}

// MARK: Person's Projects

private extension Person {
    
    func projectsFolder() throws -> Folder {
        try folder.createSubfolderIfNeeded(withName: "Projects")
    }
}

struct Project: Container, Codable, Equatable {

    let name: String
    let person: Person

    var folderName: String {
        "Project_" + name.alphanumericsOnly
    }

    var parent: Folder {
        try! person.projectsFolder()
    }

    static func == (lhs: Project, rhs: Project) -> Bool {
        lhs.name == rhs.name
    }
}

extension Directory where Item == Project {

    convenience init(container person: Person, isPreview: Bool = false) {
        let parent = try! person.projectsFolder()
        try! self.init(isPreview: isPreview, parent: parent)
    }
}
```

You will then be able to create a store like so

```swift
// The persons projects
let projectsStore = Directory<Project>(container: person)
```