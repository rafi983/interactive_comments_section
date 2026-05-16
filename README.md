# Frontend Mentor - Interactive comments section solution

This is a solution to the [Interactive comments section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/interactive-comments-section-iG1RugEG9).

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [Project structure](#project-structure)
  - [How to run locally](#how-to-run-locally)
  - [Available scripts](#available-scripts)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the app depending on their device's screen size
- See hover states for all interactive elements on the page
- Create, read, update, and delete comments and replies
- Upvote and downvote comments

### Screenshot

![Project preview](./preview.jpg)

### Links

- Solution URL: [Add your Frontend Mentor solution link here](#)
- Live Site URL: [Add your deployed site link here](#)

## My process

### Built with

- [Vue 3](https://vuejs.org/) (Options API)
- Vue CLI 5
- Semantic HTML5
- CSS custom properties
- Flexbox + CSS Grid
- Responsive breakpoints for mobile, tablet, and desktop

### Project structure

The app was refactored into a component-based structure:

```text
interactive-comments-section/
├── data.json
├── images/
├── src/
│   ├── App.vue
│   ├── main.js
│   └── components/
│       ├── CommentComposer.vue
│       └── CommentItem.vue
└── README.md
```

Component responsibilities:

- `App.vue`: container/state orchestration (CRUD, voting, reply targeting, edit state)
- `CommentItem.vue`: reusable comment/reply card UI and interaction emitters
- `CommentComposer.vue`: reusable form used for both new comment and reply flows

### How to run locally

1. Clone the repository.
2. Install dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npm run serve
```

4. Open the local URL shown in the terminal (usually `http://localhost:8080`).

### Available scripts

- `npm run serve` - Runs the app in development mode with hot reload.
- `npm run build` - Builds an optimized production bundle.
- `npm run lint` - Runs ESLint checks for `.js` and `.vue` files.

### What I learned

- How to break a single-file implementation into reusable Vue components without losing behavior.
- How to keep parent-level state management clean while emitting actions from child components.
- How to design responsive comment-thread layouts that still work at very small screen widths.

One useful pattern in this project is event-based composition from children to parent:

```vue
<CommentItem
  :item="comment"
  :is-editing="editingId === comment.id"
  @vote="updateScore(comment, $event)"
  @save-edit="saveEdit(comment.id, $event)"
/>
```

This keeps UI blocks modular while business logic remains centralized in `App.vue`.

### Continued development

- Persist comment state in `localStorage` so updates survive page refresh.
- Replace static `createdAt` strings with dynamic timestamps (e.g., "2 minutes ago").
- Add accessibility refinements (keyboard navigation and enhanced focus styles).
- Add unit/component tests for core actions (reply/edit/delete/vote).

### Useful resources

- [Vue 3 documentation](https://vuejs.org/guide/introduction.html) - Reference for component communication and reactivity.
- [MDN CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout) - Helped structure comment card and composer layouts.
- [Frontend Mentor challenge page](https://www.frontendmentor.io/challenges/interactive-comments-section-iG1RugEG9) - Original problem statement and requirements.

### AI Collaboration

AI tools were used to speed up implementation and refinement:

- Assisted with component refactoring (`App.vue` -> `CommentItem.vue` + `CommentComposer.vue`)
- Helped draft and structure this README to match the challenge template

All suggested code/changes were reviewed and validated in the project environment.

## Author

- Frontend Mentor - [@rafi983](https://www.frontendmentor.io/profile/rafi983)
- GitHub - [@rafi983](https://github.com/rafi983)

## Acknowledgments

Thanks to Frontend Mentor for the challenge and design assets. The project was built and iterated with a strong focus on clean component structure and responsive behavior.
