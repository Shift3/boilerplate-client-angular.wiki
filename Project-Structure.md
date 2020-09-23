# Boilerplate Project Structure

The Angular boilerplate uses an application structure that scales well for large applications. [Here](https://itnext.io/choosing-the-right-file-structure-for-angular-in-2020-and-beyond-a53a71f7eb05) is an article with its own explanation of the benefits of this kind of project setup. Below is an explanation of the structure.

- [Boilerplate Project Structure](#boilerplate-project-structure)
  - [Features vs Infrastructure](#features-vs-infrastructure)
  - [Features](#features)
    - [Feature Modules](#feature-modules)
    - [Lazy Loading](#lazy-loading)
  - [Infrastructure](#infrastructure)
    - [Core vs Shared](#core-vs-shared)
    - [Core](#core)
    - [Shared](#shared)
    - [Models](#models)
    - [Utils](#utils)
      - [Test](#test)
      - [Validation](#validation)
      - [Logger](#logger)
      - [Constants](#constants)

## Features vs Infrastructure

The majority of content in the application outside of the build tools is sorted into one of two directories: Features or Infrastructure. Features contains all of the feature modules. All of the routed content belongs here. Infrastructure contains basically everything else. The business logic and reusable code should live here.

[Return to top](#top)

## Features

### Feature Modules

Feature Modules are the high level organization of the project. The number of feature modules depends on the size and complexity of the project. Generally, it's a good idea to at least have authentication (login, register, forgot password, etc) be a feature module, any administrator-only section be a feature module, and the rest of the common content be a feature module. 

[Return to top](#top)

### Lazy Loading

Lazy loading is a very powerful tool to help keep the application bundle size down for anyone visiting the Angular site. It loads modules on demand and not before. This can help a lot with performance. However, there are some complications with lazy loading. Each lazy loaded module uses a child injector to set itself up, not the root injector from `AppModule`. This means that it is important to think carefully about putting something like a service, which is a singleton, inside of a lazy loaded module. It can reduce the overall bundle size, but if that logic needs to be used outside of the lazy loaded module, it should not live inside of of a lazy loaded module. (Having multiple registrations of singletons is bad and can lead to a lot of weird behavior.) Here's [official documentation](https://angular.io/guide/ngmodule-faq#q-why-bad) explaining why this is bad. (This application structure has services live globally in `CoreModule` to prevent this problem).

Lazy loading works very well with feature modules. It makes it easy to control access for different kinds of users (through guards), and lazy load content on demand to reduce the application size (lazy loading means that regular users don't need to load the administration parts of the webapp that they would never visit).

Lazy loaded modules are registered in the root `AppRoutingModule`. They have a unique kind of registration, explained [here](https://angular.io/guide/lazy-loading-ngmodules#lazy-loading-basics).

[Return to top](#top)

## Infrastructure

Within the `infrastructure` directory are the following directories: `core`, `models`, `shared`, and `utils`.

### Core vs Shared

Most logic and reusable code will live in one of these two locations.

### Core

`core` has a `CoreModule`. It is designed to be a singleton, and registered only once. There is a a guard to ensure that is not registered more than once.

`CoreModule` is the home for all singletons, like services, guards, and resolvers (any of the tools that can take the `@Injectable` decorator). These are tools that should be registered only once in the app, even if they are injected multiple times.

[Return to top](#top)

### Shared

The `SharedModule` in `shared`, by contrast, is where things that need to be registered multiple times throughout the client should live. They are "shared" throughout the client. The `SharedModule` will normally be registered within  the root `AppModule`, and also in any feature modules.

Directives, pipes, shared components, and third party imports like component libraries (Bootstrap, Angular Material, etc) should live here. This should be the home for anything that would need to be registered everywhere it is used.

[Return to top](#top)

### Models

The `models` directory is a centralized location where all interfaces, classes, types, and enums should live. Having a centralized place for all models makes it easy to import them throughout the client. Often, an interface that is created adjacent to a specific service or component ends up needing to be used elsewhere (especially when consistently typing), and it can become hard to decide what its "parent" is.

Stylistic preference has associated models living together in the same `.ts` files for convenience.

Another stylistic preference is to first create a model as an interface, and add class as soon as it needs to be instantiated/have class methods. In TypeScript, interfaces do not compile down into Javascript, so they are less expensive and good for enforcing typing. Classes compile down into objects, so the pattern here is to use interfaces for typing, and classes when needing a `new` instance or accessing a class method. Because the classes here are all implementing interfaces, the boilerplate makes use of the `IFoo`/`Foo` distinction between interfaces and classes to help the developer easily distinguish between them.

TypeScript also has [type aliases](https://www.typescriptlang.org/docs/handbook/advanced-types.html#type-aliases), which are an alias shorthand. In this boilerplate, they are primarily used as a way to lock a value to specific subset:
```ts
type RoleType = 'user' | 'admin';
const developer: RoleType = 'user'; // ok
const developer: RoleType = 'suer'; // compiler error
```

[Return to top](#top)

### Utils

The `utils` directory is a handy place to put small reusable pieces of logic. By stylistic convention, these aren't services and do not require dependency injection (otherwise they would live with the services).

#### Test

Test infrastructure like mocked modules lives here.

[Return to top](#top)

#### Validation

This is where the ReactiveForm validators live. They are explained elsewhere.

[Return to top](#top)

#### Logger

The project linter will display warnings for using any of the `console` methods like `console.log`. The idea is that those are temporary debugging tools and shouldn't be committed to the project. For cases where it's necessary to have permanent or intentional logging, there is a very simple Logger class. It wraps the `console` methods and does not cause any linter warnings. We recommend not using this for standard development logging, but for exceptional cases (e.g. trying to chase down an issue that only happens in production).

[Return to top](#top)

#### Constants

There is a Constants class that can serve as a home for reusable [magic strings/numbers](https://en.wikipedia.org/wiki/Magic_number_(programming)) and other reusable values. Currently, it also contains any Regular Expressions found in the boilerplate, to help reduce duplication and also help explain what a regular expression does at a glance.

[Return to top](#top)