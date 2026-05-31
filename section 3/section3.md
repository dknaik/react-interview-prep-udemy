what is useState Hook?

```js
const App = () => {
  const result = useState('')
  console.log('result', result) // ['',f]-> value of useState hook, f is setter to set the value
  const [counter, setCounter] = useState(0)
  const onButtonClick = (value) => {
    console.log('onButtonClick in parent', value)
    setCounter(counter + 1)
  }

  return (
    <div className='app'>
      App
      <button onClick={() => onButtonClick('hello')}>{text}</button>
      {counter}
    </div>
  )
}
```

cannot nesthooks anywhy, cannot use it inside if condition, loops , in functions or if conditions.

```js
const onButtonClick = (value)=> {
    console.log("onButtonClick in parent",value)
    setCounter(count+1)
    setCounter(count+1)
}
this will not change in mutiple of 2 because

use -> setCounter(prev=>prev+1)
```

React batches state updates, so using setState(value) multiple times uses the same stale value.
To update based on the latest state, we must use the functional updater (prev => prev + 1).

```js
const [data, setData] = useState({
  isLoading: false,
  counter: 0,
  users: [],
})
setData((prevData) => ({ ...prevData, setLoading: true }))
```

But if some values of objectchanges our component rerenders. If we apply some difficult logic to properties then on changing single properties due to rerender all will be recalculated.
So we should always split useState

What do you know about useEffect hook?

```js
useEffect(() => {
  console.log('useEffect triggered')
})
// is triggred after our component renders
// this is used when we are working with sideeffect
// localstorage, working with DOM, API call.
// We are doing all the sideeffects in useeffect

// we have to specify empty square bracket to compute only onece when page rendersotherwise goes infinite

// Also we can use dependencies , using dependencies as state any changes in the state will call useeffect hook
const [counter, setCounter] = useState(0)
ex: useEffect(() => {
  console.log('useEffect triggered')
}, [counter])

// useEffect also used to initialize valuejust keep [] bracket
```

fetching data

```js
const App = () => {
  const [articles, setArticles] = useState([])
  useEffect(() => {
    axios.get('http://localhost:3004/articles').then((articles) => {
      console.log(articles)
      setArticles(articles.data)
    })
  }, [])

  return (
    <div>
      {articles.map((article) => ({
        <div key={article.id}>{article.title}</div>
      }))}
    </div>
  )
}
```

What do you know about useReducer hook?
useState is used when there less number of properties 3 or 5 proprties
When 20or 30 properties , lot of states need to be maintained userReducer is used which makes the code simple.
Also useReducer minimizes the code complexity bze we can keep out side of the componentkeepthe business logic isolated.

```js
const initialState = {
    isLoading : false,
    error:null,
    data:[],
}

const reducer = (state,action) =>{
    console.log("reducer",state,action);
    // here state is like this only
    //  {isLoadind:false,error:nul,data:null}
    // after dispatch {type:"getArticlesStart"} this is the action dispatched by dispatch
    // now logic toupdate the state
    switch(action.type) {
        case 'getArticleStart' :{
            return {
                ...state,
                isLoading:true
            }
        }
           case 'getArticleSuccess' :{
            return {
                ...state,
                isLoading:false,
                data: action.payload
            }
        }
        default:{
            return state;   // if no modification done then it return default state and it is must and should
        }
    }

}



const App = () => {
  const [state, dispatch] = useReducer(reducer,initialState)
  console.log("state",state) // {isLoadind:false,error:nul,data:null}
  useEffect(() => {
    dispatch({type:'getArticlesStart'})
    axios.get('http://localhost:3004/articles').then((response) => {
    // after getting ata set it in reducer
     dispatch({type:"getArticlesSuccess",payload:response.data})
    })
  }, [])

  return (
    <div>
      {state.data.map((article) => ({
        <div key={article.id}>{article.title}</div>
      }))}
    </div>
  )
}

```

What do you know about useContext hook?
useContext hooks are used gobally and can be used any component
It prevents prop drilling problem

