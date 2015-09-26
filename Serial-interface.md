The Arduino listens for 4-byte commands and sends 2-byte statuses over the serial interface at 9600 baud. The first byte of both is always an octal number that corresponds to an action.

### Commands

| First byte | Second byte | Third byte | Fourth byte | Description                                     |
| ---------- | ----------- | ---------- | ----------- | ----------------------------------------------- |
| 000        |             |            |             | Asks for a ready response.                      |
| 010        |             |            |             | Asks for the number of drives.                  |
| 011        |             |            |             | Resets all drives.                              |
| 012        | *n*         |            |             | Resets drive *n*.                               |
| 020        | *a*         | *f1*       | *f2*        | Sets the drive *a* frequency to *f1* + *f2* Hz. |

### Statuses

| First byte | Second byte | Description                             |
| ---------- | ----------- | --------------------------------------- |
| 000        |             | The controller is ready.                |
| 001        |             | The last submitted command was invalid. |
| 010        | *n*         | There are *n* active drives.            |
| 011        |             | All drives were reset.                  |
| 012        | *a*         | Drive *a* was reset.                    |

### Examples

Playing a note with Python:

```python
import serial

s = serial.Serial('/dev/ttyACM0', 9600)

# set drive 0 to a tuning A (440 Hz = 220 + 220)
s.write(chr(020) + chr(0) + chr(220) + chr(220))

# stop drive 0 from playing
s.write(chr(020) + chr(0) + chr(0) + chr(0))

# reset state of all drives
s.write(chr(011) + chr(0) + chr(0) + chr(0))
```