An organization represents a group of users. Each organization will generate an individual CA certificate that will be used to generate certificates for the users in the organization. Organizations should be used to delegate server access to groups of users. Organizations can be attached to multiple servers and servers can have multiple Organizations attached.

## Settings

##### Name
Name of organization.

## Debugging

Holding shift or ctrl and clicking the green "Organization" label will display the org id and user ids. The server and server link users will also be displayed. These hidden users are used for running servers and connecting linked servers, removing the users could disrupt server connectivity.