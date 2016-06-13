#### In main controller (basic, application):

```ruby
before_filter :set_site_data


  def set_site_data
    @page_selected = ''
  end

```

#### In current controller:

```ruby
 before_filter :custom_set_page_data

 def custom_set_page_data
    @page_selected = 'users'
 end


```