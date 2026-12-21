> Машинный перевод · [Оригинал](../../../sdk/ZeroCSharp.Compression/README.md)

<a id="zerocsharpcompression"></a>
# ZeroCSharp.Сжатие

Прочитайте и напишите данные DEFLATE, gzip, zlib и ZIP в программе 003. Ссылка на этот пакет в той же версии, что и в приложении. ZeroCSharp.Sdk и импорт
`System.IO.Compression`Для a .NET Используйте типы платформ.

Чтобы процедить поток, утилизируйте компрессор перед чтением результата.
`leaveOpen: true` Чтобы сохранить выходной поток открытым.

    using (var gzip = new GZipStream(output, CompressionLevel.Fastest, true))
        input.CopyTo(gzip);

Использовать `DeflateStream` для сырых и `ZLibStream` Для Zlib.Читать с
`CompressionMode.Decompress` через конец потока для проверки контрольных сумм.
Кодер использует 16 KiB блоки и фиксированные коды Хаффмана или сохраненные байты.
`SmallestSize` использует те же настройки, что и `Optimal`.

Чтобы поместить файл в новый архив и извлечь его снова, выберите пункт назначения самостоятельно. Относитесь к имени ввода как к данным, а не как к доверенному пути файла.

    using (var zip = ZipFile.Open("notes.zip", ZipArchiveMode.Create))
        zip.CreateEntryFromFile("notes.txt", "notes.txt");
    using (var zip = ZipFile.OpenRead("notes.zip"))
        zip.GetEntry("notes.txt").ExtractToFile("copy.txt");

`ZipArchive` Также работает с потоками. Творение нуждается в письменном потоке.
Завершить одну запись перед началом следующей. Чтение нуждается в разыскиваемом потоке. Поддерживаемый формат - однодисковый ZIP с именами UTF-8 и сохраненными или спущенными записями. ZIP64, шифрование и обновление существующего архива не поддерживаются. Связанный декомпрессированный выход при чтении ненадежных данных.
