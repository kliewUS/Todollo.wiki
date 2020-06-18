Our components are organized in this order.
* `Root`
  * `App`
    * `NavBar`
    * (Main component goes here)

The following routes, defined in `App`, will render components after `NavBar`.

* `/`
  * `Splash`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

*  `/boards`
   * `BoardIndex`
     * `BoardIndexItem`
   * `BoardForm`

*  `/boards/:id`
   * `BoardShow`
     * `ListIndex`
       * `ListIndexItem`
         * `CardIndex`
           * `CardIndexItem`
         * `CardForm`
     * `ListForm`

*  `/cards/:id`
   * `CardShow`
       * `CommentIndex`
       * `CommentForm`  