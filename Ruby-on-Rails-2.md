#### if/else short form 

```ruby
if boolean?
    do_one_thing
  else
    do_something_else
  end

REPLACE WITH:

 boolean? ? do_one_thing : do_something_else
 expression ? value_if_true : value_if_false
```

```ruby
 if boolean?
    var = foo
  else
    var = bar
  end

REPLACE WITH:

var = boolean? ? foo : bar
```