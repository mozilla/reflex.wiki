# Introduction

This document attempts to describe a value proposition and core principals behind [Reflex][] library. While many comparisons will be made to [React][]+[Redux][] that is not to criticize or devalue them by any means, but rather to better explain divergence in tradeoffs made.

## Core principals

Following principals also seem to represent idiomatic approach in [React][]+[Redux][] community, well maybe except the last one, at the moment of writing there seems to be no popular solution for managing effects.

1. State is modeled via immutable data structures (or data structures that are treated as such).
2. Whole application state is represented via central immutable data structure.
3. All the application state updates happen through a centralized update loop to avoid data races (two components getting out of sync).
4. No side effects are allowed as that violates 2nd principal. Managed effects is a way to perform IO (networking, raw DOM interactions, etc).

## Value proposition

Library provides simple yet powerful API to enable building a non trivial applications that run at 60FPS without compromising any of the core principals (existing solutions tend to require compromises to achieve this).

With the premise that application code will be in a constant change (due to requirement changes, new features, bug fixes, etc) one of the emphasis is on minimizing engineering efforts to make them. More specifically reduce effects of changes on performance & code quality of existing code.

Following section will attempt to elaborate on specific design decisions at play.

## Design

#### update & render schedulers

In contrast to [React][]+[Redux][] duo where store provider dictates updates followed by DOM mutations in the same tick [Reflex][] is designed with separate update and render schedulers.

###### Properties

- By separating **update** and **render** schedulers it's trivial to perform all DOM mutations only on animation frames. This improves both performance & optimizes resource usage as all updates with in the animation frame get batched and redundant view computations aren't performed.

- Races conditions are not only more apparent due to separate schedulers, but are significantly easier to reproduce since adjusting speed of render scheduler is trivial.

- DOM mutations are well balanced due to render scheduler,
 which was one of the large advantages of [OM][] library over stock [React][]. It's worth reading a very influential "[The Future of JavaScript MVC Frameworks][[OM RAF]" post that played a significant role in [React][]'s success.


#### Encapsulation

In contrast to [React][]+[Redux][] duo, where you essentially have a mostly parallel **state** and corresponding **component** trees with a central action dispatch mechanism, in reflex you have a single tree represented via fully encapsulated **logical** components. Term "logical components" is used to signify that a logical grouping rather than physical (like components in [React][]). To be specific, each logical component is formed out of state **model**, set of **action** types it supports (can send / receive) and a functions to **init**, **update** & **view** it.

##### Terminology

- The `update` function refers to equivalent `reducer` function in [Redux][] terms.
- Term `send` refers to an operation very similar to `dispatch` in [Redux][], primary difference being that `send` is not centralized like `dispatch` is.
- When component **receives an action** that in [Redux][] terminology means that appropriate reducer function can take an action of that type as an argument.

###### Properties

- You can add / remove or move logical component with in the tree and that essentially requires nothing other than add / remove / move with in that tree. For example if your previously root components is now three levels deep, there is absolutely no changes required to it or it's children. In this regard pros and cons of [Reflex][] vs [React][]+[Redux][] are similar to pros / cons as with use of "relative" vs "absolute" paths.

- Unlike central `dispatch` in [Redux][], components in [Reflex][] can only send actions to an owner. This partially earlier mentioned property, in practice this makes changes to component fully encapsulated. Meaning that regardless of code changes no other components require them. It may not be completely obvious but global `dispatch` implies shared namespace for possible actions and therefor it is possible to run into conflicts if new actions conflict with existing ones & therefor additions require careful consideration of other components or employment of namespacing conventions, which is essentially a solution to that problem. Relative approach on the other hand is free of this problem on the other hand it requires more coordination when targeting actions across several components or levels.

#### Static types

[Reflex][] uses [Flow][] type checker to ensure type safety. Not only it's source code is fully type checked but its API is also tailored to take a full advantage of a type checker. This makes [Flow][] a lot more useful than it can be with [React][]+[Redux][] duo. In our experience if code type checks it does not produces any runtime exceptions & in wast majority of cases is bug free (there are of course cases with pure logic errors).


###### Properties

- Flow can immediately catch incompatibilities on `sent` or `received` actions. For example flow will tell you if you try to send or receive action that is not in the union of supported actions. This is dramatically more useful & catches ton of bugs due to choice of "relative send" over "global dispatch", as with "global dispatch" any component can send / receive any action of any other component & there for type checker can't help identifying cases where moved / introduced actions have not being moved / implemented in all relevant code paths. It may not seem like a big deal for experienced **you**, but for new contributor this is huge. Also at scale it saves a significant amount of time & by just eliminating such types of bugs.

- Type checker catches all the incompatibilities duo to wrong assumptions about state **model**. In our experience it often catches "null type errors", for example cases where `?string` type field is treated as `string` (especially when prior to change type was a `string`). Same should be possible to achieve with [Redux][] as well, although at the moment of writing neither [Redux][] nor [Flow][] is capable to analyze type safety when reducer combinators are used, this is also a primary reason why [Reflex][] does no have similar combinators (other being polymorphism kills performance).

- Type checker catches all incompatibilities in the view code, eliminates all non-logic bugs with 0 effort from the engineer. Achieving same guarantees with [React][] + [Redux][] would requires for the very least 2x effort. Same types need to be replicated across state and component (mostly parallel) trees (and that's assuming all react components are pure, cause otherwise annotations need to get replicated per each method & not to mention difficulties with high level components or mixins.


[React]:http://reactjs.com
[Redux]:http://redux.js.org
[Flow]:http://flowtype.org
[Reflex]:http://github.com/Gozala/reflex
[OM]:https://github.com/omcljs/om
[OM RAF]:http://swannodette.github.io/2013/12/17/the-future-of-javascript-mvcs
