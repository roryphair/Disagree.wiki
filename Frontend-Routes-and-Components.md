Our components are organized as follows:

* `Root`
   * `App`
      * (main component goes here)

The following routes, defined in `App`, will render the main component and the components nested inside of that.

* `/`
   * `Splash`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/channels`
  * `/servers`
     * `ServersIndex`
        * `ChannelsIndex`
           * `ChannelChats`
  * `/messages`
     * `/dmIndex`
        * `dms`