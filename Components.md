# Wrappers

### ContentWrapper
`./src/components/ContentWrapper`

* for consistent styling and layout

_Questions regarding ContentWrapper component: [@samuelhertrich](https://github.com/samuelhertrich), [@cwsyth](https://github.com/cwsyth)_

<br/><br/>

### Context
`./src/components/Context`

Houses all Context providers used in the project to make state management more efficient and consistent.
- AGGridLocaleContext stores a key value map with the grid locale
- AuthenticatedContext stores a boolean with the users authentication status
- AuthorizedContext stores a boolean with the users authorization status
- LocaleContext stores a string with a two letter locale _(e.g. `'de'` or `'en'`)_

Every context component features a useContext.ts that can be imported by any component to use the Context.

_Questions regarding Context components: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

### UserAuthWrapper
`./src/components/UserAuthWrapper`

* ensures user authentication
* blocks and reroutes users to login page if not authenticated
* reroutes admins to the admin page if trying to access user pages

_Questions regarding UserAuthWrapper component: [@cwsyth](https://github.com/cwsyth)_

<br/><br/>

### AdminAuthWrapper
`./src/components/AdminAuthWrapper`

* ensures admin authentication
* blocks and reroutes users to login page if not authenticated

_Questions regarding AdminAuthWrapper component: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# Providers
### LangProvider
`./src/components/LangProvider`

* context provider for the i18next locale and the AG Grid locale
* makes the API call and sets the contexts initially
* ensures consistent states across the site
* every child component has access to the provided contexts

_Questions regarding LangProvider component: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

### AuthProvider
`./src/components/AuthProvider`

* context provider for the authenticated context (=valid user) and authorized context (=valid admin)
* makes the API call and sets the contexts initially
* ensures consistent states across the site
* every child component has access to the provided contexts

_Questions regarding AuthProvider component: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

# Custom Components

## Button
`./src/components/Button`

A custom button component that features disabled, loading and text props.

_Questions regarding Error component: [@cwsyth](https://github.com/cwsyth)_

<br/><br/>

## Navigation
`./src/components/ContentWrapper/Navigation`

The navigation component provides the navigation for the admin _(only visible to admin users)_. Furthermore it displays the current users email address as a link to the logout page and the `LanguageSelector`

_Questions regarding Navigation component: [@samuelhertrich](https://github.com/samuelhertrich), [@MysterionAutotronic](https://github.com/MysterionAutotronic), [@cwsyth](https://github.com/cwsyth), [@ImpyKid](https://github.com/ImpyKid)_

<br/><br/>

## Footer
`./src/components/ContentWrapper/Footer`

The footer shows links to the [amplimind page](https://amplimind.io/), the [imprint](https://amplimind.io/impressum/) and the [GitHub organization](https://github.com/amplimindcc) as well as a license text.

_Questions regarding Footer component: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

## Error
`./src/components/Error`

Is used to show error messages on forms with red text.

_Questions regarding Error component: [@cwsyth](https://github.com/cwsyth)_

<br/><br/>

## Language Selector
`./src/components/LanguageSelector`

The LanguageSelector component implements a dropdown menu to set the applications language. It updates the LocaleContext and therefore needs to be wrapped in `LangProvider`

_Questions regarding LanguageSelector component: [@ImpyKid](https://github.com/ImpyKid), [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

## Layout
`./src/components/Layout`

Adds formatting to pages and wraps them with the background.

_Questions regarding Layout component: [@cwsyth](https://github.com/cwsyth), [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

## Loader
`./src/components/Loader`

Shows a loader spinner.

_Questions regarding Loader component: [@cwsyth](https://github.com/cwsyth)_

<br/><br/>

## LoaderPage
`./src/components/LoaderPage`

Shows a page with a loader spinner.

_Questions regarding LoaderPage component: [@cwsyth](https://github.com/cwsyth)_

<br/><br/>

## Modal
`./src/components/Modal`

The Modal component is a customizable HTML dialog, that features a optional close body, and a custom body. It also features closing on pressing `Esc`. A polyfill is used to ensure compatibility with the testing environment and older browsers.

_Questions regarding Footer component: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

## PasswordStrengthMeter
`./src/components/PasswordStrengthMeter`

The PasswordStrengthMeter component shows a password strength meter using [zxcvbn](https://www.npmjs.com/package/zxcvbn). It features the levels weak, fair, good and strong. It requires the **zxcvbn score** to be passed as a param.

_Questions regarding Footer component: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

## LocalizedFileInput
`./src/pages/Commit/components`

The localized file input component is a custom HTML `<input type="file" />` component that supports dynamic localization with i18next. It features a `onChange` prop that takes the usual `onChange()` callback, an `accept` prop that is used as in `<input type="file" accept="file_type" />` to specify the file type and a `id` prop that is used as in `<input type="file" id="id" />` to pass a **REQUIRED** and **UNIQUE** CSS id.

_Questions regarding Footer component: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>

## Challenges
`./src/pages/Admin/components/Challenges`

The editor used inside `Challenges.tsx` is TinyMCE. In this case it is the selfhosted version which has been setup according to the [docs](https://www.tiny.cloud/docs/tinymce/latest/react-pm-host/). Furthermore the `postinstall.js` script has been added to the `npm run dev` and `npm run build` commands in order ensure an editor copy exists for every development environment since it was ignored in `.gitignore`.

_Questions regarding Editor: [@cwsyth](https://github.com/cwsyth)_

<br/><br/>

# Hooks

## useInterval
This is a custom hook similar to the [experimental react `useInterval()` hook](https://usehooks.com/useinterval). It is used like a useEffect, requires a callback function and a number (**delay** in milliseconds) as well as an _optional_ **pause** state as params. The callback function provided is executed every **delay** milliseconds as long as the **pause** state is false.

_Questions regarding useInterval hook: [@MysterionAutotronic](https://github.com/MysterionAutotronic)_

<br/><br/>