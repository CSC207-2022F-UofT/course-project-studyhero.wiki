## Clean Architecture Summary
Below is a diagram of the general layers of clean architecture in our project, and which of the classes go in which layer.

[insert summary diagram]

## Feature-specific architecture
Below, we have tried to document how each of our feature implementations (stats, boss fights, dialog, shop, inventory, timer, saving and loading) follow Clean Architecture.

### 1. Timer

### 2. Dialog

### 3. Break Menu & Shop

### 4. Inventory

### 5. Stats

### 6. Boss Fights

### 7. Saving and Loading

## SOLID Principles
SOLID principles are important to abide by because they make code easily extensible, such that very little change has to be made to existing code whenever a feature is added or modified. Below, we identify how we tried to make the implementation of our project consistent with the SOLID principles. Then, we talk about why this has made our code easily extensible by giving some examples of possible future extensions and general overviews of how we would implement them without having to change our code too much.

| SOLID Principle | Where we applied them |
|:---:|---|
|Single Responsibility Principle| Our initial implementation of the game had a single Stats class that would store all kinds of stats, including the Player Stats and Boss Stats. However, we quickly realized that this could be a violation of the Single Responsibility Principle, since some of the Player Stats (current HP during boss fight, temporary damage due to the use of consumables) would only depend on how the boss fights are implemented. Thus, if Boss Fights were to be implemented differently, the entire Stats class would have to change. This also meant that there was loose cohesion within the Stats class and it was tightly coupled to the Boss Fight class. Thus, we decided to separate the Stats class into two classes: the StatsUser class that stores the User's permanent stats that exist outside boss fights, and the FightBossStats class that stores the User's temporary stats that only change during the boss fight. Thus, it was ensured that each class has at most one source of potential change. |
|Open-Closed Principle| |
|Liskov Substitution Principle | |
|Interface Segregation Principle | |
|Dependency Inversion| |

Below are some examples of how abiding by the SOLID principles has made our code extensible:

| Future Changes | Possible Implementation |
|---|---|

## Design Patterns

## Code Smells and Refactoring

## Packaging

## Remaining Issues