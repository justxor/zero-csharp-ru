> Машинный перевод · [Оригинал](../../../../docs/how-to/system/work-with-paths-and-directories.md)

---
title: Work with paths and directories index: 2
---

<a id="work-with-paths-and-directories"></a>
# Работа с путями и каталогами

Файловый пикер показывает `today.txt`, но для открытия файла требуется
`logs/2026/today.txt`Чтобы сохранить резервную копию рядом с оригиналом, вам нужно
папка, имя без ее расширения и новой концовки, `.bak`.

```text
logs/2026/today.txt   ->   logs/2026  +  today  +  .bak
                           logs/2026/today.bak
```

`Path` Он может разделить путь до файла.
Чтобы узнать, что на самом деле в папке, используйте `Directory`.
[Поддержка каталогов варьируется в зависимости от цели](read-and-write-files.md#on-each-target).
Примеры приходят из `samples/Paths.cs` и `samples/Directories.cs`.

<a id="the-parts-of-a-path"></a>
## Части одного пути

С тропинкой, `GetFileName`, `GetFileNameWithoutExtension`, `GetExtension` и
`GetDirectoryName` Возвращать струны. `ReadOnlySpan<char>` Они возвращают кусочки входного сигнала.
И ничего не выделять.

<!-- sample: samples/Paths.cs parts -->
```csharp
// The parts of a path are slices of it: nothing is allocated.
ReadOnlySpan<char> path = "logs/2026/today.txt";
ReadOnlySpan<char> name = Path.GetFileName(path);      // today.txt
ReadOnlySpan<char> stem =
    Path.GetFileNameWithoutExtension(path);             // today
ReadOnlySpan<char> extension = Path.GetExtension(path); // .txt
ReadOnlySpan<char> folder = Path.GetDirectoryName(path); // logs/2026
```

<div class="fs-alt"></div>

<!-- sample: samples/Files.fs parts -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// A string path gives string results.
let parts (path: string) =
    let name: string = Path.GetFileName(path)
    let stem = Path.GetFileNameWithoutExtension(path)
    let extension = Path.GetExtension(path)
    let folder = Path.GetDirectoryName(path)
    name = "today.txt" && stem = "today"
    && extension = ".txt" && folder = Path.Combine("logs", "2026")
```

Они следуют за .NET's `Path`: `GetExtension("archive.tar.gz")` is `.gz`Название, которое начинается с точки
(`.profile`Все это является расширением и `GetDirectoryName` Само по себе имя пустое. `IsPathRooted` говорит
если путь начинается с корня, а не с текущего каталога, и `GetPathRoot` Для корня, похожего на `/`, `GetDirectoryName(string)` Перегрузка отсека возвращает пустой отрезок.

`/` Имена разделяются повсюду. WindowsDOS и UEFI `\` Это тоже так, и корень также может быть приводом.
(`C:\`или `C:` для текущего каталога этого диска или акции (`\\server\share\`На. Linux и macOS
`\` Это обычный персонаж в имени. `Path.Separator` Это тот, который пишет система, и
`Path.IsSeparator` Он показывает, разделяет ли персонаж имена.

<a id="join-and-tidy-paths"></a>
## Присоединяйтесь и аккуратные пути

`Combine` соединяется с разделителем системы и возвращает новую строку:

<!-- sample: samples/Paths.cs combine -->
```csharp
// Combine puts the system's separator between two paths, unless the
// first ends with one; a rooted second path replaces the first.
string log = Path.Combine("logs", "today.txt"); // logs/today.txt
string other = Path.Combine("logs", "/tmp/x");   // /tmp/x
```

<div class="fs-alt"></div>

<!-- sample: samples/Files.fs combine -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Combine puts the system's separator between two paths, unless the first
// ends with one; a rooted second path replaces the first.
let log = Path.Combine("logs", "today.txt") // logs/today.txt
let other = Path.Combine("logs", "/tmp/x")   // /tmp/x
```

`Join` - сохраняет оба пути, даже если второй укоренен. `Path.Join("a", "/b")` is
`a/b`Хотя `Path.Combine("a", "/b")` is `/b`Оба занимают две или три части. `TryCombine`
записывает в пролет и возвращает ложные, если результат не подходит. `ChangeExtension("a/b.txt", ".md")` Перейдите нуль, чтобы удалить его, или пустую строку, чтобы оставить конечную точку.

`Normalize` Очерчивает путь только из текста:

<!-- sample: samples/Paths.cs normalize -->
```csharp
// Normalize tidies a path from its text: "." goes, ".." takes the name
// before it away, and separators become the system's.
string tidy = Path.Normalize("logs/./old/../today.txt"); // logs/today.txt
```

<div class="fs-alt"></div>

<!-- sample: samples/Files.fs normalize -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Normalize tidies a path from its text: "." goes, ".." takes the name
// before it away, and separators become the system's.
let tidy = Path.Normalize("logs/./old/../today.txt") // logs/today.txt
```

Относительный путь сохраняет любой `..` не может быть удалена (`../..`), корневой останавливается у его корня, и путь, который заканчивается пустой `.`Нормализация не смотрит на диск, поэтому не знает о символьных ссылках:
`link/..` Возможно, это не то место, куда пойдет система. `TryNormalize` Пишет в пролет. `GetFullPath`
Сочетает относительный путь с текущим каталогом и нормализует результат. Ему нужен текущий каталог, поэтому он работает там, где каталоги делают. `GetRelativePath("logs", "logs/today.txt")` давать
`today.txt`и `GetRelativePath` возврат `.` Когда оба пути называют одно и то же место.
`GetTempPath()` возвращает временный каталог с помощью сепаратора.
`TMPDIR` или возвращается обратно `/tmp/`Проверьте, что каталог доступен для ограниченных целей.

<a id="create-and-delete-directories"></a>
## Создавать и удалять каталоги

`Directory.CreateDirectory` отсутствующих родителей и возвращает `DirectoryInfo`.
Его `Name` Это последняя часть, `FullName` Это абсолютный путь, и `Parent` Дает каталог выше него.

<!-- sample: samples/Directories.cs create -->
```csharp
// Missing parent directories are created too.
DirectoryInfo logs = Directory.CreateDirectory("dirs.tmp/logs/2026");
```

<div class="fs-alt"></div>

<!-- sample: samples/Files.fs create -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Missing parent directories are created too.
let logs = Directory.CreateDirectory("dirs.tmp/logs/2026")
```

Создание существующего каталога увенчалось успехом. Файл на его месте вызывает `IOException`.
`Directory.Exists` Это верно только для каталогов и `File.Exists` Только для файлов.
`Directory.Delete` ожидает пустой каталог, если вы не попросите его удалить содержимое.

<!-- sample: samples/Directories.cs delete -->
```csharp
// Delete with recursive: true deletes everything inside first.
Directory.Delete("dirs.tmp", recursive: true);
```

<div class="fs-alt"></div>

<!-- sample: samples/Files.fs delete -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Delete with recursive = true deletes everything inside first.
Directory.Delete("dirs.tmp", recursive = true)
```

Рекурсивное удаление удаляет символические ссылки, не следуя им. `Directory.Move` перемещает или переименовывает каталог в пределах одной файловой системы. Если новое имя взято, оно бросает `IOException`Для кодов ошибок пройдите пролет. `Directory.Delete(path.AsSpan())` возврат
`FileError.NotEmpty` Непустая директория. `CreateDirectory`, `Move` и `SetCurrentDirectory`
Также есть перегрузки.

<a id="list-a-directory"></a>
## Перечислить каталог

`Directory.GetFiles` и `GetDirectories` Возвращение множества путей. `EnumerateFiles` и
`EnumerateDirectories` Пусть вы читаете их по одному за раз. Каждый путь включает в себя каталог вас
Например, листинг `logs` может дать `logs/today.txt`Пройдите абсолютный путь, чтобы получить абсолютные результаты. Эти звонки перечисляют один уровень. Недостающий каталог бросает `DirectoryNotFoundException`.

Предположим, вам просто нужно знать, сколько файлов существует и есть ли у вас какие-либо файлы.
`snö☃.txt` Среди них есть и такие. `Directory.Enumerate` повторно использовать буфер имен.
Нативный SDK не может проверить `GetFiles` or `GetDirectories` внутри
[`Temporary.Open()`](read-and-write-files.md#list-a-directory).

Проведите сканирование до примера удаления, приведенного выше. Образец создает
`dirs.tmp/notes.txt`, `dirs.tmp/snö☃.txt` и `dirs.tmp/logs/` Сначала.
Ожидайте два файла, одну папку и `sawSnow` равный `true`Сканирование пропускает
`.` и `..`Его результат не зависит от порядка каталога.

<!-- sample: samples/Directories.cs enumerate -->
```csharp
// Enumerate lists a directory for foreach: each entry's name (a span,
// good until the next entry) and kind, without "." and "..".
int files = 0, folders = 0;
bool sawSnow = false;
DirectoryEntries entries = Directory.Enumerate("dirs.tmp");
foreach (DirectoryEntry entry in entries)
{
    if (entry.IsDirectory)
        folders++;
    else if (entry.IsFile)
        files++;
    sawSnow |= entry.Name.SequenceEqual("snö☃.txt".AsSpan());
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Files.fs enumerate -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Enumerate lists a directory for a for loop: each entry's name (a span,
// good until the next entry) and kind, without "." and "..".
let mutable files = 0
let mutable folders = 0
let mutable sawSnow = false
for entry in Directory.Enumerate("dirs.tmp") do
    if entry.IsDirectory then folders <- folders + 1
    elif entry.IsFile then files <- files + 1
    sawSnow <- sawSnow || entry.Name.SequenceEqual("snö☃.txt".AsSpan())
```

Каждый вход `Name` - это промежуток над буфером, который листинг повторно использует, так что это хорошо до следующей записи.`Str.ToArenaString`или `Path.Combine` С каталогом), если вам это понадобится позже. `IsDirectory`,
`IsFile` и `IsSymbolicLink` Скажите, что это за запись. Символическая ссылка на каталог считается как
Ссылка, а не каталог.

Списки содержат открытый каталог, и `foreach` Если директорию невозможно прочитать, закройте ее в конце. `Error` Сказал почему?`NotFound`, `NotADirectory`, `AccessDenied`) и никаких записей. `Enumerate` Не перебирая результат, звоните `Dispose` На нем сам.

<a id="the-current-directory"></a>
## Текущий каталог

`Directory.GetCurrentDirectory` возвращает текущий каталог в виде абсолютного пути, и
`SetCurrentDirectory` Относительные пути начинаются оттуда. WebAssembly
Программа начинается с `/`и `./run.sh --wasm` Дает ему каталог, из которого вы его запускаете.

<a id="on-each-target"></a>
## На каждую цель

Пути работают везде. Каталоги и `FileError` формами `File`Функции, работа над Linux, macOS, WindowsAndroid, WebAssembly И командир X16. В другом месте программа, которая их использует, все еще строит, и пролет перегружает сообщение о сбое через `FileError`Список целей, и то, что отличается в каждом, находится в
[Читать и писать файлы](read-and-write-files.md#on-each-target).

См. также: [Читать и писать файлы](read-and-write-files.md)и тот
[`Path`](../../reference/path.html) и [`Directory`](../../reference/directory.html) Ссылка.
