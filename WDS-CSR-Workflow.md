_This Workflow, itself, is in Draft & Trial format and is currently being edited for an accurate process for changing WebDevStudios own Coding Standards._

________________

#### Summary

- Form a working group
- Work on proposal documentation and code changes
- Get in Draft Status (get CSR number)
- Get in Review Status
- Four week review process
- Accept, Deprecate, Abandon

____________


In order to make introducing, changing, or deprecating rules for coding standards easier, we sill use PHP's own [PSR workflow](https://www.php-fig.org/bylaws/psr-workflow/) as a guideline for all WebDevStudios coding standards changes. Please review the rest of this document on specific differences we'll use.

[Example...](https://github.com/WebDevStudios/php-coding-standards/issues/17)

## CSR not PSR

`PSR` stands for PHP Standards Recommendation, but since this workflow will encompass all our coding standards, we will change the abbreviation to `CSR` for Coding Standards Recommendation.

## FIG

Obviously the work towards establishing a new standard change, deprecation, or addition will all be for WebDevStudios as a whole, not the PHP FIG.

## Roles

### Working Group

Unlike the PHP PSR standard, all you need to form a group is an editor and a sponsor, (2) people. But the more people you have involved, the more likely the support you will show to get a CSR through.

### Editor

In difference from the PHP PSR standard, this is the person suggesting the change and is in charge of seeing the proposal through to the review process and implementation. The editor is the only one allowed to edit the specifications of the change to be reviewed (issue content) until it is in review.

### Sponsor

At WebDevStudios, this is a Senior Developer or Lead who will advise and support the editor in the overall proposal (even if they disagree with the change). If someone outside of WebDevStudios is proposing a change, please ping @aubreypwd or @greg to see if anyone is interested.

In the review step, the sponsor is the only one allowed to change the specifications of the CSR.

### WebDevStudios Core Committee

The WebDevStudios Core Committee currently consists of:

- Greg Rickaby, Directory of Engineering
- Aubrey Portwood, Project Owner

### Voting

WebDevStudios CSR's will not undergo any voting process. Once in a review state, the WDS Core Committee alone will make the decision. The Director of Engineering gets the final say and the final vote and can veto or approve any CSR at anytime.

### Elections

The WDS Core Committee is assigned by the Director of Engineering.

## Licensing Policies

Does not apply, WebDevStudios coding standards may be re-licensed at any time and may even be made private.

_________________

## Establishing a Pre-Draft WDS-CSR

To begin the proposed changes, a Github issue must be created to document and track discussion on the proposed change. The content of the issue (not comments) must contain all the details of the proposal all the way through the review phase, when it should be finalized. But, at the Pre-Draft phase, it does not have to be complete. 

- Describe, briefly, the change in the title of the issue.
- Add the tag `WDS-CSR` to the issue.
- Discussion and editing of the overall issue content will begin.

Assign the people involved to the ticket and document (in the issue content), at minimum, who the Editor and Sponsor is. The ticket should have at least 2 people assigned to it that are the editor and sponsor.

## Draft Status

Once the proposal is out of the Pre-Draft status, you may request that a WDS Core Committee member assign the `WDS-CSR/Draft` label to the ticket and they will also assign the issue a WDS-CSR number and an issue label will be created with the same number, e.g. `WDS-CSR-1` and all involved issues, PR's, etc must be assigned that label as well as a collection. If there are communications outside of Github, please ensure to link to it in the comments of the WDS-CSR issue, please.

Editing and discussion on the WDS-CSR will continue.

## Review Status

Once a WDS-CSR is ready for review, ask a WDS Core Committee Member to remove the `WDS-CSR/Draft` label and add the `WDS-CSR/Review` label to it. No major changes to the proposal must be made for four weeks onward, so that everyone else can review it and discuss it in the comments. If any major changes need to be made, put back in `WDS-CSR/Draft` status. Once ready for review again, we re-add the `WDS-CSR/Review` tag again to it and start another four week review process.

A WDS-CSR in Review status must have, at least:

- 2 people assigned to the ticket, an editor, and a sponsor clearly documented
- Implementations on two WebDevStudio's projects
- Complete issue content that has the content noted in **WDS-CSR Format** below
- A PR against `master` with all the proposed changes with the correct branch name

Once a CSR is put in Review status, it must be posted to the company Slack for review by the entire company. In four weeks from this status, it will be reviewed.

### Trial Implementations

Since this is not related to PHP directly, the definition of a trial implementation is:

The proposed changes must be collected in a branch (on Github) called by the same WDS-CSR number, e.g. `WDS-CSR-1` so it can be installed easily via `xxx install ...webdevstudios/*-coding-standards@dev-WDS-CSR-1` at the time of review. It must also be installed on two WebDevStudios projects on a branch with the same name so that the proposed change can be seen on two live projects and those projects need to be noted in the issue content (note, for client projects they can be noted in Slack).

### WDS-CSR Issue Content Format

When an issue is created for a WDS-CSR, it's content (not comments) must contain at minimum (upon review):

#### Working Group Information

Who is the Editor, who is the sponsor?

#### The Proposal

A synopsis describing the proposed change in detail.

#### Reasoning

Must describe why the proposal is being brought about and why it's being done.

#### Pros

The upsides to the change.

#### Cons

The downsides to the change, any backwards-compatibility issues, or anything the change may break elsewhere.

#### Changelog

A bullet list of all the final decisions/changes (when ready for review, which may even be in contrast to the original proposal), for example:

> - Ignore WordPress' own requirement for array() format and enforce shorthand [] format instead
> - Allow anonymous function calls, except when using a hook

This acts a bit like a timeline of the decisions made up until review.

#### Implementations

Links to at least two projects where this has been implemented (remember, using the same branch name as your WDS-CSR, e.g. `WDS-CSR-1`).  

#### Code Changes

Link to the PR that implements the entire change against `master` here on Github (also with the same branch name as the WDS-CSR, e.g. `WDS-CSR-1`).

_________

Once in a review state, and four weeks after it had been entered into Review state, it may be:

### `WDS-CSR/Accepted`

Once the WebDevStudios Core Committee has decided on implementing the change, the process will begin to implement and release the change. The `WDS-CSR/Accepted` tag will be added by a core committee member. We may change the involved PR(s) base to an upcoming release branch.

At this point the working group is dissolved and the Editor and Sponsor will help see the changes through.

##### `WDS-CSR/Deprecated`

Same as documented in PHP PSR if another CSR does it better. Will be rare.

_______________

During any state of the CSR, it may be get flagged as:

##### `WDS-CSR/Abandoned`

After 60 days of non-involvement towards a Review status of a CSR, we may mark it as abandoned. In order to re-introduce it, it must start back at the Draft stage per the workflow info above.
