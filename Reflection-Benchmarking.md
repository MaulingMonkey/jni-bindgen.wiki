# x64

```
C:\local\jni-bindgen\jni-bindgen-reflection>cargo test --release -- --nocapture
```

| path                                                  | load jdk      | Object    | Object2   | gather all    | deserialize   |
| ----------------------------------------------------- | -------------:| ---------:| ---------:| -------------:| -------------:|
| android-7\android.jar                                 |  3.983 ms     | 0.147 ms  | 0.002 ms  |  58.679 ms    |   177.670 ms  |
| android-8\android.jar                                 |  3.768 ms     | 0.125 ms  | 0.003 ms  |  59.866 ms    |   182.848 ms  |
| android-9\android.jar                                 |  4.776 ms     | 0.184 ms  | 0.002 ms  |  68.461 ms    |   193.941 ms  |
| android-10\android.jar                                |  4.419 ms     | 0.242 ms  | 0.003 ms  |  57.269 ms    |   194.047 ms  |
| android-11\android.jar                                |  5.938 ms     | 0.157 ms  | 0.003 ms  |  71.662 ms    |   207.096 ms  |
| android-12\android.jar                                |  7.111 ms     | 0.167 ms  | 0.002 ms  |  74.765 ms    |   209.187 ms  |
| android-13\android.jar                                |  8.157 ms     | 0.155 ms  | 0.002 ms  |  73.737 ms    |   214.487 ms  |
| android-14\android.jar                                |  9.931 ms     | 0.144 ms  | 0.002 ms  |  90.243 ms    |   220.740 ms  |
| android-15\android.jar                                |  8.200 ms     | 0.125 ms  | 0.002 ms  |  90.775 ms    |   222.849 ms  |
| android-16\android.jar                                |  8.457 ms     | 0.159 ms  | 0.002 ms  |  91.579 ms    |   229.062 ms  |
| android-17\android.jar                                |  7.209 ms     | 0.245 ms  | 0.003 ms  | 115.063 ms    |   237.579 ms  |
| android-18\android.jar                                |  8.489 ms     | 0.138 ms  | 0.002 ms  | 117.329 ms    |   239.209 ms  |
| android-19\android.jar                                |  8.044 ms     | 0.127 ms  | 0.003 ms  | 120.395 ms    |   249.497 ms  |
| android-20\android.jar                                | 10.280 ms     | 0.236 ms  | 0.002 ms  | 120.134 ms    |   251.906 ms  |
| android-21\android.jar                                |  9.964 ms     | 0.182 ms  | 0.002 ms  | 136.146 ms    |   276.397 ms  |
| android-22\android.jar                                | 10.323 ms     | 0.164 ms  | 0.002 ms  | 133.447 ms    |   277.029 ms  |
| android-23\android.jar                                |  9.751 ms     | 0.138 ms  | 0.020 ms  | 129.260 ms    |   272.721 ms  |
| android-24\android.jar                                |  8.988 ms     | 0.134 ms  | 0.002 ms  | 133.592 ms    |   310.403 ms  |
| android-25\android.jar                                |  9.566 ms     | 0.121 ms  | 0.002 ms  | 155.382 ms    |   328.011 ms  |
| android-26\android.jar                                | 10.885 ms     | 0.129 ms  | 0.003 ms  | 152.045 ms    |   370.015 ms  |
| android-27\android.jar                                | 10.345 ms     | 0.159 ms  | 0.002 ms  | 152.512 ms    |   338.543 ms  |
| android-28\android.jar                                | 11.453 ms     | 0.173 ms  | 0.002 ms  | 150.432 ms    |   356.915 ms  |
| android-29\android.jar                                | 11.114 ms     | 0.145 ms  | 0.004 ms  | 143.123 ms    |   376.452 ms  |
| C:\Program Files\Java\jdk-13.0.1                      |  0.698 ms     | 0.116 ms  | 0.040 ms  |  17.558 ms    | 2,518.425 ms  |
| C:\Program Files\Java\jdk1.8.0_231                    | 17.645 ms     | 0.133 ms  | 0.002 ms  | 163.288 ms    | 1,455.125 ms  |
| C:\Program Files\Java\jre1.8.0_241                    | 17.546 ms     | 0.075 ms  | 0.002 ms  | 160.636 ms    | 1,354.947 ms  |
| C:\Program Files\AdoptOpenJDK\jdk-13.0.1.9-hotspot    |  1.381 ms     | 0.128 ms  | 0.020 ms  |  18.655 ms    | 2,584.032 ms  |
| C:\Program Files\AdoptOpenJDK\jdk-13.0.1.9-openj9     |  0.902 ms     | 0.198 ms  | 0.074 ms  |  15.327 ms    | 2,238.280 ms  |
| C:\Program Files\AdoptOpenJDK\jdk-8.0.232.09-hotspot  | 17.525 ms     | 0.139 ms  | 0.002 ms  | 161.291 ms    | 1,472.840 ms  |
| C:\Program Files\AdoptOpenJDK\jre-11.0.5.10-hotspot   |  0.841 ms     | 0.132 ms  | 0.018 ms  |  14.846 ms    | 1,833.971 ms  |
| C:\Program Files\AdoptOpenJDK\jre-12.0.2.10-hotspot   |  0.666 ms     | 0.111 ms  | 0.040 ms  |  14.693 ms    | 1,843.276 ms  |
| C:\Program Files\AdoptOpenJDK\jre-13.0.1.9-hotspot    |  0.645 ms     | 0.110 ms  | 0.038 ms  |  14.461 ms    | 1,896.681 ms  |
| C:\Program Files\AdoptOpenJDK\jre-8.0.232.09-hotspot  | 17.480 ms     | 0.095 ms  | 0.002 ms  | 159.779 ms    | 1,471.946 ms  |
