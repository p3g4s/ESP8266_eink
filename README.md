# ESP8266_e-ink
How to connect a NodeMCU ESP8266 to an e-ink display

I did not find a satisfactory explanation (for stupid me) how to connect an e-ink display to an Arduino / NodeMCU.

My e-ink display is : 

WARNING ! ! ! ! !
Initially, I intended to connect my e-ink display to an Arduino Uno Board that I had around, for commodity reasons. Fortunately, I read a bit about the display and Arduino Uno board and realized that Arduino seems to output 5V on GPIO pins, while my e-ink display supports 3.3V...

After more reading, I understood that NodeMCU ESP8266 that I had around outputs 3.3V on GPIO pins.

Now do not get me wrong. You can use Arduino boards and this display, but voltage level adaptions are needed so that you do not burn your precious display.

