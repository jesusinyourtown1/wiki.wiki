#### if/else short form 

```ruby
if boolean?
    do_one_thing
  else
    do_something_else
  end

REPLACE WITH:

 boolean? ? do_one_thing : do_something_else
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