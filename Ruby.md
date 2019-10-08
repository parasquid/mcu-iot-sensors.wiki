# pigpiod

* https://github.com/nak1114/ruby-extension-pigpio

## Examples

``` ruby
require "pigpio"
include Pigpio::Constant

pi = Pigpio.new

unless pi.connect
  puts "Unable to connect to the pigpiod daemon."
  puts "Maybe you need to run: sudo pigpiod ?"
  exit -1
end

led = pi.gpio(17)
led.mode = PI_OUTPUT
led.pud = PI_PUD_OFF

# make sure we exit gracefully on ctrl-c
trap "SIGINT" do
  puts "Exiting"
  led.write 0
  pi.stop
  exit 130
end

loop do
  led.write 1
  sleep 1
  led.write 0
  sleep 1
end
```