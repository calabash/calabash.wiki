**DRAFT DRAFT DRAFT**

## TODO

- [ ] Threads on Calabash iOS and Android:  Which support service should we use?
- [x] @jmoody edited
- [x] @tobias approved
- [ ] @topgenorth approved
- [ ] @krukow approved

Where should this be posted?  

The problem with posting to the Google group is that the original post cannot be edited; once it is up, nothing can be changed or added.

I was thinking about a gist.  A gist could be edited, but only by one person.

I think a GitHub Issue on this repository is the best place.  Everyone who needs to edit can and everyone else can make comments. The only drawback is that it requires a GitHub account to edit.

My plan is to make a post on each of the Calabash Google Groups linking to the GitHub Issue.


## Begin Content

Calabash 2.0 is a merge of the iOS and Android APIs.

### Why?

* A unified API will make cross-platform testing much easier.
* APIs are difficult to design.  Now that we've had several 
  years of experience with hundreds of different applications
  on both Android and iOS, we believe we've created an API that is 
  easier to use and understand.    
* Both projects have accumulated a lot of behaviors that are
  either broken, no longer relevant, wrong-headed, or dangerous.
  Calabash 2.0 is our opportunity to fix what is broken and
  deprecate what is unnecessary.

### Goals

1. Wherever possible, the Calabash 2.0 API will be cross-platform.
2. The API and tools will have a high level of test coverage.
3. The Calabash toolchain will be semantically versioned.

### Features

* Better wait behaviors.
* Better gestures interface.
* Better query results.
* Fewer environment variables.
* More and better documentation.
* More example projects.
* Dropping support for 1.9.
* Cucumber 2.0 support.

### FAQ

##### Q1 Are the Calabash 2.0 and Calabash 0.x.x APIs compatible?

The short answer is, no.  We've redesigned the API from the bottom. All of the API will be familiar, but many method signatures have changed.  You will almost certainly have to refactor some of you code.  Ouch!  Yeah, we understand, and if it makes you feel better, we're not happy about it.

##### Q2 Why are the Calabash 2.0 and Calabash 0.x.x APIs not compatible?

There were many inconsistencies between the Android and iOS APIs.  We analyzed our options and found that if we made a backward compatible API, we'd be repeating many mistakes and not making much improvement.

##### Q3 When will Calabash 2.0 be released?

Developers get burned by answering this question all the time.  Estimating is hard and no matter how much experience you have, your chances of being correct are very low.  Our plan is to start making pre-releases very soon.

##### Q4 Can I see the new API?

* http://calabashapi.xamarin.com/calabash
* http://github.com/calabash/calabash

##### Q5 Can I comment on the API?

The best place to comment is on GitHub, either with a pull request or an issue.

* http://github.com/calabash/calabash

##### Q6 How will support be handled?

With Calabash 2.0, we plan to merge our support channels. We don't yet know what that will look like.  The Google Groups are a difficult place to do support; questions and answers cannot be curated, older posts with incorrect information cannot be deleted, and the support formatted code is almost nil.  We have been discussing tools like Vanilla Forums and discuss.io.  We'd like to hear from you.  Do you know of an awesome support tool?  We'll open topics on the Calabash iOS and Android groups where you can weigh in with opinions.

##### Q7 Why 2.0?

We feel like Calabash is ready for a 2.0 release. This API will feel like a dramatic departure from the old because you will need to refactor your test suites.  And we can't release a 1.x version because RubyGems .org already has a Calabash version 1.2.6.
