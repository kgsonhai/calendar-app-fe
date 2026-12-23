# Weekly Workout Planner

Arrange workouts across a week in a React calendar. Move an entire session to another day or drag one exercise into a different workout.

## Try it

1. Use <img src="public/add-icon.svg" alt="Add" width="16"> on a day to create a workout.
2. Drag a workout to a new day and check that its exercises move with it.
3. Move one exercise between sessions. The <img src="public/elipsis-icon.svg" alt="Ellipsis" width="16"> icon appears on the workout card.

The calendar starts with [sample training data](src/mockData.js). Changes live in React state and reset on refresh.

## Run locally

From the repository root, run

```bash
npm ci
npm start
```

[App.js](src/App.js) handles the calendar and drop events. [Workouts.js](src/component/Workouts.js) and [Exercise.js](src/component/Exercise.js) render the two draggable levels. Run `npm run build` to create a production bundle.
