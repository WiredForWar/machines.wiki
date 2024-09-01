## LAN Game

Connection establishment

- [void NetINetwork::initHost(bool asServer)](https://github.com/WiredForWar/machines/blob/97f001d622cea1a677c674ed3f6babecc39fb21b/src/libdev/network/netinet.cpp#L241)
- then client sends its name: [netinet.cpp:455](https://github.com/WiredForWar/machines/blob/97f001d622cea1a677c674ed3f6babecc39fb21b/src/libdev/network/netinet.cpp#L455)
- server considers it as join message, and replies with `UpdatePlayers` and `UpdateGameSettings`: [machgui/strtdata.cpp:432](https://github.com/WiredForWar/machines/blob/97f001d622cea1a677c674ed3f6babecc39fb21b/src/libdev/machgui/strtdata.cpp#L432)
