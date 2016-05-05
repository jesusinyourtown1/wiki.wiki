# Ruby on Rails on Windows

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