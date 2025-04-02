## Installation Steps

npm i -D @playwright/test allure-playwright

Now run the test case

npx playwright test --grep @web --reporter=line,allure-playwright

allure generate ./allure-results --clean

allure open ./allure-report