**Unit tests** should be written such that only a single class is being tested at a time. If you are writing tests that cover input, output and everything in between, you are actually writing integration tests - which are useful, but should exist in a separate directory.

There is an incredibly helpful [video](https://www.youtube.com/watch?v=URSWYvyc42M) on minimizing unit tests while maximizing their value, which is summarized below for convenience.

We'll be using Jasmine to test our application. There's an amazing tutorial for it [here](https://evanhahn.com/how-do-i-jasmine/).

## Queries and Commands
There are two types of messages: **queries**, which are statements that return some value and don't change anything; and **commands**, which don't return anything and change some value.

Queries and commands are often conflated, and this is not necessarily bad practice. The best example of a message that is both query and command is popping an element from a stack or queue.

The origin of the message is also import to note: incoming, outgoing, and sent-to-self.

## What to Test and How
### Queries:
- Incoming: Make assertions about what the query returns.
```
def test_calculates_power_2
  result = calculate_power_2(3)
  assert(result, 9)
end
```
- Sent-to-self: DO NOT TEST; Only this object can see private methods, and if all the public method tests that use them pass, testing them is redundant.
- Outgoing: DO NOT TEST; Only the receiver of a message is responsible for assertions that involve state.

### Commands:
- Incoming: Make assertions about the direct public side effects of the command.
```
def test_set_cog  
  gear = Gear.new  
  gear.set_cog(27)  
  assert(27, gear.cog)  
end
```
- Sent-to-self: DO NOT TEST; Only this object can see private methods, and if all the public method tests that use them pass, testing them is redundant.
- Outgoing: expect to send the command.
```
def test_notifies_observers_when_cogs_change
  @observer = Mock.new
  @gear = Gear.new(chainring: 52, cog: 11, observer: @observer)

  @observer.expect(:changed, true, [52, 27])
  @gear.set_cog(27)
  @observer.verify
end
```