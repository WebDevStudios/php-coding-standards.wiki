_This is a WIP_

_______________________

In order to make introducing or deprecating rules for coding standards, we sill use PHP's own [PSR workflow](https://www.php-fig.org/bylaws/psr-workflow/) as a guideline for all WebDevStudios coding standards. Please review the rest of this document on specific differences we'll use.

## FIG

Obviously the work towards establishing a new standard change, deprecation, or addition will all be for WebDevStudios as a whole, not the PHP FIG.

## WebDevStudios Core Committee

The WebDevStudios Core Committee currently consists of:

- Greg Rickaby, Directory of Engineering
- Aubrey Portwood, Project Owner

## Establishing a Pre-Draft WDS-PSR

To begin the proposed changes, a Github issue must be created to document and track discussion on the proposed change. The content of the issue (not comments) must contain all the details of the proposal all the way through the review phase when it should be finalized, but at the Pre-Draft phase it does not have to be complete. Discussion and editing of the overall issue content will begin.

Add the tag **`WDS-PSR`** to the issue

Describe, briefly, the change in the title of the issue

Assign the people involved to the ticket and document (in the comments), at minimum, who the Editor and Sponsor is. The ticket should have at least 5 people assigned to it per the PHP PSR guidelines. 

## Draft Status

Once the proposal is out of the Pre-Draft status, assign the `WDS-PSR-Draft` label to the ticket and a WebDevStudios Core Committee Member will assign the issue a WDS-PSR number in line with the workflow above. An issue label will be created with the same number, e.g. `WDS-PSR-1` and all involved issues, PR's, etc must be assigned that label as well. If there are communications outside of Github, please ensure to link to it in the comments of the WDS-PSR issue, please.

Editing and discussion on the WDS-PSR will continue.

## Review Status

Once a WDS-PSR is ready for review, remove the `WDS-PSR/Draft` label and add the `WDS-PSR/Review` label to it.

### Trial Implementations

Since this is not related to PHP, the definition of a trial implementation is:

> The proposed changes must be collected in a branch (on Github) called by the same WDS-PSR number, e.g. `WDS-PSR-1` so it can be installed easily via `xxx install webdevstudios/*-coding-standards@dev-WDS-PSR-1` at the time of review. It must also be installed on two WebDevStudios projects on a branch with the same name so that the proposed change can be seen on two live projects and those projects need to be noted in the issue content.

### WDS-PSR Format

When an issue is created for a WDS-PSR, it's content (not comments) must contain at minimum (upon review):

#### Proposal

A synopsis describing the proposed change in detail.

#### Reasoning

Must describe why the proposal is being brought about.

#### Pros

The upsides to the change.

#### Cons

The downsides to the change, any backwards-compatibility issues, or anything the change may break elsewhere.

#### Decisions

A bullet list of all the final decisions (when ready for review, which may even be in contrast to the original proposal), for example:

> - Ignore WordPress' own requirement for array() format and enforce shorthand [] format instead
> - Allow anonymous function calls, except when using a hook

#### Implementations

Links to at least 2 implementations of this.

#### Code Changes

Link to the PR that implements the entire change against `master`.

