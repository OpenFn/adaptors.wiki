This is a living document for best practice guidelines for how to create adaptors.

It includes advice and guidance on how to design the adaptor API (in other words, what functions do you expose to users, and what parameters to they take?), as well how to actually implement the API.

You may want to check out the [Creating A New Adaptor](https://github.com/OpenFn/adaptors/wiki/Creating-a-new-Adaptor) guide to get started.

Checklist

You need to consider the following before releasing your adaptor:
* Is the API design sufficient for your needs, and logically and semantically consisten?
* Have you created and documented operations?
* If creating a HTTP/RESTful adaptor, are you using the common request helper?
* Are references being expanded on each operation?


## API Design

When creating an adaptor you basically have two choices: you can either wrap/mirror/reproduce the destination datasource (usually a REST API or an npm library), or you can build out an opinionated API for OpenFn users.

For example: at the time of writing our  [openlmis adaptor](https://docs.openfn.org/adaptors/packages/openlmis-docs) just exposes `get`, `post`, `put` and `request` functions which allow you to easily access the REST API, with minimal URL construction. This makes the whole openlmis API available to implementations - although job code may need to work hard to prepare and parse data. An for users who don't know openlmis very well, this might not be a very easy interface to use.

On the other hand, our [msgraph adaptor]() provides a more opinionated API, with `getDrive`, `getFile` and `uploadFile` functions which allow content to be easily retrieved from remote sharepoint drives. They're designed specifically to be more accessible to users.

A good approach is usually to implement the adaptor in two phases:
- A first pass, which is a light wrapper around the destination API. Something that domain experts could use
- When you know more about how the adaptor is to be used, start phasing in higher-level convenience functions.

A good API design is concise, focused, and has as few parameters as possible. It's good to consider who is going to use the function and what mindset they'll have, and scope/name/document the function internally. Some tips for this:
* Use terminology and nomenclature from the destination system where appropriate, so that the OpenFn signature and docs align with the destination docs.
* Use semantics appropriate to the function (and this might change across functions within the same adaptor). For example, a HTTP wrapper should use the language of HTTP - methods and query parameters and URLs and such. But a domain specific function shouldn't use these concepts - it should mask the HTTP layer and only expose domain semantics. For example, a `getUser` function probably shouldn't expose HTTP semantics like `method` or `url`

Adaptor design is usually tactical - we design and implement the smallest surface area to satisfy the needs of our workflow/implementation needs.

Adaptors rarely sit still: we encourage rapid releases and fast iteration. Sometimes you just don't know what you need until you're half-way through a workflow implementation, and requirements often change. This is fine.

## Operations vs Utility Functions

It's important to understand the difference between an operation and a function (or utilit function) in openfn.

Operations are the main functions of your adaptor. An operation sits at the top level of your code and cannot be called inside a promise or callback. It does not return anything (this is handled by compiler magic). 

An operation is written as a factory function - it's actually an operation factory. An operation is a function that returns a function/promise that takes and returns state, ie, `(userArg1, userArg2) => (state) => Promise<State> | State`.

See [docs.openfn.org](https://docs.openfn.org/documentation/jobs/job-writing-guide#operations-run-at-the-top-level) for more details about operations.

A util function is just a regular javascript function. In OpenFn it can only be used inside a callback or promise (not at the top level). Functions are usually namespaced, ie, `util.parseDate()` or `util.uuid()`.

These utils can be used in job code, but they're also helpful in adaptor implementations.

## Handling State

Most operations will "return" the result or side effect of their actions to the state object.

Basically, if an operation generates some data that the user might want to use, they should return that result to state.data.

Usually, we return the "result" of the function to `state.data`. So if an operation fetches records from a server, those records are written to `state.data`.

If your adaptor mutates the state object, you should document this with the `@state` JSdoc annotation (search the repo for `@state` for examples).

## Documentation

For an operation to be documented, it must be annotated with `@public` and `@function`.

You can preview the generated documentation by building the adaptor and looking at `docs/index.md`. This markdown file contains all the docs that will be loaded to docs.openfn.org.

To test your docs locally, see [How to test docs changes]()(https://github.com/OpenFn/adaptors/wiki/How-to-test-docs-changes)

## Handling Clients

setup, teardown, closuresm config

Many adaptors 

## Credentials

TODO: document oath requirements, configuration usage, basic auth in http
## Version Numbers and Semver

## Callback functions

Many adaptor functions provide a callback. There are two uses for this:
1. As an iterator, as in `each`, where the callback is called for each item
1. As a way to intercept the result of an operation
1. To chain operations together

The second case and third cases are the most typical. For example, here's some job code which gets some data and transforms it before returning it to state:
```
get('www', {}, (state) => {
   const { data, response } = state;
   // do something with the result
   return state
})
```
We can also write this job like this:
```
get('www')
fn((state) => {
   const { data, response } = state;
   // do something with the result
   return state
})
```

## Chaining 

However! As of mid-2024, callbacks are increasingly being phased out of adaptor design. For adaptors which run on platform v2 (lightning), all operations behave like promises. So instead of this:
```
get('www', {}, (state) => {
   const { data, response } = state;
   // do something with the result
   return state
})
```
Users can do this:
```
get('www').then(state) => {
   const { data, response } = state;
   // do something with the result
   return state
})
```
With no change to your code.

The benefit of this is that adaptor APIs don't need to have optional `optiosn` AND `callback` arguments, which can result in awkward signatures like this:
```
get('www', undefined, (state) => state)
```

## Common Patterns

While it's not necessary for our adaptors to have similar APIs, it is generally helpful for OpenFn implementors if adaptors *feel* similar.

To this end, there are some patterns and conventions you may wish to adopt in your API design.


## Error handling

Standard practice with adaptors is to throw an error when something goes wrong. Thrown errors will be written by the runtime to `state.errors`.

NOTE: A util helper will soon be added to common to build better errors.

It's usually considered appropriate to have a workflow fail on an error, which will show up in a FAILED state on Lightning and prompt further investigation. It can also help workflow logic if a step fails and reports an error on state.
## Testing

Testing adaptors is often difficult - but it's also important.
Unit tests in the adaptor itself can be useful to:

1. Show how the adaptor is designed to work
1.  Validate that the implementation actually works as designed
1. Catch regressions when the next developer works on the adaptor and accidentally breaks something.

See the Unit Testing Guide for more insight.

## Other Guidance


* The common adaptor exposes a `request` function in `src/util/http.js`. You should use this where possible as a HTTP library, rather than importing third party libraries or using native node ones. This helps ensure a consistent user experience, and also allows for easy mocking of HTTP functions.
* If you really can't use `request` or the supporting functions on common, we prefer use of the `unidici` library in new adaptors
* You should wrap almost  all parameters in `expandReferences()` calls (this ensures that arguments can be lazily evaluated against state)
Eg: 

`get(path, options)`
```
export function get(path, options) {
  return (state) => {
    path = expandReferences(path)(state);
    options = expandReferences(options)(state);

    return state
  };
}
```

