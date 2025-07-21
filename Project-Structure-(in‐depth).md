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

## /student/Assignment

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

## /student/Dashboard

* `/Sidebar`

* #### `DashboardCard.vue (student)`

The card for each course, used on the [student dashboard page][studentDashboardPage].

There should only be unsubmitted assignments, sorted by closest due, including past due assignments.

* #### `Header.vue (student)`

The header.

* #### `JoinClass.vue`

An abstraction for the joining class modal.

### /student/Dashboard/Sidebar

* #### `CourseLink.vue (student)`

Links used for each course on the sidebar.

* #### `PageLink.vue (student)`

Links used for each page on the sidebar.

* #### `Sidebar.vue (student)`

The actual sidebar.

## /student/Todo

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

## /teacher

* `/Assignment`

* `/Course`

* `/Dashboard`

## /teacher/Assignment

* `/Create`

* `/Stats`

* #### `AssignmentCard.vue (teacher)`

Teacher equivalent of the [student assignment card](#assignmentcardvue-student).

* #### `CatalogPageNavigationButton.vue`

The back/forward buttons used in the [question catalog](#questioncatalogvue) in the pagination at the bottom.

> \[!WARNING]\
> These `Catalog` components should probably be in their own folder.
>
> The entire question catalog is written pretty badly, a rewrite could be nice.

* #### `CatalogQuestion.vue`

Card for each question in the [question catalog][#questioncatalogvue].

Individual questions can be added/revealed/excluded without affecting the rest of the topic.

For more information about how the question catalog works, see [question catalog](#questioncatalogvue).

* #### `CatalogQuestionButton.vue`

Used for adding/revealing/excluding questions in both individual questions and entire topics.

For more information about how the question catalog works, see [question catalog](#questioncatalogvue).

* #### `CatalogTopic.vue`

Used for the topic selection at the top of the [question catalog](#questioncatalogvue).

* #### `PrintAssignment.vue`

The actual page that is used when printing assignments.

* #### `QuestionCatalog.vue`

The question catalog, which allows teachers to add/reveal/exclude individual questions, or entire topics, to their assignment.

This component is meant to be reusable, but right now it's only used in [create assignment](#create-assignmentvue).

**Adding**:
  * a question will add that specific question to the assignment. Teachers can then mark it as "guaranteed" or "random".
  * a topic will add every unexcluded question from that topic to the assignment. Any question that is not individually added will be set to "random".
    * on the frontend, an added topic will just add the topic ID to the topics array; we're not actually adding every question to the questions array.

For more information on guaranteed and random questions, see [create assignment](#create-assignmentvue).

**Revealing**:
  * a question will reveal the answer to that specific question. This is used for if the teacher is showing the question catalog to students. Toggling "reveal" on an individual question will override the topic's "reveal" toggle.
  * a topic will reveal the answer to every question of that topic.

**Excluding** is only available when the topic is added to the assignment. Excluding a question will remove it from the pool of possible questions.

In the user store are the objects `loadedTopics`, `loadedTopicPaths`, and `loadedQuestions`. Once a topic or question is requested, we check if it exists in these objects. If they aren't, they are fetched and added to their respective object by ID. The next time the topic or question is requested, no fetch is required since we already have it in the `loaded` objects.

I forgor how subtopics and topic paths work so good luck with that.

### /teacher/Assignment/Create

* #### `Input.vue`

Used for the assignment field inputs on the [create assignment page](#create-assignmentvue).

### /teacher/Assignment/Stats

* #### `CompletionBar.vue`

The big progress bar on the [teacher assignment stats page](https://bigrat.kennethng.dev).

Shows the number of students that haven't submitted vs have submitted.

* #### `QuestionCard.vue`

Card used in the [questions tab][#questionstabvue].

* #### `QuestionsTab.vue`

The "questions" tab in the [teacher assignment stats page](https://bigrat.kennethng.dev).

Only shows guaranteed questions (I think, don't quote me on that)

Selecting a question will display the full question and answer choices in a modal.

* #### `StudentCard.vue`

Card used in the [students tab][#studentstabvue].

Shows individual student stats.

* #### `StudentsTab.vue`

The "students" tab in the [teacher assignment stats page](https://bigrat.kennethng.dev).

Shows every student and their assignment status.

Selecting a student will display the student's questions and answers in a modal.

## /teacher/Course

* #### `ActionButton.vue`

Used for the roster, assignment, and delete buttons on the [teacher course page](#indexvue-teachercourse).

* #### `TabButton.vue`

Used for the current/past tab switch on the [teacher course page][(#indexvue-teachercourse).

## /teacher/Dashboard

* `/Sidebar`

* #### `CreateClass.vue`

An abstraction of the create class modal.

When the request is made, the `subject` field is turned into a number because that's what the backend wants.

* #### `DashboardCard.vue (teacher)`

Teacher equivalent of the [teacher dashboard card](#dashboardcardvue-student).

* #### `Header.vue (teacher)`

Teacher equivalent of the [student header](#headervue-student).

### /teacher/Dashboard/Sidebar

* #### `CourseLink.vue (teacher)`

Teacher equivalent of the [student course link](#courselinkvue-student).

* #### `PageLink.vue (teacher)`

Teacher equivalent of the [student page link](#pagelinkvue-student).

* #### `Sidebar.vue (teacher)`

Teacher equivalent of the [student sidebar](#sidebarvue-student).



[studentCoursePage]: https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/student/course/%5BcourseCode%5D/index.vue
[studentTodoPage]: https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/student/todo.vue
[studentAssignmentStatsPage]: https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/student/course/%5BcourseCode%5D/%5BassignmentId%5D/stats.vue
[studentAssignmentPage]: https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/student/course/%5BcourseCode%5D/%5BassignmentId%5D/index.vue
[studentDashboardPage]: https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/student/dashboard.vue