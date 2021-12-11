Async
=====

Any function can be executed in async manner. Just use `async` function.

This example demonstraits a 'sleep sort' algorythm implementation - for each number start a new async function that sleeps for a proportional timeout (in internal time deltas) and prints a number to the output.

```scheme
(define (sleep-sort lst)
   (for-each (lambda (timeout)
         (async (lambda ()
            (sleep timeout)
            (print timeout))))
      lst))

(sleep-sort '(5 8 2 7 9 10 5))
```
Output:
```
5
5
7
8
9
10
```

Coroutines
==========

Async function can be a coroutine. Coroutine is not just a run simultaneously with main program execution flow, but process incoming and send outcoming messages. Therefore coroutines should have a name - an unique object that will be used to pointer of a coroutine. Name can be an enum (small number that is a value, not a reference), a constant or a symbol.

As example let's make a coroutine that produce sequence of a numbers every time to ask.
```scheme
(coroutine 'ids (lambda ()
(let this ((id 1))
(let*((envelope (wait-mail))
      (sender msg envelope))
   (mail sender id)
   (this (+ id msg))))))

(define (generate-unique-id n)
   (await (mail 'ids n)))
```
Testing of a coroutine:
```
> (generate-unique-id 7)
1
> (generate-unique-id 11)
8
> (generate-unique-id -3)
19
> (generate-unique-id 0)
16
```

Coroutines extend the purely functional paradigm of Otus Lisp without breaking functional idioms.

Coroutines used by Ol internally to process symbols and bytecode tables. With coroutines built next libraries: (scheme read), (scheme dynamic-bindings), etc.