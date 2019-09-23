Welcome to the CSC3380_Project wiki!
## Git commands
#### IMPORTANT: Make sure to work from a seperate branch, NEVER commit directly to Master.
To pull the most recent changes for a branch:
```
git pull origin branch-name
```
To create a new branch:
```
git checkout -b branch-name
```
To switch to a different branch:
```
git checkout branch-name
```
To push your changes you will need to use three seperate commands
* (1) to add your changes to git's system
```
git add .
```
* (2) to commit your changes to the repo with a message
```
git commit -m "message about commit"
```
* (3) send changes to server (able to be pulled by others)
```
git push origin branch-name
```

###### Hint: Before pushing your code, it is best to pull the latest changes from Master. This will help reduce merge conflicts
ex:
```
git pull origin master
git add .
git commit -m "commit message"
git push origin branch-name
```

## Formatting/Naming convention

#### Naming:
###### variables/functions: 
  camelCase
* if component: 
  UpperCase
###### folders: 
  lower_case 
* if component: 
  UpperCase
###### branches: 
  kebab-case

#### Formatting:
###### React Component:
```
const CompName = (parameters) => {                   // component names and props/parameters to be used
  const [var, func] = React.useState(initialState);  // declare state using hooks if necessary, var will be set to initialState and can be updated with func
  const otherFunction(input){                        // declare other necessary functions for component
    // code to do something
   };
   return (                                          // start JSX syntax, this is basically HTML using JavaScript; return will render the component
    <div>
      <p>Hello, World!</p>
    </div>
   )
}
```
###### Styling:
As opposed to CSS, we will use the styled-components library to include CSS directly into our JavaScript files
```
const Container = styled.div`                       // can use this syntax to restyle HTML elements, then can call <Container/> in React components
  color: black;                                     // these are normal CSS properties and follow CSS syntax
  width: 100%;
  height: 100vh;
`
```