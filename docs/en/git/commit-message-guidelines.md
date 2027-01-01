# Commit message guidelines

Clear commit messages make changes easier to review and project history easier to search.

## Subject line

- Describe the change in a concise, imperative sentence.
- Capitalize the first word and omit the trailing period.
- Aim for a subject of 50 characters or fewer when practical.
- Use a conventional prefix when it adds useful context.

```text
feat: Add an endpoint for static images
fix: Expire sessions after a password change
docs: Explain the deployment process
```

Common prefixes include `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `ci`, and `chore`. Follow the conventions of the repository rather than introducing a new format unexpectedly.

## Body and issue references

Use the body for context that does not fit in the subject:

```bash
git commit -m "docs: Explain deployment" \
  -m "Describe the Linux publish workflow and its operational caveats."
```

Reference an issue when the change relates to it. Use GitHub-supported closing keywords when the commit is intended to close an issue after it reaches the default branch:

```text
fix: Handle expired sessions

Fixes #12
```

Keep commits focused on one logical change. When collaborating, preserve accurate authorship and co-author attribution.

## References

- [How to Write a Git Commit Message](https://cbea.ms/git-commit/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [DHIS2 commit message guidance](https://github.com/dhis2/wow-backend/blob/master/guides/git_commit_messages.md)
