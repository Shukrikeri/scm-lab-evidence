\# Session 2 Reflection



\## Q1. How do Issues and pull requests work together to support change control?



I used Issue #1 to explain why I needed a traceability template and list the fields it should contain. In PR #2, I checked the proposed template against those requirements and recorded my feedback on the verification field. Adding `Closes #1` to the PR description linked the change to its purpose and closed the issue when I merged the PR.



\## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?



Both branches started with the same line in `session2/conflict-demo.md`, but `branch-a` changed the deployment target to staging and `branch-b` changed it to production. Git could not choose between them, so I resolved the conflict by specifying staging first and production after approval. A team could reduce similar conflicts by agreeing on the deployment target in an issue before two people edit the same line.



\## Q3. What would be lost if people merged straight into main without a pull request?



If I had added the template directly to `main`, I would have missed the review discussion about what to record in the verification field. The commit would still show which lines changed, but it would be harder to tell whether anyone had checked them against Issue #1. A pull request also gives the team a chance to catch missing fields before the template is merged.

