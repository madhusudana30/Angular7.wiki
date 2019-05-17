**Create components for each functionality to reuse across Application.**

Root Component <app-root>, which will bootstrap when application starts up. <app-root> is listed in index.html

**How to create a Component:**

* Add your component to Root Component.

* Component is Type script class, Angular can instantiate.

* Create a typescript class, Annotate with @Component Directive to add other details or attributes.

* import the component from Angular core package.
* Component Directive attributes are:
* selector is must be unique. (HTML selector or tag)
* template url: pass with relative path. same directory then start with ./ (component html file name)

* component file name for example: server.component.ts (type script file)
* Template for example: server.component.html

* Register the component in App module under declaration attribute in @NgModule directive.
* and import the same. So webpack builds all required modules or components to run application.

* Add newly created component in app.component.html do not add in index.html (this only will have root component <app-root>).
   *   add selector tag <></> in app.component.html file.

* There is ng command in Angular CLI to generate template of Angular component

* ng g c yourcomponentname.

*  or

* ng generate component yourcomponentname

 It generate html,ts,specs.ts,css files
 specs.ts file for unit test.


