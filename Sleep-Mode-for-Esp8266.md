The Esp8266 sleep support in this library will allow you to enter a low power mode by calling `EnterSleep()`.  This method requires a duration of how long to sleep in microseconds.  It also takes optional parameters to control the WiFi features and to store state that can be retrieved when the Esp8266 wakes up.

```
    void EnterSleep(uint32_t microSeconds, 
        void* state = NULL, 
        uint16_t sizeofState = 0, 
        WakeMode mode = WAKE_RF_DEFAULT);
```

There is a hardware requirement to make the timed wake up work.  The `GPIO16` (WAKE) pin must be connected to the `RST` pin, otherwise it will never wake up.

The WakeMode effects the WiFi radio.  The default should be good for most sketches, but it is exposed for those who need more control.  The explanation of the modes is not covered here and a search online for WakeMode or RFMode will provide the details.

The Esp8266 will wake up by restarting the complete sketch.  Due to this, all running state is lost unless it saved and then checked and retrieved in `setup()`.

## Simple sleep and wake
This is a simple example of how to enter sleep and react when the Arduino wakes up from sleep.  60 seconds after the call to `EnterSleep()` the Esp8266 will restart the sketch; where the check for `RestartedFromSleep()` can be used to do specific work as needed.

```
TaskManager taskManager;

void setup() {
  if (taskManager.RestartedFromSleep()) {
    // wake from sleep
  }
  else {
    // normal boot
  }
}

// somewhere in code, enter sleep for 60 seconds or external interrupt
  taskManager.EnterSleep(60 * 1000000); // 60 seconds
```

## Sleep with saved state
This example demonstrates how to enter sleep and save some state so that when you wake, you are given context to apply  when the Arduino wakes up from sleep.  60 seconds after the call to `EnterSleep()` the Esp8266 will restart the sketch; where the check for `RestartedFromSleep()` can be used to do specific work as needed.

```
TaskManager taskManager;

struct SleepState {
  // replace the contents with what you need
  // avoid the String class and use char[#] instead
  uint16_t someValue; 
  uint8_t anotherValue;
};

void setup() {
  SleepState state;
  if (taskManager.RestartedFromSleep(static_cast<void*>(&state), sizeof(state))) {
    // wake from sleep
    // state now contains what ever you stored in it when you called EnterSleep()
    if (state.anotherValue == 0) {
      // sleep called from second location
    }
    else {
      // sleep called from first location
    }
  }
  else {
    // normal boot
  }
}

// somewhere in code, enter sleep for 60 seconds or external interrupt
  SleepState state;
  state.someValue = 3333; 
  state.anotherValue = 42;
  taskManager.EnterSleep(60 * 1000000, &state, sizeof(state)); // 60 seconds

// another somewhere in code, enter sleep for 60 seconds or external interrupt
  SleepState state;
  state.someValue = 3333; 
  state.anotherValue = 0;
  taskManager.EnterSleep(60 * 1000000, &state, sizeof(state)); // 60 seconds
```

