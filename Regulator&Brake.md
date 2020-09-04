Regulator and train brake are the two controls that require an analog value. Both have a function mode to be choose because each train requires specific operation controls. Using the incorrect mode results in incorrect command duration and wrong lever response.
### Regulator
The setThrottle(value, mode) function requires a value between 0 and 4000.
Available operation modes are: THROTTLE_NORMAL, THROTTLE_REDUCED and THROTTLE_MINIMAL.
### Train brakes
The setBrake(value, mode) function requires a value between 0 and 1000.
Available operation modes are: BRAKE_NORMAL and BRAKE_EXTENDED.

### Configuration table
| Locomotive    | Regulator           | Train brake |
| ------------- |:-------------:| -----:|
| BR101      | THROTTLE_NORMAL  | BRAKE_NORMAL    |
| Class 101 DMU  | THROTTLE_MINIMAL | BRAKE_NORMAL   |
| Class 801  | THROTTLE_MINIMAL | NOT_REQ   |
| DASH 8-40 CW  | THROTTLE_MINIMAL | BRAKE_NORMAL   |
| ICE 3M  | THROTTLE_MINIMAL | BRAKE_EXTENDED   |
| 8-12 Allegra  | THROTTLE_REDUCED | BRAKE_EXTENDED   |
| V200  |  ??? | BRAKE_NORMAL  |
| GE P42DC     | ???  | ???    |
| BR294      | THROTTLE_NORMAL  |  ???            |
| Class 47   | ??? | BRAKE_NORMAL  |
| Class 37  | ??? | ???   |
| Class 55  | THROTTLE_MINIMAL | ???   |
| Class 483  | ??? | ???   |
| Class 166 DMU  | ??? | ???  |

Please note that steam engines are not currently supported.
_Please open a pull request if you wish a locomotive to be added to the list._