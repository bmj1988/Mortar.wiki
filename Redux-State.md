The Redux state for Mortar currently consists of 3 slices: 

 ### Session State
 On successful login to the site, the Redux state is loaded with the user's information. For as long as the user's XSRF token remains valid, redux can dispatch a thunk to obtain the current user's information, and this information is supplied to the redux store to serve any number of purposes. These include but are not limited to: providing details to the account panel, populating the Manage Spots page with only the current user's spots, making sure a user cannot access forbidden functionality (leaving reviews on their own spots, leaving multiple reviews). This is accomplished with a restoreUser thunk which the App component dispatches every time it (the app component which wraps the entire site) re-renders, based on a useState function which provides a boolean (userFetched) which, when false, triggers the dispatch. Upon dispatching, the boolean is set to true and the dispatch is only sent if something causes this state to be reset.

The Session state also handles the Create User functionality, which creates a new account and sets the user's status to logged in.

Other than this, the Session state only governs login/logout.

 ### Spot State

Spot State is used to populate any spot information needed and is the most widely used slice of state in the application. Spot State pulls information for all spots, singular spots in specific, and all spots filtered by owner id (to prevent access of certain forbidden functionality). The actual store is continually refreshed with different spots to cater to what the user needs, however in the case of a particular spot, its more detailed route GET '/spots/:id', only overwrites the store at the key of the spot's id.

 ### Review State

Review state supplies reviews for spots or users, depending on the feature being used. When looking at a spot in detail, its reviews are displayed underneath the description in their own individual components. When selecting a new spot, the reviews slice of state is rewritten entirely with the reviews from the new spot. When a user selects 'Manage Reviews' from the account dropdown, this populates the state with all that user's reviews and those are displayed on a Manage Reviews page. The individual reviews all possess a Delete button, no matter where they are rendered, for the user that made the review. This is used by cross referencing the current user with the user Id of the user who posted the review.