```js
Theme.jsx

const themes = {
  light: {
    foreground: '#000000',
    background: '#eeeeee',
  },

  dark: {
    foreground: '#000000',
    background: '#eeeeee',
  },
}
export const ThemeContext = React.createContext()
export const ThemeContextProvider = ({ children }) => {
  // children is the all the components wrapped insie the main app wrapped by ThemeConextProvider, we can pass props inside the component
  const [theme, setTheme] = useState(themes.light)
  const [activeTheme, setActiveTheme] = useState('light')
  const onToggle = () => {
    const newtheme = activeTheme == 'light' ? 'dark' : 'light'
    setTheme(themes[newtheme])
  }
  return (
    <ThemeContext.Provider value={[theme, toggleTheme]}>
      {children}
    </ThemeContext.Provider>
  )
}

const App = () => {
  const [theme, toggleTheme] = useContext(ThemeContext)
  return (
    <div className='app'>
      <h1 style={{ background: theme.background, color: theme.foreground }}>
        Hello React
      </h1>
      <button onClick={() => toggleTheme()}></button>
    </div>
  )
}

ReactDOM.createRoot(document.getElementById('root')).render(
  <ThemeContextProvider>
    <App />
    // app is a childern
  </ThemeContextProvider>,
)
```

What do you know about useRef hook?
used to store immutabl value between rerendering of application or we want to access dom elements

```js
const App = () => {
  console.log('render') // render happens only once
  const [userName, setUserName] = useState('')
  const textnput = useRef()
  const onTextFocus = () => {
    console.log(textInput.current.value) // on typing
    textInput.current.focus()
    textInput.current.value = 'abc'
  }
  return (
    <div className='app'>
      <input
        type='text'
        ref={textInput}
        onChange={(e) => setUSerName(e.target.value)}
      />{' '}
      //typing text will not rerender the UI
      <button onCick={onTextFocus}>Focus on the input</button>
    </div>
  )
}
```

This is bad approach, everything is direct plan DOM utside of the react. and doesnot make lot of sense

The rel attribute in an HTML anchor (<a>) or link (<link>) tag stands for "relationship". It specifies the relationship between the current document and the linked document or resource, providing context to browsers and search engines.
Common rel values for <a> tags
For anchor tags (<a>), the rel attribute helps define how the destination URL relates to the current page, which is especially useful for security and SEO purposes.
nofollow: Instructs search engines that the current document's author does not endorse the linked document, often used for paid links or unendorsed content to prevent passing ranking credit (link "juice").
noopener: A security measure used with target="\_blank" (which opens a link in a new tab/window). It prevents the new page from accessing the originating page's window.opener property, mitigating potential security vulnerabilities.
noreferrer: Similar to noopener, it also prevents the browser from sending an HTTP referrer header to the destination site, which enhances privacy by not revealing where the user came from.
alternate: Points to an alternate version of the document (e.g., a print page, a translated version, or a different media format).
author: Links to the author of the current document or article.
help: Provides a link to a help document or related help information.

What is useMemoHook ?

```js

const users= [
    {id:'1',name:'Foo'}
    {id:'2',name:'Bar'}
]
const App =()=>{
 const [search,setSearch]=useState('')
 const [text,setText] = useState('')

 const filteredUsers = useMemo(()=> users.filter((user) =>user.name.toLowerCase().includes(search.toLowerCase())),[search])
 console.log("filteredUsers",filteredUsers)
 return <div className='app'>
 <input type="text" value={text} onChange={(e)=>setText(e.target.value)}  />
 <button onClick={()=>setSearch(text)}>Search</button>
 {text} {search}
 <ul>
 {filteredUsers.map(filteredUser => <li key={filteredUser.id}>
 {filteredUser.name}
 </li>)
 </ul>
 }
 </div>
}

```

PRoblem is every time when i type in text field the state targeted is text.
But filtered user is also recalculated.means rerendered. We are changing the input which is not related to filtered user.

We can use useMemo hook and wrap it in filtered function.
ive second parameter as array of all dependencies. keep search as dependency.
FiltereUser is cached and only recaclculates when search is changed.

////////////////////////
UseCallBack hook

```js

const initialUsers =[
    {id:"1",name:"Foo"}
    {id:"2",name:"Foo"}

]

const List = React.memo(({users,onRemove})=> {
    return (
        <ul>
{users.map(user=>(
    <li key={user.id}>{user.name}
    <span onClick={()=>onRemove(user.id)}>X</span>
    </li>
))}
        </ul>
    )
})
const App=() =>{
    const [users,setUsers] = useState(initialUsers)
    const [text,setText]=useState('')
    const handleRemove = useCAllback((userId)=> {
      const upatedUSers = users.filter((user)=>user.id!==userId)
      setUsers(updatedUsers)
    },[users])
    return <div className="app">
    <input type="text" value={text} onChange={(e)=> setText(e.target.value)} />
    <List users={users} onRemove={handleRemove}>
    </div>
}

```

Problem : when you are typing text in input field it is rerendeing the parent component , but it also rendering chil component it isList component.
We need to fix it.
Wrap the child component using React.memo - it says change child component only when props are being changed.

