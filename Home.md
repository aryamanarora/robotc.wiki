Some notes.

## Turning

### Pivot turns
The most recent code used for pivot turns is this:

```c
void pivot_turn(float degrees) {
	nSyncedTurnRatio = -100;
	nMotorEncoder[motorB] = 0;
	nMotorEncoderTarget[motorB] = 350 * (degrees/180);
	if (degrees > 0) {
		motor[motorB] = 20;
	}
	else {
		motor[motorB] = -20;
	}

	while(nMotorRunState[motorB] != runStateIdle) {}
	nSyncedTurnRatio = 100;
	motor[motorB] = 0;
}
```

`nMotorEncoderTarget[motorB]` seems to vary daily though... expect anything between `350 * (degrees/180)` and `390 * (degrees/180)`.