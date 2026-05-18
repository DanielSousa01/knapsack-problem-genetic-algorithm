To test this code, you can use the following commands:

```bash
./gradlew run
```
This will execute the main function in the `Main.kt` file, that will only run all the implementations with the respective prints.

```bash
./gradlew jmh
```
This will run the JMH benchmarks, allowing you to measure the performance of the different implementations. The results will be printed in the console and also saved in the `build/reports/jmh` directory in JSON format.