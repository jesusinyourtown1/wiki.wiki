## Very basics

#### Read from console: 

```ruby
city = gets.chomp
```


#### if-else

```ruby
if user_num < 0
  puts "You picked a negative integer!"
elsif user_num > 0
  puts "You picked a positive integer!"
else
  puts "You picked zero!"
end
```
#### Unless

```ruby
unless hungry
  puts "I'm writing Ruby programs!"
else
  puts "Time to eat!"
end
```

### Vars

Class variable (@@a_variable): Available from the class definition and any sub-classes. Not available from anywhere outside.  
Instance variable (@a_variable): Available only within a specific object, across all methods in a class instance. Not available directly from class definitions.  
Global variable ($a_variable): Available everywhere within your Ruby script.  
Local variable (a_variable): It depends on the scope. You’ll be working with these most and thus encounter the most problems, because their scope depends on various things.  