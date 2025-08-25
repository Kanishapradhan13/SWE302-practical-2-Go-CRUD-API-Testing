# Go CRUD API Testing Practice

## Introduction

This is a simple hands-on project to learn how to test web APIs in Go. To build a basic user management system (like a mini social media backend) and write tests to make sure it works correctly.

## Objectives

Write unit tests for HTTP handlers (the functions that respond to web requests)

Use Go's built-in testing tools without needing external libraries

Check if the tests cover all the code (test coverage)

See exactly which parts of the code are tested with a visual report

## Steps Involved

1. Setup Your Project

``` 
mkdir go-crud-testing
cd go-crud-testing
go mod init crud-testing
go get github.com/go-chi/chi/v5
```

![alt text](<assets/Screenshot from 2025-08-25 11-26-54.png>)

2. Create Files

main.go - Starts the web server
handlers.go - Contains all the logic for handling requests
handlers_test.go - Contains all the tests

3. Run the Tests

![alt text](<assets/Screenshot from 2025-08-25 11-30-59.png>)

![alt text](<assets/Screenshot from 2025-08-25 11-32-10.png>)

Generate Visual Coverage Report

![alt text](<assets/Screenshot from 2025-08-25 11-34-25.png>)

![alt text](<assets/Screenshot from 2025-08-25 11-35-29.png>)

![alt text](<assets/Screenshot from 2025-08-25 11-35-35.png>)

![alt text](<assets/Screenshot from 2025-08-25 11-35-43.png>)

This project teaches the fundamentals of testing web APIs in Go using only the standard library.






