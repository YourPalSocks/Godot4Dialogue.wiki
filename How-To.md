## Creating dialogue chunks
A dialogue object is broken into 3 distinct components:
| Object Component | Definition |
| ------| ------ |
| Label | Identifying name of the chunk |
| Text | Lines to appear in the dialogue box |
| Options | **(Optional)** Various settings for this dialogue object |

### Label
The **Label** of a Dialogue Object acts as its ID. Each Dialogue Object should have a unique ID per-file to avoid mixing up which object is used. The label is used by [`ActivateDialogue.cs`](https://github.com/YourPalSocks/Godot4Dialogue/wiki/API#ActivateDialogue) and various built-in events to load certain objects from a file. This allows multiple dialogue objects to occupy one file.
```yaml
basic_chunk:
  text:
    - 'This is text'
```
> A dialogue chunk containing a line of dialogue, the Label is `basic_chunk`.

### Text
The **Text** of a Dialogue Object is the core of the object, being the lines that are ultimately displayed on-screen. The text section must be a list of strings. Arrays in YAML are denoted as indented lines starting with a hyphen (-). Use the `text` key to denote the text array of an object.
```yaml
tutorial:
  text:
    - 'Welcome to my super awesome game!'
    - 'Hints will show up like this in the window below'
```
> A dialogue chunk containing 2 lines of dialogue. `text` is a child of the chunk labeled `tutorial`. 
#### Speaker text
Each line of `text` can be given a 'speaker' prefix, that displays that prefix in a separate box above the main dialogue box. This is most commonly used to show who is speaking the line of dialogue. The Speaker is split from the rest of the line of dialogue by using a double colon (::) as such:
- `<Speaker>:<Text>`

This splitting process is automatically taken care of in the Dialogue Manager class.
```yaml
tutorial_speaker:
  text:
    - 'Narrator::Welcome to my super awesome game!'
    - 'Narrator::Hints will show up like this in the window below'
```
> The same dialogue chunk seen above, but each line now has the `Narrator` speaker prefix, separated by a colon (:).

Assigning a speaker is totally optional. If no colon could be found, the Dialogue Manager will automatically assign an empty speaker.

### Options
The **Options** of a dialogue object change different settings of the object. Currently, the only built-in option type is Event (described in the next section). Use the `options` key to denote the options dictionary of an object.
```yaml
tutorial_pt1:
    text:
    - 'To move, use the W,A,S,D keys.'
    options:
        event:
            type: 'Transition'
            name: 'tutorial_pt2'
```
> A dialogue chunk containing a Transition event, listed under the `options` key.

A chunk of dialogue can have multiple options at once.
```yaml
test:
  text: 
    - 'Me:This is text'
  options:
    event:
      type: 'Choice'
      name: 'test_choice'
    event:
      type: 'Wait'
      line: 2
      time: 3
```
> A dialogue chunk containing two events: a Wait event and a Choice event. Both are listed under the `options` key.

### Events
An **Event** is a broad term for a data object that triggers certain code to run when a condition is met when a chunk of dialogue is active. Specifically, events are structs that inherit the [`IDialogueEvent`](https://github.com/YourPalSocks/Godot4Dialogue/wiki/API#IDialogueEvent) interface. More about this struct is discussed on the API page.

## Built-In Events
There are a number of built-in dialogue events you can use. Each has different uses and must be set up in a different way.

### Transition Event
**Transition events** are used to queue up another dialogue chunk when the current one has finished, playing the two back-to-back. This can be used in tandem with the **Choice Event** to create dialogue trees that diverge and converge with different choices. To denote a Transition event, use the 'Transition' event `type`.

A transition event must have two properties:
- `type: 'Transition'`: Denotes this event as a Transition event.
- `name: <chunk name>`: The Label of the dialogue chunk to transition to.
```yaml
tutorial_pt1:
    text:
    - 'To move, use the W,A,S,D keys.'
    options:
        event:
            type: 'Transition'
            name: 'tutorial_pt2'
```
> A dialogue object labeled `tutorial_pt1` with a Transition event. When this dialogue instance ends, the `tutorial_pt2` chunk will be activated.

### Wait Event
**Wait events** are used to insert dramatic pauses between lines of dialogue in a chunk. To denote a Wait event, use the 'Wait' event `type`.

A wait event must have three properties:
- `type: 'Wait'`: Denotes this event as a Wait event.
- `line: <int>`: The (1-indexed) line to trigger the waiting
- `time: <int>`: The amount of time (seconds) to wait.
```yaml
dramatic_pause:
  text: 
    - 'Luke...'
    - 'I am your Father'
  options:
    event:
      type: 'Wait'
      line: 1
      time: 3
```
> A dialogue object labeled `dramatic_pause` with a Wait event. After the `Luke...` line is typed out, the next line cannot be loaded for 3 seconds.

### Choice Event
**Choice events** use the built-in [`Choice Box`](https://github.com/YourPalSocks/Godot4Dialogue/wiki/API#ChoiceBox) to prompt the user to select a dialogue option between a set amount. Choice events are the most powerful built-in event, allowing what would be a linear dialogue sequence to become a sprawling tree. To denote a Choice event, use the 'Choice' event `type`.

Choice events are different in that they are loaded as separate chunks all together, with their own format to follow:
```yaml
test_choice:
  choices:
    - 'Option 1'
    - 'Option 2'
    - 'Option 3'
  results:
    - 'test_choice_result_a'
    - 'test_choice_result_b'
    - 'test_choice_result_c'
```
> A choice event chunk labeled `test_choice` containing 3 options.

A choice chunk contains two arrays: `choices` and `results`.
- `choices <array[string]>`: The various choices displayed to the user
- `results <array[string]>`: The dialogue chunks corresponding to each choice.

A choice event must have 3 properties:
- `type: 'Choice'`: Denotes this event as a choice event.
- `name: <string>`: The label of the choice chunk to load.
```yaml
test:
  text: 
    - 'Me::This is text'
    - 'Me::Test text'
    - 'Text?'
  options:
    event:
      type: 'Choice'
      name: 'test_choice'
```
### Multiple Events
As mentioned above, multiple events can occur during the same dialogue chunk. To do so, you can list the events under the options key, using the required properties of each event as described above. Each subsequent event will require it's key to be unique, as per the YAML standard. As of v1.0.1 this has now been accounted for by instead making sure the option contains the word "event".
```yaml
test:
  text: 
    - 'Me::This is text'
    - 'Me::Test text'
    - 'Text?'
  options:
    event:
      type: 'Wait'
      line: 2
      time: 2
    event1:
      type: 'Choice'
      name: 'test_choice'
```
> A dialgoue chunk that waits on line 2, then displays a choice at the end of line 3.