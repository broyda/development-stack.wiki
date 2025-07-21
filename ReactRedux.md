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
```javascript
fooditems.map(food => <li key={food}>{food}</li>)
```
# Children (use destructuring instead of props.children use just children)
```javascript
const Container = ({ children }) => {
  return <div className={styles.container}>{children}</div>;
};

``` 
# useState()
```
let [textInput, setTextInput] = useState("Enter some food");
```
The above returns (1) the textvalue and (2) the javascript function to change the text value.  

# Events
1. Why we use synthetic events (as opposed to native events) in React? Synthetic event wraps around OS level (android, windows, etc) differences.  
2. (event) which is of type synthetic event is available as a method parameter.  

# Child communicates with the parent  
Through function passing through props. useState(...) hooks set a value. For example, consider calculator - button click function is set in the parent that uses the state (the calculated value). The onclick function is executed by the child, but the function is defined in the parent, which causes it's state to change - the user is presented with the answer when user presses the "=" key.