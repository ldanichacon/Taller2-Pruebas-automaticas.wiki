# PlayWright vs Puppeteer!
## Ventajas
* Mientras Puppeteer solo funciona para Chrome o chronium, PlayWright funciona para todos los browsers en su versión headless. En su versión normal funciona para chronium, webkit y firefox.
* Hay una funcionalidad que permite esperar por conexión a la red y otros eventos.
* Intenta ser _cloud-native_. Se refiere a poder tener aislado los _BrowserContext_, que pueden ser creados localmente, o proveídos como servicio.
## Desventajas
* Aún no está desplegado oficialmente. Tiene su versión para recibir feedback.

|  | Cypress | Protractor | Puppeteer | PlayWright |
|-------------|------------|------------|------------|------------|
| Interfaz gráfica | Sí | No | No | No |
| Generador de configuración | Sí | Sí (Con angular CLI) | No |	No |
| Locators para AngularJS | No | Sí | No | Su Turno |
| Integración con Test frameworks | No, interno (sintaxis jasmine) | Jasmine, Mocha, Cucumber | Principalmente todos | Principalmente todos |
| Sistemas operativos |	Mac, Linux | Mac, Linux, Windows | Mac, Linux, Windows | Mac, Linux, Windows |
| Grabación de pruebas | Sí | No | No | No |
| Selenium backend | No | Sí | No | No |
| Time-traveling | Sí |	No | No | No |
