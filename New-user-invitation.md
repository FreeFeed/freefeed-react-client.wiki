**:construction: THIS IS A DRAFT. WORK IN PROGRESS.**

**The Goal**

Provide each existing user an ability to invite new people to join the service.

**High-level Requirements**

- An existing User should be able to invite a new User to register an account.
- A new User should be able to pass an automatic registration procedure, using an invitation code (link) from existing User.
- The System should periodically reset amount of available invitation codes for each User to a fixed number.
- If a User didn't spent all invites during a period, overall amount should not grow over this fixed number.
- The System should track invitations.

**User perspective**

- Authenticated users should see a new section in the side bar.
- This section should contain:
  - A short text telling about availability to invite new people (an excerpt from a detailed blog post, with "Read more" link to the original announcement).
  - A number of currently available invites.
  - A link to the invitation form.
- After feature launch, invitation section should be positioned on the top of the sidebar to acquire user attention. In a few days it should be moved to a permanent location, below Groups section.

Presumable content and in-page position for the invitation section (for a general idea of scale, there is a blue dotted rectangle, denoting desktop browser viewport for ~13" screen size):

![Alt text](https://monosnap.com/file/Kh0q6tMH6tpEz2Flz9SRscSCQIEF78.png)

**Invitation workflow**

- "Invite" link from the sidebar should follow to the invitation form.
- Invitation form should contain text input for the email address, and submit button.
- After the user submit an email address, there should be and explicit notification, saying the invite was sent.
- After sending an invite, the user should be possible to send another one, unless the limit is exceeded.
- If the invites limit is exceeded, the form should go to inactive state.
- Inactive form should inform user about the exceeded invitation limit.
- Email should be validated on form submit ([expected behaviour example](http://jqueryvalidation.org/files/demo/)).

![Alt text](https://monosnap.com/file/HFj7xD0ZCaZioNNmdsqWqq2UkPpGut.png)

Inactive form state:

![Alt text](https://monosnap.com/file/ThwrVQA4yVyzXp3D6pn4rGnA2VBvt4.png)

**Invitations history**

- After a User sends their first invite, "Invited users" section should appear on the invitation page (the section should not appear unless there are no sent invitations).
- This section should display invitation records in chronological order.
- Each record should contain the following fields:
  - Invitation date (short format; year should be displayed only if this is not the current year).
  - Invited user email address.
  - Registration status (Pending or Registered).
  - User name for registered users, linked to the personal feed.
  - "Send again" link for not-accepted invitations.
  - "Recall" link for the case if User change their mind.

![Alt text](https://monosnap.com/file/3kuOcg593vlXmSnklbXw2qeRdiUVER.png)

**Recalling an invitation**


**New user registration workflow**

Guest perspective

- Invitation code delivery
- Registration workflow
- Email confirmation is automatic


Forgot password workflow
