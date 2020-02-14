_This Workflow, itself, is in Draft & Trial format and is currently being edited for an accurate process for changing WebDevStudios own Coding Standards._

__________________

Steps to introduce or modify a current standard:

## Consideration

In an **issue** in the proper coding standards repository (php-coding-standards for PHP, js-coding-standards for JavaScript, or css-coding-standards for CSS/SASS), first find at least (2) people to show interest in the change and assign them to the ticket w/ their permission before submitting an issue where you must:

- Describe the proposed change
- Must supply, in brief:
	- Your reasoning
	- Pros & Cons
	- Any Breaking Changes
- Add the `CSR/Consideration` tag and assign to Project Lead
- Project Lead will bring up on upcomming BEE, FEE, or Engineering Call
- Project Lead will decide if it goes on to the next phase, or close it out

Please do not submit a Pull Request at this point! The Project Lead will consider the request, and move it on to the next step or close out the issue with feeback.

## Testing

If your proposal moves on to this step, now we need to experiment with the proposed change. Project Lead will assign a CSR # to the title of the issue, ping you and you must:

- Work on your implementation on a `csr-#/clever-branch-name` branch (but don't create a pull request yet)
- Implement on at least (1) project that exemplifies the change with instructions on how to test that are easy to follow

**Please do not create a Pull Request at this time!**

When you are ready add `CSR/Testing` label to the issue to indicate it's ready for testing. Anyone is invited to test the implementation and show support, and the project lead will test as well. At some point, if things are going well the Project Lead will add the `CSR/Adopting` label to the issue indicating we plan on adopting the CSR.

At this point work will be done to finalize the issue and a pull request (do not issue pull requests until Adopting label is added) will be submitted to close the CSR issue.

## Code Review

Once ready, the Pull Request will undergo a code review and further testing until it is merged into a release branch or master for immediate release into the wild! The issue and pull request will get closed.
