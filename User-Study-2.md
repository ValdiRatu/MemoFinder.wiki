# User study format

First to introduce the user to our tool, we use the default python code that populates the text box when the page is loaded:
```python
def fib(n):
    if n == 0 or n == 1:
        return 1
    return fib(n-1) + fib(n-2)

if __name__ == "__main__":
    fib(5)
```

The user runs the above code in our tool and explores the various screens.

After the user was acquainted we move on to a larger python module:
```python
import time
def fib(n):
    if n == 0 or n == 1:
        return 1
    return fib(n-1) + fib(n-2)

def veryImportantLoop(l):
    ret = []
    for i in range(l):
        ret.append(heavyComputation(i))
    return ret

def heavyComputation(n):
    time.sleep(1)
    return n+1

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
    fib(5)
    house_robber([1,2,3,1,2,7,9,3,1,3,2,1])
    veryImportantLoop(5)
```
The user is then tasked with determining where in the code we should consider implementing memoization, based on the information provided by the tool.

Afterwards, the user's thoughts on the tool's features were recorded

# User 1: Steve
## Tree View:
- Steve felt that for larger trees, the tree view was annoying to use:
    - Didn't like how much horizontal scrolling had to be done to look over the nodes in the tree
        - Had to click and drag from the right many times before he was able to find the the child node of a function call (Steve was using a Windows Desktop and a mouse that didn't support horizontal scrolling)
    - Felt that the tree should have centered on the root when loaded
        - currently centers on the left-most node
    - When zooming out(even a little bit), the nodes got too small to read
    
- Steve liked that the edges of the tree contained the line numbers at which the sub-calls were made
- Steve liked how he could click and drag the tree nodes to move them around
    - However, he thought this wouldn't be very helpful in practice
- Steve would have prefered that problematic nodes (ie. red nodes) should have been grouped closer together

## Grid View
- Steve assumed that the grid view was a bit unintuitive
    - He first had to hover over the squares and check each's time to figure out that they are sized and coloured based on runtime
- Steve said he would have prefered the data be compiled into a pie chart

## Table View
- Steve really liked how the table was sorted and how the first items were the most suitable for optimization
- Had some confusion as to how the values for the `Estimated Time` column were calculated
- Confused by the meaning of a `0` value for `Memoization Score`. Assumed that this was a rounding error from sig figs

## Overall
- Steve was able to correctly identify which functions would have benefitted from memoization
- When working, Steve noticed that the line numbers reported in the Table View and Tree View no longer lined up with the actual line numbers of function calls in the code editor due to the inserted comment

# User 2: Bob
## Tree View
- Bob thought that the Tree View was unusable for larger trees
    - When zooming out to the point where you could see the whole tree, the nodes themselves were unreadable
    - Bob thought that some of the nodes were too wide (ie, the `recursive_robber` nodes) and suggested somehow shortening them
    - Would have liked a method to collapse subtrees

## Grid View
- Bob thought the differences in sizes and colours weren't too distinct between grid nodes
    - the nodes he was looking at had a time of 50ms and 1000ms

## Table View
- Bob thought this view was the most useful for determining where to start optimizing
- Bob liked the details provided such as call quantities, and estimated time saved
- Bob thought that the view would be more helpful if the table rows were grouped based purely on functions instead of function calls with distinct parameters
    - Just based on how memoization works as it is implemented on a per-function level rather than for specific function calls
