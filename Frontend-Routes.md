#Frontend Routes

Components are organized as follows:

* `Root`
  * `App`
    * `SideBarContainer`
      * `SideBar`
    * (main component goes here)

The following routes, defined in App, will render components after SideBar:
* `/`
  * `Splash`
* `/login`
  * `LoginFormContainer`
    * `LoginForm`
* `/signup`
  * `SignupFormContainer`
    * `SignupForm` - JoinHousehold or CreateHousehold
* `/chores`
  * `ChoresContainer`
    * `Chores`
      * `YourChores`
      * `AllHouseholdChores`
      * `ChoresForm`
* `/events`
  * `EventsContainer`
    * `Events`
      * `UpcomingEvents`
      * `EventForm`
* `/bills`
  * `BillsContainer`
    * `Bills`
      * `YourBill`
      * `AllHouseholdBills`
      * `BillForm`
* `/settings`
  * `SettingsContainer`
    * `Settings`

