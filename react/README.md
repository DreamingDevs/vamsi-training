# ⚛️ React JS Mastery: 80-Day Engineering Roadmap

This repository is a structured curriculum designed to transform a Computer Science student into a production-ready Frontend Engineer. It focuses on the **how** and **why** of the React reconciliation engine.

### 📅 The Daily Protocol
1. **One Concept Per Day:** Mastery takes time. Do not skip days or rush the logic.
2. **Mental Model First:** Before writing code, describe the data flow (Props -> State -> UI).
3. **The Constraint Rule:** Follow the constraints strictly; they are designed to prevent "bad habits."
4. **Document Your Learning:** In each solution, include a comment block explaining your architectural choices.

---

## 📂 Phase 1: The "Brick & Mortar" of React (Days 1–20)
*Focus: Mastering the mental shift from Imperative DOM manipulation to Declarative state management.*

1. **Imperative vs. Declarative UI**
    * **Objective:** Understand the fundamental difference between telling the browser *how* to change (Vanilla JS) vs. telling it *what* the UI should look like based on state (React).
    * **Requirement:** Build a "Counter" in Vanilla JS using `document.getElementById`. Then, build the same in React using `useState`.
    * **Constraint:** Write a paragraph explaining why the Vanilla JS version becomes difficult to maintain as you add more features (e.g., adding a "Reset" or "Double" button).

2. **JSX: Behind the Scenes**
    * **Objective:** Realize that JSX is just a function call, not HTML.
    * **Requirement:** Create a component that renders a nested structure (a `div` with an `h1` and a `p`).
    * **Constraint:** You must also write the equivalent component using only `React.createElement()` calls and render them side-by-side to prove they are identical.

3. **Virtual DOM "Diffing"**
    * **Objective:** Visualize how React updates only specific parts of the DOM rather than the whole page.
    * **Requirement:** Create a component that displays the current time using `setInterval`.
    * **Constraint:** Open the browser's "Inspect Element" tool. Identify which specific text node is flashing (updating) and explain why the container `div` is not.

4. **Functional Components as Pure Functions**
    * **Objective:** Learn the rule of "Purity." A component should always return the same UI for the same props.
    * **Requirement:** Create a `UserProfile` component that takes `name` and `age` as props.
    * **Constraint:** The component must not change any variable outside its scope. It must be "Predictable."

5. **The Power of Props**
    * **Objective:** Learn to pass data from parent to child efficiently.
    * **Requirement:** Create a `Dashboard` parent and a `StatusCard` child. Pass a "status" string (Online/Offline) and a "color" hex code as props.
    * **Constraint:** The child must use the color prop to dynamically change its CSS background style.

6. **State: The Component's Memory**
    * **Objective:** Understand that local variables reset on every render, but `useState` persists across re-renders.
    * **Requirement:** Build a "Like Counter" button.
    * **Constraint:** Try using a regular `let count = 0` first. Log it to the console to show it increasing, then explain why the UI doesn't change until you switch to `useState`.

7. **State Batching Mechanics**
    * **Objective:** Learn that state updates are "batched" for performance and are not instantaneous.
    * **Requirement:** Inside one click handler, call `setCount(count + 1)` three times.
    * **Constraint:** Use `console.log(count)` immediately after the setters. Explain why the log shows the "old" value and why the UI only increments by 1.

8. **Conditional Rendering: Ternaries**
    * **Objective:** Toggle UI elements based on logical conditions.
    * **Requirement:** Build a "Login/Logout" toggle. If logged in, show "Welcome"; otherwise, show a Login button.
    * **Constraint:** You must use the JavaScript Ternary operator `condition ? true : false` inside the JSX curly braces.

9. **List Rendering & Mapping**
    * **Objective:** Learn to transform arrays into UI elements.
    * **Requirement:** Take an array of 5 programming languages and render them as an `<li>` list.
    * **Constraint:** You must use the `.map()` function. Explain why `for` loops are not used inside JSX.

10. **The "Key" Prop Warning**
    * **Objective:** Help React identify which item changed in a list to optimize rendering.
    * **Requirement:** Render a list of tasks where each task has a "Delete" button.
    * **Constraint:** Intentionally use the array `index` as a key first. Delete the middle item and observe the console warnings. Then fix it with a unique ID.

