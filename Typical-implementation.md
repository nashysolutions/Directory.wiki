Let's assume you have a data type called 'Person'. 

```swift
struct Person {
    let name: String
}
```

1. Conform to `Identifiable`, `SovereignContainer` and `Codable`.
2. Specify the database filename by extending `Directory`.

```swift
import Files

struct Person: Identifiable, Hashable, SovereignContainer, Codable {

    var id: Self { self }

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

private let databaseFilename = "persons.json"

extension Directory where Item == Person {
    
    convenience init() throws {
        try self.init(
            parent: personsFolder(),
            fileName: databaseFilename
        )
    }
}

private func personsFolder() -> Folder {
    let root = Person.root.folder // Consider temp folder for SwiftUI previews.
    let folder = try! root.createSubfolderIfNeeded(withName: "Data")
    return try! folder.createSubfolderIfNeeded(withName: "Persons")
}
```

The directory structure becomes.

```swift
// root: /whatever/you/like
// root/Persons/Person_name1
// root/Persons/Person_name2
```

### Parent-child relationship

Here are two values that represent a parent child relationship between a Person > Project (a person has many projects).

```swift
private extension Person {
    
    func projectsFolder() throws -> Folder {
        try folder.createSubfolderIfNeeded(withName: "Projects")
    }
}

struct Project: Identifiable, Hashable, SovereignContainer, Codable {

    var id: Self { self }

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
    
    convenience init(container person: Person) {
        try! self.init(
            parent: person.projectsFolder(),
            fileName: databaseFilename
        )
    }
}
```

You will then be able to create a store like so

```swift
// The persons projects
let projectsStore = Directory<Project>(container: person)
```

You can store photos by conforming to `PhotoStore`.

```swift
extension Project: PhotoStore {
    
    var photos: PhotosDirectory<Project> {
        try! PhotosDirectory<Project>(for: self)
    }
}
```

See [Demo App](https://github.com/nashysolutions/Projects) for example of async load image data from disk.