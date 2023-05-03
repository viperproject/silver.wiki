Here are some resources to profile Viper, tested on Ubuntu 22.04.

## [VisualVM](https://visualvm.github.io/)
* [VisualVM](https://visualvm.github.io/) Can be used to profile **Java/Scala code**.
* To profile Silicon it's important to launch VisualVM with 1G of stack space. This can be done writing `visualvm_default_options="$visualvm_default_options -J-Xss1G"` into `~/.visualvm/<version>/etc/visualvm.conf`.

![image](https://user-images.githubusercontent.com/4523232/230132256-fc9857f7-e3a1-462d-8121-5f20f6f87013.png)

## [JetBrains dotTrace](https://www.jetbrains.com/profiler/)
* [JetBrains dotTrace](https://www.jetbrains.com/profiler/) can be used to profile **dotnet code** (i.e. Boogie).
* Academic licenses are free.

![image](https://user-images.githubusercontent.com/4523232/230133731-254783ae-4e82-4258-8a08-b153aa0f00e9.png)

## [Hotspot](https://github.com/KDAB/hotspot)
* [Hotspot](https://github.com/KDAB/hotspot) can be used to profile applications composed of **multiple processes**.
* It uses `perf record` under the hood.
* It can show where Z3 spends its time.

![Screenshot from 2023-04-05 16-31-18](https://user-images.githubusercontent.com/4523232/230129505-3b562d23-8324-4400-9ed6-58d6b9230e77.png)
![Screenshot from 2023-04-05 16-37-00](https://user-images.githubusercontent.com/4523232/230129603-e2e4c613-e6d1-4b01-b3dc-c534418c2b63.png)

## Other tools
* The [YourKit](https://www.yourkit.com/java/profiler)/[JProfiler](https://www.ej-technologies.com/products/jprofiler/overview.html) commercial profilers might be better than VisualVM, but they require a license. They provide free licenses for open-source projects, but only after adding their logo and link on the webpage of the project.

