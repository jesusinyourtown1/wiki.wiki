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
