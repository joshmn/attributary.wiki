Validations are Attributary's way of validating an attribute before it is set.

# Usage

There are two ways of validating an attribute: with a proc, with an instance-method, and a collection. 

```Ruby
class Character
  include Attributary::DSL

  attribute :name, :string, :validate => proc { |value| value.length > 4 }
  attribute :age, :string, :validate => :validate_age
  attribute :gender, :string, :collection => ['male', 'female', 'other']

  private

  def validate_age
    age > 18
  end 
end 
```

## The proc

For the `name` attribute, a proc is sent. The proc is called with the attribute's value when it's attempted to be set a la `name=`

## The instance-method

For the `age` attribute, we call the instance-method within the instance context before the attribute is written to.

## The collection

For the `gender` attribute, we check for the inclusion of the value in the array `:collection`
 
# Errors

If a validation fails — regardless of how an attribute is validated — an error is raised or written to depending on the configuration.

If the class has `raise_errors` to true, these errors will be raised. Otherwise, they will be held in the `attributary_errors` instance method.

## Using `:validate`

For a validation using the `:validate` key, a default error of `ValidationError` is raised.

## Using `:collection`

For a validation using the `:validate` key, a default error of `CollectionValidationError` is raised.

# Custom errors

You can override the default error with a proc that returns an error, or an error class itself. You can pass this in the [configuration](https://github.com/joshmn/attributary/wiki/Configuration) on the global-level or on the class-level.