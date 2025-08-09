# Tutorial: GithubProfileChecker

This project, 'GitHub Profile Checker,' is a handy web application designed to help you *quickly find and view* GitHub user profiles. You simply **enter a username**, and the app fetches and displays important details like their picture, bio, and follower count. It also provides *helpful messages* if a user isn't found and lets you switch between **light and dark themes** for a comfortable viewing experience.


## Visual Overview

```mermaid
flowchart TD
    A0["User Search Workflow
"]
    A1["GitHub API Integration
"]
    A2["Profile Data Rendering
"]
    A3["Interactive UI Feedback
"]
    A4["Dynamic DOM Updates
"]
    A5["Application Theming
"]
    A0 -- "Invokes API" --> A1
    A0 -- "Controls feedback" --> A3
    A0 -- "Triggers display" --> A2
    A2 -- "Performs updates" --> A4
    A3 -- "Modifies elements" --> A4
    A5 -- "Applies styles" --> A4
```

## Chapters

1. [User Search Workflow
](01_user_search_workflow_.md)
2. [GitHub API Integration
](02_github_api_integration_.md)
3. [Profile Data Rendering
](03_profile_data_rendering_.md)
4. [Interactive UI Feedback
](04_interactive_ui_feedback_.md)
5. [Dynamic DOM Updates
](05_dynamic_dom_updates_.md)
6. [Application Theming
](06_application_theming_.md)

---