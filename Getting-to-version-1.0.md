In order to get RDS to version 1.0, a final review is required. Each block or component requiring a review has a git issue logged for it, and each issue includes a checklist of items that need to be checked.

# Local setup of RDS

Before issue can be completed, a local copy of RDS is required. To set that up, [clone the RDS repo](https://github.com/ravendesignsystem/rds) somewhere on your computer and run:

- `npm install`
- `composer install`

Once all dependencies are installed, you can run the watch task on RDS with the following command:

- `npm run dev`

# Review Process

Each [issue](https://github.com/ravendesignsystem/rds/issues) is currently unassigned and prefixed with `Review: `. To do a block or component review, do the following:

- Select an issue and assign it to yourself
- Go through each of the items in each individual checklist
- If an item cannot be completed, make note of this as a comment and mention why it could not be completed

### Additional dev work

If any dev work is required, such as additional work for accessibility purposes, a feature branch off of develop is required, using the github issue ID as the branch name, for example `feature/GH-123`. All work relating to the issue will committed into this featured branch.

### Completing an issue

Once an issue has been complete, add `troychaplin79` and `dannybrown73` as an assignee and make a comment noting that the review has been completed and is ready for final review.