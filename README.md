# Setup for testing cases in Playwright ->
- It is much simpler than jest and it is now modern+widely use.
- So first setup your codes and project then start the testing process from below->
- First install it by "npm i @playwright/test"
- Here is the doc url if you want (https://playwright.dev/docs/intro).
- Then you have to sutup the config file whose location in your project should be outside the src folder and inside the project and file name should be playwright.config.js.You can see the config file from the doc whose url is (https://playwright.dev/docs/test-configuration).In our case you can see the repo name as react-playwright-testing in my github id.
- After setting the config file make a new folder outside the src folder and inside the project name as tests and inside it screenshot.test.js and define the logic for test.
- then install one more dependency which will allow to see the screenshots in different different browsers for this type in terminal "npx playwright install".
- then run the test case by typing on terminal "npx playwright test".
- After it the screenshots will be added according to path what you had given and also based on different different devices.
Code for playwright.config.js
```
import { devices } from '@playwright/test';

export default {
    webServer: {
        command: 'npm run dev',
        port: 5173,
        reuseExistingServer: !process.env.CI,
    },
    projects: [
        {
            name: 'Desktop Chrome',
            use: { ...devices['Desktop Chrome'] },
        },
        {
            name: 'iPhone 11',
            use: { ...devices['iPhone 11'] },
        },
        {
            name: 'Pixel 5',
            use: { ...devices['Pixel 5'] },
        }

    ],
    use: {
        baseUrl: 'http://localhost:5173',
        screenshot: 'only-on-failure',
        trace: 'on-first-retry',
    }
}
```

tests/screenshot.test.js
```
import { test, expect } from '@playwright/test';


test('should render the button', async ( { page }) => {
    await page.goto('/'); // Go to the home page
    await page.waitForSelector('button'); // Wait for the button to be rendered
    // take a screenshot
    const screenshot = await page.screenshot({ path: `screenshots/ss-${page.viewportSize().width}.png` });

    await expect(page).toHaveScreenshot({ maxDiffPixels: 100 });
});
```

App.jsx ->
```
import { useState } from "react";
import Button from "./components/Button";

function App() {

  const [count, setCount] = useState(0);

  return (
    <div className="App">
      <p>Count: {count}</p>
      <Button
        onClick={() => setCount(count + 1)}
      >
        Increment
      </Button>
    </div>
  )
}

export default App;
```

- Also you can see the doc for making more test case like for particular element or like for different devices and like giveing logs and many more.You should read from doc (https://playwright.dev/docs/intro).
