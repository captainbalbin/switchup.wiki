# Compal Repo Wiki

Please follow the guidelines provided in this document on how to contribute to this project.

## Table of Content

- [Pull Request](#pull-request)
  - [Commits](#commits)

## Pull Request

The standard approach of creating pull request, but only rebasing is allowed. Please refrain from one large commit and instead use smaller changed per commit. If this is not possible, use features branches.

### Commits

Please follow the following rules when creating new commits. See [Cbeam's git commit guide](https://cbea.ms/git-commit/) on why.

1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain _what_ and _why_ vs. how

Example:

```
Add wiki for commit rules

Added wiki for creating pull request and commit messages, in
order to have a clean and easy-to-follow git history.

Resolves #<issue>
```