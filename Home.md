# Talking Actors

## Overview

`Talking Actors` is a FoundryVTT module that enhances your tabletop experience by enabling actors and narrators to "talk" in chat, with support for text-to-speech (TTS) integration. The module provides tools for immersive storytelling, including actor voice assignment, chat message enrichment, and compatibility with external TTS connectors.

## Features

- Actor and narrator chat message enrichment
- Integration with TTS connectors (e.g., ElevenLabs)
- Customizable voice settings per actor
- Context menu enhancements for chat and tokens
- Localized language support (English, German)
- Extensible architecture for additional TTS providers

## Installation

1. Install directly through Foundry's module manager or manually using this manifest URL: https://github.com/acd-jake/acd-talking-actors/releases/latest/download/module.json
2. Enable the module in your FoundryVTT game settings.

## Usage

### Configuration of voices for actors

The UI for configuring an actor's voice can be opened via a button in the title bar of the actor sheet.

In addition to the voice itself, additional settings for speech behavior can also be made here.

The UI and the setting options are provided by the TTS Connector and are described in more detail there.

## Configuration of a voice for a narrator

It is possible to specify a narrative actor in the module settings. This actor can serve as a narrator if voice output is not to be provided for a specific actor. This voice can then be used to narrate descriptions of locations or flashbacks, for example.

It is advisable to create an actor exclusively for this purpose and then specify the voice settings for this actor.

## Configuration

- Use the settings UI in FoundryVTT to configure TTS providers and voice options.
- For advanced customization, modify scripts in the `scripts/` directory.

## Extending

The module is not implemented for a specific TTS provider. Rather, it should be possible to use any provider. Therefore, no connection to a provider is implemented in the module itself—instead, there is a separate module (“acd-talking-actors-elevenlabs”) that must be installed separately to provide this connection.

To add support for new TTS providers:
- Implement a connector following the interface in `scripts/tts-connector-interface.js`.
- Register your connector using the hook “acdTalkingActors.registerTtsConnector” as follows:
```
Hooks.on("acdTalkingActors.registerTtsConnector", (mainModule, logger) => {
    mainModule.registerTtsConnector(new NewConnector(mainModule, logger));
    logger.info(`Registered NewConnector as TTS Connector.`);
});
```

## Troubleshooting

- Ensure your TTS Connector is properly installed and configured.
- Check the browser console for errors if TTS playback fails.
- Refer to the `README.md` for additional setup instructions.

## Credits

Developed by acd-jake. Contributions welcome!