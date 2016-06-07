
### (very) simple web server recipe
```ruby
apt_update 'Update the apt cache daily' do
  frequency 86_400
  action :periodic
end

package 'apache2'

service 'apache2' do
  supports :status => true
  action [:enable, :start]
end

file '/var/www/html/index.html' do
  content '<html>
  <body>
    <h1>hello world</h1>
  </body>
</html>'
end
```
##### Teamplate: 
```ruby
template '/var/www/html/index.html' do
  source 'index.html.erb'
end
```

##### Run recipe from cookbook locally:

```bash
sudo chef-client --local-mode --runlist 'recipe[learn_chef_apache2]'
```
