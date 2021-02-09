Application is a core of application (project).

It should be inherited from `Flame::Application` class:

```ruby
# application.rb

module MyProject
  class Application < Flame::Application
  end
end
```

It contains application configuration (`config` method, also available in controllers,
check [Config](Config) wiki page), mounting of controllers (check [Mounting](Mounting) wiki page),
and everything else you want to.
