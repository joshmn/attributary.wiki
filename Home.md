Welcome to the Attributary wiki!

# Getting started

## Install

`gem install attributary`

## Make a class

```Ruby
class Character
  include Attributary::DSL
  
  attribute :name, :string, :default => "Thomas"
  attribute :age, :integer, :validate => proc { |value| value >= 18 }
end 
```

Use it

```Ruby
character = Character.new
character.name = "Ruby"
character.age = 15 
character.attributary_valid? # false 
character.attributary_errors {:age => {:name => :age, :klass => ValidationError, :message => "Validation failed."}}
character.age = 18
character.attributary_valid? # true 
```

You can also initialize.

```Ruby
character = Character.new(:name => "Ruby", :age => 18)
```