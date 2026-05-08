MockUp uses a `Controller-State-Component` system architecture which uses two main components to control the program.
1. `AppController.cpp` - the main controller of the application, it owns the AppState and orchestrates main components. 
2. `AppState.cpp` - the brain of the application, owns all components and provides accessor methods.

***
### Key Pattern:
- `AppController` owns an `AppState` (not individual components)
- `AppState` owns all components and provides accessor methods
- `AppController` calls `AppState` to get components, then orchestrates them
### Why This Works:
- **Single point of state access**: Everything goes through `AppState`, so you know where components live
- **Clear responsibility**: Controller handles logic/input flow; State manages component lifecycle
- **Callback-based**: UI/Input systems can request state changes without tight coupling