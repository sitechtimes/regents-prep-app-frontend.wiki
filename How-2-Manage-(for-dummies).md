## `.github` Rundown

```sh
| /.github
|---- /ISSUE_TEMPLATE # issue templates
|-------- bug_report.yml
|-------- new_feature.yml
|---- /workflows # github actions
|-------- ci.yml
|-------- dependency_review.yml
| PULL_REQUEST_TEMPLATE.md # pull request template
```

### Issue Templates

Issue templates are the options that you have when creating a new issue.

While they're supposed to make creating new issues easier, they could definitely be improved because right now I hate them.

> \[!IMPORTANT\]
> When creating issues, it's important that you **DETAIL EVERYTHING** in the description.
>
> Don't just rely on telling people what their issue is - that just goes in one ear and out the other.
>
> When you write everything down, it's easier to remember and ensures the issue actually gets done.

### GitHub Actions

GitHub Actions will automatically run on every PR (Pull Request).

In our CI (Continuous Integration), `ci.yml`, are all of the checks we want to run. The next time someone creates or updates a PR to `dev`, these checks will run and the PR will have either a ✔️ or ❌ next to it.

> \[!TIP\]
> Why have automatic checks?
>
> It saves time for both the reviewer and the PR creator, as the reviewer doesn't need to run all of those checks themselves and the PR creator doesn't need to wait 3-5 business days for a review.
>
> While PR creators don't forget to run tests intentionally, they are easy to forget. These checks just make sure we don't forget.

### Pull Request Template

When initially writing the PR description, this template will be the description.

Right now it's just telling people to summarize their PR into bullet points, and that's for making the reviewer's job easier.

On a big PR, reading a bunch of files may not make the features of the PR obvious.

> \[!NOTE\]
> Right now nobody's really enforcing this and summaries vary in quality.
>
> Should fix that.

## Branches & Releases

The `dev` branch is what everyone should be creating PRs to and pulling from.

The `prod` branch is what the Netlify is linked to. All commits are blocked, even from admins; only PRs can be made to it.

Any PRs to `prod` should be a version change. This also means creating a new release, which should detail everything that has changed. Think of it like patch notes.