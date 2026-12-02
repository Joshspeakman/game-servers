# Running a server on Fly.io

Fly builds the image on its own machines: no Docker needed here. You need a Fly.io account and `flyctl`
(fly.io/docs/flyctl/install), signed in with `flyctl auth login`.

1. Copy the server's folder somewhere of your own (or fork this repository) and open a terminal in it:
   `cd servers/<server>`.
2. In `fly.toml`, set `app` to a name of your own (it becomes `<name>.fly.dev` and must be free on Fly) and
   `primary_region` to the region nearest your players (`flyctl platform regions`). For TimeSplitters' server, copy
   `fly.toml.template` to `fly.toml` first (or run its `deploy.sh`, which asks and does all of this).
3. Create the app without deploying: `flyctl launch --copy-config --no-deploy`
4. Deploy it as exactly one machine (rooms live in its memory): `flyctl deploy --ha=false`
5. Give it a dedicated IPv4 address (games' TCP and UDP need one; Fly bills it monthly): `flyctl ips allocate-v4`

Players then paste `<name>.fly.dev` into their launcher (the game's own port is the default, so none is typed).
The UDP servers (Delta Force, TimeSplitters) bind Fly's `fly-global-services` address by themselves.

To update a server later, deploy again from the new folder: `flyctl deploy --ha=false` (open rooms close).
