This page contains some key guidelines for design of the application. This entails code architecture, as well as UX/UI design.

## File Structure
Flat folder structure based on components.

For a component ABC:
ABC.tsx (component renderer)
ABCActions.ts (objects defining state manipulation)
ABCReducer.ts (handling state changes based on actions)
ABCSelectors.ts (used by components to retrieve part of the state)
ABCThunks.ts (Complex state handling logic, to fire one or more actions)