# Frontend Routes
* `/`
    *  `Splash`
         * `navBar`
         * `splashView`
* ` /signup `
    * `SessionForm`
* ` /login `
    * `SessionForm`
* `/servers/:serverId`
    * `sideNavBar`
        * `homeButton`
        * `serverIndex`
            * `serverIndexItem`
     * `serverNavBar`
        * `categoryIndexItem`
            * `channelIndex `
                 * `channelIndexItem`
    * `ServerComponent`
        * `channelShowPage`
        * `messageIndex`
            * `messageIndexItem`
        * `messageForm`
        * `memberIndex`
            * `memberIndexItem`
   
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

- Access to settings will be via a user modal accessible on every page
- Each Server Show page is the same as the Server's first channel show page