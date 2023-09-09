# Goal for the Iteration

- Add some new features.
- Implement unit tests for both existing and new features.
- Error Handling: Implement code to handling some edge case error such as vote < 0.

# Features

- Question Data Model: Refine the filtering system for publishing based on the date and time properties of questions..
    - Add new field of data, `end_date`
    - Add method that control publishing.
- Redirect: Prevent user from navigating to poll detail page
- CI/CD: Use git action to test code.
- UI/UX: Improve UI and UX of polls and overall webpage.
- Error Handling or vote system.

# Milestone

- View
  - Redirect from home to polls page
- Question Data Model
  - Refine publish and end_date, add a way to check permission to vote and see on polls.
- Add GitHub Action for automate unit test
- UI/UX: Improve UI and UX by re-design and use CSS framework
- Add some error handling methods such as check vote (must always be >= 0)

## Iteration 1
- Achieving a functional Django poll website with the essential features mentioned above.
  1. Setup Database model of polls.
  2. Setup Poll listing and voting.
  3. Setup poll creation and modification

## Iteration 2
- Achieving a functional Django poll website with the essential features mentioned above.
  1. Refine Database model of polls.
  2. Time unit test
  3. Navigation improvement


# Acceptance Criteria

- Better Poll Publishing
- Unit test: Each features those may lead to bug must have unit test.