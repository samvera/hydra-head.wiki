- `Rubydora::Repository#next_pid` has been superseded by `Rubydora::Repository#mint`.

  Example:

  ```ruby
ActiveFedora::Base.connection_for_pid('0').next_pid
```
  should be:

  ```ruby
ActiveFedora::Base.connection_for_pid('0').mint
```