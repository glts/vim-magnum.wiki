Here are some practical usage examples of magnum.vim.


## FizzBuzz

The classic problem implemented with magnum.vim. Note `Rem` for
'remainder'.

```vim
let three = magnum#Int(3)
let five = magnum#Int(5)

for i in range(1, 100)
  let n = magnum#Int(i)
  if n.Rem(three).IsZero() && n.Rem(five).IsZero()
    echo "FizzBuzz"
  elseif n.Rem(three).IsZero()
    echo "Fizz"
  elseif n.Rem(five).IsZero()
    echo "Buzz"
  else
    echo n.Number()
  endif
endfor
```


## Average voting time

Given some UNIX timestamps, determine the average. This is something you
couldn't do with Vim numbers.

```vim
let times = [
  \ 1390938148,
  \ 1390759759,
  \ 1391028429,
  \ 1390992724,
  \ 1391100465,
  \ ]

let sum = magnum#ZERO
for time in times
  let sum = sum.Add(magnum#Int(time))
endfor
let tally = magnum#Int(len(times))
let average = sum.Div(tally).Number()
```


## Prevent number overflow

You can use this library to prevent integer overflow from happening.

```vim
let userinput = input("Please enter a number: ")
try
  let n = magnum#Int(userinput).Number()
catch /ERROR(NumberOverflow)/
  echo "The number you entered is too big!"
  return
endtry
" ...
```

`Integer.Number` throws a `ERROR(NumberOverflow)` exception when the
Integer value doesn't fit in a Vim number.


## Large factorial

Obligatory example problem. The factorial of 21 is
21!&nbsp;=&nbsp;21&nbsp;·&nbsp;20&nbsp;·&nbsp;19&nbsp;·&nbsp;...&nbsp;·&nbsp;1,
that is, a pretty large number. Here is an elegant solution using the
`maktaba#function#Reduce1` function provided by the Maktaba library.

```vim
function! Multiply(a, b)
  return a:a.Mul(a:b)
endfunction

let factors = map(range(1, 21), 'magnum#Int(v:val)')
echo maktaba#function#Reduce1(factors, 'Multiply').String()
```

Echoes `51090942171709440000`.
