# Exercise 

We will consider to porting [Underscore](https://github.com/jashkenas/underscore) in Javascript language to Go language

# Most features

Some features such as `IsEmpty`, `Last` ... are missed in Go so we will try first

## Helpers
###  IsEmpty

We can consider some of case:
- `slice`, `map` with `len` is zero
- `string` is `""`
- `boolean` is false
- `number` is 0
- ...

So the simplest code could implemented is:

```go
func IsEmpty(obj interface{}) bool {
  if obj == nil || obj == "" || obj == false || obj == 0 {
    return true
  }
  return false
}

func TestIsEmpty(t *testing.T) {
  table := []interface{}{false, "", 0, nil}
  for _, v := range table {
    expected := IsEmpty(v)
    if expected != true {
      t.Error("IsEmpty of \"", v, "\" is failed.")
    }
  }
}
```

## Slice
### Last

