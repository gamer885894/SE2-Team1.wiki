# Content

* [Log in](https://github.com/gamer885894/SE2-Team1/wiki/Use-Cases/#log-in)


# Flows

## Locally Loading Data

### Preconditions
*User is on a device that can connect to the internet.

### Basic Flow
1. User gets on the login page
2. User logs in
3. The data is loaded onto device

### Alternative Flow
**1A1.** The user is not connected to the internet
1. User tries to get to the login page
2. The user is prompted to connect to the internet

**3A1.** There is no data to be loaded
1. The user cannot load the data
2. The user is prompted to add data

## Cloud Based Loading Data

### Preconditions
* The user is connected to the internet
* The user logs in
* The data is loaded

### Basic Flow
1. The user logs in

### Alternative Flow 
**1A1.** The user is not connected to the internet
1. User tries to get to the login page 
2. The user is prompted to connect to the internet

**1A1.** There is no data to be loaded
1. The user cannot load the data
2. The user is prompted to add data

## Syncing Data

### Preconditions 
* The user is connected to the internet
* The user is logs in
* The data is loaded

### Basic Flow
1. The user logs in

### Alternative Flow
**1A1.** The user is not connected to the internet
1. The user tries to get to the login page
2. The user is prompted to connect to the internet

**1A1.** There is no data to sync
1. The user cannot sync the data
2. The user is prompted to add data

## Log in

### Preconditions
* User is in the app.
* User is not logged in.

### Basic Flow
1. Puts in credentials
2. Clicks login button
3. Account Overview shows

### Alternative Flows
**1A1.** The user gives incorrect credentials.
1. Puts in incorrect credentials
2. Clicks login button
3. Prompt stating login failed shows
4. Login view shows

**1A2.** The user is not in the system.
1. Inputs a user that is not in the system
2. Clicks login button
3. Prompt showing login failed shows
4. Login view shows

## View Account Transactions

### Preconditions
* User is logged in
* User is in the Overview view 

### Basic Flow
1. User clicks Account button
2. The Account view is shown

## Delete Category

### Preconditions
* User is logged in
* User is in the Overview view

### Basic Flow 
1. User clicks drop down tab on category
2. The user selects delete
3. The user is prompted are you sure you want to delete this category
4. The user pushes the button saying yes
5. The category is deleted

### Alternative Flows 
**3A1.** The User clicks the delete button
1. The user clicks the cancel button to cancel deleting the category

## Create Category

### Preconditions 
* User is logged in
* User is in the Overview view

### Basic Flow
1. User clicks create new category button
2. Then the user puts in the required information to create a category
3. The user will click the create button for the category

### Alternative Flow
**2A1.** The user does not put in the required information
1. A prompt will say that so,e required information is missing
2. The user will put in the required information that was missing
3. Then it will allow the user to create the category

## Rename Category

### Preconditions 
* User is logged in
* User is in the Overview view

### Basic Flow
1. User clicks drop down tab on category
2. The user selects edit
3. The user inputs a name
4. The user clicks update 
5. The category is updated with that name

### Alternative Flow
**3A1.** The user inputs a name that is already used
1. A prompt starting that the name is already used is shown
2. The edit view is shown
3. Restart at 3 of basic flow

**3A2.** The user cancels the edit
1. There are no updates made
2. The Overview view is shown

## Make Inflow

### Preconditions
* The user is logged in
* User is in the Overview view

### Basic Flow
1. User clicks the inflow button
2. The user inputs the required information
3. The user clicks button to create inflow

### Alternative Flow
**2A1.** The user does not input all of the required information
1. A prompt stating that some required information is missing
2. The edit view is shown
3. The user can now click the create flow button

**3A1.** The user clicks the cancel button
1. The user gets to end of the edit view
2. The user clicks the cancel button
3. The user is brought back to the Overview view

## Make Outflow

### Preconditions 
* The user is logged in
* user is in the Overview view

### Basic Flow
1. User clicks the outflow button
2. The user inputs the required information
3. The user clicks button to create outflow

### Alternative Flow
**2A1.** The user does not input all of the required information
1. A prompt stating that some required information is missing 
2. The edit view is shown
3. The user can now click the create flow button

**3A1.** The user clicks the cancel button
1. The user gets to end of the edit view 
2. The user clicks the cancel button
3. The user is brought back to the Overview view

