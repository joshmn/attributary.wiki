There are two types of configuration for Attributary: One is globally (app-by-app basis), and one on the class-level. They both have the same settings.

# Settings

### validation_error (default of `::Attributary::ValidationError`)

A proc that returns an error class or an error class that is raised or stored when a validation failed.
 
### collection_error (default of `::Attributary::CollectionValidationError`)

A proc that returns an error class or an error class that is raised or stored when a validation via collection failed.

### strict_mode (default of `false`)

If true, raises an error if the value written is not already casted to the correct type.

### dsl_name (default of `:attribute`)

The name of the DSL for the attribute.

### raise_errors (default of `false`) 

Be really mean and raise errors when validations fail.

# Project-level

Simply initialize it in an initializer.

# Class-level

Call it within the class like so:

```Ruby
class Character
  include Attributary::DSL
  
  attributary do |c|
    c.raise_errors = true 
  end 
end
```
