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