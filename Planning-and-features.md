# SkyLite UX
## The open-source family manager

### Frontend  
* Responsive UI written React, Angular, Vue, etc
    * Action bar/navigation bar
        * User selectable location (left, right, bottom)
        * Icons visible or removed based on user permissions
    * Themes 
        * Light and dark mode
        * Manually set or auto based on light sensor or time of day
        * Optional custom themes
        * Including seasonal themes set manually or auto based on date
    * Screensaver
        * Adjustable timeout and/or schedule 
        * Stopped via a touch, motion, or camera sensor
        * Turn off screen or use images from local storage, Google photos, Immich, etc
    * Calendar view
        * Filter events by family members
        * Toggle view to month, week, day/timeline, etc
        * Optional time and weather
        * Add, edit, manage events (PIN/account controls)
    * To do/chore view
        * User specific to do and chore lists
        * Add, edit, manage list items (PIN/account controls)
        * Optional encouragement animations 
        * Optional rewards system (earn a star when all chores complete)
    * Shopping list view
        * Multiple named lists
        * Add, edit, manage list items (PIN/account controls)
        * Optional headers/labels
    * Meal planner view
        * Add, edit, manage meals (PIN/account controls) 
        * View recipe 
    * Optional web views
        * Example: Home Assistant dashboard, floorplan, etc
    * Settings/administration view
        * Locked behind a PIN and/or user account controls

### Backend  
* Install as a Progressive Web App (PWA)
* API
     * Allowing for integration with other projects such as Home Assistant, Mealie, Tandoor, Grocy, etc
* Database
     * SQLite, MySQL, etc
* Integrations
     * Mealie/Tandoor
         * Sync meal plan
         * View recipe
     * Mealie/Grocy
         * Sync shopping lists
     * Immich/Google Photos
         * Photos for screensaver
* iCal and CalDAV support
* AI
    * Add API key/credentials to use
    * Add event or list via photo
* User accounts
    * Individual user colors
    * Automatic kiosk account for displays
        * Requires administrator pin to access restricted features
        * Only available on LAN for increased security
    * Permissions
        * Administrator privilege
            * Access to all settings/features
            * PIN required in kiosk account 
        * Allowed to log in
        * Can edit/add
            * Calendar events
            * To do/chores
            * Shopping list items
            * Meal plan
        * Can access optional web views

### Documentation  
* Readme
   * Detail what SkyLite is, what it is not, and why it exists
   * Screenshots/gifs of UI
   * Detail installation/deployment
   * Detail development/contributing 
* FAQ
* Build tutorial 
   * BoM
   * How to build wall mounted display 
