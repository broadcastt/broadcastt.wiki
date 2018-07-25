Applications can have infinity number of channels.

They are special filters for data. With tem you can create different streams of information.

Channels are created on the fly during subscription, which means they don't have to be initialized.

### Types
* [Public](#public-channel): anyone can subscribe.
* [Private](#private-channel): Your system grants access to the users to be able to subscribe.
* [Presence](#presence-channel): Your system grants access and data to the users to be able to subscribe and share information on subscription, which will be sent to all other subscribers of the channel.

## Public channel

Public channels do not require authorisation. Anyone can access which means you can share any public information.

### Events
* Subscribe
* Unsubscribe
* Listen

## Private channel

Private channels do require authorisation. Access is restricted by your system which means you can share confidential information on this type of channel.

The authentication occurs via a HTTP Request to a configurable authentication url which is executed via AJAX.

> Private channels must be prefixed with "private-"

> Private channel requires authorisation

### Events
* Subscribe
* Unsubscribe
* Listen

## Presence channel

Presence channels do require authorisation. Access is restricted by your system which means you can share confidential information on this type of channel.

The authentication occurs via a HTTP Request to a configurable authentication url which is executed via AJAX. The developer can provide additional information about that user in the response to the HTTP authentication request, which can then be used within your application.

Presence channels can be used for any kind of application which requires the client to share additional information about them self eg. chat rooms, collaborator tools, competitions.

> Presence channels must be prefixed with "presence-"

> Presence channel requires authorisation

### Events
* Subscribe
* Unsubscribe
* Joining
* Leaving
* Here
* Listen