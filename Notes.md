Saibaba Vinayakaya Namaha! Saraswati devi


### Architecture

* Framework
* Core libraries
* Optional libraries
* HTML templates
* Angularized markup
* Component classes
* Application logic
* Services
* Modules
* Box Components, Services in Modules


#### Responsbilities

* Application logic => Services
* Managing HTML templates => Components
* Organize Components, Services => Module

> Modularization in Angular2 => NgModules, its own system of thinking

### NgModule

* An NgModule is any class that is decorated with the @NgModule decorator
* Atleast One NgModule class in an app
* The root module
* Feature modules
* @NgModule => Decorator
* Decorator functions => Functions that modify JavaScript Classes
* Angular's decorators attach metadata to the classes => What do the classes mean, how do they work?

### @NgModule

* Decorator function
* Takes in a single metadata object
* The metadata object describes the module

### Angular Libraries

* Install from `npm`
* Each angular library starts with a `@angular` prefix
* Each library is a JavaScript module
* Import into application via the `import` statement

```js
import { Component } from '@angular/core';

```