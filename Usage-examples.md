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
