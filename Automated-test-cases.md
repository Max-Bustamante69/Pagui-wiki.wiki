# Automated frontend test cases.

Functionality | Type of Test | Justification
--|--|--
Handle redirection failure from Didit (HU005) | E2E | Ensure that errores are clearly shows and the user can retry.
Stop process after failed Didit verification (HU005) | E2E/UI | Inform user of failure and provide options to retry or contact support.
Display collected after failed Didit verification (HU006) | E2E/UI | Ensure the data from TusDatos.co is correctly shows to the user.
Allow user to give feedback on collected data (HU006) | Integration/E2E | Confirm feedback is captured and processed correctly by the user.
Show contact option after rejection (HU0011) | UI/E2E | Ensure users can contact support if verification fails.
utton to return to the main page after verification (HU0013) | UI/E2E | Check visibility and funcionality of the return button.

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
![image](https://github.com/user-attachments/assets/ac28cfeb-fc15-4a94-801d-11d6de5eaa48)

---
## HU002
Functionality | Type of Test | Justification
--|--|--
Accept terms and conditions (HU002) | E2E | Validate the full flow from display to acceptance.

#### Automated testing code ``
#### Test output.
---
Functionality | Type of Test | Justification
--|--|--
Disable "Accept" button until terms are read (HU002) | UI | Check UI logic (scroll requirement and button state).

#### Automated testing code ``
#### Test output.
---
## HU005
---
### Documented Strategy
Functionality | Type of Test | Justification
--|--|--
Redirect to Didit after accepting terms (HU003) | Integration/ E2E | Validate the connection between frontend and Didit.
Handle error or timeout during redirection (HU003) | E2E | Ensure a clear error message is shows if the redirection fails.
Receive response from Didit `approved/rejected` (HU004) | Integration | Validate that the system correctly interprets external responses.
Show collected data to the user (HU007) | E2E/UI | Verify that users can view and confir or report errores in their data.
Store encrypted data after verification (HU0012) | unit/Backend | Test encryption logic and secure storage.
