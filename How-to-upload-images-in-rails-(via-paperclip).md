### Generate controller
```ruby
rails generate controller NAME [action action] [options]
```
## Generate model
```ruby
rails generate model NAME
```
## Add to model something like - 
```ruby 
has_attached_file :avatar, styles: { medium: "300x300>", thumb: "100x100>" }, default-url: "/images/:style/missing.png"

validates_attachment_content_type :avatar, content_type: /\Aimage\/.*\Z/
```
##Permit params
```ruby
 before_action :set_sup

 def support_params
    #ActionController::Parameters.permit_all_parameters = true
    params.require(:support_test).permit(:avatar)
 end
```


## Create update method 

```ruby
 def sup_update
    #sup_params = support_params
    @res = @support_test.update(support_params)
    #@res = @support_test.update_attributes(support_params)
    puts("123")
    puts(@res)


    respond_to do |format|
      if @res
        format.json {render json: {"res"=>"1"}}
        format.html {
          redirect_to support_test_index_path, notice: 'Avatar was successfully updated'
        }
      else
        format.json {render json: { "res"=>"0"}}
      end
    end
  end
```

##Add to routes

```ruby
put '/sup_update', to: 'support_test#sup_update', as: 'sup_update'
```

##Add to view 

```ruby

#= image_tag @support_test.avatar.url(:medium)

= horizontal_simple_form_for(@support_test, :url => sup_update_path, :method => :put, :html => { :multipart => true}) do |f|
  = f.input :avatar, as: :file
  = f.button :submit
```

## Run 

```ruby
 rails generate paperclip SupportTest avatar
 bin/rake db:migrate RAILS_ENV=development
```

## Restart server