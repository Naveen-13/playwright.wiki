Welcome to the playwright wiki!

    const {test, expect} = require('@playwright/test');
This is used to initiate the fixtures used to access the various method

### Basic syntax of test:
    test('Testcase', async ({page})=> 
    {
    await page.goto("https://www.google.co.in/");
    await expect(page).toHaveTitle("Goofgle");
    });

## Different Useful Methods in Playwright

    .title() //used to get the title name
    .fill()  //used to fill the input text
    .locator("") //to enter the locator, we can use both CSS and Xpath
    .click() //to perform the click
    .textContent()  //to get the text of an element
    .toContainText('Incorrect')  //to check whether the element contains the desired text or not
    await expect(page.locator("[style*='block']")).toContainText('Incorrect')

### Handling the array:
    const titles = await page.locator('.card-body b').allTextContents(); // to get all the elements
    console.log(titles); 

    console.log(await page.locator("//h4[@class='card-title']/a").first().textContent());
    console.log(await page.locator("//h4[@class='card-title']/a").nth(1).textContent());
    console.log(await page.locator("//h4[@class='card-title']/a").last().textContent());

### Synchronization
    await page.waitForLoadState('networkidle'); // it will wait till all API's are loaded
    await page.locator('.card-body b').first().waitFor(); //dont give list of webElemnts in this 

### dropdown, Radio button
    //Handling the static dropdown
    const dropdown = page.locator('select.form-control');
    await dropdown.selectOption('consult');
    //handling radio buttons
    await page.locator('.checkmark').last().click(); //we can use last, first, nth() as per the usage
    await page.locator('okayBtn').click();
    console.log(await page.locator('.checkmark').last().isChecked()); //.ischecked() returns the boolean value
    await expect(page.locator('.checkmark').last()).toBeChecked(); //this is assertion for checkbox

    await page.locator('#terms').click();
    await expect(page.locator('#terms')).toBeChecked();

    //there is not method to check that button is unchecked so we use ischecked 
    wait page.locator('#terms').uncheck();
    expect(await page.locator('#terms').isChecked()).toBeFalsy();
    await page.pause();

    //validate the attribute and its value
    const blinkLink = page.locator("a[href*='documents']");
    await expect(blinkLink).toHaveAttribute('class','blinkingText');
    //await page.pause();

### Handling the Child Window
    test("Handling the new Page", async ({browser})=>{
    const context = await browser.newContext();
    const page = await context.newPage();
    await page.goto("https://rahulshettyacademy.com/loginpagePractise/");
    const [newPage] = await Promise.all(
    [
        context.waitForEvent('page'),
        page.locator("[href*='documents-request']").click()
    ]
    )
    const text = await newPage.locator(".red").textContent()
    console.log(text);
    const email= text.split("@")[1].split(" ")[0];
    console.log(email)
    //now enter the above mail to first page
    })

### Playwright in-build CSS Selector
    await page.locator("text=Checkout").click();
    //below is based on filtering of tag
    const bool = await page.locator("h3:has-text('ADIDAS ORIGINAL')").isVisible();