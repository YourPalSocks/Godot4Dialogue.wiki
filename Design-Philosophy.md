## Easy and Intuitive
Dialogue scenes should be easy to write and easy to string together, it should make sense at-a-glance. To achieve this goal, this system has the following design decisions:
- **Easy to Read**: The [YAML](https://yaml.org/) (YAML ain't Markup Language) format was chosen due to having the easy digestibility of other formatted text files like JSON, while using an indent-sensitive format to reduce file clutter.
- **Dialogue as Objects**: Each dialogue chunk (more below) is treated as an object. Events, special dialogue chunks, can string these chunks together as a sequence or as a large tree of branching decisions.
- **Extensible**: It should be just as easy to modify the system to fit the unique needs of an individual project. The Events system contains minimal overhead, allowing for the easy creation of custom events.

## Dialogue as Pieces
Dialogue pieces are divided into two distinct general types: **chunks** and **events**.
### Chunks
Chunks are run-of-the-mill pieces of dialogue, minimally containing a sequence of lines and a name:
```yaml
basic_chunk:
  text:
    - 'This is text'
    - 'Test text'
    - 'Text'
```
> A sample dialogue chunk named `basic_chunk`, that contains 3 lines of dialogue, signified by the 'text' key
### Events
Events are specially formatted dialogue chunks that can trigger special interactions (opening a choice selection or text input box, a dramatic pause, etc). There are a handful of built-in event types, but they all generally follow the same format.
An event must first be created as its own chunk:
```yaml
basic_choice:
  choices:
    - 'Subchoice 1'
    - 'Subchoice 2'
  results:
    - 'choice_result_a'
    - 'choice_result_b'
```
> An example Choice box event named `basic_choice`
Then, that event must be added to the 'options' key of a chunk:
```yaml
basic_chunk:
  text:
    - 'This is text'
    - 'Test text'
    - 'Text'
  options:
    event:
      type: 'Choice'
      name: 'basic_choice'
```
> The same `basic_chunk` chunk created before, but now with the `basic_choice` event attached