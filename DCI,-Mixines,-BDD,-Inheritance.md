## Mixines

What is a Mixin?

A Mixin is basically just a Module that is included into a Class. When you “mixin” a Module into a Class, the Class will have access to the methods of the Module.

```ruby
module Greetings
  def hello
    puts "Hello!"
  end
 
  def bonjour
    puts "Bonjour!"
  end
 
  def hola
    puts "Hola!"
  end
end
```

Then:

```ruby
class User
  include Greetings
end
```

Aaand:

```ruby
philip = User.new
philip.hola
=> Hola!
```

Or use it like class methods:

```ruby
class User
  extend Greetings
end
```
```ruby
User.hola!
=> Hola!
```

## Inheritance

```ruby
class Car

  def start_engine
    true
  end

  def something
    5
  end

end

class Supercar < Car 

  def something
    7
  end

end

```

#### Super

```ruby
class Car
  attr_accessor :colour
 
  def initialize(colour)
    @colour = colour
  end
end


class Aventador < Car
  def initialize(colour)
    super
  end
end


```