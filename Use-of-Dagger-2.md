# Dagger 2 Dependency Injection

Dagger 2 is used as the Dependency Injection framework for this application.  This wiki page is to attempt to describe how the application is wired up.

There are 3 main pieces to the use of Dagger 2:
1. EatOutLogApplication class -> The Android Application class, and where we tell Dagger 2 to build our ApplicationComponent (and start all the dependency injection isms)
2. ApplicationComponent / ApplicationModule -> The main (or root) Dagger component and module.  This duo is responsible for exposing the Android Application Context for injection, which it receives from the Application class when it is built, and makes it available for injection in other Dagger controlled classes.  It also passes on Dagger injected items received from sub components (like the specific repository classes)
3. RepositoryComponent / RepositoryModule -> Responsible for providing all the Repository (Database) access classes to Dagger, along with 'new'ing them up with the Application Context it received from Dagger (via ApplicationComponent / Module)


The instantiation process looks like this:

Android (starts app)   
  -> EatOutLogApplication (builds with context)   
    -> ApplicationComponent / ApplicationModule (passes context and builds)   
      -> RepositoryComponent / RepositoryModule (returns database access objects)   
    -> ApplicationComponent (injects Dagger @Inject items to views)   
-> App is shown on phone!   