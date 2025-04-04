# Change History

This page documents the evolution of the Jaffle Shop dbt project based on Git history. This provides context about how the project has developed over time and helps track important changes.

## Recent Changes

| Date | Author | Description |
|------|--------|-------------|
| 2025-04-03 | wybler | Using dbt Power User to generate documentation |
| 2025-04-03 | wybler | Update profile name to training-dbt-RpwDbtTraining in dbt_project.yml |
| 2025-04-03 | wybler | Add .vscode/ to .gitignore |
| 2025-04-03 | wybler | Merge pull request #11 from RichWyble/Refactoring-SQL-for-Modularity |
| 2025-04-03 | Rich Wyble | CTE Groupings and Cosmetic Cleanups |
| 2025-04-03 | wybler | Merge pull request #10 from RichWyble/Refactoring-SQL-for-Modularity |
| 2025-04-03 | Rich Wyble | Choosing a Refactoring Strategy |
| 2025-04-03 | wybler | Merge pull request #9 from RichWyble/Refactoring-SQL-for-Modularity |
| 2025-04-03 | Rich Wyble | Implementing Sources |
| 2025-03-27 | wybler | Merge pull request #8 from RichWyble/dbt-Fundamentals |
| 2025-03-27 | Rich Wyble | Changes from the documentation section |
| 2025-03-27 | wybler | Merge pull request #7 from RichWyble/dbt-Fundamentals |
| 2025-03-27 | Rich Wyble | Changes in Tests section |
| 2025-03-27 | wybler | Merge pull request #6 from RichWyble/dbt-Fundamentals |
| 2025-03-27 | Rich Wyble | Syncing for Sources section |
| 2025-03-27 | Rich Wyble | Adjusting the models folder/file structure |
| 2025-03-26 | wybler | Project initialization Cloud and Snowflake |
| 2025-03-26 | wybler | Initial commit |

## Major Development Phases

Based on the commit history, we can identify several major development phases:

### 1. Initial Setup (2025-03-26)
- Project initialization with Cloud and Snowflake
- Initial commit

### 2. dbt Fundamentals (2025-03-27)
- Adjusting the models folder/file structure
- Syncing for Sources section
- Changes in Tests section
- Changes from the documentation section

### 3. SQL Refactoring for Modularity (2025-04-03)
- Implementing Sources
- Choosing a Refactoring Strategy
- CTE Groupings and Cosmetic Cleanups

### 4. Documentation (2025-04-03)
- Using dbt Power User to generate documentation
- Update profile name to training-dbt-RpwDbtTraining in dbt_project.yml

## How to View Detailed Change History

To view a more detailed change history, you can use Git commands in your local repository:

```bash
# View commit history
git log

# View changes in a specific commit
git show <commit-hash>

# View changes between two commits
git diff <commit-hash-1> <commit-hash-2>

# View history of a specific file
git log --follow <file-path>
```

## Keeping This Document Updated

This change history document should be updated periodically to reflect new developments in the project. You can update it by:

1. Running `git log` to get recent commits
2. Adding new entries to the tables above
3. Updating the "Major Development Phases" section as needed

Alternatively, you could automate this process with a script that generates this document from the Git history.

[Back to Home](./Home)
