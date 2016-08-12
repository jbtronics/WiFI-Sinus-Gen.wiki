# API-Documentation

The API to control the generator is very simple: You send GET-Requests via HTTP to some specific "sites".
As the GET-Params you send the param you want to change/get and the value it should have: So all Commands looks like this `[Wifi-Gen-Address]/operation?param=value`. For example if you want to set the red led to on, the command looks like this: `[Wifi-Gen-Address]/set?red=on`. If the Operation was successful completed the Server sends API_SUCCESS, which equals HTTP-Code 300. In the cause there was an error, it sends API_ERROR with HTTP-Code 400. 
 
## /set
Here you can change some basic function of the generator (for example Led States or frequency)
* `red=`: Sets the state of the red LED.Can either be _on_ or _off_ or a value between 0 and 1024, when you want to dim it with PWM.
* `green=`: Same params as for the red LED.
* `freq=` : Sets the Frequency (As a double) in Hz.
* `phase=`: Sets the phase in the "raw" format. Its an 5-bit value where each bit equals an specific phase step. You can combine it to get 32 different phase values.
* `mode=` : When set to _down_, the output of the AD9850 module will be deactivated (and it need less power). Set it to _up_ to reactivate output. 
