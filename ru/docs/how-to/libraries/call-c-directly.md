> Машинный перевод · [Оригинал](../../../../docs/how-to/libraries/call-c-directly.md)

---
title: Call C directly index: 8
---

<a id="call-c-directly"></a>
# Позвоните по C напрямую

Вы можете вызвать функцию из библиотеки C в программе нулевого режима.
[Программа "Привет"](../../get-started/install-with-dotnet.md) Обычный выходной вызов с C `puts`.
Он принимает адрес последовательности байтов, заканчивающейся на ноль, и добавляет саму новую строку.

Используйте Linux or macOS Проект из [Ваша первая программа](../../get-started/install-with-dotnet.md)Заменить его `Program.cs` or `Program.fs` со следующей программой.

<!-- sample: samples/Minimal.cs file -->
```csharp
// Example: Minimal zero-mode "Hello World" (~11 KB, no .NET runtime).
// Build: ./build.sh Minimal
//
// Under the updated memory safety rules, creating a pointer (stackalloc) is
// safe; only the call that reads through it needs an unsafe block.

using System.Runtime.InteropServices;

namespace MinimalSample;

public static class Program
{
    [DllImport("libc")]
    static unsafe extern int puts(byte* s);

    public static int Main()
    {
        byte* msg = stackalloc byte[] {
            (byte)'H', (byte)'e', (byte)'l', (byte)'l', (byte)'o',
            (byte)' ', (byte)'f', (byte)'r', (byte)'o', (byte)'m',
            (byte)' ', (byte)'z', (byte)'e', (byte)'r', (byte)'o',
            (byte)'-', (byte)'m', (byte)'o', (byte)'d', (byte)'e', (byte)'!', 0
        };
        unsafe { puts(msg); } // SAFETY: msg is NUL-terminated.
        return 0;
    }
}
```

<div class="fs-alt"></div>

<!-- sample: samples/Minimal.fs file -->
```fsharp no-check reason="a zero program: the SDK tests build and run it"
// Example: Minimal zero-mode "Hello World" in F#: the C library's puts, called
// directly. Minimal.cs is the same program in C#. The SDK's tests
// (fsharp_doc_samples) build it as an F# zero project's Program.fs.
#nowarn "9" // a native pointer: the call below reads through it

open System.Runtime.InteropServices
open Microsoft.FSharp.NativeInterop

[<DllImport("libc")>]
extern int puts(nativeint s)

// puts reads up to the 0 that ends the text.
let say (text: byte[]) =
    use bytes = fixed text
    puts (NativePtr.toNativeInt bytes) |> ignore

// "..."B is the text's bytes.
say "Hello from zero-mode!\000"B
```

<div class="lang-text" data-lang="csharp">

Это возможно, потому что программа нулевого режима является родной программой: `[DllImport("libc")]` связывается с функцией C, когда программа связана, без слоя сортировки между ними.
`stackalloc` массив байтов, который безопасно создавать; только вызов, который читает через указатель, нуждается в
an `unsafe` Блок, с комментарием, почему это безопасно. C# 15's
[Обновленные правила безопасности памяти](../../concepts/safety-rules.md) на работе. `Tiny`который печатает `Hi` тот
Таким же образом, это самый маленький образец: 6 КБ на Linux x64.

</div>

<div class="lang-text" data-lang="fsharp">

Это возможно, потому что программа нулевого режима является родной программой: `[<DllImport("libc")>]` связывается с функцией C, когда программа связана, без слоя сортировки между ними. `"..."B` байты текста, и `use bytes = fixed text` закрепляет их и дает их адрес, внутри функции F# Требуется. F# не имеет `unsafe` блок: `#nowarn "9"` В верхней части говорится, что файл читается через нативный указатель нарочно, что и является C# Об этом говорится в комментарии версии.

</div>

<a id="check-the-result"></a>
## Проверьте результат

Беги. `dotnet run`Ты все еще должен видеть `Hello from zero-mode!` Последний ноль в сообщении говорит, что `puts` Если бы не было нуля, он бы прочел его в конце буфера.

Для другой библиотеки, см. [Функция Call C](../platforms/call-c-libraries.md)Чтобы идти в другом направлении, [Создать библиотеку, которую можно назвать](build-a-native-library.md).
