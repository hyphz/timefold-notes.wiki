The configuration XML file! One of the snags I ran into is that the documentation explains lots of things you can put into the configuration file, but doesn't seem to list all of them anywhere. It also doesn't mention something important - that there's a fixed **order** that everything has to be in in the XML file, and if it doesn't match, the solver won't even start, giving a validation error while loading. So here's an overall breakdown.

`<solver>` - this is the top level. The "document element" in XML-ese. Similar to `<html>` in HTML, everything else must be contained in it, and **in the following order**.

| Element | Effect |
| - | - |
| `<enablePreviewFeature>` | Turns on beta features. One element per feature you want to enable. | 
| `<environmentMode>` | Sets the tradeoff between debugging checks, solver speed, and reproducability. Values are in the documentation, *Running Timefold Solver* section 3.2. |
| `<daemon>` | If set, the solver won't "terminate" when the termination condition is met, it'll just pause until it gets a problem change. See the documentation, *Responding To Change* section 4.2. |
| `<randomType>`, `<randomSeed>` | Sets the type of random number generator used and the seed for that generator. See the documentation, *Running Timefold Solver* section 6. |
| `<randomFactoryClass>` | Presumably if you really, really, really hate all the standard random number generators for some reason, you can write your own that extends `RandomFactory`. I have no idea why you would and it's probably not documented because of that. |
| `<moveThreadCount>` | Doesn't work in Community Edition. Allows multiple move evaluation threads in Enterprise Edition, but I don't know how. |
| `<moveThreadBufferSize>` | More Enterprise Edition stuff. Look, I'm just a peasant, 'k? Also this isn't even listed in the main documentation so it's probably like platinum or something. |
| `<threadFactoryClass>` | Doesn't work in Community Edition. Gives the name of the class to use to create threads, if creating them the regular way isn't acceptable. |
| `<monitoring>` | Lets you add extra metrics to the micrometer monitoring. See the documentation, *Running Timefold Solver* section 5.1. |
| `<solutionClass>` | The class type of a solution - that is, that encapsulates a full candidate solution for your planning problem. |
| `<entityClass>` | There can be multiple of these. The class type of a planning entity - that is, the thing that has the planning variables you want the solver to change to look for the solution. |
| `<domainAccessType>` | Either REFLECTION (the default) or GIZMO depending on how you want the bytecode to access properties. See *Configuring Timefold Solver* section 4. |
| `<scoreDirectorFactory>` | The big one. If you use Timefold whatever you put in here will become the focus of your life. The name and type of the class that generates the heuristic score for search. See below or *Score Calculation* in the documentation. |
| `<termination>` | Tells the solver when to stop (the entire thing, not just a phase). The default is never, which might not be a terrible idea if you've got your code set up to save your results incrementally, which you probably should have (since chances are you'll never find a perfect solution to any non-trivial problem before you and everyone you love is dead and/or the AIs have taken over) These are documented in *Optimization Algorithms Overview* section 2.4 for individual phases, but they apply to the solver as a whole too. |
| `<nearbyDistanceMeterClass>` | Enterprise Edition again. Look, at that point you can just call the author and ask, right? |

Following that comes as many ''phase descriptions'' as you want, in the order you want them to run in. These are:

| Element | Effect |
| - | - |
| `<constructionHeuristic>` | A phase that generates the best possible initial guess in linear time. You probably want to start with this, unless you're refining an existing solution. See *Construction Heuristics* in the documentation. |
| `<exhaustiveSearch>` | See *Exhaustive Search* in the documentation for all the reason why you shouldn't use this. |
| `<localSearch>` | See *Local Search* in the documentation. |
| `<noChangePhase>` | A phase that doesn't do anything. Has a termination but nothing else. Undocumented and deprecated. Not sure why you'd need one, but there it is. |
| `<customPhase>` | See *Optimization Algorithms Overview* section 2.6 in the documentation. |
| `<partitionedSearch>` | You and your fancy pants Enterprise Edition again. |

Most of these are quite clear, but there's a snag with `<localSearch>`, which is the one you're most likely to be using. It's not entirely clear, but specifying `MoveSelectors` is an all-or-nothing proposition. If you don't specify any, it'll use defaults, but if you *do* specify *even one*, you must specify them **all**; otherwise the solver will only ever use the one move you specified. So even if you just want to add a custom move or alter how a single move works, you'll still need to list all the default selectors by hand unless you want to ban them. 

The default move selector is a `<unionMoveSelector>` containing `<changeMoveSelector>`, `<swapMoveSelector>`, and possibly `<tailChainSwapMoveSelector>` if there are chained variables. The exception is if there's only a single planning variable and it's a list variable, in which case it contains `<listChangeMoveSelector>`, `<listSwapMoveSelector>` and `<kOptListMoveSelector>`. Note that this means that as well as `<ruinRecreateMoveSelector>` being unused by default, so are `<pillarChangeMoveSelector>` and `<pillarSwapMoveSelector>`.

