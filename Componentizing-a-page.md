## Setup

1. Copy all HTML into a top-level component
2. Make tests pass

Loop: Until all components have been broken out

## Move HTML into Component

1. Starting at the top, find the most nested piece that can be a component
  * It may be one of many, such a list items; only do one at a time
  * If you've already done one of many:
    * If the component has the same functionalility as the one you've done, replace all HTML with instances of the component
      * If it's a list, extract the data into a computed property that returns an array of data, then iterate through the list
    * If the component has different functionality as the one you've done, make a new component
      * When you're done with the new component, refactor the two together and repeat this step
2. Create a new file for the component
3. Copy all of the content of the original component file into the new file
4. In the new component file, starting at the top and working to the bottom:
  * Delete any irrelevant HTML
  * Delete any unneeded imports
  * Change the paths of any imports if needed
  * Change the name of the component
  * Declare any dependent data as props
  * Delete any irrelevant CSS
  * Delete any CSS you keep from the new component file
5. In the original component file:
  * Import the new component
  * Add it to the component list
  * Replace the old template HTML with the new component declaration
    * If there are any existing data dependencies, pass them in as props
  * Delete any unused imports or components that were copied to the new component file
6. Lint
7. Test
8. Commit

## Make Component Dynamic

Loop: Until all data has been parameterized

1. Starting at the top, find the first piece of hard-coded data that needs to be parameterized
2. Add a prop to the component that defaults to the hard-coded data
3. Replace the hard-coded data in the template with the prop
4. Move the hard-coded data from the prop default to a hard-coded prop
5. Replace the hard-coded prop with a computed property
  * If the component is one of many, have the computed property only return one until you are ready to implement the whole list
6. Implement any necessary data processing on the component

---

7. Lint
8. Test
9. Commit

## Refactoring Multiple Components

Make a new component

For every difference:

* Use conditionals for things that aren't always present
* Look for opportunities to reuse components that are in one but not the other
* You may need to use conditionals in child components

* Import the the new component
* Replaces instances, pass any new values needed
* Delete the unused ones

## Working with Lists

## Existing Data

* Does it already use data?
* Add those as props
* Import the component
* Put it above the longhand instance of it
* Copy the props in
* Change the props in the component
* Delete the longhand


Go least destructive-to-most-destructive