11. **Handling User Events**
    * **Objective:** Learn the React "Synthetic Event" system.
    * **Requirement:** Change an image's border color when the mouse enters and leaves the image area.
    * **Constraint:** Use `onMouseEnter` and `onMouseLeave`. Explain what `e.target` represents in the event handler.

12. **Controlled Components (Forms)**
    * **Objective:** Sync the browser's input state with React's state (Single Source of Truth).
    * **Requirement:** Build a text input that displays "Character Count: X" as you type.
    * **Constraint:** The input `value` must be bound to a state variable and updated via `onChange`.

13. **Uncontrolled Components (useRef)**
    * **Objective:** Access the DOM directly when "Controlled" logic is not needed (e.g., for simple form submission).
    * **Requirement:** Create a "Search" bar. Instead of updating on every keystroke, only get the value when a "Search" button is clicked.
    * **Constraint:** Use the `useRef` hook to grab the input's current value.

14. **Lifting State Up**
    * **Objective:** Understand how to allow sibling components to share data by moving state to the closest parent.
    * **Requirement:** Create an `InputComponent` and a `PreviewComponent`.
    * **Constraint:** The state must live in a common `Parent`. The input must update the parent's state, and the preview must display it.

15. **The useEffect Hook (Mounting)**
    * **Objective:** Run code only once when the component first appears in the DOM.
    * **Requirement:** Use `useEffect` to trigger a `console.log("App Started")` only once.
    * **Constraint:** You must use an empty dependency array `[]`. Explain what happens if the array is missing.

16. **Side Effects & Cleanup**
    * **Objective:** Prevent memory leaks when using subscriptions or timers.
    * **Requirement:** Create a "Window Width" tracker that updates whenever the browser window is resized.
    * **Constraint:** You must return a "cleanup function" in `useEffect` to remove the event listener when the component unmounts.

17. **Handling Objects in State**
    * **Objective:** Learn the "Immutable" update pattern for objects.
    * **Requirement:** Create a state object `user = { name: "", age: 0 }`.
    * **Constraint:** Create two buttons: "Update Name" and "Update Age." You must use the spread operator `...` to ensure you don't delete one field while updating the other.

18. **Derived State vs. Redundant State**
    * **Objective:** Avoid bugs by keeping state lean. If you can calculate it from existing state, don't make it a new state.
    * **Requirement:** You have an array of prices. Display the "Total Price."
    * **Constraint:** Do **not** create a `const [total, setTotal] = useState(0)`. Calculate it as a regular variable during render.

19. **React Fragments**
    * **Objective:** Return multiple elements without adding unnecessary `div` nodes to the DOM.
    * **Requirement:** Create a list of `<td>` elements for a table.
    * **Constraint:** Use `<React.Fragment>` or `<>` and explain why a `<div>` would break table semantics.

20. **Phase 1 Capstone: Personal Dashboard**
    * **Objective:** Combine all Phase 1 concepts into a single application.
    * **Requirement:** Build a page with a user profile form, a list of hobbies that can be added/deleted, and a dark/light mode toggle.
    * **Constraint:** Must use at least 4 separate components and handle state for both primitives and objects.

---

## 🧠 Phase 2: Advanced Hooks & Optimization (Days 21–40)
*Focus: Deep dive into React's built-in hooks for performance and complex state logic.*

21. **useMemo: Expensive Calculations**
    * **Objective:** Prevent heavy logic from running on every single render.
    * **Requirement:** Write a function that calculates the factorial of a large number. Display it in a component with an unrelated "Theme Toggle" button.
    * **Constraint:** Use `useMemo` so that clicking the "Theme Toggle" does not trigger the factorial calculation again.

22. **useCallback: Stable Function References**
    * **Objective:** Understand that functions in JS change their "identity" on every render.
    * **Requirement:** Pass an `onClick` handler from a parent to a child wrapped in `React.memo`.
    * **Constraint:** Use `useCallback` to prevent the child from re-rendering unless the logic of the function actually changes.

