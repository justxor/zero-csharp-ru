> Машинный перевод · [Оригинал](../../../android/sysroot/README.md)

<a id="androids-loader-and-c-library-for-running-android-programs-on-linux"></a>
# Загрузчик Android и библиотека C для запуска программ Android на Linux

`./test.sh --android` Запускает программы Android на телефоне или эмуляторе
через adb. `ANDROID_RUN=container`Он управляет ими в руке64. Linux Вместо этого контейнер, как это делает CI, на его руке64 Linux Для запуска программы Android нужны только эти файлы с Android: пути - это те, которые она называет (`/system/bin/linker64`) или его погрузчик заглядывает внутрь.

| Файлы | Что это такое |
|---|---|
| `system/bin/linker64` | Динамический загрузчик Android |
| `system/lib64/libc.so`, `libm.so`, `libdl.so` | Бионика, библиотека Android C |
| `system/etc/hosts` | `localhost`Для поиска собственного имени Бионика (на телефоне вместо этого отвечает системный сервис) |
| `linkerconfig/ld.config.txt` | Пустое: без него погрузчик предупреждает на каждом бегу |

Четыре двоичных файла являются неизмененными копиями с эмулятора Android 15 arm64.
(`google/sdk_gphone64_arm64/emu64a:15/AE3A.240806.036/12592187:user/release-keys`),
Из его модуля времени выполнения (`/apex/com.android.runtime/`) с
`adb pull`:

```
0352ddba8142758a6b0b92e19a8a061dfabbf8a7cac5865bd34654fad8db9fe8  system/bin/linker64
e816c59b415d679a6f21011cd52fdad7340d73f188a6f7ed3e160ab3005d44a1  system/lib64/libc.so
4841d2c7d1959019ccbdb252a9b844bd874f7c9c53003189353b18cd69bef747  system/lib64/libdl.so
9cc799be57e74ba89f62cc264389d88db99f14f2444ff600fb2ea3804f1747c0  system/lib64/libm.so
```

Они построены из бионики проекта Android Open Source, по лицензиям в `NOTICE/` (Собственные файлы уведомлений Бионика для `android15-release`Лицензии в стиле BSD и Apache License 2.0.

Чтобы освежить их с другого эмулятора или телефона (arm64 с adb):

```
for f in bin/linker64 lib64/bionic/libc.so lib64/bionic/libm.so lib64/bionic/libdl.so; do
    adb pull "/apex/com.android.runtime/$f" .
done
```

Затем переместить их в `system/bin/` и `system/lib64/`Обновить строение и хэши здесь.
