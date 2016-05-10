## Preface
### Web basics 
#### HTTP
- todo  

#### RESTful
- todo

#### Nginx
- todo

## Main part
### Create and generate 

##### Create project: 
```ruby
rails new project_name
```
##### Generate controller: 
```ruby
rails g controller name
```
##### Generate model: 
```ruby
rails g model Name
```
##### Basic methods for controller: 
- Add in `routes`:  
```ruby
resources :comments
```
- Nested:  
```ruby
resources :articles do
    resources :comments
end
```

### Undoing things

##### Destroy model/controller:
```ruby
rails destroy  controller ControllerName view_name view_name
rails destroy model ModelName
```

##### Undo `db migrate`:
```ruby
bundle exec rake db:rollback
```
- To go all the way back to the beginning:
```ruby
bundle exec rake db:migrate VERSION=0
```


### A bit of Ruby  


```ruby
>> "foobar".empty?
=> false
>> "".empty?
=> true

>> if s.nil?

>> elsif s.include?("foo")

```

##### Hash keys
```ruby
>> user = { :name => "Michael Hartl", :email => "michael@example.com" }
=> {:name=>"Michael Hartl", :email=>"michael@example.com"}
>> user[:name]              # Access the value corresponding to :name.
=> "Michael Hartl"
>> user[:password]          # Access the value of an undefined key.
=> nil
```

### Back to Rails
```ruby
root_path -> '/'
root_url  -> 'http://www.example.com/'
```