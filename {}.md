Dictionaries
============

Ol provides a simple syntax for built-in dictionaries (also known as `ff`). This syntactic sugar makes dictionaries declaration look like json notation (but without redundant commas, etc.).

Following record is fully valid in Ol and ...
```ol
{
  'name "John"
  '|full name| "John Smith"
  'age 42
  'weight 156.18
  'married #false
  'address {
    'street "21 2nd Street"
    'city   "New York"
  }
  '|additional staff| [
    {
      'type "numbers"
      'numbers [ 1 -2 0.75 -4.567 "not-a-number" ]
    }
    {
      'type "phone"
      'number "222 222-2222"
    }
  ]
}
```
... and equals to the following classical form.
```ol
#ff(
  (name . "John")
  (|full name| . "John Smith")
  (age . 42)
  (weight . 7809/50)
  (married . #false)
  (address . #ff(
    (street . "21 2nd Street")
    (city . "New York")))
  (|additional staff| . #(
    #ff(
      (type . "numbers")
      (numbers . #(1 -2 3/4 -4567/1000 "not-a-number")))
    #ff(
      (type . "phone") (number . "222 222-2222")))))
```

Nice, yeah?

Of course, quotating apostrophe and backquote are fully applicable:
```
> (define x 123)
;; Defined x
> { x 1 }
'#ff((123 . 1))
> '{ x 1 }
'#ff((x . 1))
> `{ x 1 }
'#ff((x . 1))
> `{ ,x 1 }
'#ff((123 . 1))

> { 'x x }
'#ff((x . 123))
> '{ 'x x }
'#ff(((quote x) . x))
```

This syntax has been stabilized since version 2.1 and is included in the Ol standard library.