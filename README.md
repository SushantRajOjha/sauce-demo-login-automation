# SauceDemo Login Automation

## Objective
Automate three login scenarios on SauceDemo.

## Tools
- Java 17+
- Maven
- Selenium WebDriver
- TestNG
- Google Chrome

## Test cases
1. Standard user logs in successfully.
2. Locked-out user is rejected with an error.
3. Wrong password is rejected with an error.

## Run
From the project root:
mvn clean test

## Reports
See target/surefire-reports/.

## Notes
Uses public practice credentials displayed on SauceDemo.
No live Shramii system is accessed.




















<<<<<<< HEAD
# Sauce Demo login tests (Playwright)

Requires Node.js (current LTS).

    npm install
    npx playwright install chromium
    npm test

Covers: standard_user login, locked_out_user refused, wrong password refused.
=======
# sauce-demo-login-automation
>>>>>>> 7950be26de45566b72762f7e394adb0309997f32