23. **React.memo: Component Memoization**
    * **Objective:** Stop child components from updating if their props haven't changed.
    * **Requirement:** Create a `GrandParent`, `Parent`, and `Child`. Add a counter to `GrandParent`.
    * **Constraint:** Wrap the `Child` in `React.memo`. Prove using a `console.log` that `Child` does not re-render when the counter in `GrandParent` increases.

24. **Custom Hooks: The useFetch Pattern**
    * **Objective:** Learn to extract and reuse logic across different components.
    * **Requirement:** Create a custom hook `useFetch(url)` that returns `{ data, loading, error }`.
    * **Constraint:** The hook must handle state transitions (loading becomes false when data arrives).

25. **Custom Hooks: Persistent Storage**
    * **Objective:** Sync React state with the browser's LocalStorage.
    * **Requirement:** Create a `useLocalStorage(key, initialValue)` hook.
    * **Constraint:** When the page refreshes, the state must be retrieved from LocalStorage automatically.

26. **useReducer: Decoupling Logic from UI**
    * **Objective:** Handle complex state logic outside the component body.
    * **Requirement:** Build a "Counter" that has "Increment", "Decrement", "Reset", and "Set to Value" buttons.
    * **Constraint:** All logic must live inside a `reducer` function. You cannot use `useState`.

27. **useReducer: Managing Lists**
    * **Objective:** Use reducers for dynamic arrays.
    * **Requirement:** Build a To-Do list with "Add", "Toggle Complete", and "Remove" features.
    * **Constraint:** The state must be an array of objects managed by a single `useReducer` call.

28. **useContext: Theme Provider**
    * **Objective:** Eliminate "Prop Drilling."
    * **Requirement:** Create a `ThemeContext` with "Light" and "Dark" values.
    * **Constraint:** Wrap the whole app in a `Provider` and use `useContext` in a component 3 levels deep to change its background color.

29. **useContext: User Authentication State**
    * **Objective:** Manage global application state.
    * **Requirement:** Create an `AuthContext` that stores the current user's name and logged-in status.
    * **Constraint:** Show a "Sign In" button in the Navbar that updates the context, instantly changing a message in the "Footer."

30. **useLayoutEffect vs useEffect**
    * **Objective:** Understand when to run code *before* the browser paints.
    * **Requirement:** Create a tooltip that positions itself based on the width of a button.
    * **Constraint:** Use `useLayoutEffect` to measure the button and explain why using `useEffect` might cause a "flicker."

31. **useRef for DOM Focus**
    * **Objective:** Learn to handle focus management for accessibility.
    * **Requirement:** Create a Modal. When it opens, the first input field should be automatically focused.
    * **Constraint:** You must use `useRef` and the `.focus()` DOM method.

32. **forwardRef: Passing Refs Down**
    * **Objective:** Pass a reference through a component to its underlying HTML element.
    * **Requirement:** Create a custom `MyInput` component. The parent component should be able to clear this input using a button.
    * **Constraint:** You must use `React.forwardRef` to expose the input to the parent.

33. **useImperativeHandle: Custom Ref Methods**
    * **Objective:** Limit what the parent can do with a child's ref.
    * **Requirement:** Create a `VideoPlayer` component. The parent should have buttons for "Play" and "Pause" only.
    * **Constraint:** Use `useImperativeHandle` to expose only those two functions to the parent, hiding the rest of the video element's properties.

34. **The "Rules of Hooks" Investigation**
    * **Objective:** Understand why hooks cannot be conditional.
    * **Requirement:** Try to call `useState` inside an `if (true)` block.
    * **Constraint:** Read the console error. Explain in a comment why React relies on the "Call Order" of hooks to keep track of state.

35. **Handling API Race Conditions**
    * **Objective:** Prevent old API calls from overwriting new ones.
    * **Requirement:** Build a "Search-as-you-type" component.
    * **Constraint:** Use a boolean flag or an `AbortController` inside `useEffect` to ignore the result if the user has already typed a new character.

36. **useId for Form Accessibility**
    * **Objective:** Generate stable, unique IDs for SSR and Client-side hydration.
    * **Requirement:** Create a reusable `InputField` component.
    * **Constraint:** Use the `useId` hook to link the `<label>` and `<input>` elements. Explain why using a hardcoded string like "name-input" is bad for reusable components.

