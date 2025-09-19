## Lab 1: useState

### Learning Goals

- Use React to control application state
- Hold data in state with `useState`
- Update state with the `setState` function returned by `useState`

## Component Lifecycle

Components in React go through three main phases during their lifecycle:

- **Mounting**: When the component is added to the DOM for the first time.
- **Updating**: When the component is already in the DOM and re-renders in response to changes in props or state.
- **Unmounting**: When the component is removed from the DOM.

Each phase allows you to run specific logic using lifecycle methods (in class components) or hooks like `useEffect` (in functional components).

## Virtual DOM in React

Under the hood, React uses the **Virtual DOM (VDOM)** to update content in the browser efficiently. The Virtual DOM is a lightweight copy of the actual DOM.

React compares the Virtual DOM to the real DOM, looking for differences. When it finds changes, React updates only the parts of the real DOM that are different. This process makes DOM manipulation much more efficient and improves performance.

## React Hooks and useState

[Use State](https://react.dev/reference/react/useState)

Hooks in React are functions that let you use state and other lifecycle features in functional components.

One of the most commonly used hooks is `useState`, which allows you to manage local component state. State is an object (or value) that holds information about the component. When state changes, React re-renders the component to reflect those updates.

The `useState` hook returns two things:

- The current state value
- A setter function to update that state

```
  `import { useState } from "react";

  // [currentState, setCurrentState]
  // We'll use the setter function in the next lab.
  // For now, we're just setting state with existing data.
  // If we don't pass a value, state starts as undefined:
  const [data, setData] = useState();

  // We can pass useState an initial value.
  // That value becomes the first element of the array returned by useState:
  const [numbers, setNumbers] = useState([1, 2, 3]);

  numbers.forEach(num => console.log(num)); // Logs: 1 2 3`

```

In this lab, you’ll focus on using useState to hold data.
In the next lab, you’ll combine state with events to see it in action. Keep that in mind if you're not yet, impressed with the hook. I promis it will do more soon.

### Setup

1. Navigate into your project folder: cd usestate
2. Install dependencies: npm install
3. Start the dev server: npm run dev
4. Open http://localhost:5173/

### Deliverables

1. **Add state in App.jsx**

   - Import `useState` from React.
   - Import your data, for example restaurants from ./data/data.js.
   - Create state in App:
     - `restaurantState` holds the current list
     - `setRestaurants` updates it
   - Initialize with a fresh copy of your data (spread into a new array).
   <details> 
      <summary>Click Here to view solution</summary>

   ```
   //App.js
   import { useState } from "react";
   import { restaurants } from "./data/data.js";
   import RestaurantsContainer from "./components/RestaurantsContainer.jsx";

   function App() {
   const [restaurantState, setRestaurants] = useState([...restaurants]);

   return (
    <div className="App">
      <RestaurantsContainer restaurants={restaurantState} />
    </div>
   );
   }

   export default App;

   ```

   </details>

2. **Pass state to children**
   - Render `RestaurantsContainer` inside App.
   - Pass `restaurantState` to `RestaurantsContainer` via a prop named restaurants.
   - Destructure props so you can access the data directly for example, use restaurant.name instead of props.restaurant.name.

<details>
<summary>Click Here to view solution</summary>

```

function RestaurantsContainer({ restaurants }) {
  return (
    <section>
      <h1>Restaurants</h1>
      {restaurants.map(r => (
        <Restaurant key={r.id} restaurant={r} />
      ))}
    </section>
  );
}

export default RestaurantsContainer;


function Restaurant({ restaurant }) {
  return (
    <article className="restaurant">
      <img src={restaurant.image} alt={restaurant.name} />
      <h2>{restaurant.name}</h2>
      <ul>
        <li>{restaurant.address}</li>
        <li>{restaurant.phone}</li>
        <li>{restaurant.cuisine}</li>
        <li>Rating: {restaurant.rating}</li>
      </ul>
    </article>
  );
}

export default Restaurant;

```

</details>

### What to Submit

1. Push your code to GitHub.
2. Submit the link to your GitHub repository URL.
