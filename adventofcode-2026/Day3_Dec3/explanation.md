# advent of code Day 3
>the part 1 problem is we need to find number of squares in the given graph or list and comming to part 2 we need to find sqaures even they are rotated means a square in any position and angle



### some info
> yeah first I taken a small graph from the examples not the input given to me and build code on it, yeah after spedning much time and doing modifications it worked perfectly I though I did it, bur when I given I actual input it failed and I tried with other examples also but it failed then I found it worked for the example I took
> so I asked chatpgt when wrong give me hints, it given me hints so I found I was taking column instead of row, I changed it then it worked for one of then example I took, but later again it failed for the main input
> so this time I asked chatgpt expalin me what I was doing wrong, so it did I found my point, the lopp which is messing with the inputs from starting is not even needed and I found that my code is not only checking squares but rectangles also, so with that one hint I replace the loop with conditions so it worked, it fianlly worked for all the inputs
>The code that made me wrong:
`for i in range(len(grid)):
    for j in range(len(grid[0])):
        if grid[i][j] =="#":
            # print(grid[i][j])
            for k in range(i+1,len(grid)):
                if grid[k][j] =="#":
                    # print(grid[k][j])
                    for l in range(j+1,len(grid[0])):
                        if grid[k][l]=="#":
                            for m in range(k-1,i-1,-1):
                                if grid[m][l]=="#":
                                    total+=1
                                else:
                                    continue
                        else:
                            continue
                else:
                    continue


print(total)`


***coming to part 2**
>really the part 2 is wow thing, if we learned part 1 we cn easily go through the part 2, but but but we miss things
> this part 2 showed me how maths is important in programming, I know maths is needed in programming but I didn't came to know where and how much deep we use
> here in this part the formulas like :
`
All four sides equal.
Both diagonals equal.
One diagonal squared equals twice one side squared.
`
> we need to check all this conditions and then the code I written worked only for some types of graphs, then by the hint of chatgpt I intrduced a small checks like `(x, y) > (i, j)` in every loop so the next # will be checked after this #
> so finallt it started working I got exicted and given my input, but then it stuck. I came to know the input size is too large and my loops are crazy, they are taking the time complexity to next level where my execution just goes on, then chatgpt told me one optimization - to just take # pos first and then just check then with out looping all the points, so then I done and it also just took time means it is just struck there, chatgpt told me do more optimization but it's going like that, so I checkd the github for the solution and it has the best optimized one
> the optimized solution is too fast and this is the one:
`

from itertools import combinations

# Collect all # positions
grid = [line for line in data.splitlines() if line.strip()]

trees = set()

for i, row in enumerate(grid):
    for j, char in enumerate(row):
        if char == "#":
            trees.add((i, j))

total = 0

# Select every pair of points
for (x1, y1), (x2, y2) in combinations(sorted(trees), 2):

    # Vector between the two points
    dx = x2 - x1
    dy = y2 - y1

    # Rotate the vector 90 degrees
    p = (x2 - dy, y2 + dx)
    q = (x1 - dy, y1 + dx)

    # Check whether the other two corners exist
    if p in trees and q in trees:
        total += 1

# Each square is counted twice
total //= 2

print("Total squares:", total)
`

**SO by solving this problem I came to know that I can code things but my code is not optimized I need to write Optimized code so from this time I keep on learning towards this direction**