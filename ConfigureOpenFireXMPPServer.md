# Configuring the Openfire XMPP Server

In general, any standard compliant XMPP server can be used. Since we relying on the Smack client libraries by <a href="http://www.igniterealtime.com" target="_blank">Ignite Realtime</a>, we have used their <a href="http://www.igniterealtime.org/projects/openfire/index.jsp">OpenFire</a> server so far and we highly recommend it. To install the server:

  1. <a href="http://www.igniterealtime.org/downloads/index.jsp#openfire">Download Openfire</a> for your platform of choice and install it locally to your machine.
  1. Under 'bin' in the installation directory, start the `openfired` executable.
  1. An HTTP server is now available locally on port 9090. Hit that port with the browser.
  1. Go through the configuration steps in the web interface: selected the _Embedded Database_ for simplicity.
  1. At the end of the configuration process, it (the current version 3.6.4) prompts you to login to the admin console, but the password you selected doesn't work. Just kill the server and start it again, it will work.

Once the server is properly installed, the next step is configuring users and/or chat rooms so that peers can see each other. There are two ways that peers A and B can connect:

  1. Both A and B are registered users and they are in each other's roster (i.e. list of "friends").
  1. There is a chat room to which both A and B are participants.

Users and chat rooms can be configured with the web interface of Openfire. The names and passwords that you choose will have to be provided to HyperGraphDB (configuration files or whatever UI sits on top). Since the HyperGraphDB P2P API doesn't offer means to manage rosters, they need to be administered directly with the server web console, or by some other means. Hence option 2, creating a chat room, is easier to get started. But for a fine-grained connectivity control (who talks to who), option 1 is better.

By default, the server allows peers to create their accounts automatically or to login anonymously. The HyperGraphDB API lets you do that as well. That is, if automatic registration is enabled, you can just pass in a username and a password to the API and if it can't login, it will create an account with that username and password.