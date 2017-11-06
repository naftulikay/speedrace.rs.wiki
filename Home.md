Tested on my local laptop, Intel(R) Core(TM) i7-4870HQ CPU @ 2.50GHz, with 500 million iterations:

![](https://i.imgur.com/KBzXmJj.png)

Using simple division, I'm able to calculate that each loop iteration takes on average:

 - `parking_lot`: `204.49` nanoseconds per iteration
 - `std::sync`: `241.21` nanoseconds per iteration
 - `spinlock`: `74.39` nanoseconds per iteration