### In web:
- About scopes: [click me](http://blog.plataformatec.com.br/2013/02/active-record-scopes-vs-class-methods/)

#### Defining a scope

Two ways:

```ruby
class Post < ActiveRecord::Base
  scope :published, where(status: 'published')
  scope :draft, -> { where(status: 'draft') } 
end
```

(first one is deprecated - calculated when class loaded)

##### (bad) Example: 

```ruby
class Post < ActiveRecord::Base
  scope :published_last_week, where('published_at >= ?', 1.week.ago)
end
```

#### Examples:

```ruby
class Post < ActiveRecord::Base
  scope :by_status, -> status { where(status: status) }
  scope :recent, -> { order("posts.updated_at DESC") }
end
```

Then call:
```ruby
Post.by_status('published').recent
```