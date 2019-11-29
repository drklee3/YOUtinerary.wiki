As compared to the [development tools](https://github.com/drklee3/YOUtinerary/wiki/Development-Tools), the following technologies and libraries provide the fundamental structure YOUtinerary relies on.

## API

### [Koa](https://github.com/koajs/koa)

HTTP middleware framework utilizing async functions.  Provides the HTTP API endpoints for proxying and handling Google Maps API requests.

**Motivation:** Compared to alternatives like [Express.js](https://github.com/expressjs/express), Koa provides modern JavaScript features like async/await to get rid of callback hell and simplify error handling.

## Web

### [Gatsby](https://github.com/gatsbyjs/gatsby)

Gatsby provides an easier way to set up a React application and reduces the amount of configuration required.

**Motivation:** [create-react-app](https://github.com/facebook/create-react-app) is a very similar way to get started with a React application, and could have been used instead.  However, Gatsby provides a few benefits like plugins and static rendering ("server side rendering" on build) which speeds up the website (though there aren't really many pages on YOUtinerary so the benefit is very minimal).

### [React](https://github.com/facebook/react)

A JavaScript UI library which splits parts of the UI into components.  Logic is written in JavaScript (or TypeScript in this case) alongside [JSX](https://reactjs.org/docs/introducing-jsx.html) which allows for data to be passed around easily.  

**Motivation:** There are a number of other UI libraries like [Vue.js](https://vuejs.org/), [Angular](https://angular.io/), and [Svelte](https://svelte.dev/).  React is more JavaScript focused and more intuitive (imo).  Also have more experience in React compared to other libraries.

### [Ant Design](https://ant.design/)

A design system with a React UI library for various UI components.  Provides both style elements and functional aspects such as buttons, cards, and a column system.

### [Google Maps JavaScript API](https://developers.google.com/maps/documentation/javascript/tutorial)

Provides the frontend map interface via [google-map-react](https://github.com/google-map-react/google-map-react).