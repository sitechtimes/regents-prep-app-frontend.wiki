An explanation for every file - **EVERY** file.

# /assets

* #### `how2pr.png`

Infographic for the README.

* #### `main.css`

For CSS variables and global styles.

Some styles are specifically for the teacher print page because you can't style it with tailwind.

> \[!NOTE]\
> The CSS variables should probably be phased out in favor of tailwind.

# /components

* `/student`

* `/teacher`

* #### `AccountSettings.vue`

The menu dropdown when clicking the user icon in the top right of the header.

Meant for accessing user settings, but we didn't add those so right now it's just the logout button.

> \[!NOTE]\
> Very unfinished, could use some work. (or delete it if user settings aren't being added)

* #### `FullScreenModal.vue`

A reusable template for all full-screen modals.

Has a transparent black background with a small menu that matches the theme color.

Width can be overridden with the `:custom-width-class` prop.

> \[!NOTE]\
> Additional transition styles can easily be added in the future, but we only have 2 basic ones for now.

* #### `NotFound.vue`

Used in the dashboard and course pages for when a nonexistent (or unauthorized) class is requested.

This is different from the catch-all page, which is used for when a nonexistent route is requested.

* #### `ScrolltoTop.vue`

A button that appears when you scroll a fair amount down a page that brings you back to the top. wow who would've guessed

> \[!IMPORTANT]\
> The `t` in `to` should be capitalized and it's bothering me, but I'm not paid enough to change it

* #### `ToggleTheme.vue`

The theme toggle button in the top right of the header.

## /student

* `/Assignment`

* `/Dashboard`

* `/Todo`

## /Assignment

* #### `AssignmentCard.vue (student)`

The card for each assignment on the [student course][studentCoursePage] and [student todo][studentTodoPage] pages.

This is **NOT** the assignment card on the dashboard cards; those are baked into the [dashboard card component](#dashboardcardvue).

If the assignment is completed, links to the [student assignment stats page][studentAssignmentStatsPage]; if not, to the [student assignment page][studentAssignmentPage].

* #### `DynamicQuestion.vue`

The dynamic question UI, used on the [student assignment page][studentAssignmentPage].

Not meant to be reusable, just an abstraction.

* #### `Sidebar.vue`

The sidebar shown on large screens on the [student assignment page][studentAssignmentPage].

> \[!NOTE]\
> Kind of useless and unnecessarily buggy, might want to remove in favor of just adding a submit button to static assignments.

* #### `StaticQuestion.vue`

The static question UI, used on the [student assignment page][studentAssignmentPage].

Not meant to be reusable, just an abstraction.

## /Dashboard

* `/Sidebar`

* #### `DashboardCard.vue`

The card for each course, used on the [student dashboard page][studentDashboardPage].

There should only be unsubmitted assignments, sorted by closest due, including past due assignments.

* #### `Header.vue`

The header.

* #### `JoinClass.vue`

An abstraction for the joining class modal.

### /Sidebar

* #### `CourseLink.vue`

Links used for each course on the sidebar.

* #### `PageLink.vue`

Links used for each page on the sidebar.

* #### `Sidebar.vue`

The actual sidebar.

## /Todo

* #### `ByClass.vue`

Emits a function that takes each course in the user store and adds options to filter the given assignments by course.

Not meant to be reusable, just an abstraction. See `Toolbar.vue` for the reusable component.

* #### `Filter.vue`

Emits a function that filters the given assignments by an assortment of options.

Not meant to be reusable, just an abstraction. See `Toolbar.vue` for the reusable component.

* #### `Search.vue`

Emits a function that filters the given assignments by the user's input.

Not meant to be reusable, just an abstraction. See `Toolbar.vue` for the reusable component.

* #### `Sort.vue`

Emits a function that sorts the given assignments via an assortment of options.

Not meant to be reusable, just an abstraction. See `Toolbar.vue` for the reusable component.

* #### `Toolbar.vue`

Emits a function that is a combination of all the filters and sorts from the other components.

Used to filter/sort assignments on the [student course][studentCoursePage] and [student todo][studentTodoPage] pages.

## /Teacher

* `/Assignment`

* `/Course`

* `/Dashboard`

## /Assignment

* `/Create`

* `/Stats`

* #### `AssignmentCard.vue`

Teacher equivalent of the [student assignment card][https://bigrat.kennethng.dev]



[studentCoursePage]: https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/student/course/%5BcourseCode%5D/index.vue
[studentTodoPage]: https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/student/todo.vue
[studentAssignmentStatsPage]: https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/student/course/%5BcourseCode%5D/%5BassignmentId%5D/stats.vue
[studentAssignmentPage]: https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/student/course/%5BcourseCode%5D/%5BassignmentId%5D/index.vue
[studentDashboardPage]: https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/student/dashboard.vue