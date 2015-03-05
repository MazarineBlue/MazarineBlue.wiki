By now you probably already have written your first script. The scrips will become unmaintainable if you follow the way the script are setup in [[Writing your first script]]. On this page we'll write an automated test script using a specified script for manual testing. But we'll structure it so that it will be easy to write, review and revise by using a abstraction level.

# Test script
Lets say where testing a simple banking website. The clients will be able to deposit, withdraw and transfer money. And edit there profile, check there balance and history. A script that tests this may look like the 
following.

| User case ID | Scenario ID | Test Scenario
|--------------|-------------|----------------------------------------------------
| UC01         | TS01        | Validate the account manipulation functionality
| UC02         | TS02        | Validate the money deposit, withdraws and transfers

| Testcase ID | Test Step          | Expected
|-------------|--------------------|------------
| TC02.01     | Create account A   | The account was created and only the account number and name are shown.
| TC02.02     | Create account B   | The account was created and only the account number and name are shown.
| TC02.03     | Login to account A | The account dashboard is opened and shows the account number and name in the top.
| TC02.04     | Deposit 200 coins  | An message indicates 200 coins has been deposited.
| TC02.05     | Deposit 300 coins  | An message indicates 300 coins has been deposited.
| TC02.06     | Check balance      | An message indicates the balance is 500 coins.
| TC02.07     | Transfer 100 coins to account B | An message indicates 100 coins where transferred to account B.
| TC02.08     | Check balance      | An message indicates the balance is 400 coins.
| TC02.09     | Logout and login to account B | The account dashboard is opened and shows the account number 
| TC02.10     | Check balance      | An message indicates the balance is 100 coins.
| TC02.11     | Logout             | The login page is shown.

# Converting
## Abstraction level
Each of these test steps requires several fields to be filled and buttons to be pushed. If we where to write without using an abstraction, like the way it's done in [[Writing your first script]], then our script would quickly unreadable. And even the author himself may have difficulty reading it in the future. So we'll fix this by introducing an abstraction level. The abstraction level should tell the story of the testcase. The goal is that our target audience is able to understand on a high-level what happens without the need for documentation. 

I found that an top-down approach has significant advantages over a bottom-up approach. Using the top-down approach you start with the test scenario and break that up in individuals steps. If you have an test script than this is already done for you, but you may still need to rewrite it a bit. Following up on our test script, you may end up with something like the following:

|                       |                          |           |
|-----------------------|--------------------------|-----------|
| Data Driven suite     | **Website**              |           |
| **Setup**             |                          |           |
| Open browser          | Main browser             | $Platform |
| Select browser        | Main browser             |           |
| Load URL              | http://www.bank.com/     |           |
|                       |                          |           |
| **Teardown**          |                          |           |
| Close browser         | Main browser             |           |
|                       |                          |           |
| **Testcase**          | **Account Manipulation** |           |
|                       |                          |           |
| **Testcase**          | **Money Manipulation**   |           |
| Create account        | Smith                    | secret1   |
| Create account        | Anderson                 | secret2   |
| Login                 | Smith                    | secret1   |
| Deposit               | 200                      |           |
| Deposit               | 300                      |           |
| Check balance         | 500                      |           |
| Transfer              | Anderson                 | 100       |
| Check balance         | 400                      |           |
| Logout                |                          |           |
| Login                 | Anderson                 | secret2   |
| Check balance         | 100                      |           |
| Logout                |                          |           |
| End data driven suite |                          |           |

## Detailed level
This is a script that is written for the computer, but still understandable for humans. Notice also that some instructions are used multiple time. Remember that the goal is to make a script that is understandable for human. When you need to make a choice between removing duplication or a clear understandable with some duplication, then always go for the latter. The next step is to implement each instruction we have used as procedures. They may look something like this:

|                        |                    |                 |          |
|------------------------|--------------------|-----------------|----------|
| Procedure              | **Create account** | Username        | Password |
| Type                   | wizard.username    | $Username       |          |
| Type                   | wizard.password    | $Password       |          |
| Click                  | wizard.submit      |                 |          |
| End procedure          |                    |                 |          |
|                        |                    |                 |          |
| Procedure              | **Login**          | Username        | Password |
| Type                   | login.username     | $Username       |          |
| Type                   | login.password     | $Password       |          |
| Click                  | login.submit       |                 |          |
| End procedure          |                    |                 |          |
|                        |                    |                 |          |
| Procedure              | **Logout**         |                 |          |
| Click                  | main.logout        |                 |          |
| End procedure          |                    |                 |          |
|                        |                    |                 |          |
| Procedure              | **Deposit**        | Amount          |          |
| Click                  | main.deposit       |                 |          |
| Type                   | deposit.amount     | $Amount         |          |
| Click                  | deposit.submit     |                 |          |
| End procedure          |                    |                 |          |
|                        |                    |                 |          |
| Procedure              | **Check balance**  | Amount          |          |
| Click                  | main.balance       |                 |          |
| Validate element value | balance.value      | ^${Amount}\\\\$ |          |
| Click                  | balance.ok         |                 |          |
| End procedure          |                    |                 |          |
|                        |                    |                 |          |
| Procedure              | **Transfer**       | Account         | Amount   |
| Click                  | main.transfer      |                 |          |
| Type                   | transfer.account   | $Amount         |          |
| Type                   | transfer.amount    | $Amount         |          |
| Click                  | transfer.submit    |                 |          |
| End procedure          |                    |                 |          |

The procedure name provides context. It tells the reader that a account is being created, a deposit is made or money is transferred to another account. As a result the detailed instructions are a lot more understandable than if they where hard copied in the test case we wrote before. In addition the line count is reduced because we have six procedures that are reused.

## Heuristics
- C1: Inappropriate infomation
- Testcases and procedures larger than 10 or max 20 lines indicates an problem in your abstraction layer.
- 
- Wat zijn blokken?

# Convention
There are a couple conventions that you can follow when writing a script. Some are intuitively understood and violating them may cause the reader to be confused. While others are part of a learning curve and are understood by experienced users.

- Comments: use dark gray font color and italic formatting
- Wrong: use red font color
- Correct: use green font color
