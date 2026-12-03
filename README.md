# Garden Light System

For security reasons, the connectivity data (usernames / passwords) have been removed from the code

This code will run on an ESP32 connected to two PIR sensors and a ledband.
Once it's connected, the esp32 will get the sunset and sunrise hours of the location it's in (here the coords are for Bucharest). Then it will calculate it's activity hours (namely sunset + 30 mins, sunrise + 30 mins).

If it detects movement during that time, it will activate the part of the ledband that corresponds to the sensor. Then, based on wether or not it's day or not, it will color the leds in a specific color.

If the user wants to activate the lights while outside of the activity hours, it can use Google Assistant to send a command through IFTT, which will then make the system 'active' for 5 minutes.