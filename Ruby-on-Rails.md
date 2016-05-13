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


### Dealing with model basic interactions

```ruby
User.find(1)
```
```ruby
User.find_by(email: "mhartl@example.com")
```
```ruby
User.first
User.all
```

#### Update model


```ruby
>> user.email = "mhartl@example.net"
=> "mhartl@example.net"
>> user.save
=> true
```
```ruby
>> user.update_attributes(name: "The Dude", email: "dude@abides.org")
=> true
```

#### Model testing
```ruby

  def setup
    @user = User.new(name: "Example User", email: "user@example.com")
  end

  test "should be valid" do
    assert @user.valid?
  end
```
```ruby
 bundle exec rake test:models
```

##### Validate in model
```ruby
  validates :name,  presence: true, length: { maximum: 50 }
  VALID_EMAIL_REGEX = /\A[\w+\-.]+@[a-z\d\-.]+\.[a-z]+\z/i
  validates :email, presence: true, length: { maximum: 255 },
            format: { with: VALID_EMAIL_REGEX },
            uniqueness: { case_sensitive: false }
```

##### Uniqueness on db level
```ruby
rails generate migration add_index_to_users_email
```

```ruby
class AddIndexToUsersEmail < ActiveRecord::Migration
  def change
    add_index :users, :email, unique: true
  end
end
```


##### Password
```ruby
 has_secure_password
 validates :password, presence: true, length: { minimum: 6 }
```

##### Find by
```ruby
user = User.find_by(email: "mhartl@example.com")
```

##### Authenticate
```ruby
 user.authenticate("password")
```



