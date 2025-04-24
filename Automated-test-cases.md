# Automated frontend test cases.

### HU001.
Functionality | Type of Test | Justification
--|--|--
Show option to start KYC verification (HU001) | UI/E2E | Ensure users can see and click the verification button.

#### Automated testing code `kycVerification.test.js`
```
import { Builder, By, until } from "selenium-webdriver";

(async function verifyKYCButton() {
  let driver = await new Builder().forBrowser("chrome").build();

  try {
    // Navegar a la URL inicial
    await driver.get("https://pagui-kyc.vercel.app");

    // Esperar a que el botón esté presente
    const startButton = await driver.wait(
      until.elementLocated(By.css("button[aria-label='Next']")),
      5000 // Esperar hasta 5 segundos
    );

    // Verificar que el botón sea visible
    const isDisplayed = await startButton.isDisplayed();
    console.log("Start Verification button is visible:", isDisplayed);

    // Hacer clic en el botón
    await startButton.click();

    // Depurar la URL actual después de hacer clic
    const currentUrl = await driver.getCurrentUrl();
    console.log("Current URL after clicking the button:", currentUrl);

    // Verificar que la URL cambie al siguiente paso
    await driver.wait(until.urlContains("/terms"), 10000); // Aumentar tiempo de espera
    console.log("Redirection to KYC step 1 successful!");
  } catch (error) {
    console.error("Test failed:", error);
  } finally {
    await driver.quit();
  }
})();

```
#### Test output.
Error process.

