# API Reference

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/azure-aks-kubernetes-masterclass`](https://github.com/rseshi1/azure-aks-kubernetes-masterclass)  
**Default branch:** `master`  
**Generated:** 2026-06-25 01:19 UTC

## Overview

This page lists HTTP route/endpoint definitions and externally-callable surfaces
detected via static pattern matching. Treat it as a starting index, not an
exhaustive contract.

## Detected routes / handlers

| File | Match |
| --- | --- |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/Hello/HelloWorldController.java` | `@RequestMapping(method = RequestMethod.GET, path = "/helloworld")` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/Hello/HelloWorldController.java` | `@GetMapping("/helloworld1")` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/Hello/HelloWorldController.java` | `@GetMapping("/helloworld-bean")` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/controllers/WelcomeController.java` | `@RequestMapping(value = "/", method = RequestMethod.GET)` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/controllers/LogoutController.java` | `@RequestMapping(value = "/logout", method = RequestMethod.GET)` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/controllers/UserWebController.java` | `@RequestMapping(value = "/list-users", method = RequestMethod.GET)` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/controllers/UserWebController.java` | `@RequestMapping(value = "/add-user", method = RequestMethod.GET)` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/controllers/UserWebController.java` | `@RequestMapping(value = "/add-user", method = RequestMethod.POST)` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/controllers/UserWebController.java` | `@RequestMapping(value = "/update-user", method = RequestMethod.GET)` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/controllers/UserWebController.java` | `@RequestMapping(value = "/update-user", method = RequestMethod.POST)` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/controllers/UserWebController.java` | `@RequestMapping(value = "/delete-user", method = RequestMethod.GET)` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/controllers/UserController.java` | `@RequestMapping("/secure")` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/controllers/UserController.java` | `@GetMapping("/admin/users/all")` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/controllers/UserController.java` | `@PostMapping("/admin/users/create")` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/controllers/UserController.java` | `@PutMapping("/admin/users/update/{id}")` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/controllers/UserController.java` | `@DeleteMapping("/admin/users/delete/{id}")` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/controllers/UserController.java` | `@GetMapping("/users/{id}")` |
| `azure-aks-usermgmt-webapp-demo/src/main/java/com/stacksimplify/restservices/controllers/UserController.java` | `@GetMapping("/users/byusername/{username}")` |

## CLI / scripts as interfaces

- `git-deploy.sh`
- `18-Azure-Container-Registry-ACR/18-02-ACR-not-attached-to-AKS-Schedule-to-NodePools/shell-script/generate-service-principal.sh`

## npm scripts

_n/a_