37. **useTransition: Keeping UI Responsive**
    * **Objective:** Prioritize user typing over heavy data rendering.
    * **Requirement:** Render a list of 10,000 items that filters based on a search input.
    * **Constraint:** Wrap the list filtering logic in `startTransition`. Observe how the input field remains responsive even while the list is loading.

38. **useDeferredValue: Smoothing UI**
    * **Objective:** Defer an expensive UI update until the main thread is free.
    * **Requirement:** Implement a search result list that updates as the user types.
    * **Constraint:** Use `useDeferredValue` on the search query. Explain the difference between this and "Debouncing."

39. **Dependency Array Pitfalls (Objects)**
    * **Objective:** Understand why `useEffect` might run in an infinite loop.
    * **Requirement:** Pass an object literal `options={{ color: 'red' }}` to a component that uses it in a `useEffect` dependency array.
    * **Constraint:** Fix the infinite loop using `useMemo` in the parent or primitive dependencies in the child.

40. **Custom Hook: useDebugValue**
    * **Objective:** Make your custom hooks easier to debug.
    * **Requirement:** Take your `useFetch` hook and add `useDebugValue`.
    * **Constraint:** The debug value should show the "URL" and "Status" inside the React DevTools "Hooks" section.

---

## 🏗 Phase 3: Architecture & Ecosystem (Days 41–60)
*Focus: Scaling applications with routing, forms, and advanced patterns.*

41. **Higher-Order Components (HOC)**
    * **Objective:** Reuse component logic through wrapping.
    * **Requirement:** Create a `withLogger` HOC that logs every time a component is clicked.
    * **Constraint:** Wrap a `Button` and a `Heading` with it.

42. **Render Props Pattern**
    * **Objective:** Share logic using a function as a prop.
    * **Requirement:** Create a `MouseTracker` component that provides the `{ x, y }` coordinates to whatever child function is passed to it.
    * **Constraint:** Use it to render a "Coordinates" text and a "Following Circle."

43. **Error Boundaries**
    * **Objective:** Prevent the whole app from crashing if one component fails.
    * **Requirement:** Create an `ErrorBoundary` class component.
    * **Constraint:** Wrap a "BuggyComponent" that throws an error. Show a "Something went wrong" UI instead of a blank screen.

44. **Portals: Breaking the DOM Tree**
    * **Objective:** Render elements outside their parent's HTML structure (useful for Modals).
    * **Requirement:** Build a Modal that is physically located at the end of `document.body` but exists logically inside the React component.
    * **Constraint:** Use `ReactDOM.createPortal`.

45. **React Router: Basic Navigation**
    * **Objective:** Handle multiple "pages" in a Single Page App (SPA).
    * **Requirement:** Set up `Home`, `About`, and `Contact` pages.
    * **Constraint:** Use `Link` instead of `<a>` tags and explain the difference.

46. **Dynamic Routing & Params**
    * **Objective:** Render content based on the URL.
    * **Requirement:** Create a `/user/:id` route.
    * **Constraint:** Use the `useParams` hook to display the specific ID on the screen.

47. **Nested Routes & Layouts**
    * **Objective:** Share a layout (Sidebar/Navbar) across multiple sub-pages.
    * **Requirement:** Create a `/dashboard` route with sub-routes for `/dashboard/settings` and `/dashboard/profile`.
    * **Constraint:** Use the `<Outlet />` component to render sub-pages.

48. **Protected Routes (Auth Guard)**
    * **Objective:** Restrict access to specific pages.
    * **Requirement:** Create a `/admin` page. If the user is not logged in, redirect them to `/login`.
    * **Constraint:** Use a wrapper component and the `useNavigate` hook.

49. **React Hook Form: Basics**
    * **Objective:** Manage form state without manual `useState` for every field.
    * **Requirement:** Build a Login form with `email` and `password`.
    * **Constraint:** Use the `register` and `handleSubmit` functions from `react-hook-form`.

