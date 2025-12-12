**Lessons:**
* _09-09-2025_ - [Lesson 01 - DAW intro and distinguish from IPW and LS](#lesson-01)
* _09-09-2025_ - [Lesson 02 - DI and IoC and Spring Context](#lesson-02)
* _12-09-2025_ - [Lesson 03 - Spring Context, Beans, Scope, Profile, JSR 330 Jakarta Inject API](#lesson-03)
* _16-09-2025_ - [Lesson 04 - Lab 01 - Spring Framework Intro](#lesson-05)
* _16-09-2025_ - [Lesson 05 - Lab 02 - Spring Controller life-cycle, Dependencies and Beans](#lesson-05)
* _18-09-2025_ - [Lesson 06 - Pipeline; Interceptor; ResponseEntity;](#lesson-06)
* _23-09-2025_ - [Lesson 07 - Servlet API; Spring Arguments Binding and MessageConverter](#lesson-07)
* _23-09-2025_ - [Lesson 08 - Lab 03 - Spring Arguments Binding](#lesson-08)
* _26-09-2025_ - [Lesson 09 - Organising backend software; Authentication Pipeline](#lesson-09)
* _30-09-2025_ - [Lesson 10 - RFC 7807 Problem Details; `Either`;](#lesson-10)
* _30-09-2025_ - Lesson 11 - **Lab 04 - Assignment - part 1**
* _03-10-2025_ - [Lesson 12 - Mapping Object-Oriented Domain to Entity-Relationship Design; Transactions;](#lesson-12)
* _07-10-2025_ - [Lesson 13 - JDBI; `repository-jdbi`; Docker;](#lesson-13)
* _07-10-2025_ - Lesson 14 - **Lab 05 - Assignment - part 1**
* _09-10-2025_ - [Lesson 15 - Server-sent events](#lesson-15)
* _15-10-2025_ - Lesson 16 - **Lab 06 - Assignment - part 1**
* _15-10-2025_ - Lesson 17 - **Lab 07 - Assignment - part 1**
* _16-10-2025_ - [Lesson 18 - Web Linking](#lesson-18)
* _21 to 25-10-2025 - Lessons 19, 20 and 23 - Students Presentations of Assignment Part1
* _28-10-2025_ - [Lesson 22 - Browser as JS host](#lesson-22)
* _28-10-2025_ - [Lesson 23 - **Lab 08** - Vite - Frontend Build Tool](#lesson-23)
* _31-10-2025_ - [Lesson 24 - TypeScript Introduction](#lesson-24)
* _04-11-2025_ - [Lesson 25 - **Lab 09** - React Intro; React and ReactDom API; JSX;](#lesson-25)
* _04-11-2025_ - [Lesson 26 - Reconciliation; React Components;](#lesson-26)
* _07-11-2025_ - [Lesson 27 - State and React Hooks; Reducer;](#lesson-27)
* _11-10-2025_ - Lesson 28 - **Lab 10 - React State and Reducer**
* _11-11-2025_ - [Lesson 29 - State; Reducer; Effects](#lesson-29)
* _14-11-2025_ - [Lesson 30 - Effects; Context;](#lesson-30)
* _18-11-2025_ - [Lesson 31 - Scaling up with _context_ and a _reducer_](#lesson-31)
* _18-11-2025_ - [Lesson 32 - Client-side routing](#lesson-32)
* _20-11-2025_ - [Lesson 33 - Navigation; Frontend Access Controls; Authentication; CORS;](#lesson-33)
* _25-11-2025_ - [Lesson 34 - JavaScript EventSource API for SSE; Manage SSE at Backend;](#lesson-34)
* _25-11-2025_ - Lesson 35 - **Lab 11 - useFetch**
* _27-11-2025_ - [Lesson 36 - Agenda Frontend React](#lesson-36)
* _02-12-2025_ - Lesson 37 - **Lab 12 - Assignment - part 2**
* _02-12-2025_ - Lesson 38 - **Lab 13 - Assignment - part 2**
* _09-12-2025_ - Lesson 39 - **Lab 14 - Assignment - part 2**
* _09-12-2025_ - Lesson 40 - **Lab 15 - Assignment - part 2**
* _12-12-2025_ - [Lesson 41 - Nginx, Deployment and Load Balancing](#lesson-41)

***

## <a name="lesson-01">Lesson 01 - DAW intro and distinguish from IPW and LS</a>

* SSR `!=` CSR
* IPW uses SSR (Server Side Rendering)
* LS uses CSR (Client Side Rendering)
* CSR `=>` JavaScript + `fetch` API
* FrontEnd with partial updates:
  * Example appending HTML fragment to an HTML page
* BackEnd with Spring Framework (1st half of semester):
  * Equivalent do Express in IPW but with different **approach** and tech (JVM)
  * Spring may be used with an HTTP Server such as jetty, Tomcat, or other
* FrontEnd (2nd half of semester):
  * React library and TypeScript programming language
  * Vite build tool


## <a name="lesson-02">Lesson 02 - DI and IoC (Dependency Injection and Inversion of Control) and Spring Context</a>

* [Inversion of Control Containers and the Dependency Injection pattern](https://www.martinfowler.com/articles/injection.html)
* Example of `MovieLister` `-->` `MovieFinder` `-->` `DataSourceClient`
* Only the _leafs_ of a _dependency graph_ have no dependencies.
* [Mock](https://en.wikipedia.org/wiki/Mock_object) - "_an object that imitates a production object_"
* Implementing `MovieFinderMock`
* _Property Injection_ versus _Constructor Injection_
* **Context** - In the Spring Framework, the _IoC container_ is often referred to as **context**.
* `AnnotationConfigApplicationContext` - `getBean()`
* Examples on `UnsatisfiedDependencyException`

## <a name="lesson-03">Lesson 03 - Spring Context, Beans, Scope, Profile, JSR 330 Jakarta Inject API</a>

* Implementation of a simple DI and IoC function `loadInstanceOf(klass: KClass<T>) : T`:
  * No caching, no scope control no profiles management. 
***
* **Bean** - "_an object that is instantiated, assembled, and managed by a **Spring container**_".
* Bean Scopes:
  * _singleton_ - (Default) a single object instance for each Spring IoC container.
  * _prototype_ - any number of object instances.
* E.g. `context.registerBean(MovieLister::class.java, BeanDefinitionCustomizer { it.scope = SCOPE_PROTOTYPE })`
* JSR-330 standard annotations (Dependency Injection) and Jakarta Dependency Injection API
* `@Named` `<=>` spring `@Component`
* Classpath scanning and managed components:
  * `ctx.scan("pt.isel")`
  * `ctx.refresh()`
* Context configuration with Profiles
* `@Profile`- associate a Bean or configuration to a Profile
* Profiles and active profile, e.g. `ctx.environment.setActiveProfiles("viaFile")`
```kotlin
@Component
@Profile("viaFile")
class AppConfigForFile {
    @Bean
    @Scope(SCOPE_SINGLETON)
    fun createDataSourceClientViaFile() = DataSourceClientViaFile()
}
```

## <a name="lesson-04">Lesson 04 - Lab 01 - Spring Framework Intro</a>

* Introduction to Spring Framework
* [Spring Initializr](https://start.spring.io/)
* Dependency for Spring Web (**NOT** Spring Reactive Web).
* Review Gradle Wrapper
* Review build.gradle.kts
* Analyze dependencies
* [Development Environment and Practices by Pedro Felix](felix-02-development-environment-and-practices)
***
* Build the Spring project and run the `jar`
* Comparing Spring **Controllers** `!=` Express **Routes**
* Annotation `@RestController` and annotation `@GetMapping`
* Testing with the browser and in terminal with `curl`
* Analyzing the `Content-Type` response header and `Accept` request header
* [Content negotiation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Content_negotiation). 
* E.g.:
  * Request `curl -i http://localhost:8080/hello` and the `Content-Type` is `text/plain;charset=UTF-8`
  * Request from a browser responds with `Content-Type` now `text/html; charset=UTF-8`.
  * QUESTION: Can you change the curl request command to has the response also
    with the `text/html` media type?

## <a name="lesson-05">Lesson 05 - Lab 02 - Spring Controller life-cycle, Dependencies and Beans</a>

* _Controller life-cycle_
* Using logging statements and multiple HTTP requests observe how many
  `ControllerExample` instances are created?
  * **One instance** by default. This behavior can be changed.
* Observe the identifiers of the threads where the handler methods are called.
  * **One instance** whose handlers (methods) are invoked by multiple threads
* QUESTION: given the observations, what should be the restrictions to the instance state?
***
* `ControllerExample` `---->` `ServiceGreetings` (interface)
* `ControllerExample` has a **dependency** of `ServiceGreetings` (interface):
  * We need an instance of a class compatible with `ServiceGreetings` to 
  instantiate `ControllerExample`
* Spring has to resolve the **dependency**.
* How Spring instantiates `ControllerExample`?
  * ERROR: `Parameter 0 of constructor in ControllerExample required a bean of type 'ServiceGreetings' that could not be found.`
* Class implementing `ServiceGreetings` must have the `@Component` annotation.
* Classpath scanning and managed components - `@Component`

## <a name="lesson-06">Lesson 06 - Pipeline; Interceptor; ResponseEntity;</a>

* `ResponseEntity`
* `HandlerInterceptor` extensibility point to obtain information about the used
  controller and handler.
* Register the interceptor in the config class implementing `WebMvcConfigurer`
  and use the `addInterceptors` method from this interface.
* `setAttribute` and `getAttribute` methods from `HttpServletRequest` as a way
  of communicating information along the pipeline.
***
* Homework: [Interceptors](https://github.com/isel-leic-daw/s2526i-51d-52d-public/blob/main/lesson06-spring-interceptor/02-interceptors.md)

## <a name="lesson-07">Lesson 07 - Servlet API; Spring Arguments Binding and MessageConverter</a>

* HTTP servlet API: `HttpServlet` and `HttpFilter`
  * `HttpServlet`: `doGet(HttpServletRequest, HttpServletResponse)`
  * `HttpFilter`: `doFilter(HttpServletRequest, HttpServletResponse, FilterChain)`
* [Servlet Container](https://jakarta.ee/specifications/servlet/6.0/jakarta-servlet-spec-6.0#what-is-a-servlet-container):
  * implements and manages instances of `HttpServletRequest`, `HttpServletResponse`, `FilterChain`.
  * "_contains and manages **servlets** through their lifecycle._"
  *  e.g. Jetty, Tomcat, etc
* Servlet and Filter Pipeline
* E.g. running `ExampleServlet` and `ExampleFilter`on Tomcat or Jetty
* Using an `HttpFilter` in Spring.
* Implement the same homework of logging an approximation of the time took to
  process a request through an `HttpFilter`
***
* HTTP Servlet API `◄---` Spring MVC `--->` Servlet Container
* `@PathVariable` - Binding path variables to arguments.
* `@RequestParam` - Binding query string values to arguments (Nullable for optional).
* `@RequestBody` - Binding HTTP request body in JSON to an argument.
* [Bean Validation](https://beanvalidation.org) - "_Express validation rules in a standardized way using annotation-based constraints_"
* Dependency => `spring-boot-starter-validation` => `@Valid` 
* Built-in return value handling in Spring: String and JSON
***
* `WebMvcConfigurer` - configure Argument Resolvers and Message Converters
  * `HandlerMethodArgumentResolver`
  * `AbstractGenericHttpMessageConverter` => Processing the HTTP body (request and/or response).
* _Filters_ -> `DispatcherServlet` -> _Interceptors_ -> Arg resolution | Return value handling -> _Handlers_
* `HandlerMethod` - represents a Spring handler in a Controller instance.

## <a name="lesson-08">Lesson 08 - Lab 03 - Spring Arguments Binding</a>

Following item G of the Lesson 4 lab, create a class implementing
the `HandlerMethodArgumentResolver` interface as a way of providing
the `Accept-Language` in a strongly-typed way:
* Use the `WebMvcConfigurer` implementation to register the `HandlerMethodArgumentResolver`.
* Take advantage of the information provided by the HandlerMethodArgumentResolver in the greetings controller.

## <a name="lesson-09">Lesson 09 - Organising backend software; Authentication Pipeline</a>

* [Project for the 2025/2026 Fall Semester](https://github.com/isel-leic-daw/s2526i-53d-51n-public/blob/main/docs/project-requirements.md)
***
* Why a **Service**?
* **Service** `-->` **Domain** `<--` **Repository**
* Different implementations of Repository: JDBI, JPA, other.
* **Domain model**:
  * **immutable**;
  * **no side-effects**;
  * has no **dependencies** on Service or Repository.
* Design Approaches: Top-Down (UI-First) vs. Bottom-Up (DB/ER-First)
***
* SignUp; Login; Authentication Tokens;</a>
* Authentication flow:
  1. &#128100; `-- username/password -------------->` login `-->` token
  2. &#128100; `-- Authorization: Bearer <token> -->` _validate_; _find user_; ...
  3. &#128100; `-- Authorization: ...` ...
* Bearer authentication scheme
* `TokenEncoder`:
  * takes a token and produces a _validation information_ that can be stored in the database.
  * the token should be hard to compute from this information, but easy to validate.
* Configurations: TTL and maximum number of tokens per user.
* HTTP pipeline:
  1. **`AuthenticationInterceptor`**:
     1. Checks if the handler requires authentication.
     2. If so, verifies the token and retrieves the associated user.
     3. Add an `AuthenticatedUser` object to the request attributes.
  2. **`AuthenticatedUserArgumentResolver`**
     1. Applied to handlers with an `AuthenticatedUser` argument.
     2. Retrieves the `AuthenticatedUser` object from the request attributes.

## <a name="lesson-10">Lesson 10 - RFC 7807 Problem Details; `Either`;</a>

* Organising Backend in multi-module project.
* Distinguish gradle _api_ versus _implementation_ dependency.
***
* Distinguish between **Unit** and **Integration** tests.
  * Testing Web Controllers with Service mock.
  * [MockK](https://mockk.io/) - mocking library for Kotlin.
* Run **Integration tests** against a real HTTP server.
* Use **`WebTestClient`** for a programmatic API to send HTTP requests and assert responses.
***
*  Exceptions are **not** Domain Errors
   * Designed for **exceptional and unrecoverable conditions** (e.g., I/O failure, out-of-memory, unexpected runtime faults).
   * **Lack expressiveness** – callers cannot see potential failures in the function’s signature.
   * **Lack compile-time guarantees** – errors are only discovered at runtime.
   * **Lack performance** – throwing/catching involves stack unwinding and stack-trace creation.
* `Either<L, R>` – Strongly-Typed Representation of Failure
  * Represents a computation that can result in either a **success** (`R`) or a **failure** (`L`).
  * **Type-safe and explicit** – the function’s signature documents all possible outcomes.
  * **Forces the caller to handle both cases** (`error` or `value`) at compile time.
  * **Efficient** – just a data object, no stack unwinding.
  * **Well-suited for domain-level and validation errors** that are part of normal application flow.
***
* **Controller** should handle all types of `Failure` (i.e. `Either.Left`) returned by a **Service**.
* [RFC 7807 - Problem Details for HTTP APIs](https://datatracker.ietf.org/doc/html/rfc7807)
* Auxiliary sealed class `Problem` to manage `application/problem+json` responses.


## <a name="lesson-12">Lesson 12 - Mapping Object-Oriented Domain to Entity-Relationship Design; Transactions;</a>

* Discussing alternative options for mapping an OO domain to an ER design, e.g. a foreign key between tables `As` and `Bs`, where `As` `---FK--->` `Bs`:
  * **Option 1:** `class A` has a property `val idOfB: Int`
    * –– Weakly typed
    * –– Requires a second round-trip to fetch the corresponding `B` object
  * **Option 2:** `class B` has a property `val listOfA: List<A>`
    * ++ Strongly typed
    * –– Adds useless overhead if we only need a `B` without its list of `A` objects
  * **Option 3:** `class B` has a property `val listOfA: List<A> by lazy { /* fetch A objects */ }`
    * ++ Avoids useless overhead
    * –– Harder to implement manually, but supported out-of-the-box by frameworks like JPA, Hibernate, Entity Framework, etc.
  * **Option 4:** `class A` has a property `val b: B`
    * –– Delegates to a Repository abstraction the responsibility of fetching a list of `A` from a `B` object
* Use case for **Agenda** web app (~ e.g. Doodle, rallly.co, etc)
* Maintain the **domain model** with associations that have **single** multiplicity (option 4).
* Managing Many-to-One relationships at the **Repository** Level.
* <img height="300" src="agenda-domain.svg">
***
* Manage Database **connections** and **transactions**;
* `TransactionManager` `---new-->` `Transaction` `--uses/new-->*` `Repository`
```kotlin
/**
 * block > operations using the repositories provided by a Transaction, 
 * e.g. createUser:
 * 1. repoUsers.findByEmail(email) // return Failure if already exist
 * 2. repoUsers.createUser(name, email, kind)
 */
interface TransactionManager { fun <R> run(block: Transaction.() -> R) : R }
```
* `TransactionManager` life-cycle managed by DI/IoC container
* `Transaction` life-cycle **out of the scope** of the DI/IoC container (managed by a `TransactionManager`).

## <a name="lesson-13">Lesson 13 - JDBI; `repository-jdbi`; Docker;</a>

* JDBI (Java Database Interface) - high-level library that simplifies JDBC interactions.
* JDBI `Handle` - connection wrapper that manages database interaction and lifecycle.
* `repository-jdbi` - `TransactionManager` on `run(block)`:
  1. manages an `Handle` per `Transaction`;
  2. a `Transaction` instantiates repositories with given `Handle`.
* `repository-jdbi` folders:
  * `/src/sql` contains `create-schema.sql`
  * `/docker` contains docker file `Dockerfile-db-test` to build a Docker image to run Postgres.
  * `/docker/scripts/wait-for-postgres.sh` - checks when PostgreSQL is running and ready to accept connections.
* `Dockerfile` `<---` `Image` `<---*` `Container`:
  * **Dockerfile**: contains instructions for _building_ a Docker image.
  * **Image**: read-only _template_ used to create containers.
  * **Container**: _isolated_ execution environment that packages an application and its dependencies.
* "_The same way that **processes** are created from **executable** files, **containers** are created from container **images**._"
***
* Make the **Gradle test** task dependent on **Docker Compose** to manage the PostgreSQL **container lifecycle**.
* **Docker Compose** tool for running multi-container Docker applications:
  * **Service**: Represents a single container, e.g. `db-tests`
  * `docker compose.yml` - configuration file.
  * `docker compose up` - start the application by creating and starting all services.
  * `docker compose down` - stops and removes containers.

## <a name="lesson-15">Lesson 15 - Server-sent events</a>

* Using client established connections to send server initiated events.
* Sending events in the context of an **unfinished** response.
* The [**Server-sent Events** specification](https://html.spec.whatwg.org/multipage/server-sent-events.html), namely its media-type: `text/event-stream`
* `Last-Event-ID` HTTP request header and the `EventSource` object reestablishing the connection.
* Keep Alice ~ comment line (one starting with a `:` character)
* Spring MVC support for the SSE specification: `SseEmitter` class.
<img height="130" src="SseEmitter-classes.svg">

## <a name="lesson-18">Lesson 18 - Web Linking</a>

* Usage of links and the [Web Linking](https://www.rfc-editor.org/rfc/rfc8288.html) RFC.
* Usage of URIs and URI templates in the representations.
* The Internet Assigned Number Authority (IANA)
  * The [IANA Link Relation Registry](https://www.iana.org/assignments/link-relations/link-relations.xhtml).
  * The [IANA HTTP Status Code Registry](https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml).
* Analysis of the [GitHub API](https://docs.github.com/en/rest)
* Design for extensibility.
* Do not use arrays as top-level values.
  * When representing lists consider using directly an array or an object with an items property. 
  * The latter case allows for adding new information about the thing being described (e.g. length, pagination), without a breaking change.

## <a name="lesson-22">Lesson 22 - Browser as JS host</a>

* HTML tag `script` to embed or refer to JavaScript code.
* Without modules support:
  - No isolation between different JS files
  - Declarations visible in global scope
* Demo: conflict between top-level declarations in different JS files
* `<script type="module" ...` - causes the code to be treated as an **ES module**:
  - The processing of the script contents is **_deferred_**
  - That module may import other ES modules => HTTP request to that resource.
* Comparing dependency resolution on Node _vs_ Browser--HTTP server

## <a name="lesson-23">Lesson 23 - Vite - Frontend Build Tool</a>

* The motivation for an application build step:
  - transforming the **source files** into the resources provided to the browser.
* **Bundling** may include:
  - **reduction of the HTTP requests** needed to load the script resources.
  - Minification - reduction of the script size.
  - "_transpiling_" (Source-to-source compiler):
    - translate different language on the source files, namely TypeScript.
    - translate unsupported Browser features, e.g. Common JS.
***
* Vite - Modules in two categories: 
  * Dependencies are mostly plain JavaScript that do not change often. e.g. React, Lodash, etc
  * Source-code - non-plain JavaScript. e.g. JSX, CSS, etc
* Vite dev server. Run with: `npx vite`
* Modules served via standard ESM
* Hot Module Replacement (HMR)
* Source code module requests are made conditional, i.e. `304 Not Modified`
* Dependency module requests are strongly cached, i.e. `Cache-Control: max-age=31536000`
* Build command that bundles your code: `npx vite build`
***
* [Exercises about document loading](https://github.com/isel-leic-daw/s2526i-51d-52d-public/blob/main/lesson23-lab-08-browser-and-vite/lab-08-browser-application-loading.adoc)

## <a name="lesson-24">Lesson 24 - TypeScript Introduction</a>

* TypeScript type system.
* Primitive types: `string`, `number`, and `boolean`.
* Type `any`
* Object types.
* Optional properties - `<prop name>?:...`
* [**Structural Type** System](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html):
  * "_type checking focuses on the **shape** that values have._"
* **Type alias** - a name for any type. Syntax: `type <name> = ...`
* Unions, discriminated unions, and type narrowing.
* Generics
* Arrays
* See: [TypeScript for JavaScript Programmers](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)
***
* Exercises:
  * Fix the TypeScript code in the following [TypeScript Playground](https://www.typescriptlang.org/play?#code/C4TwDgpgBAZglgDwLLQLxQN4BMIGcDGATnGMHAPYB2AXFAERgA2AhvhABbmM6Gzm-MooSEPbNgUXJwCu3KACNo+MZQDmELHQC+AKB0B6fVDDEAtnDIA3aMLw78VXBOYBlYMTW14yNPXYRGRnI6e0dnADlpU0VCL0QUKHQARgAmAGYAFgBWUMonKGYAIXIuCGYaWHjfd2kIPUMCwkJmEFxc-Nd3ODUAQSaWuJ9EqABtOgAJAKC6ABp6AHV+bjoAXXqjcnkAKwh8CVs22yg3aRxKCXQMHSgbqEpmUwhBlBnr28p5WMqfV91250YcDYz18V1udweT3oPUBbFmbxuHy+qUyOT+DVwUSE4DsMGklD2FEoUCw5Bc5EewHY3VUAApumBpMAQQBKTB6cFwGBQWm2cjchlMxKodB0JweVR0Nlg8G3Bx5UoAOiCdMFwEVwHIAFUwJBCABhZi4CC0lkshFQLRQALG9myuWOJUq+mURkSAC0UDS5vBuj+8o6-RAAHkYG4JcHCJFohBCLgQcMxjCgRBZlAUdk1gYjFg4AQzN1xBpJFiDjojgAlPCyC5QHQAH0wAGtulgQXNY4R+LQAKJNfi6RsYFuUNvfF6SYDiaTxu5RGJ-PEEshUEnkHqUchU2MAFWpalphGrjGZUCrmJP0otuAA7hZlIfj+qR1gr-abvgjdA6JQIMAb-wTbup2-B0LQMrvg6CqMBAyrkHSR4XuqIGED6kG3J8ZRNgA3Bavp4XKX5+MAwBgO6iFgI4qbgQR9oBk68GPkhiovmh6EKEezA4bRloWn6OhAA)
  * [Exercise on the TypeScript type system](exercise-ts-ts)

## <a name="lesson-25">Lesson 24 - React Intro; React and ReactDom API; JSX;</a>

* **GUI** development approaches: From **_Imperative_** to **_Declarative_**:
  * Imperative e.g. AWT, Windows Forms, GWT, others
  * Declarative e.g. React, Jetpack Compose, Flutter, others
* **React approach**:
  * **GUI** = **Tree**
  * State is **Immutable**
  * life-cycle: S1 `->` S2 `->` ...  `->` SN
  * _f(model) => Tree_
* Frontend Dev Environment:
  * **Dev dependencies**: Vite, _Typecript_, _React_ and _React DOM_
  * **HTTP server in Dev env**: `npx vite`
* React and ReactDom API
* **Virtual Tree != DOM Tree**
* **JSX**:
  * Syntax extension for JavaScript that lets you write HTML-like markup within JavaScript
  * Like a _web template_ syntax WITHOUT the need of special control flow dialects like `#each`, `:each`, and others

## <a name="lesson-26">Lesson 26 - Reconciliation; React Components;</a>

* **Reconciliation**: _Virtual Tree_ `=>` _DOM Tree_
  * "_React can decide exactly which components in the tree need re-rendering and skip over the ones that don’t._"
* **Defining components** and creating elements using components.
* **React Components** as _pure_ functions: 
  * **Idempotent** – the same result for the same inputs
  * No side effects
  * **Does not mutate** non-local values:
* **React Components**: 
  * **Never call** component functions directly:
     * `<Item key={it} label={it}></Item>` `=>` `React.createElement(Item, { key: it, ...`
     * NOTE: `Item` != `Item()` - `Item` is NOT being invoked.
  * **Don’t call** them as regular functions.
  * Components should **only be used in JSX**.
  * **React should call it**.
* Passing properties JSX to React Component

## <a name="lesson-27">Lesson 27 - State and React Hooks; Reducer;</a>

* "_Components need to "remember" things_"
* **State** `=>` "_A Component's Memory_"
* How to manage **State** in **Functional Components**?
  - Global State?? **AVOID** **mutable** global state  
  - Instance Fields?? **NO** Gui components through classes definition
  - Closures?? **NO** adequate isolation
* **DON'T DO THIS**:
```js
let count = 0
function Counter({}) {
  return (
    <div>
      <button onClick={() => {count++; root.render((<Counter/>))}}>
        +
      </button>
  ...
```
* **Hooks**: special functions ONLY available while React is rendering
* _let you “hook into” different **React features**_.
* You “use” React features at the top of your component, similar to how you “import” modules at the top of your file.
* E.g. `useState`, you are telling React that you want this component to **remember something**.
* **WITHOUT a conditional order** between several uses of `useSate()`!!!!
* Hooks rely on a **stable call order** on every **render** of the same component.
* `useState` gives you an array containing 2 values:
  - The state variable with the value you stored.
  - The state setter function .
    * `=>` trigger React to render the component again.
* State is **ISOLATED** and **PRIVATE** 
* **If you render the same component twice, each copy will have completely isolated state!**
* State is **fully private** to the component declaring it.
***
* `WeakChecker`: React component to check for security leaks, such as length, use of numbers, special characters, avoidance of common weak passwords, etc.
* **reduce:** `function reduce(State, Action): State`
* `const [state, dispatch]: useReducer(reduce, { <Initial State> })`
* React Component `=>` `dispatch(<instance of Action>)`

## <a name="lesson-29">Lesson 29 - State; Reducer; Effects;</a>

* State management reviews;
* Custom implementation of an equivalent useReducer:
```ts
function useReducer<T, A>(
  reduce: (state: T, action: A) => T,
  init: T
): [T, (action: A) => void] {
  const [current, updateState] = useState<T>(init);

  function dispatch(action: A) {
    const newState = reduce(current, action);
    updateState(newState);
  }

  return [current, dispatch];
}
```
***
* REMEMBER: **React Components** as _pure_ functions: 
  * **Idempotent** – the same result for the same inputs
  * **Does not mutate** non-local values:
  * **No** side effects
* **DON'T DO THIS**: Example of a recursive loop caused by **improper use of side effects**:
```js
function FetchAndShow({uri}: {uri: string}) {
    const [respBody, setRespBody] = React.useState("")
    fetch(uri) /* DON'T DO THIS!!!! */
        .then(resp => resp.text())
        .then(body => setRespBody(body) /* Runs after rendering is complete */ )
    return (...)
}
```
* **Infinite recursion**: _render_ `->` `FetchAndShow()` `->` `fetch` `->` _render_
  completion  -> `fetch` completion `->` `setRespBody` `->` _render_ `->`
  `FetchAndShow()` `->` `fetch` `->` _render_ completion  -> `fetch` completion
  `->` `setRespBody` `->` _render_ `->` **...**
***
* **Effects** - Run after render.
* `useEffect(callback, [dependency, ...])` - **schedule an effect**
* **effect dependencies**:
  * array of values;
  * if present, effect will only activate if the values in the list change.
* `useEffect(() => { ... return Cleanup Function },  [dependency, ...])`
* **Cleanup Function**
  * called if a component is Unmounted.
  * called each time before the Effect runs again.
* Some operations, such as fetch, cannot be easily canceled: 
  * In that case, we may choose to cancel subsequent UI updates.

## <a name="lesson-30">Lesson 30 - Effects; Context;</a>

* The **_context_** concept in React.
* React Context API:
  - **Definition**:  
    1. Define the type of context `T`, e.g. `Theme`
    1. `createContext<T>(): Context<T>`: creates a [context](https://react.dev/learn/passing-data-deeply-with-context) of `T` that components can provide or read.:
       * e.g. `const ThemeContext: Context<Theme> = createContext<Theme>("light");`
    1. `ThemeContext`: A React component that can be used in JSX to **provide** the context value to its **descendant components**.
  - **Provider**:  
    - Supplies a value to its **descendants** via the component, e.g. `<ThemeContext value={...}>` used in JSX.  
  - **Consumers**:  
    - Components that are **descendants** of the `Provider` and access the context value.  
    - Use the `useContext(Context<T>): T` hook to consume the provided context value.  

## <a name="lesson-31">Lesson 31 - Scaling up with _context_ and a _reducer_</a>
 
* Combine [context](https://react.dev/reference/react/useContext) with a [reducer](https://react.dev/reference/react/useReducer) to extract the logic related to some state out of components.
* Example for Authentication: `AuthContextType`, `AuthContext`, `AuthProvider`
* State machine: `logged-out`, `logging-in`, `logged-in`, `logging-out`
* Authentication API: `useAuthUsername()`, `useAuthError()`, `useAuthCredentials()`, `useAuthStage()`, `useAuthDispatch()`
* Example of Authentication consumers:
  * `WelcomePanel` - displays logged user profile
  * `LoginForm` - updates logged user via `dispatch` of the `useAuthDispatch`
  * `ErrorPanel` - displays authentication error messages

## <a name="lesson-32">Lesson 32 - Client-side routing</a>

* server-side routing `<versus>` client-side routing
* The concept of client-side routing.
* The browser `history` API for changing the navigation history.
* Introduction to the React Router library.
* Redirection between routes.
* `Outlet` - in parent route elements to render their child route elements.
* `Link` - [<a href>](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a) wrapper to enable navigation with client-side routing.
* `useParams()` - Returns an object of key/value-pairs of the dynamic params from the current URL.
***
* [The browser’s history API](https://developer.mozilla.org/en-US/docs/Web/API/History)
* [React Router](https://reactrouter.com/start/data/installation)

## <a name="lesson-33">Lesson 33 - Navigation; Frontend Access Controls; Authentication; CORS;</a>

* React Router:
  * `Navigate` component
  * `useNavigate()` hook
* Frontend access control to authenticated users
***
* **Origin**:  combination of a _scheme_ (e.g. HTTP or HTTPS), a _hostname_, and a _port_.
* **CORS** - [cross origin resource sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
* A server returning `Access-Control-Allow-Origin: *` means that the resource can be accessed by any ORIGIN.
* Using the VITE dev server to proxy requests to the HTTP API, as a way to avoid cross-origin requests.
```js
export default defineConfig({
  // Server configuration for the Vite development server
  server: {
    // Proxy configuration - redirects API requests during development
    // This solves CORS issues by making the frontend and backend appear to be on the same origin
    proxy: {
      // Any request starting with '/api' will be proxied
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
      },
    },
  },
})
```
***
* Using **Cookies** for storing and transporting authentication tokens.
* Comparison between **Cookie** usage and the `Authorization` header with explicit storage.
* `Set-Cookie` attributes:
  * The `httpOnly` attribute and the protection against XSS attacks.
  * The `SameSite` attribute and the protection against CSRF attacks.
  * The `secure` attribute.

## <a name="lesson-34">Lesson 34 - JavaScript EventSource API for SSE; Manage SSE at Backend;</a>

* JavaScript `EventSource` API.
* `new EventSource(url)` and listen to events.
* Manage `EventSource` in React `useEffect()`
* Auto-reconnect handled by the browser with optional `Last-Event-ID` resume.
***
* Agenda Web App with SSE for updated `TimeSlot` instances -  Controller and Service to manage SSE:
<a href="http://yuml.me/preview/1a271126">
  <img height="300" src="http://yuml.me/1a271126.svg">
</a>

## <a name="lesson-36">Lesson 36 - Agenda Frontend React</a>

* Custom React hooks: `useFetch()`, `useEvenListener()`;
* Manage Authentication and Context.

## <a name="lesson-41">Lesson 41 - Nginx, Deployment and Load Balancing</a>

* Docker each container gets a unique hostname that assigns it the possibility of being identified within the Docker network.
* Load balancing
* Improving performance via horizontal scaling.
* High availability by using multiple nodes.
* Balancing policies, such as "round-robin".
* Retry policies.
