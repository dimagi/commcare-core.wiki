# CommCare Session

CommCare applications are structured around a user beginning at some home state and eventually filling out an XForm. The configuration files define the choices that a user can make in between these points, in the form of static menus the user can choose (commands) from and dynamic lists of other entities (datum).

CommCare keeps track of a user's progress through the application in the form of a Session object. The Session maintains a list of the user's choices, and can be used to determine what the next interactive component should be. Navigating through the application it should be possible to largely define the user's state as a result of this session. 

A Session's lifecycle persists until either the user completes a form, and it is processed and saved, or until the user abandons it manually, at which point they will return to the home state and can begin a new session.

## Session Stacks 

### Primer

As of CommCare 2.9, CommCare's behavior has been extended to allow for more control over a user's workflow. When forms are completed, the user can now be directed to different parts of their application, like the form menu for a newly created case or a different form about the same case.

In order to support these workflows a CommCare Session keeps track of a stack of different "frames". Each frame consists of the data associated with proceeding through the app, although only one is live at a time. When a form is completed, the configuration may create one or more frames to push onto the stack before the current frame terminates. When the current frame terminates, if there is a frame on the stack, it is popped from the stack and becomes the current session for the user. 

### Note on Usage

Directing the user through the application using the session stack should be undertaken carefully and minimally. **Consistency** is incredibly important in software, and if the user cannot predict where various actions will take them, it can make an application very difficult and unpleasant to use.

It is currently impossible (see data sources below) to build a stack frame directly from a form's contents. One reason for this is that this can create scenarios where the user is unable to recover the state that they ended up in in any other way. Session navigation should *help* the user by removing redundant navigation, not supplant the users ability to enter data or navigate through the application on their own.

### Data Sources

Session operations can only reference information that is global to the application at the time they are executed (after the form is processed). Since form data is only accessible during form entry (and not afterwards), Session Stacks can only be constructed/manipulated based on data that is persisted through cases, or other global models.

### Conditional Creation

Session frames can be created or manipulated conditionally. This is helpful when it is only useful to navigate a user to another location if, say, a case was actually created by a registration form. 

Example:

* User selects a create form. One of the datums loaded into the CommCare session is a new random case ID
* User completes a create form
* After the form is completed, there is a stack frame creation step. Before it is executed, the system checks to see whether there is a case in the current environment with the ID created. If so, the frame (containing a followup form form) is pushed onto the stack. Otherwise, no frame is pushed.

Similarly, stack frames can be created with an ID. The stack can only contain one frame with a given id at a time, and requests to generate new frames will be ignored. This can be helpful when multiple forms which are possibly part of the same workflow can all end up pushing the same followup onto the stack. Only the first request will actually be pushed, so the user is not mistakenly directed to enter the same form multiple times.

Example:

* The user is filling out a form, upon completion, two frames are created and pushed to the stack.
* The first frame has no ID, and is only executed if the case does not have a flag that denotes that it has been triaged.
* The second frame has an ID (**bloodwork**), and is executed any time the user has a bloodwork panel followup form entered more than 2 months ago. 
* The first frame is popped and becomes live.
* The user fills out the triage form. The triage form can be entered at any time, and *also* tries to create a frame with the ID (**bloodwork**) based on the same criteria as the first form.
* Since there is already a **bloodwork** frame on the stack, the create is ignored.
* The **bloodwork** frame is popped and the user enters the form once.
* Afterwards the stack is empty and the user is directed home.

### Stack Lifecycles

The stack is cleared of all session frames if the user navigates home. Additionally, in order to prevent workflows from becoming bewildering, the session stack can be cleared under certain circumstances. 

When a frame is popped off the stack and becomes the current session, a snapshot of that frame is saved if there remain more frames on the stack. If at any point a new frame is created, or if the live frame is finishing, the live frame compares its current state to that snapshot. If the two are incompatible (IE: the live frame does not contain all of the steps in order from the snapshot), the stack frame is cleared along with the snapshot. 

Example:
* Registration form is completed -> A demographics form and a referral form for the new case **A** are placed onto the stack.
* The demographics form is popped from the stack and becomes the current session. The form is shown to the user. The current frame snapshot is set to the demographics form for case **A**.
* The user navigates backwards, and selects a different case **B**, and fills out their demographics form.
* Upon completing the form, a new frame is created to be placed on the stack (sending the user to a form select screen for case **B**. The live frame is compared against its snapshot. Since there is a step in the snapshot (Selecting case **A**) which is different from the live frame (Selecting case **B**), the stack is cleared and the snapshot is removed.
* The stack is now empty. The new frame (containing a form for case **B**) is placed on it.

Without the stack clearing, the user would be very bewilderingly directed back to the original referral form for the first case. 
