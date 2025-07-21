An explanation for every file - **EVERY** file.

## /assets

* #### `how2pr.png`

Infographic for the README.

* #### `main.css`

For CSS variables and global styles.

Some styles are specifically for the teacher print page because you can't style it with tailwind.

> \[!NOTE]\
> The CSS variables should probably be phased out in favor of tailwind.

## /components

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

### /components/student

* `/Assignment`