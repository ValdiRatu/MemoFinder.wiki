## Fib
```Python
def fib(n):
    if n == 0 or n == 1:
        return 1
    return fib(n-1) + fib(n-2)

if __name__ == "__main__":
    fib(5)
```
Solution
```Python
fib_memo = {}
def fib(n):
    if n in fib_memo:
        return fib_memo[n]

    if n == 0 or n == 1:
        return 1
    fib_memo[n] = fib(n-1) + fib(n-2)
    return fib_memo[n]
```

## Robber recursive
```Python
# https://leetcode.com/problems/house-robber
def house_robber(nums):
    return recursive_robber(nums, len(nums) - 1)

# recursive house robber solution
# 0 <= i < len(nums)
def recursive_robber(nums, i):
    if i == 0: return nums[0]
    if i == 1: return max(nums[0], nums[1])

    return max(recursive_robber(nums, i-1), nums[i] + recursive_robber(nums, i-2))

if __name__ == "__main__":
    house_robber([1,2,3,1,2,7,9,3,1,3,2,1])

```

Solution
```Python
robber_memo = {}
def recursive_robber(nums, i):
    if i in robber_memo:
        return robber_memo[i]

    if i == 0: return nums[0]
    if i == 1: return max(nums[0], nums[1])

    robber_memo[i] = max(recursive_robber(nums, i-1), nums[i] + recursive_robber(nums, i-2))
    return robber_memo[i]
```

### Heavy loop
This example, although each `heavyComputation` call takes a long time, cannot be solved using memoization. Our graph should be able to show that
```Python
import time

def veryImportantLoop(l):
    ret = []
    for i in range(l):
        ret.append(heavyComputation(i))
    return ret


def heavyComputation(n):
    time.sleep(1)
    return n+1

if __name__ == "__main__":
    veryImportantLoop(5)
```

# Weighted Job Scheduling
```Python
from functools import cmp_to_key

def jobComparator(s1, s2):

    return s1[1] < s2[1]

def latestNonConflict(arr, i):

    for j in range(i - 1, -1, -1):
        if arr[j][1] <= arr[i - 1][0]:
            return j

    return -1

def findMaxProfitRec(arr, n):

    if n == 1:
        return arr[n - 1][2]

    inclProf = arr[n - 1][2]
    i = latestNonConflict(arr, n)

    if i != -1:
        inclProf += findMaxProfitRec(arr, i + 1)

    exclProf = findMaxProfitRec(arr, n - 1)
    return max(inclProf, exclProf)

def findMaxProfit(arr, n):
    arr = sorted(arr, key=cmp_to_key(jobComparator))
    return findMaxProfitRec(arr, n)


if __name__ == "__main__":
    values = [(3, 10, 20), (1, 2, 50),
              (6, 19, 100), (2, 100, 200)]

    n = len(values)

    findMaxProfit(values, n)
```

# Video Service
```Python
import time

videos = ["video1", "video2", "video3", "video4", "video5", "video6"]

def getVideos(index):
    time.sleep(0.5)
    return videos[index]

if __name__ == "__main__":
    # this should simulate a case of a video service
    # all videos are being accessed at least once
    # few get accessed very frequently
    for i in range(len(videos)):
        getVideos(i)
        getVideos(1)
        getVideos(2)
```