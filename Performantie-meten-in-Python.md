```Python
import random
import time

# Maakt een lijst van grootte n met elementen willekeurig gekozen tussen 0 en n-1
def getRandomList(n):
    xs = []
    for i in range(n):
        xs.append(random.randrange(n))
    return xs

def testPerformanceForSizeSingleRun(sort, n, f):
    xs = getRandomList(n)
    if sort:
        xs.sort()
    startTime = time.perf_counter()
    f(n, xs)
    doneTime = time.perf_counter()
    return doneTime - startTime

def testPerformanceForSize(sort, n, f):
    nbRuns = 10
    totalTime = 0
    for i in range(nbRuns):
        totalTime += testPerformanceForSizeSingleRun(sort, n, f)
    averageTime = totalTime / nbRuns
    return averageTime

def testPerformance(sort, f):
    n = 16
    while True:
        testTimeStart = time.perf_counter()
        runTime = testPerformanceForSize(sort, n, f)
        testTimeEnd = time.perf_counter()
        print("size: % 8d; run time: %fs" % (n, runTime))
        if testTimeEnd - testTimeStart > 1:
            break
        n = n * 4

def linearSearch(x, xs):
    i = 0
    while i < len(xs) and xs[i] < x:
        i += 1
    return i

def binarySearch(x, xs):
    pass # Vul hier jouw implementatie in!

print("Linear search:")
testPerformance(True, lambda n, xs: linearSearch(random.randrange(n), xs))
print("Binary search:")
testPerformance(True, lambda n, xs: binarySearch(random.randrange(n), xs))
```