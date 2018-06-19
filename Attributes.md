Attributes are... attributes.

# DSL

`attribute {attribute_name [Symbol]}, {type [Symbol]}, {options [Hash]}`

# Usage

```Ruby
class Character 
  include Attributary::DSL
  
  attribute :name, :string, :default => "Thomas"
end
```