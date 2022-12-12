## Clean Architecture Summary
Below is a diagram of the general layers of clean architecture in our project, and which of the classes go in which layer.

[insert summary diagram]

## Feature-specific architecture
Below, we have tried to document how each of our feature implementations (stats, boss fights, dialog, shop, inventory, timer, saving and loading) follow Clean Architecture.

### 1. Timer

### 2. Break Menu & Shop

### 3. Inventory

### 4. Stats

### 5. Boss Fights

### 6. Saving and Loading

## SOLID Principles
SOLID principles are important to abide by because they make code easily extensible, such that very little change has to be made to existing code whenever a feature is added or modified. Below, we identify how we tried to make the implementation of our project consistent with the SOLID principles. Then, we talk about why this has made our code easily extensible by giving some examples of possible future extensions and general overviews of how we would implement them without having to change our code too much.

| SOLID Principle | Where we applied them |
|:---:|---|
|Single Responsibility Principle| Our initial implementation of the game had a single Stats class that would store all kinds of stats, including the Player Stats and Boss Stats. However, we realized that this could be a violation of the Single Responsibility Principle, since some of the Player Stats (current HP during boss fight, temporary damage due to the use of consumables) would only depend on how the boss fights are implemented. Thus, if Boss Fights were to be implemented differently, the entire Stats class would have to change. We decided to separate the Stats class into two classes: the StatsUser class that stores the User's permanent stats that exist outside boss fights, and the FightBossStats class that stores the User's temporary stats that only change during the boss fight. This ensured that each class has **at most one source of potential change**. |
|Open-Closed Principle| Most of our code is **open for extension and closed for modification**. |
|Liskov Substitution Principle | |
|Interface Segregation Principle | All our interfaces are **small** and specify the public methods required to complete **a specific task**, so that no client has to write code for irrelevant methods when implementing an interface. For example, the StatsDisplayOutputBoundary only has one method for displaying the stats.|
|Dependency Inversion| We have inverted dependency whenever to make sure high-level classes do not depend on low level details whenever a Clean Architecture boundary is crossed. This was done by letting the high-level classes publish an interface that the lower level classes then have to implement (**Details should depend on abstractions**), for example by making the interactor depend on the output boundary which is then implemented by the presenter. |

Below are some examples of how abiding by the SOLID principles has made our code extensible:

| Future Changes | Possible Implementation |
|---|---|

## Design Patterns
### *Iterator*
For the inventory, the iterator design pattern was used to make it easy to iterate through the inventory items and add/remove them according to their
index.

### *Dependency Injection*
We used dependency injection in several places to invert dependency and make sure Clean Architecture isn't validated. For example, whenever StatsDisplayInteractor needs to be initialized, we use type StatsDisplayOutputBoundary in the constructor instead of the concrete StatsDisplayPresenter, then inject StatsDisplayPresenter object into the constructor to initialize the interactor.

### *Singleton*

### *Strategy*

## Code Smells and Refactoring

## Packaging

## Remaining Issues