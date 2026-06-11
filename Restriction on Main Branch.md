## Require approval of the most recent reviewable push
the most recent reviewable push must be approved by someone other than the person who pushed it.

Please refer to the [GitHub Guide](https://docs.google.com/document/d/1YXmdBGy1gI74YXTRhwJSareS8Y_BwPqtqg8dB6rk4uc/edit?tab=t.qjwyastm0uds#heading=h.m6wgfs54t8ug) by [JY](https://github.com/li-jiang-yan) on how to create a new branch and creating a pull request

### Git Branches on VSCode
Create a new branch from/ checkout a branch by clicking the bottom left branch icon. 
![vscode-branch](images/vscode-branches.png
)

### Git Branches on IntelliJ
1. Click on the Branch icon on the bottom left
2. Double click on a branch and select to create a new branch or checkout said branch
![intelliJ-branch](images/intelliJ-branches.png)

## Deleting branch after pull request merged
Once the pull request is merged, the branch could be deleted to [declutter the repository](https://medium.com/@pipulpant/why-you-should-delete-merged-branches-in-git-c04f3f5d5948)

## The Pull Request will need to pass the checks before allowed to merge
The `build` check will run the [`verify_build.yml`](https://github.com/Izzywa/Software-design-and-programming-Coursework/blob/main/.github/workflows/verify_build.yml) action to try building the project.

Failed build will not be allowed to merge into the `main` branch
- As JUnit is included in the build, any test cases that fail will also cause this check to fail