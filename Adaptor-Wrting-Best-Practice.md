This is a living document for best practice guidelines for how to create adaptors

* We are phasing out use of axios/superagent/http.get in favour of node's native fetch function. We MAY add a fetch-based helper in common to help this. Adaptors needing persistent sessions may want to use a client (or just add the header themselves)
* Avoid polluting the state object where possible (ie, write clients to closure variables,rather than state).
* If you DO write a client to state, always tidy it up at the end of the job.
* Adaptors using internal state or client objects should a) override the execute function to wrap setup and teardown functions at the start and end of the pipeline, and b) save the client object to a closure variable (not to state).
* Wrap (almost) all parameters in `expandReferences()` calls (this ensures that arguments can be lazily evaluated against state)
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
* The result of any operation should be written to `state.data`
* Well almost. Very occasionally an operation may want to write data to a special state property (like `response`). This is OK but should only be done with good reason. Maybe many operations use the same key. And you should probably tidy up at the end.
* Provide callbacks so that users can "promote" stuff in `state.data` up to the top of the state object
* Use `composeNextState(state, nextData)` when writing to state.data (this will ensure the references array gets updated)
* Using async/await in adaptor code is... totally fine I think? We should take advantage of the improved syntax it offers
* When writing an adaptor function, try to start by drafting some job code which USES that function. Compose it with get or each. 