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


### Components

* View
* Patch of a screen
* Component's application logic => Class
* Class interacts with the view => Through an API of properties and methods
* Angular creates, updates an destroys components.
* Component has a lifecycle.
* Component's lifecycle hooks
* Example lifecycle method `ngInit`


> Exercise: Can you read the code below?

```ts
export class HeroListComponent implements OnInit {
  heroes: Hero[];
  selectedHero: Hero;

  constructor(private service: HeroService) { }

  ngOnInit() {
    this.heroes = this.service.getHeroes();
  }

  selectHero(hero: Hero) { this.selectedHero = hero; }
}

```
##### Reading the code
* We have a class
* It is called HeroListComponent
* Ideally it stays in its own file
* The name of the class is HeroListComponent
* The constructor of the Class takes in a service
* The type of this service is HeroService
* This helps it setup for `Dependency Injection` - Through `Constructors`
* A set of private variables are declared
* These are heroes : An array of Hero objects and selectedHero  : One Hero object
* This class implements one of the lifecycle methods `OnInit` . - What is the type of OnInit?
* There is a special method called `ngOnInit`
* The service can be accessed via `this.service`
* All privates are accessible via `this` , since we are inside a class.


### Templates

* Component View definition => `Template`
* A template is a form of a html
* A template is normal html + Angular's template syntax
* You can include other components as if they are html for example : 

```html
<my-awesome-component></my-awesome-component>
```

* The above is an example of a custom tag.
* With components, you name your custom tags.
* Inside templates, you can use Angular's template syntax

* *ngFor, *ng
* {{}}
* ()
* {}
* []

### Metadata

* Metadata tells Angular how to process a class
* Everything in Angular is a `class` definition
* We can describe what the `purpose` of the class is, by using a decorator
* Each decorator takes in something, usually a `description object`
* The description object is also called a `configuration object`


##### Describing a Component's metadata

* A Component is just a class.
* But it is decorated with a special decorator function `@Component`
* The @Component decorator tells Angular that the declares class is of type Component.
* The description/configuration object takes in some attributes
  * `selector` : This is a CSS selector. You can consider this as the Component's name to use in templates
  * `templateUrl`: `module-relative address` of this Component's HTML template
  * `providers`: An array of `Service dependencies`. This tells the dependency injection system that the component needs the services mentioned.
* The description object is required.
* It provides Angular the information needed to create and present the component and its view.

> Exercise: Can you read the following code?

```ts
@Component({
  selector:    'hero-list',
  templateUrl: './hero-list.component.html',
  providers:  [ HeroService ]
})
export class HeroListComponent implements OnInit {
/* . . . */
}
```

##### Reading the code

* Here we are defining a Component
* We know this, because we are using a `@Component` decorator
* The Component is taking the required description object
* The html template can be found in the same directory, in a file called hero-list-component.html
* You can refer to this component in your app's templates as `<hero-list>` tag
* This component needs only one service and it is of type `HeroService`

### What's a view?

* The combination of `template`, `metadata` and the `Component` is a view.
* So that means the html you wrote, the component's description object and the class definition all comprise the view.


### Data Binding

* We know, templates are html
* We know Component are classes
* The Components thus can have properties and methods.
* These are available to the templates
* Everything is connected by describing to Angular, using the @Component decorator
* Inside the templates we can access properties and methods of the component using special syntax.
* The data for the view is provided by the component.
* The connection between template, and its special syntax for data and Component's properties and methods is what is called `data-binding`. 
* There are 3 categories of data binding.
  * interpolation .  We use `{{}}` to specify interpolation. For example, {{hero.name}}
  * property binding. We use `[]` to specify property binding. This is usually used to pass data to child components. For example, `<hero-detail [hero]="selectedHero"></hero-detail>` 
  * event binding. We use `()` to specify event binding. We want to bind a method to an event. Specify the event and the handler. :) For example, `<li (click)="selectHero(hero)"></li>`


> Data Binding is an important concept. Because it specifies data flow. It informs the communication between a component and its template. And also communication between parent and child components.

### Two way data binding

* With two way data binding we can combine property and event binding using a single notation.
* This is by using the `ngModel` directive.
```html
<input [(ngModel)]="hero.name">
```
* In two-way binding, a data property value flows to the input box from the component as with property binding. 
* The user's changes also flow back to the component, resetting the property to the latest value, as with event binding.


> Angular processes all data bindings once per JavaScript event cycle, from the root of the application component tree through all child components.

### Directives

* Angular templates are dynamic.
* We can give instructions to Angular as to how to transform the DOM using directives.
* Directives are classes with a `@Directive` decorator


##### Directives and Components

* There is a simple relationship between a Directive and a Component
* The relationship is between the decorators
* The @Component directive extends the @Directive decorator to include template-oriented features.
* So, we can say that 
> A Component is a Directive with template
* A Component is decorated with a @Component, and not a @Directive decorator, making it a special building block in Angular 2.
* The difference lies in responsibilities


### Types of Directives


##### Structural
*  Directives that change layout: By adding, removing, replacing elements in DOM
*  Examples : *ngFor, *ngIf

##### Attribute

* Alters the appearance or behavior of an existing element.
* In the templates, they look like simple attributes
* Example ngModel: ngModel modifies the behavior of an existing element, typically input, by setting its display value and responding to change events.

### Services

#### Semantics

* `Service` is a broad term and it can mean a lot of things
* The first question we might ask is it a function, a value or a feature?
* The notion of service can mean all the above. It depends. 
* Anything can be a service
* But we would like to think of a service as a `Single responsible unit`
* By a single responsible unit, we mean it serves a single purpose, which is well defined, and something specific.
* If a service does too many things, break into many distinct services.
* Examples of common services - `Logging`, `Data`, `Message bus`, `Tax Calculator`, `Application Configuration etc

#### Constructs

* Typically its a class, but it could technically be anything
* There are no special constructs to declare a service
* There is no service base class, no service registration etc
* But services are fundamental to Angular
* Components are big consumers of services.
* Services can depend on other services


### Components and Services

* Component classes should be lean
* A component's job is to enable the user experience and nothing more.
* It mediates between the view(rendered by template) and the application logic.
* A good component presents properties and methods for data binding.
* It delegates everything not trivial to services.
* They shouldn't do a lot of things

* Lets say we want to fetch data from a server, or validate user input
* Where should this code live?
* This kind of code should live in services.
* We can write tests against that responsibility.
* All such tasks should be delegated to responsible units (services)


### Dependency Injection

* `Dependency Injection` is a way to supply a new instance of a class with the fully-formed
dependencies it requires.
* Most dependencies are services.
* Components specify that they require services in their constructors.
* Angular can thus tell what dependencies should be provided to a component by looking at its constructor.
* During component creation, Angular asks an `injector` for the services the component requires.


### Injector

* `injector` is the unit that creates services, and keeps track of them in a container.
* An injector maintains a container of service instances that it has previously created. 
* If a requested service instance is not in the container, the injector makes one and adds it to the container before returning the service to Angular. 
* When all requested services have been resolved and returned, Angular can call the component's constructor with those services as arguments. 
* This is the gist of dependency injection.
