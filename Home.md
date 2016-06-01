# Collaboration Regulation

Here are some friendly tips for our small team.

## 1. Open an issue:

One should not directly work on master branch, an issue branch instead.
An issue should be created with Milestone and label.
A milestone is a collection of issues, which could be a new feature or a time period(due). Labels are different types of issues.

see https://guides.github.com/features/issues/

An issue could be assigned to assignee.
An issue will be successful created with an issue id, which should like:
>  "issue43"

## 2. Work on an issue:
When a member is assigned with an issue, he/she should create a branch with issue id as its name, which should like: 
>  "issue43"

If this issue is related to other issue, the branch name should like:
>  "issue43-issue54"

Commit must be with a comment, which should start with an issue id and followed with a brief introduction, like:
>  "issue43 - create a new doc"

After that one could push the branch to remote, and create a pull request.

## 3. Close a issue:
Only owner can approve pull request and create a merge. So any new pull request must be tested.
After merging, the issue could be close.