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