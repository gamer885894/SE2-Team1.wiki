# Content

* [Log in](https://github.com/gamer885894/SE2-Team1/wiki/Use-Cases/#log-in)


# Flows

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