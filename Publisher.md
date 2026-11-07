This document walks through the happy path of a Moqtopus Publisher, from establishing a connection with a relay to registering a track, accepting a subscription, and publishing objects. Each description comes with a diagram, which shows how application API calls and incoming relay messages flow through the main classes, and how those classes interact with MsQuic to send and receive data.

