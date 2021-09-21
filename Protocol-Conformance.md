If we wanted to persist instances of `Project`, we would need it to conform to a few protocols. 

* [Container](#Container)
* [Codable](#Codable)
* [Identifiable](https://developer.apple.com/documentation/swift/identifiable)
* [Equatable](https://developer.apple.com/documentation/swift/equatable/)

### Container

Demands a location on disk for your type.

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

Demands instructions for serialising your type. Make sure to ignore the `parent` property, in your implementation.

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