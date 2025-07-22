# Overview

This is a comprehensive guide to how this project works for you children, meant for onboarding.

This is **NOT** instructions for how to run the project - read the [README](https://github.com/sitechtimes/regents-prep-app-frontend/blob/dev/README.md) for that.

For the only actual documentation in this wiki, check out [Design Language](https://github.com/sitechtimes/regents-prep-app-frontend/wiki/Design-Language).

## What is Regents Prep?

This app is like if DeltaMath and AP Classroom had a child but then they forgot the baby at the hospital.

Teachers create a course (aka class) and assign assignments that they create from a list of actual Regents questions. Students join and begrudgingly do their homework. Etc. Etc.

As of June 2025 we've run a test with Colangelo's physics classes and that's about it.

## Project Structure

* The app is split into two sides, student and teacher.

  Most things have an equivalent on the other side, since handling 2 separate cases on the same page is boring and dumb and bad.

* Assignments are either **static** or **dynamic**.

  **Static** assignments (similar to AP Classroom):
    * can be completed in any order; questions can be skipped and gone back to.
    * are only submitted when all questions are completed.
    * CANNOT have an attempt limit (because how would that work).
    * are created by having all questions be set to "guaranteed".

  **Dynamic** assignments (similar to DeltaMath):
    * must be completed in the order given.
    * are submitted on each question.
    * are created by having either a topic selected or some amount of questions set to "random".

## Folder Structure

This is the frontend repo; the backend is [here](https://github.com/sitechtimes/regents-prep-app-backend) and instructions on how to run it are in [its wiki](https://github.com/sitechtimes/regents-prep-app-backend/wiki).

The frontend is using Nuxt 3, so read the [Nuxt 3 docs](https://nuxt.com/docs/3.x/guide/directory-structure/pages) for an explanation of the Nuxt structure. (Nuxt 3 isn't that old you zoomer)

**Uncomprehensive overview of project structure**: (in-depth explanations [here](https://github.com/sitechtimes/regents-prep-app-frontend/wiki/Project-Structure-(in%E2%80%90depth)))

```sh
| /.github - # CI and issue templates and stuff
| /assets
| /components
|---- /student - # student-side components
|---- /teacher - # teacher-side components
|---- index - # components for both
| /layouts
| /middleware
|---- 01.init.global.ts - # only runs once, and fetches init data if logged in
|---- student-get-course.ts - # only used on student pages; fetches the requested course and puts it in user store
|---- teacher-get-course.ts - # duh
| /nodeˍmodules - # ⚠️⚠️ VERY IMPORTANT, DO NOT DELETE ⚠️⚠️
| /pages
|---- /student - # student-side pages
|---- /teacher - # teacher-side pages
| /public
|---- /ui - # icons
| /server
| /stores
| /tests
| /utils
|---- /functions - # global functions, or just functions used in 2 or more files, sorted into folders
|---- /types - # a collection of badly-named interfaces
|              # ✨ (only interfaces because we needed extends, remember that types are superior in all ways, don't let anyone tell you otherwise) ✨
|---- fetch.ts - # some fetch functions that are used in 2 or more files
|                # and the place where all the /functions/fetch.ts functions are re-exported because nuxt is weird
|---- functions.ts - # some global functions that don't belong to any /functions folder
|                    # and the place where all the other functions are re-exported
|---- types.ts - # some types that don't belong to any /types folder
|                # and the place where all the /types types are re-exported
| tailwind.config.js - # because we're using Tailwind 3
```

## GitHub Actions

We use GitHub Actions to make pull requests easier to sift through, similar to how your job application is gonna get sifted through.

When you submit a pull request to dev, automatic checks will start running that check if:
* all files are formatted with prettier
* no eslint errors exist
* no actual typescript errors exist
* all tests pass

It currently takes 2-3 minutes with our current lack of tests to run, but in the future when/if more tests are added, it'll probably take longer.

If all checks are successful, the PR will have a green ✔️ (yay). If not, the PR will have a red ❌ (booooo).

As a lowly CSS monkey, that's all you need to worry about. For managers, check out [this page](https://github.com/sitechtimes/regents-prep-app-frontend/wiki/How-2-Manage-(for-dummies)) for more in-depth explanations.