50. **Form Validation (Zod/Yup)**
    * **Objective:** Schema-based validation.
    * **Requirement:** Add validation to a "Sign Up" form (e.g., password must be 8 chars).
    * **Constraint:** Use a validation resolver (Zod or Yup) and show error messages in red.

51. **React Query: Fetching & Caching**
    * **Objective:** Learn modern data fetching that handles caching automatically.
    * **Requirement:** Fetch a list of users using `useQuery` from `@tanstack/react-query`.
    * **Constraint:** Prove that navigating away and back does not trigger a fresh network request (cached data).

52. **React Query: Mutations**
    * **Objective:** Send data to a server and update the UI.
    * **Requirement:** Create a "Delete User" button.
    * **Constraint:** Use `useMutation` and `queryClient.invalidateQueries` to refresh the user list automatically after deletion.

53. **Zustand: Simple Global State**
    * **Objective:** Manage state that doesn't fit in a single component.
    * **Requirement:** Create a "Shopping Cart" store using Zustand.
    * **Constraint:** Add items from a `Product` component and display the count in a `CartHeader` component.

54. **CSS-in-JS (Styled Components)**
    * **Objective:** Write CSS directly in your JS files.
    * **Requirement:** Create a `PrimaryButton` and a `SecondaryButton` using the `styled` tag.
    * **Constraint:** Use a "prop" inside the CSS to change the background color dynamically.

55. **Tailwind CSS in React**
    * **Objective:** Rapidly style components using utility classes.
    * **Requirement:** Build a responsive "Navbar" (flexbox on desktop, hamburger on mobile).
    * **Constraint:** You must use only Tailwind classes (no custom CSS files).

56. **Compound Components Pattern**
    * **Objective:** Build highly flexible components (like Tabs or Selects).
    * **Requirement:** Build a `<Tabs>` component that uses `<Tabs.List>`, `<Tabs.Trigger>`, and `<Tabs.Content>`.
    * **Constraint:** The state of which tab is active must be managed internally by the parent `<Tabs>`.

57. **Code Splitting (React.lazy)**
    * **Objective:** Reduce the initial bundle size.
    * **Requirement:** Load a "HeavyComponent" (e.g., a Chart library) only when a button is clicked.
    * **Constraint:** Use `React.lazy` and `<Suspense>` with a loading spinner fallback.

58. **SEO & React Helmet**
    * **Objective:** Manage the `<head>` of your HTML for SEO.
    * **Requirement:** Change the browser tab title and meta description dynamically based on the current page.
    * **Constraint:** Use `react-helmet-async`.

59. **Optimistic Updates**
    * **Objective:** Make the UI feel instant before the server responds.
    * **Requirement:** When a user "Likes" a post, update the count on screen immediately.
    * **Constraint:** If the API fails, "roll back" the count to the previous value.

60. **Phase 3 Capstone: Mini E-Commerce**
    * **Objective:** Combine Routing, Forms, and Global State.
    * **Requirement:** Build an app with a Product List, Product Detail page (dynamic route), and a Shopping Cart.
    * **Constraint:** Data must be fetched via React Query, and the cart must be managed by Zustand.

---

## 🛠 Phase 4: Production Engineering (Days 61–80)
*Focus: Testing, Deployment, Performance, and Advanced Frameworks.*

61. **Unit Testing with Vitest**
    * **Objective:** Ensure individual components work in isolation.
    * **Requirement:** Write a test to check if a button calls a function when clicked.
    * **Constraint:** Use `@testing-library/react`.

62. **Testing Custom Hooks**
    * **Objective:** Verify logic without a UI.
    * **Requirement:** Write a test for your `useCounter` or `useFetch` hook.
    * **Constraint:** Use `renderHook` from Testing Library.

63. **Mocking APIs (MSW)**
    * **Objective:** Test components without making real network calls.
    * **Requirement:** Set up "Mock Service Worker" to mock a `/users` API.
    * **Constraint:** The test should pass even if there is no internet connection.

64. **Profiling Performance**
    * **Objective:** Identify "Bottlenecks."
    * **Requirement:** Use the React DevTools "Profiler" tab on a list of 1,000 items.
    * **Constraint:** Identify a "Wasted Render" and fix it using `React.memo`.

