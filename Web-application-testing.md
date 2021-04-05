## Web application testing


1. Test Scenario: User Register & Login
Test cases:
    1. User registers with valid information
        result: Registration successfully done and user login automatically
    2. User registers with missing fields
        result: Error message shows up and not allowing the user to register
    3. User registers multiple times with the same information
        result: User successfully registers and login automatically
    4. User enters valid username and password
        result: user cannot login
    5. User enters invalid username and password
        result: user cannot login
        
2. Test Scenario: Homepage interactions
Test cases:
    1. User presses "logout" button
        result: A 404 error occurs because the URL was not found
    2. User presses "Play" button
        result: homepage directs the user to the quizpage
    3. User presses "Top scores" button
        result: homepage directs the user to the high scores page with the top 5 scores with their usernames shown next to their score
        
3. Test Scenario: Quizpage interactions
Test cases
    1. User presses the choice prefix or the upper level of the choice container
        result: choice is not pressed due to size of the prefix
    2. User presses text or the lower level of the choice container
        result: the choice is pressed succefully and the question moves to the next one
        
4. Test Scenario: Endpage interactions
Test cases
    1. User presses the "Save" button without entering a username
        result: cannot be pressed until the user enters a username
    2. User enters a username and saves it by pressing the "Save" button
        result: the username and score are saved and the user will be directed to the homepage
    3. User presses the "Play Again" button
        result: the user will be directed to the quizpage to play again
    4. User presses the "Go Home" button
        result: the user will be directed to the homepgae
        
