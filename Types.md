Types, also known as typecasting, or sometimes referred to as coercion, are Attributary's way of converting one class to another.

# When it happens

Whenever an attribute is written to, it will be casted.

# When it doesn't happen

A default value is assumed to be already casted.

# Default Types

Attributary comes with some really naive types out of the box. [View them](https://github.com/joshmn/attributary/tree/master/lib/attributary/types)

# Creating your own Type

A Type should inherit from `Attributary::Types::Type`, have a class name of `#{type_name}Type`, and have a class-method of `cast_to`.

```Ruby
class FriendType < Attributary::Types::Type
  def self.cast_to(value)
    Friend.new(value)
  end
end
```