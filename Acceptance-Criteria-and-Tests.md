## Story 1 Criteria
### Acceptance Criteria:
1. Credentials given
### Acceptance Tests
* Criteria 1
    * Given I am logging in, when I give the correct credentials, then I successfully log in.
    * Given I am logging in, when I give the incorrect credentials, I am prompted that it is wrong and asked to try again.
    * Given I am logging in, when I give credentials that are not in the system, I am prompted that the credentials given are not in the system.

## Story 2 Criteria
### Acceptance Criteria:
1. Provide valid information
### Acceptance Tests
* Criteria 1
    * Given I am creating an account, when I pass in valid information (Username password, and email), then  a new account is created.
    * Given I am creating an account, when I pass in invalid information, then I am prompted to provide valid information.

## Story 3 Criteria
### Acceptance Criteria:
1. User already has data stored in account.
### Acceptance Tests
* Criteria 1
    * Given that I am logged, when data is already available, then I can see my data.
    * Given that I am logged in, when data is not already available, then I am asked put data in the system.

## Story 4 Criteria
### Acceptance Criteria:
1.  A category that does not exist is created.
### Acceptance Tests
* Criteria 1
    * Given that I am adding a new category, when I enter in a name that does not already exist and the value that is greater than $0, then the new category is created.
    * Given that I am adding a new category, when I enter a name that already exists or a value that is less than or equal to $0, then the new category is invalid and not created.

## Story 5 Criteria
### Acceptance Criteria:
1. User is able to add new inflow with name and amount
### Acceptance Tests
* Criteria 1
    * Given I am logged into my account, when I add a new inflow with the fields out correctly, then the new inflow is added to the current balance.
    * Given I am logged into my account, when I try to add a new inflow with an amount less than or equal to zero, then i am prompted with an error message and new inflow is not added.
    * Given I am logged into my account, when I try to add a new inflow without a name, then I am prompted with an error message and new inflow is not added.

## Story 6 Criteria
### Acceptance Criteria:
1. Be able to pick a specific budget and add inflow to it.
### Acceptance Tests
* Criteria 1
    * Given that I am logged into my account, when i pick a specific budget, then I can add inflow to that budget.
    * Given that I am logged into my account, when I don’t pick a budget, then my overall balance is updated.

## Story 7 Criteria
### Acceptance Criteria:
1. User has different categories so they can allocate their funds.
2. User has to put the amount of money they are allocating to a category.
### Acceptance Tests
* Criteria 1
    * Given that I am logged into my account, when I allocate money to an existing category, then the funds are successfully allocated.
    * Given that I am logged into my account, when I attempt to allocate money to a non existing category, then I cannot successfully allocate those funds 
* Criteria 2
    * Given that I am logged in, when I allocate money with an amount greater than zero to a budget category, then that budget category amount increases.
    * Given that I am logged in, when I attempt to allocate money with an amount less than or equal to zero, then the money is not successfully allocated.

## Story 8 Criteria
### Acceptance Criteria:
1. User adds a new outflow and can see the new budget.
### Acceptance Tests
* Criteria 1
    * Given that I am logged in, when I add a new outflow and it is less than a penny, then the outflow will not be added.
    * Given that I am logged in, when I add the new outflow and it is greater than zero, then the new balance is updated.

## Story 9 Criteria
### Acceptance Criteria:
1. I can transfer money between categories
### Acceptance Tests
* Criteria 1
    * Given that I am transferring funds between categories, when I transfer an amount that is greater than $0 and does not exceed the first categories amount, then the amount successfully transfers.
    * Given that I am transferring funds between categories, when I transfer an invalid amount, then the funds do not transfer.

## Story 10 Criteria
### Acceptance Criteria:
1. User can budget money offline.
### Acceptance Tests
* Criteria 1
    * Given that I want to budget offline, when I am logged in, then I can access the data.
    * Given that I want to budget offline, when I am not logged in, then I cannot access the data. 
    * Given that I want to budget offline, when there is no existing data, then it will prompt me to add data.

## Story 11 Criteria
### Acceptance Criteria:
1. User can sync their account across multiple devices so they can budget their money
### Acceptance Tests
* Criteria 1
    * Given that I am logged in, when I want to sync my account, then I can sync my account across multiple devices.
    * Given that I am not logged in, when I want to sync my account, then I cannot sync my account.

## Story 12 Criteria
### Acceptance Criteria:
1. User can delete any inflow item
### Acceptance Tests
* Criteria 1
    * Given I am logged in, when I delete an inflow item, then it is removed from the current balance.
    * Given I that I am not logged in, when I want to delete an inflow, then I cannot delete that outflow

## Story 13 Criteria
### Acceptance Criteria:
1. User can edit any inflow item
### Acceptance Tests
* Criteria 1
    * Given that I am editing an inflow item, when I give/change the amount and it is greater than $0 and has a valid name, then the edit is applied.
    * Given that I am editing an inflow item, when I give/change the amount so that it not greater than $0 or the name is invalid, then the change are not applied.

## Story 14 Criteria
### Acceptance Criteria:
1. User can delete an outflow
### Acceptance Tests
* Criteria 1
    * Given I am logged in, when I want to delete an outflow, then I can delete it from my account
    * Given I that I am not logged in, when I want to delete an outflow, then I cannot delete that outflow

## Story 15 Criteria
### Acceptance Criteria:
1. If outflow for an item is increased current balance and budget is updated accordingly
2. If outflow for an item is decreased current balance and budget is updated accordingly

### Acceptance Tests
* Criteria 1
    * Given that I am editing an outflow, when I increase outflow for item, then balance and budget is decreased
    * Given that I am editing an outflow, when I give an invalid number, then no changes are applied 
* Criteria 2
    * Given that I am editing an outflow, when I decrease outflow for an item, then balance and budget is increased
    * Given that I am editing an outflow, when I give an invalid number, then no changes are applied

## Story 16 Criteria
### Acceptance Criteria: 
1. Valid name given.

### Acceptance Tests
* Criteria 1
    * Given I am editing a category, when I give it a valid name that is not already used, the category’s name is changed.
    * Given I am editing a category, when I give it a invalid name or one that is already used, the category’s name is not changed.

## Story 17 Criteria
### Acceptance Criteria:
1. Select a category to delete

### Acceptance Tests
* Criteria 1
    * Given I am viewing the categories, when I select to delete one of the categories, the selected category is deleted and the leftover funds is added to the unallocated.

## Story 18 Criteria
### Acceptance Criteria:
1. Schedule a valid inflow/outflow

### Acceptance Tests
* Criteria 1
    * Given I am scheduling a recurring inflow/outflow, when I give a valid inflow/outflow, a day of the week and the time it occurs, the event is scheduled.
    * Given I am scheduling a recurring inflow/outflow, when I give an invalid inflow/outflow, a day of the week and the time it occurs, the event is scheduled.
