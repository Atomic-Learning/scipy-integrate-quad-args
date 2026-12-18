When calling `scipy.integrate.quad()`{.python}, the first argument of the function you pass will be used as the variable of integration. Any additional arguments required by your function can be passed using the `args`{.python} parameter of `scipy.integrate.quad()`{.python}. 

`args`{.python} should be sequence of values (such as a list, tuple or NumPy array). The first of these will be passed to the second argument of your function, the second to the third argument, and so on.

# Example

In this example, we want to integrate a series of quadratic functions of the form:

$$f(x) = ax^{2} + bx + c$$

The integration will be carried out with respect to the variable $x$, with $a$, $b$ and $c$ being constants in each integration.

We can achieve this by defining a common function that takes $x$, $a$, $b$ and $c$ as arguments and returns the value of the quadratic function for those parameters. We can then pass this function to `scipy.integrate.quad()`{.python}, using the `args`{.python} parameter to provide the values of $a$, $b$ and $c$ for each integration.


```py-cell
from scipy.integrate import quad

def quadratic(x, a, b, c):
    return a*x**2 + b*x + c

# Integrate 2x^2 + 3x + 4 over the interval [0, 1]
result = quad(quadratic, 0, 1, args=(2, 3, 4))
print(result)

# Integrate 5x^2 + 6x + 7 over the interval [10, 20]
result = quad(quadratic, 10, 20, args=(5, 6, 7))
print(result)
```

# Benefits

The main benefit of using the `args`{.python} parameter is that it allows a function to be reused with different sets of parameters without having to define multiple functions for each specific case. This reduces the amount of redundant code and makes your code more modular and easier to maintain.

Additionally, using `args`{.python} allows you to integrate functions that have more than one parameter.
