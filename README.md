# Natwest_25Mar26
A modern iOS application built with SwiftUI that showcases MVVM architecture, async/await data handling, and a modular, testable design. The app loads account data from a local JSON source, supports search and filtering, and follows clean architecture principles.

## Overview
This project demonstrates a modern iOS application built using **SwiftUI**, following a clean **MVVM architecture** with clear separation of concerns.

A SwiftUI-based iOS application structured using MVVM architecture, featuring a clear separation of concerns across View, ViewModel, Service, and Model layers. The app loads account data from a local JSON resource, supports search and filtering, and demonstrates modular, testable design principles with asynchronous data handling using async/await.

The application fetches account data from a local JSON resource and displays it with search and filtering capabilities.

---

## Features

- Fetch accounts asynchronously using async/await  
- Search & filter accounts by default name  
- Loading state handling  
- Modular structure using Swift Package  
- Testable architecture with protocol-based design  

---

## Architecture

The app follows **MVVM (Model-View-ViewModel)**:

View → ViewModel → Service → Data Source

---

## Layers & Responsibilities

### View (SwiftUI)
- Responsible for UI rendering  
- Binds to ViewModel using state  
- Handles user input (search)

**Example:**
- `AccountsScreen`

---

### ViewModel
- Manages UI state using `@Published`  
- Handles business logic  
- Transforms data for UI  

**Responsibilities:**
- Fetch accounts  
- Maintain loading state  
- Provide filtered accounts  

---

### Service Layer
- Handles data fetching  
- Abstracted using `AccountServiceProtocol`  
- Decodes JSON into model objects  

---

### Model Layer
- Represents domain entities  
- Conforms to `Decodable`  

**Example:**
- `Account`
- `Balances`

---

### Data Source
- Local JSON file (`accounts.json`)  
- Loaded via bundle  

---

## Folder Structure

Natwest_25Mar26
│
├── App
│   └── Natwest_25Mar26App.swift
│
├── Model
│   └── Account.swift
│
├── Service
│   └── AccountService.swift
│
├── ViewModel
│   └── AccountViewModel.swift
│
├── Views
│   └── AccountsScreen.swift
│
├── Resources
│   └── accounts.json
│
├── Natwest_25Mar26Tests
│
└── Natwest_25Mar26UITests

---

## Unit Testing

- Service layer is protocol-driven → easy to mock  
- ViewModel logic can be tested independently  
- JSON decoding can be validated  

**Test Targets:**
- `AccountServiceTests`
- `AccountViewModelTests`

---

## Tech Stack

- Swift 5  
- SwiftUI  
- Combine  
- Async/Await  
- MVVM Architecture  
- Swift Package Manager  

---

## Key Highlights

- MVVM architecture with separation of concerns  
- Protocol-oriented design  
- Testable and modular structure  
- Modern concurrency using async/await  

---

## Design Decisions

- MVVM for better separation of UI and logic  
- Protocol-based service for testability  
- Swift Package for modularity  
- Optional decoding to handle inconsistent JSON  

---

## Future Improvements

- Replace local JSON with API integration  
- Add pagination support  
- Improve error handling UI  
- Increase unit test coverage  
- Introduce dependency injection

---

## How to Run

1. Clone the repository  
2. Open the project in Xcode  
3. Build and run on simulator or device  

---

## Requirements

- iOS 15+  
- Xcode 15+  
- Swift 5.7+  
