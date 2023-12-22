open890 is able to not only stream audio from the radio to your browser, but also use the Web Audio API in modern browsers to allow you to transmit audio from the comfort of your web browser!

## Technical Requirements

* There must be an open network path on UDP port `60001` in **BOTH** directions, from the computer running open890, to the TS-890S, and vice-versa.

On local networks, this is usually not a problem, but if you are using router-level port forwarding to access open890 on a home network while out on the road, there is a good chance that the reverse is not true - the RX audio UDP packets will likely not make it across whatever firewall you are behind (e.g. you are in a hotel on vacation)

The easiest way around this is to use a VPN service like ZeroTier to establish a secure connection to your home network, and then you won't need to mess around with any port forwarding.

## Radio Setup

### KNS Config

1. Go into `Menu -> KNS -> Config -> Audio Input Level` and set it to about 25.

### Audio Input Config

1. Hold the `DATA` button to access the audio modulation menu in the TS-890.
1. TX Method: SEND/PTT should have the Rear Audio input to "LAN". Ensure DATA VOX is OFF. Other settings can be kept as-is.

It should look like this:

![20231217_140836](https://github.com/tonyc/open890/assets/10182/9bf6b0eb-7146-4220-a777-3177a96724c2)

## Computer Setup

1. Plug in a microphone, and adjust the audio level to about mid-range in your OS.

## Testing

