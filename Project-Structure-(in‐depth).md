An explanation for every file - **EVERY** file.

# [/assets](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/assets)

* #### [`how2pr.png`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/assets/how2pr.png)

Infographic for the [README](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/README.md).

* #### [`main.css`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/assets/main.css)

For CSS variables and global styles.

Some styles are specifically for the [teacher print page](#printassignmentvue) because you can't style it with tailwind.

> \[!NOTE]\
> The CSS variables should probably be phased out in favor of tailwind.

# [/components](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/components)

* [`/student`](#componentsstudent)

* [`/teacher`](#componentsteacher)

* #### [`AccountSettings.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/AccountSettings.vue)

The menu dropdown when clicking the user icon in the top right of the header.

Meant for accessing user settings, but we didn't add those so right now it's just the logout button.

> \[!NOTE]\
> Very unfinished, could use some work. (or delete it if user settings aren't being added)

* #### [`FullScreenModal.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/FullScreenModal.vue)

A reusable template for all full-screen modals.

Has a transparent black background with a small menu that matches the theme color.

Width can be overridden with the `:custom-width-class` prop.

> \[!NOTE]\
> Additional transition styles can easily be added in the future, but we only have 2 basic ones for now.

* #### [`NotFound.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/NotFound.vue)

Used in the dashboard and course pages for when a nonexistent (or unauthorized) class is requested.

This is different from the [catch-all page](#errorvue), which is used for when a nonexistent route is requested.

* #### [`ScrolltoTop.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/ScrolltoTop.vue)

A button that appears when you scroll a fair amount down a page that brings you back to the top. wow who would've guessed

> \[!IMPORTANT]\
> The `t` in `to` should be capitalized and it's bothering me, but I'm not paid enough to change it

* #### [`ToggleTheme.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/ToggleTheme.vue)

The theme toggle button in the top right of the header.

## [/components/student](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/components/student)

* [`/Assignment`](#studentassignment)

* [`/Dashboard`](#studentdashboard)

* [`/Todo`](#studenttodo)

## [/student/Assignment](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/components/student/Assignment)

* #### [`AssignmentCard.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/student/Assignment/AssignmentCard.vue) (student)

The card for each assignment on the [student course](#indexvue-student-course) and [student todo](#todovue) pages.

This is **NOT** the assignment card on the dashboard cards; those are baked into the [dashboard card component](#dashboardcardvue-student).

If the assignment is completed, links to the [student assignment stats page](#statsvue); if not, to the [student assignment page](#indexvue-student-assignment).

* #### [`DynamicQuestion.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/student/Assignment/DynamicQuestion.vue)

The dynamic question UI, used on the [student assignment page](#indexvue-student-assignment).

Not meant to be reusable, just an abstraction.

* #### [`Sidebar.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/student/Assignment/Sidebar.vue)

The sidebar shown on large screens on the [student assignment page](#indexvue-student-assignment).

> \[!NOTE]\
> Kind of useless and unnecessarily buggy, might want to remove in favor of just adding a submit button to static assignments.

* #### [`StaticQuestion.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/student/Assignment/StaticQuestion.vue)

The static question UI, used on the [student assignment page](#indexvue-student-assignment).

Not meant to be reusable, just an abstraction.

## [/student/Dashboard](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/components/student/Dashboard)

* [`/Sidebar`](#studentdashboardsidebar)

* #### [`DashboardCard.vue`]](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/student/Dashboard/DashboardCard.vue) (student)

The card for each course, used on the [student dashboard page](#dashboardvue-student).

There should only be unsubmitted assignments, sorted by closest due, including past due assignments.

* #### [`Header.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/student/Dashboard/Header.vue) (student)

The header. It has a height of `4rem`, so make sure to offset any full-height elements you make by 4rem with a `calc[100dvh-4rem]` or something.

* #### [`JoinClass.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/student/Dashboard/JoinClass.vue)

An abstraction for the joining class modal.

### [/student/Dashboard/Sidebar](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/components/student/Dashboard/Sidebar)

* #### [`CourseLink.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/student/Dashboard/Sidebar/CourseLink.vue) (student)

Links used for each course on the [sidebar](#sidebarvue-student).

* #### [`PageLink.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/student/Dashboard/Sidebar/PageLink.vue) (student)

Links used for each page on the [sidebar](#sidebarvue-student).

* #### [`Sidebar.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/student/Dashboard/Sidebar/Sidebar.vue) (student)

The actual sidebar.

## [/student/Todo](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/components/student/Todo)

* #### [`ByClass.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/student/Todo/ByClass.vue)

Emits a function that takes each course in the user store and adds options to filter the given assignments by course.

Not meant to be reusable, just an abstraction. See [`Toolbar.vue`](#toolbarvue) for the reusable component.

* #### [`Filter.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/student/Todo/Filter.vue)

Emits a function that filters the given assignments by an assortment of options.

Not meant to be reusable, just an abstraction. See [`Toolbar.vue`](#toolbarvue) for the reusable component.

* #### [`Search.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/student/Todo/Search.vue)

Emits a function that filters the given assignments by the user's input.

Not meant to be reusable, just an abstraction. See [`Toolbar.vue`](#toolbarvue) for the reusable component.

* #### [`Sort.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/student/Todo/Sort.vue)

Emits a function that sorts the given assignments via an assortment of options.

Not meant to be reusable, just an abstraction. See [`Toolbar.vue`](#toolbarvue) for the reusable component.

* #### [`Toolbar.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/student/Todo/Toolbar.vue)

Emits a function that is a combination of all the filters and sorts from the other components.

Used to filter/sort assignments on the [student course](#indexvue-student-course) and [student todo](#todovue) pages.

## [/components/teacher](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/components/teacher)

* [`/Assignment`](#teacherassignment)

* [`/Course`](#teachercourse)

* [`/Dashboard`](#teacherdashboard)

## [/teacher/Assignment](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Assignment)

* [`/Create`](#teacherassignmentcreate)

* [`/Stats`](#teacherassignmentstats)

* #### [`AssignmentCard.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Assignment/AssignmentCard.vue) (teacher)

Teacher equivalent of the [student assignment card](#assignmentcardvue-student).

* #### [`CatalogPageNavigationButton.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Assignment/CatalogPageNavigationButton.vue)

The back/forward buttons used in the [question catalog](#questioncatalogvue) in the pagination at the bottom.

> \[!WARNING]\
> These `Catalog` components should probably be in their own folder.
>
> The entire question catalog is written pretty badly, a rewrite could be nice.

* #### [`CatalogQuestion.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Assignment/CatalogQuestion.vue)

Card for each question in the [question catalog][#questioncatalogvue].

Individual questions can be added/revealed/excluded without affecting the rest of the topic.

For more information about how the question catalog works, see [question catalog](#questioncatalogvue).

* #### [`CatalogQuestionButton.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Assignment/CatalogQuestionButton.vue)

Used for adding/revealing/excluding questions in both individual questions and entire topics.

For more information about how the question catalog works, see [question catalog](#questioncatalogvue).

* #### [`CatalogTopic.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Assignment/CatalogTopic.vue)

Used for the topic selection at the top of the [question catalog](#questioncatalogvue).

* #### [`PrintAssignment.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Assignment/PrintAssignment.vue)

The actual page that is used when printing assignments.

* #### [`QuestionCatalog.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Assignment/QuestionCatalog.vue)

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

### [/teacher/Assignment/Create](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/components/teacher/Assignment/Create)

* #### [`Input.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Assignment/Create/Input.vue)

Used for the assignment field inputs on the [create assignment page](#create-assignmentvue).

### [/teacher/Assignment/Stats](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/components/teacher/Assignment/Stats)

* #### [`CompletionBar.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Assignment/Stats/CompletionBar.vue)

The big progress bar on the [teacher assignment stats page](#assignmentidvue).

Shows the number of students that haven't submitted vs have submitted.

* #### [`QuestionCard.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Assignment/Stats/QuestionCard.vue)

Card used in the [questions tab](#questionstabvue).

* #### [`QuestionsTab.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Assignment/Stats/QuestionsTab.vue)

The "questions" tab in the [teacher assignment stats page](#assignmentidvue).

Only shows guaranteed questions (I think, don't quote me on that)

Selecting a question will display the full question and answer choices in a modal.

* #### [`StudentCard.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Assignment/Stats/StudentCard.vue)

Card used in the [students tab](#studentstabvue).

Shows individual student stats.

* #### [`StudentsTab.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Assignment/Stats/StudentsTab.vue)

The "students" tab in the [teacher assignment stats page](#assignmentidvue).

Shows every student and their assignment status.

Selecting a student will display the student's questions and answers in a modal.

## [/teacher/Course](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/components/teacher/Course)

* #### [`ActionButton.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Course/ActionButton.vue)

Used for the roster, assignment, and delete buttons on the [teacher course page](#indexvue-teacher-course).

* #### [`TabButton.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Course/TabButton.vue)

Used for the current/past tab switch on the [teacher course page](#indexvue-teacher-course).

## [/teacher/Dashboard](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/components/teacher/Dashboard)

* [`/Sidebar`](#teacherdashboardsidebar)

* #### [`CreateClass.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Dashboard/CreateClass.vue)

An abstraction of the create class modal.

When the request is made, the `subject` field is turned into a number because that's what the backend wants.

* #### [`DashboardCard.vue`]](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Dashboard/DashboardCard.vue) (teacher)

Teacher equivalent of the [student dashboard card](#dashboardcardvue-student).

* #### [`Header.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Dashboard/Header.vue) (teacher)

Teacher equivalent of the [student header](#headervue-student).

### [/teacher/Dashboard/Sidebar](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/components/teacher/Dashboard/Sidebar)

* #### [`CourseLink.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Dashboard/Sidebar/CourseLink.vue) (teacher)

Teacher equivalent of the [student course link](#courselinkvue-student).

* #### [`PageLink.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Dashboard/Sidebar/PageLink.vue) (teacher)

Teacher equivalent of the [student page link](#pagelinkvue-student).

* #### [`Sidebar.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/components/teacher/Dashboard/Sidebar/Sidebar.vue) (teacher)

Teacher equivalent of the [student sidebar](#sidebarvue-student).

# [/layouts](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/layouts)

* #### [`defualt.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/layouts/default.vue)

Yes

* #### [`student.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/layouts/student.vue)

Shows the student [header](#headervue-student) and [sidebar](#sidebarvue-student).

The header has a height of `4rem`, so make sure to offset any full-height elements you make by 4rem with a `calc[100dvh-4rem]` or something.

* #### [`teacher.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/layouts/teacher.vue)

Teacher equivalent of the [student layout](#studentvue).

# [/middleware](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/middleware)

* #### [`01.init.global.ts`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/middleware/01.init.global.ts)

If the user is authenticated, redirects them away from login and to their respective dashboard. This is run on every page.

The below only runs once per site visit, at the start:
  * Attempts to fetch init data.
  * If the user is unauthenticated and requesting and authenticated route, redirects them to login.
  * If the user is authenticated and requesting the login page, redirects them to their respective dashboard.

* #### [`student-get-course.ts`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/middleware/student-get-course.ts)

Must be added to a route that has a `[courseCode]` parameter.

If the associated course has not been fetched yet, fetches the course and adds it to `studentCourses` and sets it to `studentCurrentCourse`, which can be used on the requested page.

* #### [`teacher-get-course.ts`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/middleware/teacher-get-course.ts)

Teacher equivalent of [student-get-course.ts](#student-get-coursets).

# [/nodeˍmodules](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/nodeˍmodules)

Add a new node module whenever the time has come.

> \[!WARNING]\
> This is **NOT** the actual node_modules folder, **DO NOT** delete this one.
>
> If you delete this, I will sue you from my grave.
>
> You will ***NEVER*** delete this, not even from my **COLD**, **DEAD HANDS**.

# [/pages](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/pages)

* [`/reset-password`](#pagesresetpassword)

* [`/student`](#pagesstudent)

* [`/teacher`](#pagesteacher)

* #### [`[...error].vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/%5B...error%5D.vue)

The catch-all route. Bogdan's cat, yoda, resides here, hidden away behind the errors.

Pat yoda. Hold yoda. Cherish yoda. Forfeit all mortal possessions to yoda.

* #### [`index.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/index.vue)

The landing page.

* #### [`login.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/login.vue)

A login page.

## [/reset-password](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/pages/reset-password)

* [`confirm.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/reset-password/confirm.vue)

Confirmation page for reset password. `uid` and `token` are passed in the route parameter in the reset email.

* [`index.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/reset-password/index.vue) (reset password)

A reset password page.

## [/pages/student](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/pages/student)

* [`/course/[courseCode]`](#studentcourse)

* #### [`dashboard.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/student/dashboard.vue) (student)

Student dashboard page. Displays a [dashboard card](#dashboardcardvue-student) for each course in `studentCourses`.

Completely original and not inspired by Google Classroom.

* #### [`todo.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/student/todo.vue)

List of all assignments that the student has for every course the student is in.

Completely original and not inspired by Google Classroom at all.

> \[!NOTE\]
> Might want to add an infinite scroll to this page as to not request every assignment all at once.

### [/student/course](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/pages/student/course/%5BcourseCode%5D)

(shortened for brevity)

* [`/[assignmentId]`](#studentcourseassignment)

* #### [`index.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/student/course/%5BcourseCode%5D/index.vue) (student course)

The student course page. The course is fetched and `studentCurrentCourse` is set in the [`student-get-course.ts`](#student-get-coursets) middleware.

### [/student/course/assignment](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/pages/student/course/%5BcourseCode%5D/%5BassignmentId%5D)

(shortened for brevity)

* #### [`index.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/student/course/%5BcourseCode%5D/%5BassignmentId%5D/index.vue) (student assignment)

The page where assignments are done.

Student answers are automatically saved every few seconds, and saved again when the user leaves the page.

Time tracking is never paused, even if the user is not on the assignment page. This is to prevent students from leaving the page to stop the timer.

> \[!NOTE\]
> Should add a middleware that checks if the assignment is completed already, and redirects to assignment stats if it is.
>
> Pretty sure we don't have anything like that rn.

* #### [`stats.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/student/course/%5BcourseCode%5D/%5BassignmentId%5D/stats.vue)

Shows the question, selected choice, correct choice, and whether or not the choice was correct.

> \[!NOTE\]
> Should add whether or not to show the correct answer as a toggle option when creating assignments.

## [/pages/teacher](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/teacher)

* [`/course/[courseCode]`](#teachercourse)

* #### [`create-assignment.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/teacher/create-assignment.vue)

Lets teachers create and print assignments for their classes.

Any courses can be selected, and the assignment will be sent to all of the courses.

If the teacher went to this page from the button on a specific course, that course will be automatically selected and cannot be unselected.

As of now, the assignments that are sent to each course are separate assignments and are not linked to each other.

Assignments are either **static** or **dynamic**.

**Static** assignments (similar to AP Classroom):

  * can be completed in any order; questions can be skipped and gone back to.
  * are only submitted when all questions are completed.
  * CANNOT have an attempt limit (because how would that work).
  * are created by having all questions be set to "guaranteed".

**Dynamic** assignments (similar to DeltaMath):

  * must be completed in the order given.
  * are submitted on each question.
  * are created by having either a topic selected or some amount of questions set to "random".

A "guaranteed" question means the question is guaranteed to appear for every student.

A "random" question means the question has a chance to appear for any given student.

When the assignment instances are generated for each student, a random "random" question is chosen until the assignment instance has the number of questions specified in the `numOfQuestions` field. Any topics added will add all of its questions to this pool of questions as "random" questions.

> \[!NOTE\]
> Should separate create assignment and print assignment into 2 pages, and use the [question catalog component](#questioncatalogvue) for both.
>
> Also should add linked assignments.

* #### [`dashboard.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/teacher/dashboard.vue) (teacher)

Teacher equivalent of the [student dashboard page](#dashboardvue-student).

### [/teacher/course](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/pages/teacher/course/%5BcourseId%5D)

(shortened for brevity)

* #### [`[assignmentId].vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/teacher/course/%5BcourseId%5D/%5BassignmentId%5D.vue)

Teacher equivalent of the [student assignment stats page](#statsvue).

The questions tab only displays "guaranteed" questions. (I think, don't quote me on that)

* #### [`index.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/teacher/course/%5BcourseId%5D/index.vue) (teacher course)

Teacher equivalent of the [student course page](#indexvue-student-course).

* #### [`roster.vue`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/pages/teacher/course/%5BcourseId%5D/roster.vue)

A list of students in the class that allows teachers to remove students if they choose to.

# [/public](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/public)

* [`/ui`](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/public/ui) - a bunch of icons sourced from Ionic's [Ionicons](https://ionic.io/ionicons).

* #### [`banner.png`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/public/banner.png)

The banner used in the [README](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/README.md). Made by Bridget.

* #### [`landingCat.png`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/public/landingCat.png)

Unused image, used to be the landing page image before the seagull.

> \[!NOTE\]
> Should probably delete.

* #### [`landingYoda.png`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/public/landingYoda.png)

Bogdan's cat yoda who now resides on the [catch-all page](#errorvue).

* #### [`seagull.png`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/public/seagull.png)

Regents Prep App logo, made by Bridget.

* #### [`siths.png`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/public/siths.png)

Unused I think, used to be the app logo.

> \[!NOTE\]
> Should probably delete.

# [/stores](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/stores)

* #### [`user.ts`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/stores/user.ts)

Everything is stored here.

`_Course` and `_CurrentCourse` refs are set in their respective middlewares.

`loaded_` refs are used in the [question catalog](#questioncatalogvue) for caching fetched questions and topics.

> \[!NOTE\]
> Should probably separate everything into separate stores.

# [/tests](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/tests)

I added tests near the beginning, which was probably not a good idea and in hindsight should not have done.

Tests should be done closer to the end **(which is where the project is right now)**.

Now that most features and finished, **unit** tests and **integration** tests can help managers review PRs faster.

**Unit** tests are used to test individual functions with mock data; **integration** tests are used to check if everything works with everything else.

When/if testing returns to Regents Prep, if someone's PR fails because a test failed due to changes related to the issue, they should update the test so that it matches the new code.

As of now, most tests are deleted, so have fun bringing them back.

# [/utils](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/utils)

* [`/functions`](#utilsfunctions)

* [`/types`](#utilstypes)

* #### [`fetch.ts`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/utils/fetch.ts)

A collection of fetch functions that are used in multiple files, so it'd be dumb to repeat the function in both files.

* #### [`functions.ts`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/utils/functions.ts)

  * `changeRouteQuery` - simplifies changing the route query. Read its JSDoc documentation for more details.

* #### [`types.ts`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/utils/types.ts)

A colletion of interfaces that are used in multiple files, so it'd be dumb to repeat the interface in both files.

## [/utils/functions](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/utils/functions)

* #### [`fetch.ts`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/utils/functions/fetch.ts)

  * `tryCatch` - takes a promise and returns it as a `Result<Type, Error>`. Read its JSDoc documentation for more details.
  * `requestEndpoint` - simplifies fetching an endpoint. Read its JSDoc documentation for more details.
  * `tryRequestEndpoint` - combines `tryCatch` and `requestEndpoint` into one function. Read its JSDoc documentation for more details.

> \[!IMPORTANT\]
> **USE `tryRequestEndpoint` TO FETCH ENDPOINTS**! Don't reinvent the wheel to fetch an endpoint!
>
> Or, more realistically, **don't let ChatGPT reinvent the wheel**!

* #### [`formatting.ts`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/utils/functions/formatting.ts)

Read JSDoc documentation for actual documentation.

* #### [`parsing.ts`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/utils/functions/parsing.ts)

Read JSDoc documentation for actual documentation.

* #### [`studentAssignment.ts`](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/utils/functions/studentAssignment.ts)

Read JSDoc documentation for actual documentation.

## [/utils/types](https://github.com/sitechtimes/regents-prep-app-frontend/tree/dev/utils/types)

Self explanatory. Read JSDoc documentation for actual documentation.

# [eslint.config.js](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/eslint.config.js)

All of the rules have been chosen in order to keep code quality consistent(ly good). **DO NOT** disable the rules just because you're bad at writing code!