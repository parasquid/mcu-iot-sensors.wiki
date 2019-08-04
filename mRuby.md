``` ruby
class Blinky
  include ESP32::GPIO

  def initialize
    @led = GPIO_NUM_2
    pinMode(@led, OUTPUT)
  end

  def run
    loop {
      digitalWrite(@led, HIGH)
      ESP32::System.delay(1000)
      digitalWrite(@led, LOW)
      ESP32::System.delay(1000)
    }
  end
end

Blinky.new.run
```