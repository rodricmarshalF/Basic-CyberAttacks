# Burp Suite Basics

## Overview

This project demonstrates the basic features of **Burp Suite**, a widely used web application security testing tool. The experiment focuses on capturing, inspecting, modifying, and analyzing HTTP/HTTPS traffic to understand how web applications communicate with clients.

> **Disclaimer:** This experiment was conducted in a controlled lab environment for educational and ethical cybersecurity purposes only.

## What is Burp Suite?

**Burp Suite** is an integrated platform used by penetration testers and security professionals to identify and test vulnerabilities in web applications. It acts as a **proxy** between the browser and the web server, allowing users to inspect and manipulate network traffic.

## Key Concepts

### HTTP vs HTTPS

* **HTTP (Hypertext Transfer Protocol)** transfers data in plain text and is not encrypted.
* **HTTPS (Hypertext Transfer Protocol Secure)** encrypts communication using **TLS/SSL**, protecting sensitive information such as usernames and passwords.

### Proxy

A **proxy** acts as an intermediary between the browser and the target web server. Burp Suite's Proxy captures all requests and responses, allowing them to be viewed or modified before they reach their destination.

### HTTPS History

The **HTTP/HTTPS History** tab records every request and response passing through Burp Suite. It helps analyze web traffic, identify endpoints, inspect headers, cookies, parameters, and server responses.

### Intercept

The **Intercept** feature pauses HTTP requests before they reach the server. This allows testers to modify request parameters, headers, or cookies and observe how the application responds.

### Repeater

**Repeater** allows a captured request to be sent multiple times after making manual modifications. It is useful for testing input validation, authentication, parameter changes, and observing different server responses.

### Target Scope

The **Target Scope** feature limits Burp Suite's analysis to selected websites or applications. This reduces unnecessary traffic and makes testing more organized.

## Objectives

* Understand the Burp Suite interface.
* Capture and inspect HTTP/HTTPS traffic.
* Intercept and modify requests.
* Use Repeater to test server responses.
* Filter traffic using Target Scope.

## Tools Used

* Burp Suite Community Edition
* Web Browser
* Kali Linux / Windows

## Results

* Successfully captured HTTP/HTTPS traffic.
* Intercepted and modified requests.
* Tested requests using Repeater.
* Filtered traffic to analyze only the target application.

## Learning Outcomes

* Learned the basic workflow of Burp Suite.
* Understood the role of a proxy in web security testing.
* Gained hands-on experience with HTTPS History, Intercept, Repeater, and Target Scope.
* Improved understanding of web application security testing.
