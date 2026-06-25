# Java LLD, SOLID Principles & Design Patterns

## Overview

This repository was created as part of Java Full Stack Development Placement Training to understand software design principles and design patterns used in real-world application development.

The training focused on:

* High-Level Design (HLD)
* Low-Level Design (LLD)
* Object-Oriented Programming (OOP)
* Inheritance
* SOLID Principles
* Creational Design Patterns

The concepts were implemented using Java programs and real-world scenarios.

---

## Training Timeline

### Day 19 – 23/06/2026

#### Topics Covered

* Introduction to High-Level Design (HLD)
* Introduction to Low-Level Design (LLD)
* OOP Concepts Revision
* Real-world examples of OOP implementation

### Day 20 – 24/06/2026

#### Topics Covered

* Principles of Low-Level Design
* SOLID Principles
* Real-world examples and implementations

### Day 21 – 25/06/2026

#### Topics Covered

* Revision of SOLID Principles
* Categories of Design Patterns
* Creational Design Patterns
* Factory Method Pattern
* Abstract Factory Pattern
* Singleton Pattern

---

## High-Level Design (HLD)

High-Level Design focuses on the overall system architecture and interaction between major components.

Topics Discussed:

* System Architecture
* Modules and Components
* Database Design
* Service Communication
* Scalability Concepts

---

## Low-Level Design (LLD)

Low-Level Design focuses on the internal implementation of classes, objects, interfaces, and relationships.

Topics Covered:

* Class Design
* Object Relationships
* Encapsulation
* Inheritance
* Abstraction
* Design Principles

---

## Object-Oriented Programming (OOP)

Real-world examples were discussed to understand:

* Class
* Object
* Inheritance
* Polymorphism
* Abstraction
* Encapsulation

The inheritance examples demonstrated how child classes can acquire properties and behaviors from parent classes, promoting code reusability and maintainability.

---

## Inheritance Concepts

### Types of Inheritance

The following inheritance types were studied:

* Single Inheritance
* Multiple Inheritance
* Multilevel Inheritance
* Hierarchical Inheritance
* Hybrid Inheritance

These inheritance models help establish relationships between classes in different real-world scenarios.

### Practical Example

An Employee Management System was implemented using:

* Employee
* Developer
* SeniorDeveloper
* Manager
* Interfaces for Interview Skills and Budget Skills

This example demonstrates inheritance, interface implementation, and hybrid inheritance concepts.

---

# SOLID Principles

SOLID principles are five object-oriented design principles that help create maintainable, scalable, and flexible software systems.

---

## S - Single Responsibility Principle (SRP)

A class should have only one reason to change.

Example:

A Library Management System was separated into:

* BookInventory
* UserRegistration
* FineCalculation

Each class performs only one responsibility.

---

## O - Open Closed Principle (OCP)

Software entities should be open for extension but closed for modification.

Example:

Festival discount calculations were implemented using separate discount classes:

* DiscountDiwali
* DiscountNewYear

New discount types can be added without modifying existing code.

---

## L - Liskov Substitution Principle (LSP)

Derived classes should be replaceable for their base classes without affecting functionality.

Example:

Shape interface implemented by:

* Rectangle
* Square

Both classes provide their own area calculation implementation.

---

## I - Interface Segregation Principle (ISP)

Clients should not be forced to depend on interfaces they do not use.

Example:

The Smart Device example was divided into:

* Phone
* AudioPlayer
* WebBrowser

Classes implement only the required interfaces.

---

## D - Dependency Inversion Principle (DIP)

High-level modules should depend on abstractions rather than concrete implementations.

Example:

OrderService depends on the Database interface instead of:

* MySQLDatabase
* PostgreSQLDatabase

This enables easy switching between database implementations.

---

# Design Patterns

Design Patterns provide reusable solutions to commonly occurring software design problems.

## Categories of Design Patterns

### Creational Patterns

Focus on object creation mechanisms.

Patterns Studied:

* Factory Method
* Abstract Factory
* Singleton

---

## Factory Method Pattern

The Factory Method Pattern creates objects without exposing object creation logic to the client.

Example:

Payment processing system supporting:

* Credit Card
* PayPal
* UPI

The PaymentFactory class creates the appropriate payment object based on user input.

---

## Abstract Factory Pattern

The Abstract Factory Pattern creates families of related objects without specifying their concrete classes.

Example:

GUI component creation for:

* Windows
* Mac

Objects Created:

* Button
* Checkbox

Different factories generate platform-specific UI components.

---

## Singleton Pattern

The Singleton Pattern ensures that only one instance of a class exists throughout the application.

Example:

DatabaseConnection class:

* Single Instance Creation
* Shared Access Point
* Centralized Resource Management

Implemented using a private constructor and static getInstance() method.

---

## Skills Gained

* Software Design Thinking
* Object-Oriented Analysis
* Low-Level Design
* SOLID Principles
* Design Patterns
* Java Application Architecture
* Code Reusability
* Maintainable Software Design

---

## Learning Outcomes

Through this training, I learned:

* Difference between HLD and LLD
* Applying OOP concepts in real-world systems
* Designing maintainable applications using SOLID principles
* Implementing inheritance effectively
* Using interfaces and abstractions correctly
* Applying creational design patterns
* Writing scalable and extensible Java applications

---

## Technologies Used

* Java
* Object-Oriented Programming
* SOLID Principles
* Design Patterns
* Low-Level Design Concepts

---

## Author

**Shrinidhi Dhamodharan**

Aspiring Java Full Stack Developer

Currently learning Java Full Stack Development, Spring Boot, React, System Design, Design Patterns, and Software Architecture through hands-on projects and placement training.
