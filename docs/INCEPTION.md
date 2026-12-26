```html
<TELEWAXOR> сделать чтоль слопом прогу CHATICK_MONSTRUOZ для ирц и жабера в одном,
со всякими и2п хостингами картинок и прочего
<TELEWAXOR> чтоб на телегу отдалённо похоже было
<TELEWAXOR> правда на quasar я заебусь всё интегрировать
<ffi> TELEWAXOR давай в личке обсудим
<TELEWAXOR> ffi, обсуждай, запишу
<TELEWAXOR> ffi, потом лог в доки скину
<TELEWAXOR> по логам слоп построит код
<ffi> TELEWAXOR ircv3

implement a chat superapp for i2p, onion, and yggdrasil, and maybe other networking means
in the future, according to this doc

use quasar and nvm, install all these

add community-server-gateway app as a docker compose using postgresql with
community-server-gateway-admin web utility allowing to:
1. 'backup all postgresl data with all other state data
   (create and download a restore point file)' and
2. 'restore all postgresql data with all other state data
   (apply a restore point file) (erase current state)' and
3. 'migrate all (code and data) to the latest version of
   community-server-gateway apps (server app & admin webapp)'
```

