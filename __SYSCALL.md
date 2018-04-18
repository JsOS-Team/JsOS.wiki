# Russian
Для доступа к низкоуровнему API можно использовать системные вызовы (__SYSCALL).
Это глобальный JavaScript объект, содержащий функции:
- log - Отображает сообщение в терминале родительской системы (при использовании QEMU)
- write
- eval - Аналог JS eval
- version - Версия ядра и V8 ({"kernel: Number, "v8": String})
- getCommandLine - Возвращает параметры запуска (обычно - путь к ядру)
- initrdReadFile - Читает файл из системного раздела
- initrdReadFileBuffer - Читает файл в буфер из системного раздела
- initrdListFiles - Возвращает массив со всеми системными файлами (аналог find в linux)
- initrdGetKernelIndex
- startProfiling - Запускает профайлинг
- stopProfiling - Останавливает профайлинг
- debug
- takeHeapSnapshot
- memoryInfo - Информация об используемой и доступной оперативной памяти
- systemInfo
- reboot - Перезагрузка ОС
- bufferAddress
- memoryBarrier
- allocDMA - Выделить память DMA
- getSystemResources
- stopVideoLog
- setTime - Задать системное время
- halt
- acpiGetPciDevices
- acpiSystemReset
- acpiEnterSleepState
- vesaGetCInfo - (временно не работает до реализации VESA)