## Clean Architecture Summary
Because we have decided to package by layers of clean architecture (and by use case), our layering is obvious from our packaging structure (see [Packaging](https://github.com/CSC207-2022F-UofT/course-project-studyhero/wiki/Design#packaging)). We have also made efforts to ensure that all dependencies are inwards, and there are no outward dependencies (however, there might be some issues -- see the [Remaining Issues](https://github.com/CSC207-2022F-UofT/course-project-studyhero/wiki/Design#packaging) section for details.)

Below is a diagram of the general layers of clean architecture in our project, and which of the classes go in which layer.

[insert summary diagram]

UPDATE 12/12: We've decided to change the organize the packaging by feature/use case. Inside each feature, however, you should be able to encounter folders with different layers of clean architecture! 

## SOLID Principles
SOLID principles are important to abide by because they make code easily extensible, such that very little change has to be made to existing code whenever a feature is added or modified. Below, we identify how we tried to make the implementation of our project consistent with the SOLID principles. Then, we talk about why this has made our code easily extensible by giving some examples of possible future extensions and general overviews of how we would implement them without having to change our code too much.

| SOLID Principle | Where we applied them |
|:---:|---|
|Single Responsibility Principle| Our initial implementation of the game had a single Stats class that would store all kinds of stats, including the Player Stats and Boss Stats. However, we realized that this could be a violation of the Single Responsibility Principle, since some of the Player Stats (current HP during boss fight, temporary damage due to the use of consumables) would only depend on how the boss fights are implemented. Thus, if Boss Fights were to be implemented differently, the entire `Stats` class would have to change. We decided to separate the `Stats` class into two classes: the `StatsUser` class that stores the User's permanent stats that exist outside boss fights, and the `FightBossStats` class that stores the User's temporary stats that only change during the boss fight. This ensured that each class has **at most one source of potential change**. |
|Open-Closed Principle| Most of our code is **open for extension and closed for modification**. |
|Liskov Substitution Principle | We don't have many significant uses of inheritance in our code for now, so this is a bit hard to find. |
|Interface Segregation Principle | All our interfaces are **small** and specify the public methods required to complete **a specific task**, so that no client has to write code for irrelevant methods when implementing an interface. For example, the StatsDisplayOutputBoundary only has one method for displaying the stats.|
|Dependency Inversion| We have inverted dependency whenever to make sure high-level classes do not depend on low level details whenever a Clean Architecture boundary is crossed. This was done by letting the high-level classes publish an interface that the lower level classes then have to implement (**Details should depend on abstractions**), for example by making the interactor depend on the output boundary which is then implemented by the presenter. |

Below are some examples of how abiding by the SOLID principles has made our code extensible:

| Future Changes | Possible Implementation |
|Changing the UI| Because our presenters and controllers (and any classes that are in the inner layers of Clean Architecture) are not dependent on the UI, different UIs can easily be plugged out and plugged in as long as they implement the interface required by the presenters and controllers. |

## Design Patterns
### *Iterator*
For the inventory, the iterator design pattern was used to make it easy to iterate through the inventory items and add/remove them according to their
index.

### *Dependency Injection*
We used dependency injection in several places to invert dependency and make sure Clean Architecture isn't validated. For example, whenever `StatsDisplayInteractor` needs to be initialized, we use type `StatsDisplayOutputBoundary` in the constructor instead of the concrete `StatsDisplayPresenter`, then inject `StatsDisplayPresenter` object into the constructor to initialize the interactor.

### *Singleton (didn't use but considered)*
We initially considered using the Singleton pattern for the Stats class, since there is only a single instance of the Stats class that will persist
throughout the runtime of the program. However, we later decided to not go through with this, since singletons are harder to test due to the static nature of the object, and because it might hide dependencies between too many classes and cause greater coupling. 

### *Strategy (to be implemented)*
As our TA pointed out, we should try to implement our code in a way that ensures that we can, in the future, have different types of boss fights or mini games that have the same general idea (defeating the boss based somehow on your stats) but different specifics (different from the rock-paper-scissors implementation). To do this, we have decided to refactor our code to have a Strategy design pattern, where there will be a `BossFight` context class containing the methods for creating the specific `FightStrategy` object that the user wants (e.g. `RockPaperScissors` or `TicTacToe`) and then deciding who wins based on which strategy has been used. **Due to time constraints, this is still yet to be implemented.**

## Code Smells and Refactoring
Here, we will list any code smells we find, along with links to the issue related to them and refactoring suggestions.

1. **Repeated code:** Whenever a Stats entity is needed, any interactor that needs it will load a dictionary of the stats from memory, create the StatsUser object, access/update stats from it, then save it back into memory. Because this involves several interactors sharing a similar code structure (and therefore all of these interactor needs to know about how stats is saved, which increases coupling), this can cause problems if some part of this procedure is changed (this is also a *Shotgun Surgery* code smell since a change in how stats is stored would result in multiple small changes in all of these interactors). 
**Solution:** We could extract a class containing these steps, whose responsibility would be to load stats from memory, update/return stats as needed, and then save stats back to memory. Any other interactor needing to do these things would simply call methods in this UpdateOrAccessStatsInteractor.

## Packaging
As mentioned earlier, we are packaging by layers of Clean Architecture, and within each layer, the classes are packaged by feature/use case. For example, the `entities` package contains all the entities of the program, while the `use_cases` package contains further packages, each for a specific use case or feature, which then contains the classes within the use cases layer for that feature. This makes it easy to keep track of Clean Architecture in our program, while also making the files easy to navigate according to feature.

UPDATE 12/12: As mentioned in the previous update, we have decided to change our packaging strategy to one that packages by feature/use case. Inside each feature's package, there should be further packages with layers of clean architecture. This change was implemented to make file navigation more natural/intuitive. 

## Use of GitHub features for development
### 1. GitHub Issues
We used these to announce important changes to be made, as TODO lists, or to ask others for opinions on a problem.

### 2. GitHub Wiki
You're looking at it! This was very useful for documentation, and we hope to enhance our wiki in the future when we have prettier graphics to have somewhere where we can showcase them (and maybe go deeper into the lore of our world...).

### 3. GitHub Actions
GitHub Actions was used as a way to automate our project development and testing, and it gave us an easy way to find errors in our code and fix them.

### 4. GitHub Projects
We used Projects for a while as a way of organizing our workflow and sorting issues and pull requests into separate categories depending on priority/progress. The Basic Kanban template is especially useful, since it can be used to get an overview of our project and categorize tasks into todos, in-progress, completed etc. We definitely intend on using this going forward.

## Remaining Issues
1. As mentioned above, some code smells still remain.
2. Some classes have not been fully tested yet (see Test Coverage in README).
3. Strategy design pattern needs to be incorporated for the boss fights.