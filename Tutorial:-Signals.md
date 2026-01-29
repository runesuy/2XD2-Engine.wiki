# Signals

A signal, is a very basic, but handy class, effectively implementing the observer pattern.
It allows to link a function to the signal, that will be called when signal.emit() is called.

Connecting to a signal is done using

`void connect(SignalReceiver& receiver, const CallBack& callback);`

When the SignalReceiver is destroyed, it will automatically disconnect from the Signal, preventing dangling pointers.
**Node** already inherit from **SignalReceiver**.

`void disconnect(SignalReceiver& receiver)` disconnects all connected functions linked to receiver.

## Intended use:

Signals can be displayed as public members, allowing other nodes to easily connect to the signal.
After that, the class can emit the Signal when it wants, without needing to know what is connected to it.

## Example
```cpp
class Player : public Node {
public:
    Signal onDeath;
    ...
}

class ScoreCounter : public Node {
     ScoreCounter(const Player* player) {
         player.onDeath.connect(*this, [this]() {decreaseScore()})
     }
}
```