## Functional Component Hierarchy
* `Root`
  * `App`
     * `NavBar`
     * `Main`
     * `Footer`

## NavBar
* `NavBar`
  * Components: 
     * `SessionButtonsContainer` + `SessionsButton`
        * State: `session`

_***N.B. All other components will be rendered inside Main (NavBar and Footer remain static on each page)***_

## Session
* `SessionFormContainer` + `SessionForm`
   * State: `errors.login`

---INSERT WIREFRAME---