![image](https://github.com/user-attachments/assets/3db67847-b888-4056-a8a7-e1b70bbc91f3)

Success process.

![image](https://github.com/user-attachments/assets/ddbf5aa9-a1b0-4ccf-b48f-a67bc4cdfdf0)

----
Functionality | Type of Test | Justification
--|--|--
Behavior when the page fails to load (HU001) | E2E/UI | Validate that an error message like 404 is displayed.

#### Automated testing code `ErrorPageverification.test.js`
```
import { Builder, By, until } from "selenium-webdriver";

(async function verifyErrorPage() {
  let driver = await new Builder().forBrowser("chrome").build();

  try {
    // Navegar a una página inexistente
    await driver.get("https://pagui-kyc.vercel.app/non-existent-page");

    // Esperar a que el mensaje de error esté presente
    const errorMessage = await driver.wait(
      until.elementLocated(By.css("h1.text-3xl.text-primary.font-bold")), // Selector actualizado
      5000
    );

    // Verificar el texto del mensaje de error
    const text = await errorMessage.getText();
    console.log("Error message displayed:", text);

    // Validar que el texto sea "ERROR 404"
    if (text !== "ERROR 404") {
      throw new Error(`Unexpected error message: ${text}`);
    }
  } catch (error) {
    console.error("Test failed:", error);
  } finally {
    await driver.quit();
  }
})();

```
#### Test output.
Error process.

![image](https://github.com/user-attachments/assets/ae95c362-4445-4d3a-9a15-e156fa7449ee)

Success process.

![image](https://github.com/user-attachments/assets/d8959cd4-daff-424e-977c-3e7d9f27291f)
---
Functionality | Type of Test | Justification
--|--|--
Responsive desing on mobile devices (HU001, HU002) | UI | Ensure UI elements adapt properly to mobile screens.

### Automated testing code `ResponsiveDesignVerification.test.js`
```
import { Builder, By } from "selenium-webdriver";
import chrome from "selenium-webdriver/chrome.js";

(async function verifyResponsiveDesign() {
  let driver = await new Builder()
    .forBrowser("chrome")
    .setChromeOptions(new chrome.Options().windowSize({ width: 375, height: 812 })) // Tamaño de iPhone X
    .build();

  try {
    await driver.get("https://pagui-kyc.vercel.app");

    // Verificar si el texto principal es visible
    const mainText = await driver.findElement(By.css("h1.text-2xl"));
    const isDisplayed = await mainText.isDisplayed();
    console.log("Main text is visible on mobile:", isDisplayed);

    // Verificar el contenido del texto
    const textContent = await mainText.getText();
    console.log("Main text content:", textContent);

    // Normalizar texto para comparación
    const normalizeText = (text) =>
      text.normalize("NFD").replace(/[\u0300-\u036f]/g, "").toLowerCase();

    if (normalizeText(textContent) !== normalizeText("Bienvenido a la Experiencia Pagüi")) {
      throw new Error(`Unexpected main text content: ${textContent}`);
    }
  } catch (error) {
    console.error("Test failed:", error);
  } finally {
    await driver.quit();
  }
})();
```
#### Test output.
Error process.

![image](https://github.com/user-attachments/assets/bb7c0238-7f72-40c2-80d1-949c45f4b5b9)

Success process.

![image](https://github.com/user-attachments/assets/ac28cfeb-fc15-4a94-801d-11d6de5eaa48)

---
## HU002
Functionality | Type of Test | Justification
--|--|--
Accept terms and conditions (HU002) | E2E | Validate the full flow from display to acceptance.

#### Automated testing code `AcceptTermsCondi.test.js`
```
import { Builder, By, until } from "selenium-webdriver";

// Accept terms and conditions (HU002)
(async function verifyAcceptTerms() {
  let driver = await new Builder().forBrowser("chrome").build();

  try {
    await driver.get("https://pagui-kyc.vercel.app/terms");

    // Simular desplazamiento al final de los términos
    const termsContent = await driver.findElement(By.css("a[aria-label='Read all terms first']"));
    await driver.executeScript("arguments[0].scrollIntoView(true);", termsContent);

    // Esperar un momento para que el botón se habilite
    await driver.sleep(1000);

    // Esperar a que el botón "Aceptar" esté presente
    const acceptButton = await driver.wait(
      until.elementLocated(By.css("button[aria-label='Accept']")),
      10000 // Aumentar tiempo de espera
    );

    // Verificar si el botón está habilitado
    const isEnabled = await acceptButton.isEnabled();
    console.log("Accept button is enabled:", isEnabled);

    if (!isEnabled) {
      throw new Error("Accept button is disabled. Ensure all terms are read before enabling.");
    }

    // Hacer clic en el botón "Aceptar"
    await acceptButton.click();

    // Verificar la redirección
    await driver.wait(until.urlContains("/next-step"), 5000);
    console.log("Redirection to the next step successful!");
  } catch (error) {
    console.error("Test failed:", error);
  } finally {
    await driver.quit();
  }
})();
```
#### Test output.
Error process.

![image](https://github.com/user-attachments/assets/8843d182-2e4b-4aa1-9db6-308b3f418a3f)

Succes proces.

![image](https://github.com/user-attachments/assets/b6c3f303-e163-4e0d-9c6a-2331da331c87)

---
Functionality | Type of Test | Justification
--|--|--
Disable "Accept" button until terms are read (HU002) | UI | Check UI logic (scroll requirement and button state).

#### Automated testing code ``
#### Test output.
Error process.
Success process.
---
## HU005
Functionality | Type of Test | Justification
--|--|--
Handle redirection failure from Didit (HU005) | E2E | Ensure that errores are clearly shows and the user can retry.

#### Automated testing code `HandleRedirectionDidit.test.js`
```
import { Builder, By, until } from "selenium-webdriver";

// Handle redirection failure from Didit (HU005)
(async function handleRedirectionFailureFromDidit() {
  let driver = await new Builder().forBrowser("chrome").build();

  try {
    await driver.get("https://pagui-kyc.vercel.app/didit-failure");

    // Esperar a que el mensaje de error esté presente
    const errorMessage = await driver.wait(
      until.elementLocated(By.css("h1.text-3xl.text-primary.font-bold")),
      5000
    );

    // Obtener el texto del mensaje de error
    const text = await errorMessage.getText();
    console.log("Error message displayed:", text);

    // Validar el mensaje de error
    if (!text.includes("ERROR 404")) {
      throw new Error(`Unexpected error message: ${text}`);
    }

    // Esperar a que el botón "Back" esté presente
    const backButton = await driver.wait(
      until.elementLocated(By.css("button[aria-label='Back']")),
      5000
    );

    // Verificar si el botón "Back" está visible
    const isDisplayed = await backButton.isDisplayed();
    console.log("Back button is visible:", isDisplayed);

    // Hacer clic en el botón "Back"
    await backButton.click();
    console.log("Back button clicked successfully!");
  } catch (error) {
    console.error("Test failed:", error);
  } finally {
    await driver.quit();
  }
})();

```
#### Test output.
Error process.

![image](https://github.com/user-attachments/assets/a85d5bc5-c622-4845-8a75-2099fc7d76d9)

Success process.

![image](https://github.com/user-attachments/assets/fdb2bdbf-c921-43f8-8e5f-e4ef687838ea)

---
Functionality | Type of Test | Justification
--|--|--
Stop process after failed Didit verification (HU005) | E2E/UI | Inform user of failure and provide options to retry or contact support.

#### Automated testing code ``
#### Test output.
Error process.
Success process.

---
## HU006
Functionality | Type of Test | Justification
--|--|--
Display collected after failed Didit verification (HU006) | E2E/UI | Ensure the data from TusDatos.co is correctly shows to the user.

#### Automated testing code `CollectedData.test.js`
```
import { Builder, By, until } from "selenium-webdriver";

// Display error message and back button after failed Didit verification (HU006)
(async function displayErrorMessageAndBackButton() {
  let driver = await new Builder().forBrowser("chrome").build();

  try {
    await driver.get("https://pagui-kyc.vercel.app/didit-failure");

    // Esperar a que el mensaje de error esté presente
    const errorMessage = await driver.wait(
      until.elementLocated(By.css("h1.text-3xl.text-primary.font-bold")),
      5000
    );

    // Obtener el texto del mensaje de error
    const errorText = await errorMessage.getText();
    console.log("Error message displayed:", errorText);

    // Validar el mensaje de error
    if (!errorText.includes("ERROR 404")) {
      throw new Error(`Unexpected error message: ${errorText}`);
    }

    // Esperar a que el botón "Back" esté presente
    const backButton = await driver.wait(
      until.elementLocated(By.css("button[aria-label='Back']")),
      5000
    );

    // Verificar si el botón "Back" está visible
    const isDisplayed = await backButton.isDisplayed();
    console.log("Back button is visible:", isDisplayed);

    // Hacer clic en el botón "Back"
    await backButton.click();
    console.log("Back button clicked successfully!");
  } catch (error) {
    console.error("Test failed:", error);
  } finally {
    await driver.quit();
  }
})();

```
#### Test output.
Error process.

![image](https://github.com/user-attachments/assets/cb6818b1-bcf1-4c33-9a9f-b09916b9a263)

Success process.

![image](https://github.com/user-attachments/assets/452b8123-11ca-429d-9f30-82a3967bc06c)

---
Functionality | Type of Test | Justification
--|--|--
Allow user to give feedback on collected data (HU006) | Integration/E2E | Confirm feedback is captured and processed correctly by the user.

#### Automated testing code ``
#### Test output.
Error process.
Success process.

---
## HU0011
Functionality | Type of Test | Justification
--|--|--
Show contact option after rejection (HU0011) | UI/E2E | Ensure users can contact support if verification fails.

#### Automated testing code `ContactOptionVerification.test.js`
```
import { Builder, By, until } from "selenium-webdriver";

// Show contact option after rejection (HU0011)
(async function verifyContactOptionAfterRejection() {
  let driver = await new Builder().forBrowser("chrome").build();

  try {
    await driver.get("https://pagui-kyc.vercel.app/rejected");

    // Esperar a que el botón "Back" esté presente
    const backButton = await driver.wait(
      until.elementLocated(By.css("button[aria-label='Back']")),
      5000
    );

    // Verificar si el botón "Back" está visible
    const isDisplayed = await backButton.isDisplayed();
    console.log("Back button is visible:", isDisplayed);

    // Hacer clic en el botón "Back"
    await backButton.click();
    console.log("Back button clicked successfully!");
  } catch (error) {
    console.error("Test failed:", error);
  } finally {
    await driver.quit();
  }
})();

```
#### Test output.
Error process.

![image](https://github.com/user-attachments/assets/06279e4a-226d-414b-9249-d4fe6645a731)

Success process.

![image](https://github.com/user-attachments/assets/d24525e1-525b-472d-a44d-2cddfaa60589)

---
## HU0013
Functionality | Type of Test | Justification
--|--|--
Button to return to the main page after verification (HU0013) | UI/E2E | Check visibility and funcionality of the return button.

#### Automated testing code `ReturnHome.test.js`
```
import { Builder, By, until } from "selenium-webdriver";

// Button to return to the main page after verification (HU0013)
(async function verifyReturnToHomeButton() {
  let driver = await new Builder().forBrowser("chrome").build();

  try {
    await driver.get("https://pagui-kyc.vercel.app/verified");

    // Esperar a que el botón "Back" esté presente
    const backButton = await driver.wait(
      until.elementLocated(By.css("button[aria-label='Back']")),
      5000
    );

    // Verificar si el botón "Back" está visible
    const isDisplayed = await backButton.isDisplayed();
    console.log("Back button is visible:", isDisplayed);

    // Hacer clic en el botón "Back"
    await backButton.click();

    // Verificar la redirección a la página principal
    await driver.wait(until.urlIs("https://pagui-kyc.vercel.app/"), 5000);
    console.log("Successfully returned to the home page!");
  } catch (error) {
    console.error("Test failed:", error);
  } finally {
    await driver.quit();
  }
})();

```
#### Test output.
Error process.

![image](https://github.com/user-attachments/assets/d4561eea-6404-4fe4-8b77-e032ed7e8b97)

Success process.

![image](https://github.com/user-attachments/assets/2ad8afae-4ef4-4019-929b-0ec9b00653ba)

---
### Documented Strategy
Functionality | Type of Test | Justification
--|--|--
Redirect to Didit after accepting terms (HU003) | Integration/ E2E | Validate the connection between frontend and Didit.
Handle error or timeout during redirection (HU003) | E2E | Ensure a clear error message is shows if the redirection fails.
Receive response from Didit `approved/rejected` (HU004) | Integration | Validate that the system correctly interprets external responses.
Show collected data to the user (HU007) | E2E/UI | Verify that users can view and confir or report errores in their data.
Store encrypted data after verification (HU0012) | unit/Backend | Test encryption logic and secure storage.
