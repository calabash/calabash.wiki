## Feature #1 - Hashes as queries
Enable the use of hashes as valid queries. This could be a limited implementation - we might only support a few simple keywords.
```ruby
query({marked: 'mark'})
# Equivalent to
query("* marked:'mark'")
```


## Feature #2 - Query results as classes
```ruby
query("something").text
#or
query("something").first.text
# Instead of
query("something").first['text']
```