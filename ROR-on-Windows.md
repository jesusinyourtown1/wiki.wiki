# Ruby on Rails on Windows

### Acivate RM: 

0.1) Имя пользователя должно быть на латинице,иначе будут проблемы при активации.   
1) Заходим Help/Register… -> License server.   
2) В поле пишем “http://idea.qinxi1992.cn”.   
3) Жмем ОК.   


#### 1. Error: 
TypeError: Object doesn't support this property or method (in C:/DevKit/lib/ruby/gems/1.9.1/gems/turbolinks-2.5.3/lib/assets/javascripts/turbolinks.js.coffee)

#### Solution:
There is a problem with coffee-script-source 1.9.0 running on windows.
add this to your gemfile:  
```ruby
gem 'coffee-script-source', '1.8.0'
```
Then run:  
```bash
bundle update coffee-script-source
```


#### 2. Error: 
```bash
The system cannot find the path specified.
```  
#### Solution:
Change *.bat files in RailsInstaller/Ruby_v/bin to
```bash
@ECHO OFF
IF NOT "%~f0" == "~f0" GOTO :WinNT
ECHO.This version of Ruby has not been built with support for Windows 95/98/Me.
GOTO :EOF
:WinNT
@"%~dp0ruby.exe" "%~dpn0" %*
``` 


#### 3. Error: 
```bash
Uncaught exception: No source of timezone data could be found.
```  

#### Solution:
Install gem:
```ruby
gem install tzinfo-data
``` 

More at: https://github.com/tzinfo/tzinfo/wiki/Resolving-TZInfo::DataSourceNotFound-Errors


#### 4. Error: 

```bash
config.eager_load is set to nil. Please update your config/environments/*.rb files accordingly:

  * development - set it to false
  * test - set it to false (unless you use a tool that preloads your test environment)
  * production - set it to true

Rails Error: Unable to access log file. Please ensure that C:/Users/home/Desktop/ee/log/C:/RailsInstaller/Ruby2.2.0/bin/.log exists and is writable (ie, make it writable for user and group: chmod 0664 C:/Users/home/Desktop/ee/log/C:/RailsInstaller/Ruby2.2.0/bin/.log). The log level has been raised to WARN and the output directed to STDERR until the problem is fixed.
```  

#### Solution: ???