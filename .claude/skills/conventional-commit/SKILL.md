---
name: conventional-commit
description: Specifications to follow when committing changes. Always use when saving progress. 
---

# Conventional Commit Skill

Every time you need to commit changes, use this skill to analyze the staged changes and generate a professional commit message following the Conventional Commits specification, including an architectural impact assessment.


1.  **Diff Analysis**: Run `git status && git diff` to check the current changes. If nothing is staged, add the relevant files.
2.  **Classification**: Identify the type of change:
    * `feat`: New feature.
    * `fix`: Bug fix.
    * `refactor`: A code change that neither fixes a bug nor adds a feature.
    * `test`: Adding missing tests or correcting existing tests.
    * `chore`: Changes to the build process or auxiliary tools and libraries.
    * `docs`: Documentation only changes.
    * `style`: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc).
    * `perf`: A code change that improves performance.
    * `ci`: Changes to CI configuration files and scripts.
    * Other types can be used as needed, but these are the most common ones.
3.  **Branch validation**: Ensure you are on a proper branch, and not on a protected one like `main`, `master` or `develop`. If you are on a protected branch, change to a new branch before proceeding. Use the format `<type>/<short-description>`, e.g., `feat/add-user-authentication`.
4.  **Title**: Create a concise title: `<type>[scope]: <short description in English>`. For example: `feat(api): add new endpoint for user authentication`. The scope is optional but recommended for clarity. Check the complete [Conventional Commits Specification](specification.md) for more details on formatting.
5.  **Body**: List the relevant changes in bullet points.
6.  **Impact Assessment**: Add a brief section called "Impact Assessment", describing whether the change affects stability, performance or other modules.
7.  **Footer**: Do not include any reference to the commit being co-authored by any AI Agent (e.g. Claude Code).
8.  **Confirmation**: Present the final message to the user and ask: "Would you like to commit with this message?".