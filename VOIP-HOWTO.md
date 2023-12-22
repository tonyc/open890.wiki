open890 is able to not only stream audio from the radio to your browser, but also use the Web Audio API in modern browsers to allow you to transmit audio from the comfort of your web browser!

## Network Requirements

* There must be an open network path on UDP port `60001` in **BOTH** directions, from the computer running open890 to the TS-890S, and vice-versa.

On local networks, this is usually not a problem, but if you are using router-level port forwarding to access open890 on a home network while out on the road, there is a good chance that the reverse is not true - the RX audio UDP packets will likely not make it across whatever firewall you are behind (e.g. you are in a hotel on vacation)

The easiest way around this is to use a VPN service like ZeroTier to establish a secure connection to your home network, and then you won't need to mess around with any port forwarding.

## Radio Setup

### KNS Config

1. Go into `Menu -> KNS -> Config -> Audio Input Level` and set it to about 25.

### Audio Input Config

1. Hold the `DATA` button to access the audio modulation menu in the TS-890.
1. TX Method: `SEND/PTT` should have the `Rear` audio input set to `LAN`. 
1. Ensure `DATA VOX` is OFF.
1. Other settings can be kept as-is.

It should look like this:

![20231217_140836](https://github.com/tonyc/open890/assets/10182/9bf6b0eb-7146-4220-a777-3177a96724c2)

## Computer Setup

* Plug in a microphone, and adjust the audio level to about mid-range in your OS.
* In open890, click the red "VOIP Mic: OFF" button at the top of the screen, and it will turn green. This button is effectively a mute toggle for your microphone:

![2023-12-22_712b](https://github.com/tonyc/open890/assets/10182/dffa6138-7f94-4013-ac99-3081694c69bd)

* You will be prompted by your browser for permission to access the microphone: 
![2023-12-22_2519](https://github.com/tonyc/open890/assets/10182/f2cbb111-316d-4c30-a0f8-a0aed90ce729)

* **Be sure to select the correct microphone device.** If you have your TS-890 plugged into USB on the same computer running open890, it will show up as a device as well. Do not select `USB AUDIO CODEC`, as it will cause feedback!

## Testing

You should be set to transmit audio now, but it's always good to check the audio levels. If you can, switch to a dummy load.

Pressing SEND should put the radio into TX mode, and you should now see modulation while you speak into the mic. Pressing SEND a second time will stop transmission.

If it seems like the microphone levels are too high, you can either drop them further in your OS audio settings, or also make adjustments in the radio's KNS menu (`Menu -> KNS -> Config -> Audio Input Level`)

If you aren't getting any modulation while speaking, either the microphone levels are too low, or there is not a clear network path on UDP port 60001 from open890 to the radio.

Once you are happy with the audio setup, you're all set to make contacts through your web browser!