# User Study Format
- Ask the user about their experience with code analysis tools
- Ask about their coding experience and whether they know about memoization
- Introduce the user to the tool and run sample code

```python
def fib(n):
    if n == 0 or n == 1:
        return 1
    return fib(n-1) + fib(n-2)

if __name__ == "__main__":
    fib(5)
```
- We asked the user to first explore the tool and explain what they see
- Once the user understands the basics of the tool, we ask them to look at different problems and figure out where memoization should take place

# User 1: Alyssa
- Experience with coding through biology research
- Never user code analysis tools
- Know about memoization as a concept of caching
- User did problem [fib](https://github.students.cs.ubc.ca/CPSC410-2022W-T1/Project2Group2/wiki/User-Study-Code-Problems#fib)
- Liked the ease of use
- Instantly can see that some calls for fib can be cached
- Although the user knew that caching would help, they could not come up with the most efficient code. Instead, they chose to hard code some values of fib --> can be attributed to their background in biology and not CS
- The user tried to use `fib(7)`, however, they said it became too cumbersome to go through the tree
- The user asked if there is a way to truncate the tree or have a different view

# User 2: Fumi
- Experience with coding through lab research
- Currently working at BC Cancer as RA
- Mainly uses Python and R
- Knows a little about memoization
- User did all three problems at [User Study Code Problems](https://github.students.cs.ubc.ca/CPSC410-2022W-T1/Project2Group2/wiki/User-Study-Code-Problems)
### Fib Sequence
- User quickly recognized that there are many repeating calls of fib with the same arguments
- The user was unsure though if they have the same return value but assumed they do have the same value because of color
- The user suggested caching the calls in order to optimize the script
- Had a good experience with the front end and said it was intuitive to use
- Was unsure what color meant in the graph
### Robber Recursive
- Similarly to fib, the user quickly managed to see identical calls
- Said the graph was too hard to navigate since every node was very wide and the tree had a high depth level
- Asked if there is a way to truncate the tree or get some kind of summary graph
### Heavy Loop
- The user was able to see that although every call was taking a long time, it was not possible to memoize since there were no repeated calls
- He did suggest, based on the graph, to cache these in case they get repeated in the future

# Reflections
- User liked the tree graph and intuitiveness of it
- The didn't like when the graph became too wide and you had to scroll through it to understand it
- All the users were able to see where memoization is needed and where it is not needed

