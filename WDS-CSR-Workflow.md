_This Workflow, itself, is in Draft & Trial format and is currently being edited for an accurate process for changing WebDevStudios own Coding Standards._

__________________

- Project Lead: Aubrey Portwood <aubrey@webdevstudios.com>
- Director of Engineering: Greg Rickaby <greg@webdevstudios.com>

_______________

Steps to introduce or modify a current standard:

## Consideration

In an **issue** in the proper coding standards repository (php-coding-standards for PHP, js-coding-standards for JavaScript, or css-coding-standards for CSS/SASS), first find at least (2) people to show interest in the change and assign them to the ticket w/ their permission before submitting an issue where you must:

- Describe the proposed change
- Must supply, in brief:
	- Your reasoning
	- Pros & Cons
	- Any Breaking Changes
- Add the `CSR/Consideration` tag and assign to Project Lead
- Project Lead will bring up on upcoming BEE, FEE, or Engineering Call to discuss as a proposal for feedback
- Project Lead will decide if it goes on to the next phase, or close it out

Please do not submit a Pull Request or code anything up at this point! It may be wasted time! Let's get feedback on the concept first! The Project Lead and/or Directory of Engineering, then, will consider the request and move it on to the next step or close out the issue with feedback.

## Testing

If your proposal moves on to this step, now we need to experiment with the proposed change. Project Lead will assign a CSR # to the title of the issue and then you must:

- Work on your implementation on a `csr-#/clever-branch-name` branch (but don't create a pull request yet)
- Implement on at least (1) project that exemplifies the change with instructions on how to test that are easy to follow (a demo may be requested if it's too complicated)
- Document the coding standard change in the `README.md`/Changelog under a `## NEXT` heading

**Please do not create a Pull Request at this time! Just work on your branch.**

When you are ready, add `CSR/Testing` label to the issue to indicate it's ready for testing. Anyone is invited to test the implementation and show their support, and the project lead will test as well. If implementation is not going well, the issue could be closed out and the CSR abandoned with feedback. But, if things are going well, the Project Lead will add the `CSR/Adopting` label to the issue indicating we plan on adopting the CSR and that it is moving in the right direction.

At this point work will continue to finalize the issue and a pull request will be submitted to finalize the change and close out the CSR issue.

## Code Review & Merge

Once the Pull Request is submitted it will undergo a code review and further testing until it is merged into a release branch or master for immediate release into the wild! The issue and pull request will get closed.
