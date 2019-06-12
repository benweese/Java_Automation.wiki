## `import org.junit.Assert;`

This is pretty much all the JUnit I use. Assert. We need it so our test can fail or pass but in the end we don't need anything more. Recruiters will ask you if you know JUnit when all you use is this. I don't know why they ask but they do and the person who should be unit testing is the developer not the QA.

### `Assert.assertEquals(url, driver.getCurrentUrl());`
All this does is compare 2 things and passes of they are equal. In this case it looks at a variable that is set as a string and compares it to the current URL we are on.

### `Assert.assertTrue(button.isDisplayed());`
This Assert just checks if the statement inside is true. The code above looks a WebElement button and sees if it is displayed.

### `Assert.assertNotNull(driver.findElement(comPOM.capAnswer).getAttribute("value"));`
This makes sure that the value of a text box is not null. The Assert it self just checks if the thing is null.