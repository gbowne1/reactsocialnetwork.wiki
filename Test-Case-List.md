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

### **Cookie Modal Section:**

#### 1. **Cookie Modal:** 
* should display cookie modal, close it when clicking 'Accept Necessary' and not display again after page reload
* should display cookie modal, close it when clicking 'Accept All' and not display again after page reload
* should display cookie modal, close it when clicking on the X button and display it after page reload

### **Top Navigation Section:**

#### 1. **Top Navigation:** 
* should display all elements and pages when clicking through navbar

### **Posts Section:**

#### 1. **Add Post:** 
* should display posts, post elements and texts
* should create a post when submitting post form

#### 2. **Delete Post:** 
* should remove post when clicking on the post's close button

### **Events Section:**

#### 1. **Add Event:** 
* should create a new event when submitting valid data
* should display error labels when leaving required inputs empty or on validation errors

#### 2. **Delete Event:** 
* should delete events when clicking event's delete button

#### 3. **Filter Event:**
* should filter events by 'Going', 'Interested' and 'Not Going' when using the event filter