65. **Component Storybook**
    * **Objective:** Build components in isolation.
    * **Requirement:** Create a "Story" for a reusable `Button` and `Modal`.
    * **Constraint:** Show "variants" (Primary, Secondary, Disabled) in the Storybook UI.

66. **Next.js: The App Router**
    * **Objective:** Understand Server-Side Rendering (SSR).
    * **Requirement:** Create a basic Next.js project with a `page.tsx` and a `layout.tsx`.
    * **Constraint:** Explain in a comment how Next.js routing differs from React Router.

67. **Server Components vs Client Components**
    * **Objective:** Optimize bundle size by moving logic to the server.
    * **Requirement:** Fetch data inside a "Server Component" and pass it to a "Client Component" button.
    * **Constraint:** Use the `"use client"` directive correctly.

68. **Static Site Generation (SSG)**
    * **Objective:** Build pages at "Build Time" for maximum speed.
    * **Requirement:** Create a blog where the post pages are generated during the build process.
    * **Constraint:** Use Next.js `generateStaticParams`.

69. **Incremental Static Regeneration (ISR)**
    * **Objective:** Update static pages without rebuilding the whole app.
    * **Requirement:** Set a revalidation time of 60 seconds on a page.
    * **Constraint:** Explain how this combines the speed of SSG with the freshness of SSR.

70. **Environment Variables**
    * **Objective:** Securely manage API keys.
    * **Requirement:** Store an API URL in a `.env` file.
    * **Constraint:** Access it in your React app using `import.meta.env` (Vite) or `process.env` (Next.js).

71. **Strict Mode & Dev Checks**
    * **Objective:** Understand why `useEffect` runs twice in dev.
    * **Requirement:** Intentionally write a "side effect" that is not cleaned up.
    * **Constraint:** Observe how Strict Mode helps you find this bug in the console.

72. **Debouncing Search Inputs**
    * **Objective:** Prevent excessive API calls.
    * **Requirement:** Implement a search bar that only triggers a fetch 500ms *after* the user stops typing.
    * **Constraint:** Use `setTimeout` and `clearTimeout` in `useEffect`.

73. **Infinite Scroll Pattern**
    * **Objective:** Load data as the user scrolls.
    * **Requirement:** Build a list that fetches "Page 2" when the user reaches the bottom.
    * **Constraint:** Use the `Intersection Observer` API.

74. **Image Optimization**
    * **Objective:** Prevent large images from slowing down the site.
    * **Requirement:** Use the Next.js `<Image />` component or the `loading="lazy"` attribute in React.
    * **Constraint:** Prove the image size is reduced using the "Network" tab.

75. **Hydration Mismatch Errors**
    * **Objective:** Understand the bridge between Server HTML and Client JS.
    * **Requirement:** Intentionally trigger a hydration error (e.g., use `new Date()` in the render).
    * **Constraint:** Fix it using `useEffect` to ensure the server and client render the same initial HTML.

76. **PWA: Service Workers**
    * **Objective:** Make your app work offline.
    * **Requirement:** Register a basic Service Worker in your React app.
    * **Constraint:** Verify in Chrome DevTools "Application" tab that the app is "Installable."

77. **Bundle Analysis**
    * **Objective:** Find "heavy" libraries.
    * **Requirement:** Run a bundle analyzer (like `rollup-plugin-visualizer`).
    * **Constraint:** Identify a library that can be replaced with a smaller alternative.

78. **Deployment to Vercel/Netlify**
    * **Objective:** Make your code live.
    * **Requirement:** Connect your GitHub repo to Vercel.
    * **Constraint:** Successfully deploy and share the live URL.

79. **CI/CD with GitHub Actions**
    * **Objective:** Automate testing.
    * **Requirement:** Set up an action that runs `npm test` every time you push code.
    * **Constraint:** The build should "Fail" if a test doesn't pass.

80. **Final Capstone: Production-Ready Portfolio**
    * **Objective:** Prove your mastery.
    * **Requirement:** Build a full-stack-style React app (e.g., a Task Manager or Movie DB).
    * **Constraint:** Must include Routing, State Management (Zustand/Query), Unit Tests, and be fully deployed with an optimized Lighthouse score.
