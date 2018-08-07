# Frontend Routes

Our components are organized as follows:

* `Root`
  * `App`
     * `NavBar` 
     * `Stories Feed` - The following routes, defined in App, will render components between NavBar and Footer.

*`/`
  * Splash
* `/login`
  * SessionForm
* `/signup`
  * SessionForm
* `/newsfeed`
  * StoryIndex
    * StoryIndexItem
* `/users/:userId`
  * ProfileComponent
  * ClapContainer
  * StoryIndex
    * StoryIndexItem
* `/stories/new`
  * StoryForm
* `/stories/:storyId`
  * StoryShow
* `/stories/:storyId/edit`
  * StoryForm