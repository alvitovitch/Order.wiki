# Frontend Routes
* `/`
    *  `Splash`
         * `navBar`
         * `splashView`
* ` /signup `
    * `SessionForm`
* ` /login `
    * `SessionForm`
* ` /users/:userId`
    * `Profile Component`
* `/servers/:serverId`
    * `sideNavBar`
        * `homeButton`
        * `serverIndex`
            * `serverIndexItem`
    * `serverShow`
    * `ServerComponent`
    * `serverCategoryIndex`
        * `categoryIndexItem`
            * `channelIndex `
                 * `channelIndexItem`
* `/servers/:serverId/:channelId`
    * `serverShow`
        * `ServerComponent`
        * `serverCategoryIndex`
            * `categoryIndexItem`
                * `channelIndex `
                     * `channelIndexItem`
    * `channelShowPage`
        * `messageIndex`
            * `messageIndexItem`
        * ```messageForm```
* ```/servers/new```
    * ```ServerForm```
