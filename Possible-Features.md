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

## Feature #3 - Make assertions about the success/failure of a query

```ruby
> query("match") => success means i got back list with hash that contained views
> query("match", :foobar) => success means i got back a list containing
                 no-exceptional values - e.g. no "could not perform selector on object"
```

## Feature #4 - Make assertions about the arity of a query result
```ruby
> query("match").arity => # of results
> query("match").unique? => arity 1
> query("match").expect_unique
> query("match").expect_arity(2)
```