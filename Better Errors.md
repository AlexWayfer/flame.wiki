Integration of Flame with [Better Errors](https://github.com/BetterErrors/better_errors)
is possible, example:

```ruby
# config.ru

require 'better_errors'
use BetterErrors::Middleware
BetterErrors.application_root = __dir__
```
