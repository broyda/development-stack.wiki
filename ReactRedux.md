# Dev dependencies
Dependencies that are not counted in the final deployable.  
package-lock.json  

Functional components are preferred over Class based components. Functional components are stateless. 

# React fragment
Enclosing the output from a component inside <div></div> tags mean there is an unnecessary proliferation of divs across the DOM. In order to prevent that, use fragments. Fragments do not output any enclosing divs.  
```
<React.Fragment> 

<React.Fragment>

or 
<>

</>
```

# map function
for list items:  
```
fooditems.map(food => <li key={food}>{food}</li>)