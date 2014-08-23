Also check out: https://gist.github.com/baygross/2054898

#authentication
```ruby
gem 'rubycas-client-rails'
gem 'rubycas-client', '2.2.1'
```

In application_controller.rb:

```ruby
before_filter RubyCAS::Filter
before_filter :current_user
#so we can use current_user in the views
helper_method :current_user

def current_user
  @current_user ||= User.find_by_login(session[:cas_user]) if session[:cas_user]
end
```
In config/application.rb (inside the class Application < Rails::Application block)

```ruby
config.rubycas.cas_base_url = 'https://secure.its.yale.edu/cas/'
```

#Rails 4
As of Aug 23, 2014 `rubycas-client` hasn't yet been updated to work with Rails 4, but a fork works!
```ruby
gem 'rubycas-client', :git => "https://github.com/rubycas/rubycas-client"
```
You don't need to include `gem 'rubycas-client-rails'`