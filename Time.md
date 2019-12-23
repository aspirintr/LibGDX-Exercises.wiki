* `TimeUtils.nanoTime();`
* `MathUtils.nanoToSec`
```java

// Set the initialTime
initialTime = TimeUtils.nanoTime();
float elapsedNanoseconds = TimeUtils.nanoTime() - initialTime;
float elapsedSeconds = MathUtils.nanoToSec * elapsedNanoseconds;
```