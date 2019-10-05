_This is a WIP_

_______________________

In order to make introducing or deprecating rules for coding standards, we sill use PHP's own [PSR workflow](https://www.php-fig.org/bylaws/psr-workflow/) as a guideline for all WebDevStudios coding standards. Please review the rest of this document on specific differences we'll use.

## FIG

Obviously the work towards establishing a new standard change, deprecation, or addition will all be for WebDevStudios as a whole, not the PHP FIG.

## WebDevStudios Core Committee

The WebDevStudios Core Committee currently consists of:

- Greg Rickaby, Directory of Engineering
- Aubrey Portwood, Project Owner

## Establishing a WDS-PSR

To begin the proposed changes, a Github issue must be created to document and track discussion on the proposed change. The content of the issue (not comments) must contain all the details of the proposal all the way through the review phase when it should be finalized.

Add the tag **`WDS-PSR`** to the issue.

Assign the people involved to the ticket and document, at minimum, who the Editor and Sponsor is. The ticket should have at least 5 people assigned to it.

## Establishing a Draft Status

Once the proposal is out of the Pre-Draft status, the issue will be assigned a WDS-PSR number in line with the workflow above. An issue tag will be created with the same number, e.g. `WDS-PSR-1` and all involved issues, PR's, etc must be assigned that tag, including the main issue of the WDS-PSR. If there are communications outside of Github, please ensure to link to it in the comments of the WDS-PSR issue.

### Document format

When an issue is created to change, deprecate, or add new coding standards, it's content (not comments) must contain the:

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



