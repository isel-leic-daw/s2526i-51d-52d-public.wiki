**Lessons:**
* _09-09-2024_ - [Lesson 01 - DAW intro and distinguish from IPW and LS](#lesson-01)
* _09-09-2024_ - [Lesson 02 - DI and IoC and Spring Context](#lesson-02)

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
  * WebPack module bundler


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
