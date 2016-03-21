This library will turn on the watchdog timer and by default set it too 500ms.  If any single function takes longer than 500ms, the Arduino will reset and start over.  

This is useful where a bug in the code may cause an intermittent hang and rather than have your project just hang, it will reset to a known good state.  But this all requires that the developer make sure to use the Tasks to keep a single function to a small atomic piece of work of 500ms or less.  

The length of the WatchDog Timer can be changed by passing in one of the flags defined in wdt.h for the supported timer lengths to the loop method.

```
void loop()  
{  
  taskManager.Loop(WDTO_1S); // use one second watch dog timer  
}  