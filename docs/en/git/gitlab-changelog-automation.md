# Automating a changelog with GitLab

GitLab's changelog API can generate release notes from commits and update a repository's changelog file. This outline describes the workflow; adapt the API version, branch, permissions, and CI syntax to the GitLab instance in use.

## Prerequisites

1. Configure commit trailers or a changelog configuration that GitLab can use to categorize changes. For example, a commit may include a `Changelog: added` trailer when the project's configuration supports it.
2. Create an appropriately scoped access token.
3. Store the token as a protected and masked CI/CD variable (for example, `CI_API_TOKEN`). Never commit the token, print it in job logs, or include it in a repository URL.
4. Keep a `CHANGELOG.md` in the repository using the format chosen by the project.

Common categories include `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, and `Security`; confirm which values the project's GitLab changelog configuration accepts.

## Pipeline outline

For a release tag, a pipeline can:

1. Request generated release notes for the tag from GitLab's [repository changelog API](https://docs.gitlab.com/api/repositories/#generate-changelog-data).
2. Review or publish those notes as the release description.
3. Call the API to add the changelog entry to the target branch.

Use current `rules` syntax and carefully restrict the jobs to the intended release tags. Use a protected release branch and token with only the permissions needed. Ensure the job handles failed API requests and does not update the changelog more than once for the same release.

The exact API calls and authentication headers vary with GitLab versions and project configuration; consult the instance's current API documentation before adapting this workflow.

## References

- [GitLab Repository Changelog API](https://docs.gitlab.com/api/repositories/#add-changelog-data-to-a-changelog-file)
- [GitLab CI/CD variables](https://docs.gitlab.com/ci/variables/)
- [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
