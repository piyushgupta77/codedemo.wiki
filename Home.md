Welcome to the codedemo project

This project is based on MVP clean architecture alternatively called MVP onion architecture. You can read more about this at https://github.com/android10/Android-CleanArchitecture

This is a simple app when started makes a API call to download data from a API and store it in SQLite database using Room library. This app works seamlessly for offline viewing of data. It is based on reactive programming approach and uses RxJava for same. JUnit test cases are added for respective functionalities and ensure 100% coverage of business logic.

3rd party libraries used :
1) Dagger for dependency injection
2) RxJava for following reactive programming approach
3) Rxlifecycle2 for managing Rx observables with Android activity lifecycle 
4) Room for database handling
5) Mockito to mock dependencies for unit testing
6) OkHttp and retrofit to make network calls
7) Moshi for JSON data parsing

Future work
1) Adding Espresso tests
2) Coverage report filtering
3) Adding CI pipeline
