## Audiotica Plugin SDK

The SDK helps developer extend the Audiotica app in various ways.  There are various plugins types, each with their own purpose.


### [Plugin Types](https://github.com/zumicts/Audiotica/wiki/%5BAP-SDK%5D-4.-Plugin-Types)

#### Metadata providers

What makes Audiotica so special is how it is self sustain, it doesn't rely on one server to gather is data.  To take this feature to another level, developers can create metadata providers for specific services.
***
#### Mp3 Providers

The match engine is not in charge of gathering links but filtering possible matches out of the results the mp3 services provide.  This makes it possible for developers to build mp3 providers without worrying about filtering or sorting matches.

#### Lyrics

Creating a lyrics provider plugin allows for fallback when the player tries to find lyrics. The user can sort all the providers according to what best suits their needs.
***
#### Triggered

These are trigger in different circumstances and don't provide metadata.

## The Integrated Development Environment (IDE)

To helps developers go from idea to plugin ASAP, the Audiotica Plugin Studio was created.  Comes pack with templates for the various types, allows for testing without having to deploy to a machine and create packages that are ready for deployment or publishing to the store.

## Documentation

Before diving it, developers are advice to to read the documentation to find what is possible and what are best practices.