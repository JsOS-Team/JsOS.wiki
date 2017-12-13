# Russian

Описание JsOS API для приложений:

## stdio
stdio предоставляет доступ к стандартной системе ввода-вывода
### Доступные методы
* stdio.setColor("string color") - задать цвет текста (например "green")
* stdio.setBackgroundColor("string color") - задать цвет фона (например "white")
* stdio.clear() - очистить экран
* stdio.write("text") - вывести текст на экран без переноса строки
* stdio.writeLine("text") - вывести текст на экран с переносом строки
* stdio.writeError("text") - вывести на экран ошибку (красный текст)
* stdio.read(callback) - ввести текст
* stdio.readLine(callback) - ввести строку

### Доступные параметры
* [get] stdio.color - текущий цвет текста
* [get] stdio.bgcolor - текущий цвет фона

## keyboard
keyboard предоставляет доступ к клавиатуре
Нижеописанные методы являются EventController'ами, поэтому используйте методы .add(function) и .remove(function) для подписки/отписки на события клавиатуры

### Доступные методы
* keyboard.onKeydown - нажатие клавиши клавиатуры
* keyboard.onKeyup - отжатие клавиши клавиатуры

### Аргументы события
События передают 1 аргумент (Object):
{
  type {string} - тип клавиши
  character {string} - значение клавиши, если тип "character"
  alt {bool} - нажата ли клавиша Alt
  shift {bool} - нажата ли клавиша Shift
  ctrl {bool} - нажата ли клавиша Ctrl
}
Подробнее можно узнать в программе keylogger

## mouse
mouse предоставляет доступ к мыше (пока только клавиши)
Нижеописанные методы являются EventController'ами, поэтому используйте методы .add(function) и .remove(function) для подписки/отписки на события мыши

### Доступные методы
* mouse.onMousedown - нажатие клавиши мыши
* mouse.onMouseup - отжатие клавиши мыши
* mouse.onMousemove - движение мыши

### Аргументы события
События включают в себя 1 аргумент (Number): клавишу мыши
* 0 - левая клавиша
* 1 - средняя клавиша
* 2 - правая клавиша

Подробнее можно узнать в программе keylogger