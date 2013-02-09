Put this in your Gemfile:

#authentication
    gem 'rubycas-client-rails'
    gem 'rubycas-client', '2.2.1'

In application_controller.rb:

    before_filter RubyCAS::Filter
    before_filter :current_user
    #so we can use current_user in the views
    helper_method :current_user

    def current_user
      @current_user ||= User.find_by_login(session[:cas_user]) if session[:cas_user]
    end

In config/application.rb (inside the class Application < Rails::Application block)

    config.rubycas.cas_base_url = 'https://secure.its.yale.edu/cas/'
