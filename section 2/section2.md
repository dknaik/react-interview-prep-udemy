what is virtual DOM?

Representation: The Virtual DOM is a lightweight JavaScript object that represents the actual DOM. It mirrors the structure of the real DOM but exists entirely in memory, making it much faster to manipulate.

Efficiency: When changes are made to a component's state, React first updates the Virtual DOM. This allows React to compare the new Virtual DOM with the previous version to identify changes without directly interacting with the slower real DOM.

Batch Updates: By determining what exactly has changed between the old Virtual DOM and the new one, React can perform batch updates to the real DOM in an optimal way. This minimizes the number of changes made, resulting in better performance.

Declarative Programming: With the Virtual DOM, developers can write their UI code in a more descriptive manner, focusing on what the UI should look like rather than how to manipulate the DOM directly.

By using the Virtual DOM, React enhances application performance, especially in dynamic applications where UI can frequently change.

What is shadow Dom?
Shadow DOM allows hidden DOM trees to be attached to elements in the regular DOM tree
This shadow DOM tree starts with shadow root, underneeth which you can attach any element, in the same way as the normal DOM.

What is JSX?
JSX is a javascript extension which let you write HTML-like markup inside a javascript file.
It helps to access the JS propertie directly in side HTML.
JSX and react are two seperate things. We can use them independently.

Why can't we write class inside our jsx markup?
class is a reserved word in js.

What are functional components in react ?
How to pass props to functional components inreact?
every component in a react is functional component. entire dom tryevery node is one one function component.
functional components does not hve any state inside component. If we define any variable inside component it will be recreated every time when component renders.

props are used to pass the information to components.
we can also pass props and get by prop.data or else destructure it and take value itself

How to create class components?
How to passprops to class components?
How state is working in class components?

```js
class Button extends React.Component {
  state = {
    count: 0,
  }
  render() {
    return (
      <button
        onClick={() => {
          this.setState({ counter: this.state.counter + 1 })
        }}
      >
        {this.props.text}
        {this.state.counter}
      </button>
    )
  }
}

class App extends React.Component {
  render() {
    return (
      <div className='app'>
        <Button text='Hello  React' />
      </div>
    )
  }
}
```

In class component we can create local state and on rerender that local state stays. In the above example Button rerenderd but state is persistent not resetting.

Difference is class components are statefull component, an functionlal component are stateless.
We can achieve in functional by using hooks

Lifecycle hooks are in class component
componentDidMount() -> this will be called when the component is mounted onto the dom

what are dumb and smart components?
What are presentational vs container components?
In the above example App is a presentational component , as it is don't have any logic in it.(present or dumb component)
Button component is smart component as it is having state and logic inside

How to render a list inside react?
What is key and why it is bad to use index for it?

```go
const App = () =>{
  const users = [
    {id:'1',name:"foo"}
    {id:'2',name:"bar"}
    {id:'3',name:"baz"}

  ]

  return <div className="app">
  {users.map((user,index)=>(<div key={index}>{user.name}</div>))}
   </div>;
};
```

Using the index as a key in a list is generally discouraged in React due to potential performance and rendering issues. Here’s why:

Element Identity: Keys help React identify which items have changed, are added, or are removed. If you use the index as a key, it can lead to situations where React mistakenly identifies the wrong elements during re-renders, particularly if the list is modified (items added, removed, or reordered).

Changing Lists: When items in the list are dynamically updated, using an index as a key can result in incorrect behavior. For instance, if an item is removed from the list, the indexes of subsequent items change, causing React to misidentify which DOM elements correspond to which data item. This can lead to issues such as maintaining the wrong input states in form elements.

Consistent Key Values: It’s best to use a stable and unique identifier for each item, such as an ID, when rendering lists. This ensures that React can track the item consistently across renders, thus maintaining performance and reducing the risk of bugs.

In summary, while using the index might work in simple cases, it is a bad practice for dynamic lists where the elements might change, as it can lead to unexpected behavior and performance inefficiencies. Always prefer using unique IDs or stable identifiers as keys in lists.

What is React fragment?
Do you know short short version?

```js
<React.ReactFragment>
{

}
</React.ReactFragment>
<></>
```

///////
Conditional rendering in react
How to apply stylesin React?
How to add several classes conditionally?
iglobal styling, inline styling , import classNames from classnames

```go
const App = () =>{
    const isActive = true;
    const appClass = classNames({
        foo:true,
        baz:true,
        bar:isActive,
    })
    return <div className={appClass}></div>
}

```

///////
How parent child communication works in react?
Can we mutate props? No we cannot they are readonly

```js
const Button = ({ text, onButtonClick }) => {
  return <button onClick={() => onButtonClick('hello')}>{text}</button>
}

const App = () => {
  const onButtonClick = (value) => {
    console.log('onButtonClick in parent', value)
  }

  return (
    <div className='app'>
      App
      <Button text='hello react' onButtonClick={onButtonClick} />
    </div>
  )
}
```

We are passing onButtonClick bc weneed some information inparent.
To make parent child communication we can use props only.
