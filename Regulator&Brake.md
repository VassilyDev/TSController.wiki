Regulator and train brake are the two controls that require an analog value. Both have a function mode to be choose because each train requires specific operation controls. Using the incorrect mode results in incorrect command duration and wrong lever response.
### Regulator
The setThrottle(value, mode) function requires a value between 0 and 4000.
Available operation modes are: THROTTLE_NORMAL and THROTTLE_REDUCED.
### Train brakes
The setBrake(value, mode) function requires a value between 0 and 1000.
Available operation modes are: BRAKE_NORMAL and BRAKE_EXTENDED.

### Configuration table
| Locomotive    | Rregulator           | Train brake |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

_Please open a pull request if you wish a locomotive to be added to the list._