## Installation Steps

npm i -D @playwright/test allure-playwright

Now run the test case

npx playwright test --grep @web --reporter=line,allure-playwright

npx allure generate ./allure-results --clean

npx allure open ./allure-report