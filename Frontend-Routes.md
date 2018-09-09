# Frontend Routes

Our components are organized as follows: 
* `Root`
    * `App`
        * `NavBar`
        * (Main Component goes here)
        * `Footer`

The following routes, defined within `App`, will render between `Navbar` and `Footer`.
* `/`
    * `SessionForm`
    * `InfoScreen`
* `/signup`
    * `SignUpForm`
* `/dashboard`
    * `BillForm`
    * `UserShow`
        * `UserBalance`
        * `BillsIndex`
            * `BillItem`
    * `SideBar`
        * `FriendsIndex`
             * `FriendsItem`
        * `FriendsForm`
* `/friends/:friendId`
    * `BillForm`
    * `UserShow`
        * `BillsIndex`
             * `BillItem`
                * `CommentIndex`
                * `CommentForm`
* `/activity`
    * `RecentActivity`
         * `BillsIndex`
             * `BillItem`
         * `CommentsIndex`
             * `BillItem`
* `/all`
    * `BillsIndex`
        * `BillItem`
            * `BillShow`
                * `CommentIndex`
                * `CommentForm`