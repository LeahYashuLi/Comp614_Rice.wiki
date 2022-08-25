![image](https://user-images.githubusercontent.com/112045381/186764110-3c48ee9f-9c25-4062-a2a9-4029f38fa03b.png)

Exception : we divide -9 by 4( the remainder cannot be negative) 

When we discuss hours on the clock -- assuming that we're using standard time rather than military time --, we're basically performing arithmetic modulus 12. We go from 1:00 (am), to 2:00 (am), ... to 11:00 (am), to noon, and then back to 1:00 (pm). There's no 13:00; instead, we wrap back around to 1:00. This is because 13 % 12 yields 1. We can similarly convert any number of hours  in military time to its corresponding number of hours in standard time by taking  % 12. Now, this isn't a perfect analogy, because there's one exception: in standard time, we still refer to 12:01 as 12:01 rather than 0:01. But if we ignore this one exception, the general principle holds. 

Extending this clock to negative numbers, what is -9 % 12? To compute this, we can think of the clock hands as moving counter-clockwise rather than clockwise. If we start at 12 and move counter-clockwise by 9, we end up at 3. Therefore, -9 % 12 yields 3. If we want to compute -15 % 12, we need to go another 6 hours counter-clockwise, which leaves us at 9.

![image](https://user-images.githubusercontent.com/112045381/186765794-38c9bb94-2671-46e7-91bc-7d3fe50982cf.png)


Now, let's return to our original example: -9 % 4. Since we're now doing arithmetic modulus 4 rather than modulus 12, we need to imagine that we have a circle with 4 lines on it, labeled (going in clockwise order) 0, 1, 2, and 3. To compute -9 % 4, we start at the 0 and go 9 ticks counter-clockwise. This takes us through the following positions: 3, 2, 1, 0, 3, 2, 1, 0, and then finally 3: our result. 

eg2: -8%3=1