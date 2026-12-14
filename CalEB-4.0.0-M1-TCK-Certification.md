### Compatibility Certification Request for CalEB 4.0.0-M1 (Jakarta Enterprise Beans 4.0 Lite)

- [x] Organization Name ("Organization") and, if applicable, URL:  
  Thihup (https://github.com/Thihup)
- [x] Product Name, Version and download URL (if applicable):  
  [CalEB 4.0.0-M1](https://github.com/Thihup/caleb/releases/tag/v4.0.0-M1)
- [x] Specification Name, Version and download URL:  
  [Jakarta Enterprise Beans 4.0 (Lite)](https://jakarta.ee/specifications/enterprise-beans/4.0/)
- [x] TCK Version, digital SHA-256 fingerprint and download URL:  
  [Jakarta EE Platform TCK 11.0.3](https://download.eclipse.org/jakartaee/platform/11/jakartaeetck-11.0.3.zip) (Maven artifacts `jakarta.tck:ejb30:11.0.3`, `jakarta.tck:ejb32:11.0.3`, `jakarta.tck:signaturevalidation:11.0.3`, `@Tag("web")` EJB Lite suite)  
  SHA-256: `2d2ab66ea37fbc6b0958a8921c094e46e21f41dbf6397e6ea8a07757f6aa8b7d`
- [x] Public URL of TCK Results Summary:  
  https://github.com/Thihup/caleb/wiki/CalEB-4.0.0-M1-TCK-Certification
- [x] Any Additional Specification Certification Requirements:  
  None
- [x] Java runtime used to run the implementation:
  - openjdk version "17.0.21.1" 2026-11-17 - OpenJDK Runtime Environment Temurin-17.0.21.1+2 (build 17.0.21.1+2)
  - openjdk version "21.0.13.1" 2026-11-17 LTS - OpenJDK Runtime Environment Temurin-21.0.13.1+2 (build 21.0.13.1+2-LTS)
  - openjdk version "25.0.5.1" 2026-11-17 LTS - OpenJDK Runtime Environment Temurin-25.0.5.1+2 (build 25.0.5.1+2-LTS)
- [x] Summary of the information for the certification environment:  
  Ubuntu 26.04.1 LTS (GitHub Actions Runner `ubuntu-latest`), Weld SE 5.1.3.Final, H2 2.3.232, Hibernate ORM 7.0.0.Final
- [x] By checking this box I acknowledge that the Organization I represent accepts the terms of the [EFTL](https://www.eclipse.org/legal/tck.php).
- [x] By checking this box I attest that all TCK requirements have been met, including any compatibility rules.

### Test results:

#### Jakarta Enterprise Beans 4.0 Lite TCK (`ejb30.lite.*` & `ejb32.lite.timer.*`, `@Tag("web")`, all 4 vehicles)
- **openjdk version "17.0.21.1"**: Tests run: 2216, Failures: 0, Errors: 0, Skipped: 0 | Signature Test (`jakarta.ejb.sig`): Passed (0 failures)
- **openjdk version "21.0.13.1"**: Tests run: 2216, Failures: 0, Errors: 0, Skipped: 0 | Signature Test (`jakarta.ejb.sig`): Passed (0 failures)
- **openjdk version "25.0.5.1"**: Tests run: 2216, Failures: 0, Errors: 0, Skipped: 0 | Signature Test (`jakarta.ejb.sig`): Passed (0 failures)