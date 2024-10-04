Welcome to the music-keys-demo wiki!

```mermaid
classDiagram
    class MidiInstrument {
        +void playNotes(List~int~ notes)
        +void stopNotes(List~int~ notes)
        +void initialize()
        +void setInstrument(String instrument)
        +void setKey(String key)
        +void setScale(String scale)
        +void setOctaves(int numberOfOctaves)
        +void receiveNoteOn(int note)
        +void receiveNoteOff(int note)
    }

    class Button {
        +String label
        +List~int~ noteNumbers
        +void onPress()
        +void onRelease()
        +void lightIndicator(bool state)
    }

    class MidiManager {
        +void sendNoteOn(List~int~ notes)
        +void sendNoteOff(List~int~ notes)
        +void connectToDevice()
        +void receiveMIDIMessage(MIDIMessage message)
    }

    class App {
        +List<Button> buttons
        +MidiInstrument midiInstrument
        +bool chordMode
        +String selectedInstrument
        +String selectedKey
        +String selectedScale
        +int numberOfOctaves
        +void build()
        +void initState()
        +void toggleChordMode()
        +void selectInstrument(String instrument)
        +void selectKey(String key)
        +void selectScale(String scale)
        +void setNumberOfOctaves(int octaves)
        +void handleMIDIInput(int note, bool isNoteOn)
    }

    App --> Button : contains
    App --> MidiInstrument : uses
    MidiInstrument --> MidiManager : interacts
    Button --> MidiManager : sends commands
    MidiManager --> App : sends MIDI messages


```