front
Frontend Routes
Our components are organized as follows:

**Root**

    **App**

      _NavBar_

         (main component goes here)

      _Footer_

The following routes, defined in App, will render components between NavBar and Footer.

**/login**

SessionForm

**/logout**

SessionForm

**/signup**

UserForm

**/questions**

QuestionIndex

**/users/:userId**

ProfileComponent

QuestionIndex

**/questions/new**

QuestionForm

**/question/:questionId**

QuestionShow

**/question/:questionId/edit**

QuestionForm