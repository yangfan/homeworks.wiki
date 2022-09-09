```
Author: yangfan
Branch: hw2
Commit: 70131c33b1b877cec74f02f30fbc7e3a00f39f74
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 2 | Fortune teller | Build succeeded | ✅ |
|  |  | Fortune telling checks out for you in spring | ❌ |
|  |  | Fortune telling checks out for me in autumn | ❌ |

# Encountered errors

<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for you in spring</b></summary>

**`stderr`**
```apiblueprint
Given input: ''
Your output 'Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter adjective:
Please enter another adjective:
name size: 3, ends size: 3end idx; 0
You, the clever STL guru that eats UB for breakfast'
Expected output: 'Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:

Here is your description:
You, the clever STL guru that eats UB for breakfast'
```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter adjective:
Please enter another adjective:
name size: 3, ends size: 3end idx; 0
You, the clever STL guru that eats UB for breakfast

```

--------

</details>


<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for me in autumn</b></summary>

**`stderr`**
```apiblueprint
Given input: ''
Your output 'Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter adjective:
Please enter another adjective:
name size: 1, ends size: 3end idx; 1
I, the clever coding beast that finds errors quicker than the compiler'
Expected output: 'Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:

Here is your description:
I, the clever coding beast that finds errors quicker than the compiler'
```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter adjective:
Please enter another adjective:
name size: 1, ends size: 3end idx; 1
I, the clever coding beast that finds errors quicker than the compiler

```

--------

</details>

--------
With ❤️ from Homework Bot 🤖
