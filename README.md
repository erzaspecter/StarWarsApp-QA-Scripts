# StarWarsApp QA Test Scripts

This repository contains API test scripts used for QA testing of the StarWarsApp.

## Author
Erza Akbar  
Mid QA Engineer Candidate  
Worlder TEAM Pte. Ltd  
Date: 2 May 2026

## Prerequisites

- [Postman](https://www.postman.com/downloads/) (v10 or later)
- (Optional) [Node.js](https://nodejs.org/) + [Newman](https://learning.postman.com/docs/running-collections/using-newman/cli-with-newman/) for CLI execution

## How to Run API Tests

### Option 1: Using Postman Desktop App

1. Open Postman
2. Click **Import** → **Upload Files**
3. Select `StarWarsApp-API-Tests.postman_collection.json`
4. The collection "StarWarsApp API Tests" will appear
5. Click **Run collection** to execute all tests
6. View test results (all should pass)

### Option 2: Using Newman (Command Line)

```bash
# Install Newman globally
npm install -g newman

# Run the collection
newman run StarWarsApp-API-Tests.postman_collection.json