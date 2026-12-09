# netadmindave's Home Assistant add-ons

A Home Assistant add-on repository.

[![Add repository to my Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fnetadmindave%2Fhassio_addons)

Or add `https://github.com/netadmindave/hassio_addons` under **Settings → Add-ons → Add-on Store → ⋮ → Repositories**.

## Add-ons

### [Portainer Agent](Portainer_Agent/)

Runs a Portainer agent on the Home Assistant host so that a Portainer server elsewhere can manage its Docker
containers. Visible only with **Advanced Mode** turned on in your profile.

The agent has full Docker API access, so **`agent_secret` is required**. Set the same secret on the Portainer
server, and do not expose port 9001 beyond your LAN. See [DOCS.md](Portainer_Agent/DOCS.md).

Running third-party containers on Home Assistant OS marks the installation as unsupported. This add-on is meant for
inspecting and debugging the host.

## License

Apache-2.0, see [LICENSE](LICENSE).
