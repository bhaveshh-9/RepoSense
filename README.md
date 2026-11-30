# RepoSense

A full-stack GitHub Repository Intelligence and Development Analytics Platform built with Angular, Spring Boot, and MySQL, featuring an experimental repository health scoring approach.

## Problem Statement

- **Scattered Information:** GitHub repository information, including commits, contributors, issues, and pull requests, is distributed across multiple sections, making it difficult to get a complete overview.
- **Time-Consuming Analysis:** Manually collecting and analyzing repository data requires significant time and effort from developers and project managers.
- **Lack of Centralized Insights:** There is no single consolidated dashboard to view all important repository metrics together.
- **Difficulty Assessing Repository Health:** Evaluating overall project health based on development activity, contributor participation, and issue management can be challenging.
- **Limited Development Visibility:** Understanding contribution patterns, commit frequency, project activity, and development progress requires examining multiple metrics individually.
- **Inefficient Decision-Making:** Without consolidated analytics and meaningful insights, identifying inactive repositories and potential project issues becomes difficult.

RepoSense aims to address these challenges by providing a centralized platform that analyzes GitHub repository data and presents meaningful insights through an interactive analytics dashboard.

## Objectives

- Centralize important GitHub repository information in one platform.
- Reduce the time required for manual repository analysis.
- Analyze development activity and contribution patterns.
- Provide meaningful insights into repository performance and health.
- Help developers and project managers make data-driven decisions.

## Technology Stack

- **Backend:** Java 21, Spring Boot
- **Frontend:** Angular
- **API Integration:** GitHub REST API
- **Build Tool:** Maven
- **Version Control:** Git and GitHub

## Core Features

- **GitHub Repository Metadata Analysis:** Fetch and analyze repository details such as name, description, stars, forks, and other metadata.
- **Commit Activity Analysis:** Analyze commit history and development activity to understand repository progress.
- **Contributor Statistics:** Track contributor participation and contribution patterns.
- **Issues and Pull Request Analysis:** Monitor open and closed issues, pull requests, and repository collaboration activity.
- **Repository Health Score:** Calculate an experimental health score based on multiple repository activity metrics.
- **Interactive Analytics Dashboard:** Display repository insights and statistics through an interactive dashboard.
- **Repository Analysis History:** Maintain a history of previously analyzed repositories.

## Project Structure

```text
RepoSense/
├── backend/
├── frontend/
├── README.md
└── .gitignore
```

## Project Status

Currently in development.

## Vision

To simplify GitHub repository analysis by transforming scattered development data into meaningful insights through a centralized, intelligent, and easy-to-use analytics platform.

## Future Enhancements

- Advanced repository health scoring algorithms.
- Historical repository activity comparisons.
- Identification of inactive repositories and contributors.
- Enhanced visualizations and analytical reports.
- Support for analyzing multiple repositories.
