# whalegames.net

Landing page for whalegames.net plus client-side redirects for its subdomains. Served as static files from the `whalegames` droplet by Caddy. Pushing to `main` does not publish: run `~/whalegames-host/deploy.sh whalegames-site`.

| Host | Goes to |
|---|---|
| whalegames.net | this page |
| basho.whalegames.net | https://basho.dev |
| blockulator.whalegames.net | https://blockulator.com/#/games |
| discloud.whalegames.net | the same droplet (securedataresearch/dissociation) |
| tosim.whalegames.net | the same droplet (securedataresearch/tosim) |
| drunkenrobot.whalegames.net | separate app (SamReeves/drunken-robot) |
| sheep.whalegames.net | the same droplet (SamReeves/sheep) |

The colours are six sampled from the logo (`logo.webp`), set at the top of `index.html`: red `#aa4442`, blue `#2b647e`, gold `#dbb369`, navy `#0c273d`, foam `#c2e0e3`, parchment `#f5efdc`.

Each game's card is headed by a picture in `cards/` (800 × 420): the game's own share image where it has one, Thousand Oaks Simulator's title screen, and Golden Hunt's logo. Golden Hunt has no public page, so its card is not a link.
