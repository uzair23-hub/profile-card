# Profile Cards

A small React app that lists user profile cards. Follow/unfollow each user,
search by name, and switch between light and dark mode — all driven by
React state and props.

## Run it

```bash
npm install
npm run dev
```

Then open the local URL Vite prints (usually http://localhost:5173).

## Project structure

```
src/
  data/profiles.js            single array of profile data (source of truth)
  components/ProfileCard.jsx  reusable card, driven entirely by props
  components/ProfileCard.css  card styles (theme-aware via CSS variables)
  App.jsx                     state: profiles, theme, search term
  App.css                     layout + light/dark theme tokens
```

## Features

- `ProfileCard` is a pure, reusable component (`name`, `bio`, `avatar`,
  `isFollowed`, `onToggleFollow` props) — it holds no state of its own.
- `App` owns all state via `useState`: the profiles array (with follow
  status), the dark/light flag, and the search term.
- Clicking "Follow" / "Following" flips that one profile's `isFollowed`
  flag immutably.
- The theme toggle swaps a CSS class on the root element; every child
  reads color values from CSS variables, so the whole UI restyles at once.
- The search bar filters the rendered list by name using `useState`.
- A `useEffect` logs to the console whenever the profiles array (and
  therefore any follow status) changes.
