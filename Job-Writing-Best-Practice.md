This is a living document for best practice guidelines for how to create adaptors

* What http client to use? I'd say fetch, but we should provide a pattern for how to save cookies or reuse auth code
* Avoid polluting the state object where possible, and absolutely must tidyup any state at the end of the job
* Adaptors using internal state or client objects should a) override the execute function to wrap setup and teardown functions at the start and end of the pipeline, and b) save the client object to a closure variable (not to state).
* Wrap all parameters in `expandReferences()` calls (this ensures that arguments can be lazily evaluated against state)
* The result of any operation should be written to `state.data`
* Provide callbacks so that users can "promote" stuff in `state.data` up to the top of the state object
* Use `composeNextState(state, nextData)` when writing to state.data (this will ensure the references array gets updated)
