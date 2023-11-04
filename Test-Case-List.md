# Test Case List
✅ = Automated Test Case implemented
## **Functional Testing:**

### **Authentication Section:**

#### 1. **Login User:** 
* should login when entering hardcoded testuser credentials and stayed logged in after page reload
* should NOT login when entering un-registered credentials
* should display error labels when leaving required inputs empty or on validation errors

[(tests code)](https://github.com/gbowne1/reactsocialnetwork/blob/main/e2e/cypress/e2e/ui/login.cy.js)

#### 2. **Register User:** 
* should register a new user when entering valid data, then login with those credentials and stayed logged in after page reload
* should NOT register a new user when entering already existing credentials

[(tests code)](https://github.com/gbowne1/reactsocialnetwork/blob/main/e2e/cypress/e2e/ui/login.cy.js)