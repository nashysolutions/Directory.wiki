Let's assume you have a data type called 'Person'. 

```swift
struct Person {
    let name: String
}
```

### Steps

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
    let root = Person.root.folder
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