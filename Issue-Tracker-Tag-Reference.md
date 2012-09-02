## Tags Reference

We love our [Issue Tracker](https://github.com/symphonycms/symphony-2/issues), it's the most knowledge person in our team but it's also like trying to find a needle in the haystack. There are tags, but what do they mean? When should you use one over the other? This reference aims to take the mystery out of the tags and puts everyone on the same page.

### Needs Test Case

Used when an issue has been posted, but the author hasn't left steps to reproduce the bug, so it's a bit of a wild goose chase for anyone hoping to help fix the issue. At minimum, bug reports should include the version of Symphony, Apache, MySQL, their OS and a set of reproducible steps to repeat the bug. Screenshots and videos are worth a thousand words and will go a long way in helping fix the issue.

Issues with this tag are of the lowest priority as they can take anywhere from 5 minutes to 5 hours to fix until further information is provided.

### Needs Testing

The "Needs Testing" tag implies that the work has been committed to the `integration` branch (or a fork's branch) and requires a bit of testing before the issue can be closed. This tag is useful to get confirmation from the bug reporter that the issue has been resolved.

### Feature Request

Used when an issue is more of a request for a new feature, or an alteration on current behaviour. These issues are open for discussion until slapped with a tag with a higher value. It's always useful to get some background on why this feature request is important to you, and why you think that it's something that the core should provide rather than an extension (or if that's half the problem, it's not possible via the delegates). Symphony is a lean, mean, fighting machine and we like to keep it that way.

### Enhancement

Used when an issue regards enhancing a current feature, already in the codebase. As with Feature Requests, these issues are open for discussion until slapped with a tag with a higher value. It's always useful to get some background on why this enhancement is important to you, and why you think that it's something that the core should provide rather than an extension (or if that's half the problem, it's not possible via the delegates). Symphony is a lean, mean, fighting machine and we like to keep it that way.

### Task

Sometimes there are things Symphony related, such as documentation or reviewing new technologies, that don't require any actual commits to the codebase but just need to be 'done'. This tasks can usually be picked up by anybody who would like to complete them!

### Won't fix

From time to time there may be a Feature Request that doesn't quite fit with [The Tao of Symphony](http://getsymphony.com/learn/articles/view/the-tao-of-symphony/) or a Bug Report that's actually by design, or perhaps it's a bug in third party software. All the same, these are issues that we are not interested in implementing/resolving. We love Symphony for how lean and powerful it is, so we strive to keep it that way. 

## Difficulty

### 1 - Minor

The issue has been confirmed, whether it be bug or feature request, but is considered to be of low priority as it's only a minor inconvenience. Fixing this issue should be relatively simple and not risk breaking backwards compatibility. Unless this issue has been assigned to a user, you are free to take it and complete it! These issues are ones to look for if you're just starting out and would like to contribute more to Symphony.

### 2 - Nominal

The issue has been confirmed, whether it be bug or feature request, and is a relatively straightforward task. Fixing this issue may improve current behaviour or prevent an annoying bug from happening. Backwards compatibility will not be compromised.

### 3 - Major

The issue has been confirmed, whether it be bug or feature request, and represents an involved task that requires some knowledge of the Symphony codebase. While not always, fixing this issue may break backwards compatibility on a minor level (issues that can be resolved with the Updater), or will represent a significant improvement in existing behaviour.

Issues of this level will need to be mindful that their changes will not affect extension developers, and if they do, there is a migration path for the current release cycle.

### 4 - Critical

Fixing this issue/implementing this feature request is an very involved task that requires significant knowledge of the Symphony codebase to complete. It may require refactoring of current components, new classes or significantly changing existing behaviour. These issues will generally have owners and milestones and it is expected that upon completion the changes will be fully documented using PHPDoc/JSDoc or any other standalone documentation.

Critical bugs should be completed for the next release as the bug represents major broken functionality which provides a crippling experience for the majority of users, whilst critical feature requests should be left for major releases (`2.x`).

## Other tags

From time to time, similarly grouped issues will be assigned a tag help show the connection. Usually these tasks all have a common theme and involve the same contributors working towards a common goal (ie. Core Email API, UX-UI). Tagging these issues helps keep a history of changes for this subject and it's recommended that Working Groups be mindful of this.