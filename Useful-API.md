Let's assume you have a data type called 'Project'.

```swift
struct Project: Container, Codable, Equatable {

    let name: String

    // ...
}
```

By conforming to the above protocols, the following API becomes available.

```swift

@StateObject var store: Directory<Project>

var isEmpty: Bool
func insert(_ candidates: [Project]) throws
func append(_ candidates: [Project]) throws
func move(from source: IndexSet, to destination: Int) throws
func delete(index: Int) throws
func fetch() async
func fetchAndWait()

/// ===

@StateObject var store: PhotosDirectory<Project>

// All of the above, and the following.

func readFirst() -> UIImage?
func insert(_ data: Data) throws
func insert(_ datas: [Data]) throws

// Adds photo to tmp dir.
// You may want to keep instances of TempPhoto in a local in memory array for example.
let temp = TempPhoto(id: UUID(), date: Date())
try temp.write(data)

// These functions migrate data from the temp dir, to a permanent directory.
func insert(temp: TempPhoto) throws
func insert(temps: [TempPhoto]) throws
func append(temp: TempPhoto) throws
func append(temps: [TempPhoto]) throws
```

You may find situations where the user captures several images in a scene, then wishes to discard those images and leave the scene. It would be inappropriate, in a reactive environment, to call `delete` on each photo. So instead, `Directory` offers a means of storing images in the [temp directory]. Given the nature of the temp directory, you may discard the array of `Temp` instances, without any concern of estranged files on disk.