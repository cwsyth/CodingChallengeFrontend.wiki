# App
`./src/App.tsx`

The App.tsx file serves as the main entry point for the application. It sets up the necessary providers and routes for the application, ensuring that different components are rendered based on the current URL path. It ensures that users and admins can navigate to different parts of the application securely and that the application is properly localized and authenticated.

Informations regarding [Wrappers](https://github.com/amplimindcc/frontend/wiki/Components#wrappers), [Providers](https://github.com/amplimindcc/frontend/wiki/Components#providers) and [Toast](https://github.com/amplimindcc/frontend/wiki/Services#toast).

_Questions regarding App component: [@cwsyth](https://github.com/cwsyth), [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# Login
`./src/pages/Login`

### Context Management
The useAuthenticatedContext hook is utilized to manage the authentication state across the application. This context provides two values:
* authenticated: Indicates if a user is currently authenticated. It is used for role based routing in the following section.
* setAuthenticated: A function to update the authenticated state.

### Role-Based Routing
Upon component mount, the useEffect hook triggers an asynchronous route, which uses `serviceHelper.routeBasedOnRole` to navigate the user to different routes based on their role (if signed in else stay on the page).

### Handling Login
The handleSubmit function includes a try-catch block to handle login attempts and displays the result inside the `Toaster`. The response status codes are managed as follows:
* **StatusCodes.OK**: Successful login and navigates to role-based routes
* **StatusCodes.FORBIDDEN**: Displays an error toast indicating invalid email or password
* **StatusCodes.TOO_MANY_REQUESTS**: Displays an error toast indicating too many login attempts
* **Default**: Handles other status codes with a generic error message
* **Catch Block**: For Network errors 

_Questions regarding Login page: [@cwsyth](https://github.com/cwsyth)_

<br/><br/>

# ProjectStart
`./src/pages/ProjectStart`

### Submission Status
Upon component mount, the useEffect hook triggers an asynchronous fetch for the submission status of the project. This status determines whether the project has expired, started, or is still in progress:
* **expired && !isStarted**: Stay on page and render welcome container
* **expired**: Display expired container
* **isStarted**: Route to commit page 

_Questions regarding ProjectStart page: [@cwsyth](https://github.com/cwsyth), [@samuelhertrich](https://github.com/samuelhertrich)_

<br/><br/>

# Admin
`./src/pages/Admin`

## Welcome
`./src/pages/Admin/components/AdminWelcome`
The Admin Welcome Page greets administrators with a personalized message confirming their login status and displaying their email address to ensure each admin has a clear and personalized confirmation of their successful login.

_Questions regarding Welcome page: [@samuelhertrich](https://github.com/samuelhertrich), [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

## Users
`./src/pages/Admin/components/Users`
The Users page displays the user management. It shows all existing users with their respective email address, status, admin status and their invite token expiration date in a AG Grid table and offers the functionality to reinvite users, delete them or add new users.

### Adding users
Adding a new user is achieved using the **_Add User_ form**. The new users email address in the input field is checked for validity using `/^[^\s@]+@[^\s@]+\.[^\s@]+$/` and an [Error](https://github.com/amplimindcc/frontend/wiki/Components#Error) is displayed if the email is invalid. The admin checkbox is used to specify if the new user should be a contestant or an admin. Clicking the **Add User** button asks for confirmation and sends a request to the backend. As soon as the backend returns a success the new user received an email containing his personal invite link and is rendered in the table.

### Deleting users
Deleting a user with the **Delete** button requests the backend to delete the user after confirming the action(ConfirmationModal). When the backend returns success, the table is updated and the entry for the deleted user is no longer displayed.

### Reinviting users
A custom cell renderer for a **Reinvite** button is conditionally rendered when `canBeReinvited` from the API is true for the user. Clicking this button sends a new invitation email to the corresponding users email address.

### ConfirmationModal
`./src/pages/Admin/components/ConfirmationModal`
The ConfirmationModal is shown whenever a user is added, deleted or reinvited. It features a close button, a message text and yes and no buttons. The message text is assembled based on the users email address, his admin status and the action performed on the user.

_Questions regarding User page: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

## Challenges
`./src/pages/Admin/components/Challenges`
The challenges page contains all the exercises that are deployed to the users. It shows the id, description and title of the challenge. It offers the functionality to set a challenge active or delete a challenge.

### Adding challenges
Challenges can be added by using the **_Add Challenge_ form**. The title can be added in an input field. The description can be edited inside a [TinyCME](https://www.tiny.cloud/tinymce/) instance. After checking whether the title or description are not empty the the **_Add Challenge_ button** becomes enabled and the challenge can be added to the challenge pool as initially inactive.

### Deleting challenges
Deleting a challenge with the **Delete** button requests the backend to delete the user. When the backend returns success, the table is updated and the entry for the deleted challenge is no longer displayed.

_Questions regarding Challenges page: [@Edgarianom1212](https://github.com/Edgarianom1212), [@cwsyth](https://github.com/cwsyth)_

<br/><br/>

## Submissions
`./src/pages/Admin/components/Submissions`

The submission page contains all the submissions that are made or initialized by the users. It shows the email of the user alongside the result, state, turn-in-date, expiration-date and ID. The result leads to the github repository of the user and is only visible if the state of the submission is set to _SUBMITTED_. If the state is set to _SUBMITTED_ the admin can set the the state to _REVIEWED_. It uses the [useInterval()](https://github.com/amplimindcc/frontend/wiki/Components#useInterval) hook for polling.

_Questions regarding Submissions page: [@Edgarianom1212](https://github.com/Edgarianom1212), [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# Commit
`./src/pages/Commit`

The Commit Page displays the project description and a form for submitting his submission.
It uses the custom form components [LocalizedFileInput](https://github.com/amplimindcc/frontend/wiki/Components#LocalizedFileInput) and [Error](https://github.com/amplimindcc/frontend/wiki/Components#Error)

### Expiration Status

Upon component mount, the useEffect hook triggers an asynchronous fetch for the submission status of the project. The status determines whether the project has expired, is already submitted or still in progress:

* **expired**: Display expired container
* **submissionStates is (SUBMITTED or REVIEWED)**: Redirection to [ProjectState](https://github.com/amplimindcc/frontend/wiki/Pages#projectstate)
* **Other**: Render the commit form.

### Fetch Project Information

After getting the expiration status, the useEffect hook triggers also an asynchronous fetch for getting the project information. The response status codes are managed as follows:

* **StatusCodes.OK**: Successful request containing the project details.
* **StatusCodes.NOT_FOUND**: Displays an error toast indicating that no project is assigned to current user.
* **StatusCodes.UNPROCESSABLE_ENTITY**: Displays an error toast indicating given email is not an email.
* **Catch Block**: For Network errors.

### Submission - Input Validation

During submission and before sending the information to backend the given information will be checked. The following cases will add the missing input to a string containing the error message displayed via `Toast`:

* **language input empty**: No input value for language.
* **version input empty**: No input value for version.
* **filePath input empty**: No file selected.
* **filePath not ending with .zip**: No valid file selected.

The file upload form field has its own custom errors. Note that these use a `key` consisting of the `locale` context and a unique string. This is done so every key is unique and React is forced to refresh all form error messages on language change. 

### Submission - Handling Commit

The handleSubmit function includes a try-catch block to handle login attempts and displays the result inside the `Toaster`. The response status codes are managed as follows:

* **StatusCodes.OK**: Successful request and navigates to [ProjectState](https://github.com/amplimindcc/frontend/wiki/Pages#projectstate) page.
* **StatusCodes.FORBIDDEN**: Displays an error toast indicating a zip file that is too large when decompressed or detection of a zip bomb.
* **StatusCodes.CONFLICT**: Displays an error toast indicating an already submitted project.
* **StatusCodes.GONE**: Displays an error toast indicating an expired submission.
* **StatusCodes.REQUEST_TOO_LONG**: Displays an error toast indicating a too large zip file.
* **StatusCodes.UNPROCESSABLE_ENTITY**: Displays an error toast indicating a containing README.md file.
* **StatusCodes.SERVICE_UNAVAILABLE**: Displays an error toast indicating there is a problem with the server configuration. This might occur due to the GitHub PAT token not being properly set in the backends GitHubApiClientConfig.kt.
* **Default**: Handles other status codes with a generic error message
* **Catch Block**: For Network errors.

_Questions regarding Commit page: [@ImpyKid](https://github.com/ImpyKid), [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# Logout
`./src/pages/Logout`

This page is reached by clicking ones username in the [Navigation](https://github.com/amplimindcc/frontend/wiki/Components#navigation) component. It provides a single **Logout** button that is used to end the current session by using SpringBoots default logout endpoint.

_Questions regarding Logout page: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# ProjectState
`./src/pages/ProjectState`

This page is displayed after the user has submitted his challenge. If the user is still in `INIT` or `IN_IMPLEMENTATION` state he will be redirected to the according pages. Otherwise he will be shown a message that his Project is in review or has been reviewed. If theres a linter result available, he will be shown a collapsible (`<summary`) with his linting result. This uses the `<code>` tag to use the Browsers default monospace font and the `<pre>` tag to display the linters result string from the backend with the correct formatting.

_Questions regarding ProjectState page: [@samuelhertrich](https://github.com/samuelhertrich), [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# ResetPassword
`./src/pages/ResetPassword`

After getting a email with reset password hyperlink containing the token the user can set a new password. While input the new password, the requirements must be fullfilled (like special characters, length, etc.). The two input fields for password input have to be equal. About checking the strength of a password, please see [Password Service](https://github.com/amplimindcc/frontend/wiki/Services#password).

### Handling Change Password

The handleSubmit function includes a try-catch block to handle the password request and displays the result inside the `Toaster`. The response status codes are managed as follows:

* **StatusCodes.OK**: Successful request and navigates to [Login](https://github.com/amplimindcc/frontend/wiki/Pages#login) page.
* **StatusCodes.BAD_REQUEST**: Displays an error toast indicating a not valid token.
* **StatusCodes.FORBIDDEN**: Displays an error toast indicating a expired token.
* **StatusCodes.CONFLICT**: Displays an error toast indicating an already used token.
* **StatusCodes.PRECONDITION_FAILED**: Displays an error toast indicating a given password with not fulfilled requirements.
* **Internal conflict with token**: Displays an error toast while setting new password.
* **Catch Block**: For Network errors.

_Questions regarding ResetPassword page: [@ImpyKid](https://github.com/ImpyKid), [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# ResetPasswordRequest
`./src/pages/ResetPasswordRequest`

This page is reached in the [Login](https://github.com/amplimindcc/frontend/wiki/Pages#login) page clicking on "forgot password?" (language may differ) hyperlink. It provides a input for submit the email address, a button for sumbit the request and a cancel button for redirect back to [Login](https://github.com/amplimindcc/frontend/wiki/Pages#login).

### Handling Change Password Request

The handleSubmit function includes a try-catch block to handle the password request and displays the result inside the `Toaster`. The response status codes are managed as follows:

* **StatusCodes.OK**: Successful request and navigates to [Login](https://github.com/amplimindcc/frontend/wiki/Pages#login) page.
* **StatusCodes.UNPROCESSABLE_ENTITY**: Displays an error toast indicating a not valid email address.
* **StatusCodes.NOT_FOUND**: Displays an error toast indicating a not existant user.
* **Catch Block**: For Network errors.

_Questions regarding ResetPassword page: [@ImpyKid](https://github.com/ImpyKid)_

<br/><br/>

# Invite
`./src/pages/Invite`
On page load the provided token in the url is checked on validity. If the token is invalid the user will forwarded to the login page. On successful register the user will be forwarded to the project start page.

_Questions regarding Invite component: [@cwsyth](https://github.com/cwsyth)_