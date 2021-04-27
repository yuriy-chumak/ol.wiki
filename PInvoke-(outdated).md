**This info is outdated!**
**Please, check the actual info at the [project page](https://yuriy-chumak.github.io/ol/)!**

# Introduction
Виртуальная машина OL (olvm) разработана в том числе чтобы сделать простым взаимодействие с существующим кодом, написанным на других языках программирования. В сущности, все что вам надо сделать - это создать корректную декларацию используемой функции, все остальное сделает среда исполнения olvm и механизм PInvoke (*P*latform *Invoke*).

Приводимые дальше примеры будут основаны на использовании функций [OpenGL](https://www.opengl.org/sdk/docs/man2/) и [SQLite](https://www.sqlite.org/cintro.html), как вполне достаточные для демонстрации всего спектра возможностей механизма PInvoke.

Стоит сразу обратить внимание, что использование механизма PInvoke нарушает безопасность среды исполнения и, в случае некорректного объявления таких функций или их поведения, способно нарушить поведение виртуальной среды с полностью непредсказуемыми результатами.

# Invoking Unmanaged Code
Механизм Platform Invoke реализуется посредством предоставляемой средой исполнения функцией pinvoke ("word(\*)(OL* self, word arguments)") исходный код которой можно найти в конце src/olvm.c. Эта функция анализирует предоставленную шаблоном вызова *native* функции информацию и в соответствии с ним производит приведение аргументов (если они есть) к требуемому типу, а также возврат результата функции назад в среду исполнения olvm.

Технически механизм pinvoke не отличается для разных операционных систем. Различие между OS спрятано в бекэнде, который может однозначно сделать привязку как в Windows, так и в Linux, MacOS и даже Web (в смысле asm.js).

Итак, основой pinvoke механизма являются три syscall вызова с кодами 1030, 1031 и 59 (коды могут в будущем измениться), а также native функция pinvoke(). Первые два вызова назовем соответственно их аналогам из линукса dlopen и dlsym. Третий же является системным вызовом ``execve`` для случая, когда аргумент являет собой port.

Создадим два макроса, которые реализуют поведение 1030 и 1031 вызовов и одновременно прячут неинтересные программисту подробности работы с системой (полностью их можно найти в owl/pinvoke.scm):
```scheme
(define (dlopen name flag) (sys-prim 1030 (if (string? name) (c-string name) name) flag #false))

; The MODE argument to `dlopen' contains one of the following:
(define RTLD_LAZY       #x00001)  ; Lazy function call binding.
(define RTLD_NOW        #x00002)  ; Immediate function call binding.
(define RTLD_BINDING_MASK   #x3)  ; Mask of binding time value.
(define RTLD_NOLOAD     #x00004)  ; Do not load the object.
(define RTLD_DEEPBIND   #x00008)  ; Use deep binding.
```
Эта функция ищет динамическую библиотеку с именем name, загружает ее, если она еще не загружена, в адресное пространство процесса и возвращает уникальный port, идентифицирующий ее. Далее этот port будет использоваться в вызовах dlsym.
Под asm.js поведение этой функции (которое "под капотом") будет несколько отличаться. Дело в том, что asm.js не позволяет загружать сторонние библиотеки (хотя надо проверить) и, соответственно, виртуальная машина будет симулировать описанное выше поведение для динамической привязки к статически прилинкованным используемым библиотекам.

Для облегчения вызовов нейтивных функций и автоматического приведения lisp типов к системным (и назад) служит native функция pinvoke(), которая включена в olvm.c и компилируется при включенном HAS_PINVOKE=1. Соответственно, для вызова, например, OpenGL библиотек у нас будут вот такие процедуры:

```scheme
(define uname (syscall 63 0 0 0))
(define GL_LIBRARY
   (if (string-eq? (car uname) "Windows")  "opengl32"
   (if (string-eq? (car uname) "Linux")    "libGL.so")))

(define % (dlopen GL_LIBRARY RTLD_LAZY))
(define GetProcAddress
   (dlsym % type-port
      (if (string-eq? (car uname) "Windows")  "wglGetProcAddress"
      (if (string-eq? (car uname) "Linux")    "glXGetProcAddress"))
    type-string))

(define (glGetProcAddress type name . prototype)
   (let ((rtty (cons type prototype))
         (function (GetProcAddress (c-string name)))) ; todo: избавиться от (c-string)
      (if function
      (lambda args
         (exec pinvoke function rtty args)))))
```
В результате у нас появится функция glGetProcAddress, возвращающая обертку над запрашиваемой нейтивной функцией OpenGL с автоматическим приведением типов. Пример использования можно посмотреть в x11.ol, или вот так:
```scheme
(define glShaderSource    (glGetProcAddress GLvoid "glShaderSource" GLuint GLsizei GLchar** GLint*))
; и вызов
(glShaderSource vs 2 (tuple (c-string "#version 120 // OpenGL 2.1\n")
                            (c-string "
    void main() {
        gl_Position = gl_Vertex; // - vec4(1.0, 1.0, 0.0, 0.0); // gl_ModelViewMatrix * gl_Vertex
    }")) null)

```

Например, для работы с opengl.
```scheme
(define (get-proc-address  type dll name) ; todo: переименовать в get-proc-address ?
   (let ((function (cons type (sys-prim 31 dll (c-string name) #false)))) ; todo: избавиться от (c-string)
      (lambda args
         (syscall 59 (cdr function) (car function) args))))
```
Эта функция создает именованный вызов сторонней (native) функции и связывает ее с понятным именем. Например,
(define glViewport        (get-proc-address type-fix+ opengl32 "glViewport"))
(glViewport 0 0 width height)
связывает glViewport с "opengl32:glViewport" функцией и вызывает ее с 4 параметрами.

Теперь пара слов о параметрах:
параметры передаются в нейтив функции с распознаванием типов. Для аргументов функций, которые являются целыми функциями можно спокойно передавать целые числа, как type-fix так и type-num типов. Но, для type-num типов, которые превышают машинное слово (__int32 и __int64 соответственно) поведение не специфицировано (а по факту число будет обрезано до 32(64) бит.
Для параметров type-rational типов поведение еще продумывается. Но такие числа, скорее всего, будут автоматически приведены к типу float.

# Устаревшая информация

Далее, если нейтив функция ожидает float, а мы не можем гарантировать того, что в аргументах у нас именно такое число (а не type-int+, например, если число стало целым), то в качестве аргумента надо передать пару '(46 argument). В таком случае аргумент автоматически будет приведен к типу float. Для обратной операции предусмотрен вариант '(45 argument).
Для удобства введены два макроса (define (INTEGER arg) '(45 arg)) и (define (FLOAT arg)   '(46 arg)).
Таким образом вызов glVertex2f будет выглядеть так: (glVertex2f (FLOAT 1) (FLOAT 0))

Строки (type-string) и линейные вектора (type-vector-raw), переданные как аргументы, автоматически передаются как указатели.

Для передачи массивом указателей (например, для функции glCompileShader) используются кортежи - tuple. Таким образом вызов функции будет выглядеть как (glCompileShader shader-id 3 (tuple "src1" "src2" "src3") 0)

Возвращаемое функцией значение записывается в dlsym и результат автоматически приводится в нужному типу. Для type-string выделяется объект и в него копируется содержимое вернувшейся строки. Если надо вернуть указатель, то надо использовать type-handle.




todo: описание вариантов утечки ресурсов и т.д. и т.п.