But even after wrapping List in useMemo it renders why if only users props then won't, but there is onRemove makes it again rerender.bcz every time hanleReove is rerenderd.

So use useCallBAck hook
wrapp handle remove in useCallBack hook , and add dependencies.
We are caching the function and executing only once.

///////////
write custom hookuseFetch

```js
cexport const useFetch = url => {
    const [response,setResponse]= useState(null)
    const [isLoading,setIsLoading] = useState(false)
    const [error,setError]=useState(null)
    const [options,setOptions]=usestate({})

    coonst doFetch=useCallback((options={})=>{
     setIsLoading(true)
     setOptions(options)
    },[])

    useEffect(()=>{
    if(!isLoading) {  // when is loading changs from true false we should just return it back no need to api call
        return
    }

    const fetchData= async () =>{
     try {
      const res = await axios(url, options)
      setResponse(res.data)
     }catch(err){
        const data = err.response ? err.response.data: 'server error'
        setError()
     }
     setIsLoading(false)
    }
    fetchData()
    },[isLoading,url, options])
    return [{response,isLoading,error},doFetch]
}


const App = () => {
  const [{ response, error, isLoading }, doFetch] = useFetch(
    'http://localhost:3004/posts',
  )
  useEffect(()=>{
  doFetch()
  },[doFetch])

  if (isLoading) {
    return <div>Loading...</div>
  }
  if (error) {
     return <div>{error}</div>
  }
  return <div className='app'>
  {response.map(article => <div key={article.id}>{article.title}</div>)}
  </div>
}
```

///////////////////////
useLocalstorage hook

```js
export const useLocalstorage = (key, initialValue) => {
  const [storedValue, setStoredValue] = useState(() => {
    if (typeof window == 'undefined') {
      return initialValue // if type of window is undefined return initial  value
    }

    try {
      const item = localstorge.getItem(key)
      return item ? JSON.parse(item) : initialValue
    } catch (error) {
      return initialValue
    }
  })

  const setValue = (value) => {
    try {
      setStoredValue(value)
      if (typeof window !== undefined) {
        localstorage.setItem(key, JSON.stringify(value))
      }
    } catch (error) {
      console.log(error)
    }
  }

  return [storedValue, setValue]
}

const App = () => {
  const [name, setName] = useLocalStorage('name', 'Jack')
  return (
    <div className='app'>
      <input
        type='text'
        placeholder='Enter your name'
        value={name}
        onChange={(e) => setName(e.target.value)}
      />
    </div>
  )
}
```

//////////////////////////////
Do you know how react.memo works?
How do you add a comparator to it?

If child component is rerendering without props change in the parent component then wrap the child component export inside react memo

Example : if there is a array of some values, pass it in child component even after memoizing chil component it rerenders in parent bcz of array of values or slides just use useState and it will not rerender.

React memo sometimes can't compare objects or arrays and then ot woring correctly.

So how add comparator in react memo

```js
const comparator = (prevProps, nextProps) => {
  if (prevProps.parentWidth != nextProps.parentWidth) {
    return false
  }
}
//

return prevProps.slides.every(
  (el, index) => el.url === nextProps.slides[index].url,
)
```

/////////////////////////
What do you know about routing?
How react-router i working?

```js
ReatDOM.createRoot(document.getElementById('root')).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>,
)

const Private = () => {}

export const Layout = () => {
  return (
    <div>
      <h1>Layout</h1>
      <div>
        <Outlet />
      </div>
    </div>
  )
}

export const Article = () => {
  const param = useParam() // slug
  const [searchParams, setSearchParams] = useSearchParams() // for quaery params
  console.log(searchParams.get('page'))
  return <div>article</div>
}

const Auth = ({ children }) => {
  const token = localStorage.getItem('token')
  if (!token) {
    return <Navigate to='/' />
  }

  return children
}

const Private = () => {
  return <></>
}

const App = () => {
  return (
    <div>
      <Link to='/'>Dashboard</Link>
      <Link to='/private'>Dashboard</Link>

      <Routes>
        <Route path='/' element={<Layout />}>
          <Route index element={<Dashboard />}></Route>
          <Route
            path='/private'
            element={
              <Auth>
                <Private />
              </Auth>
            }
          ></Route>
          <Router path='/article/:slug' element={<Article />}></Router> route
          with dynamic parameter slug
        </Route>
        <Route path='*' element={<div>404</div>}></Route>
      </Routes>
    </div>
  )
}
```
