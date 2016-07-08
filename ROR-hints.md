#### Simplest method to load tab via ajax in rails using jquery


```javascript
$( document ).ready(function() {
    $(".content").animate({opacity: 0},0);
    $(".content").load("/userShares");
    $(".content").animate({opacity: 1},200);
  });
```

In controller:

```ruby
render :partial => 'new_share'
```

Source: http://csnipp.com/s/428/-Simplest-method-to-load-tab-via-ajax-in-rails-using-jquery


#### Send variable to layout

##### In main controller (basic, application):

```ruby
before_filter :set_site_data


  def set_site_data
    @page_selected = ''
  end

```

##### In current controller:

```ruby
 before_filter :custom_set_page_data

 def custom_set_page_data
    @page_selected = 'users'
 end


```


#### Avoid nil in view 

Write model method:

```ruby
  def container_node_name
    node ? node.name : "no node"
  end
```

#### Custom get_by_* method

```ruby
 def self.get_by_id(id)
    where(id: id).first
  end
```