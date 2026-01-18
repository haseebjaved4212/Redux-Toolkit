# Redux Toolkit with React & Vite

This project serves as a comprehensive guide and template for implementing **Redux Toolkit** (RTK) in a React application using Vite. Redux Toolkit is the official, opinionated, batteries-included toolset for efficient Redux development.

## 🚀 Getting Started

### Installation

If you haven't already installed the necessary dependencies, run the following command:

```bash
npm install @reduxjs/toolkit react-redux
```

### Running the Project

```bash
npm install
npm run dev
```

---

## 📂 Project Structure

A recommended folder structure for a scalable Redux Toolkit application:

```
src/
├── app/
│   └── store.js          # Global Redux Store configuration
├── features/             # Feature-based folder structure (Slices)
│   ├── counter/
│   │   ├── counterSlice.js  # Reducer & Actions for 'counter'
│   │   └── Counter.jsx      # Component using this feature
│   └── user/
│       ├── userSlice.js
│       └── UserProfile.jsx
├── main.jsx              # App entry point (Provider wraps App)
└── App.jsx
```

---

## 🧠 Core Concepts

### 1. The Store (`store.js`)
The store is the single source of truth for your application's state. In RTK, we use `configureStore`.

```javascript
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from '../features/counter/counterSlice';

export const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});
```

### 2. Slices (`slice.js`)
A "slice" corresponds to a section of your Redux state. It automatically generates action creators and action types.

```javascript
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: (state) => {
      // Redux Toolkit allows us to write "mutating" logic in reducers.
      // It doesn't actually mutate the state because it uses the Immer library.
      state.value += 1;
    },
    decrement: (state) => {
      state.value -= 1;
    },
    incrementByAmount: (state, action) => {
      state.value += action.payload;
    },
  },
});

export const { increment, decrement, incrementByAmount } = counterSlice.actions;
export default counterSlice.reducer;
```

### 3. Async Thunks (`createAsyncThunk`)
For asynchronous logic (like fetching data), use `createAsyncThunk`.

```javascript
import { createAsyncThunk, createSlice } from '@reduxjs/toolkit';

export const fetchUser = createAsyncThunk('user/fetchById', async (userId) => {
  const response = await fetch(`https://reqres.in/api/users/${userId}`);
  return response.json();
});
```

---

## 📊 Data Flow Diagram

Here is how data flows in a Redux Toolkit application:

```mermaid
graph TD
    UI[User Interface / Component] -->|Dispatch Action| Action[Action / Thunk]
    Action -->|Triggers| Reducer[Slice Reducer]
    Reducer -->|Updates| Store[Redux Store]
    Store -->|Selects State| UI
    
    subgraph Async Flow
    Action -->|API Call| API[External API]
    API -->|Response| Reducer
    end
```

---

## ❓ FAQs

### 1. Why use Redux Toolkit over plain Redux?
Plain Redux requires a lot of boilerplate code (constants, actions, switch statements). Redux Toolkit simplifies this with `createSlice`, `configureStore`, and built-in Immer support for mutable state logic, reducing code significantly.

### 2. Do I need to manually setup DevTools?
No! `configureStore` automatically enables Redux DevTools Extension by default.

### 3. Can I use Redux Toolkit with TypeScript?
Yes, RTK is written in TypeScript and provides excellent type safety out of the box. Hooks like `useAppDispatch` and `useAppSelector` are recommended for TS projects.

### 4. What is Immer and why is it important?
Immer is a library used internally by RTK that allows you to write code that *looks* like it's mutating the state (e.g., `state.value = 123`), but actually produces a shallow copy of the state with the changes applied, ensuring Immutability.

### 5. When should I use Redux?
Redux is best for managing global state that is accessed by many components, or when you have complex state logic (frequent updates, deep component trees). For simple state, `useState` or `useContext` might be sufficient.

---

## 📚 Resources

- [Official Redux Toolkit Documentation](https://redux-toolkit.js.org/)
- [React Redux Documentation](https://react-redux.js.org/)
