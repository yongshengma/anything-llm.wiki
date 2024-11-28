In WSL you can just use the Linux setup, so all you need is

* NodeJS 18.13.0
* yarn

Then

`git clone https://github.com/yongshengma/anything-llm.git`

`cd anything-llm`

`yarn setup`

Now everything is set up and installed. You can edit `server/.env.development` with your settings and keys and to start the development you can run each of these commands in separate windows from the project root:

`yarn dev:server - starts backend`

`yarn dev:frontend - starts frontend`

`yarn dev:collector - stars documents collector`

For more info you can refer to
https://github.com/Mintplex-Labs/anythingllm-docs/issues/18
