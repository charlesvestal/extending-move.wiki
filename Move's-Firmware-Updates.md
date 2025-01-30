Move uses swupdate to deliver updates, by requesting from one of two endpoints:

https://hardware-updates.ableton.com/api/v1/update/move-beta/

or https://hardware-updates.ableton.com/api/v1/update/move-stable/

By appending the current version of the device, you will get information about the latest available version for that device. For instance:

https://hardware-updates.ableton.com/api/v1/update/move-stable/1.1.3/

returns 

```
{"id":295,"version":"1.2.1","created":"2025-01-15T15:10:15.513772","product":"move-stable","mandatory":false,"updatefiles":[{"id":535,"path":"move-stable/1.2.1/update.swu","url":"https://cdn-hardware-updates.ableton.com/aks-hardwareupdates-files/update-server/artifacts/move-stable/1.2.1/update.swu","filename":"update.swu","update_rel":{"id":295,"version":"1.2.1","created":"2025-01-15T15:10:15.513772","product":"move-stable","mandatory":false}},{"id":536,"path":"move-stable/1.2.1/combo-update.swu","url":"https://cdn-hardware-updates.ableton.com/aks-hardwareupdates-files/update-server/artifacts/move-stable/1.2.1/combo-update.swu","filename":"combo-update.swu","update_rel":{"id":295,"version":"1.2.1","created":"2025-01-15T15:10:15.513772","product":"move-stable","mandatory":false}},{"id":537,"path":"move-stable/1.2.1/info.json","url":"https://cdn-hardware-updates.ableton.com/aks-hardwareupdates-files/update-server/artifacts/move-stable/1.2.1/info.json","filename":"info.json","update_rel":{"id":295,"version":"1.2.1","created":"2025-01-15T15:10:15.513772","product":"move-stable","mandatory":false}}]}
```

> The referenced files are standard swupdate files, which contain encrypted update payloads. While the symmetrical key for decryption can be found on the Move itself, and the contents do end up decrypted on the accessible filesystem in the end, decryption or circumventing this decryption is outside the scope of this wiki (and maybe against the law, depending on your location).

Once the files have been decrypted, you can extract them to find the CoreLibrary updates as well as a .ext4 file containing partitions related to the update:

- `vda1` is EFI information, containing alpine and boot efi images
- `vda2` is swap
- `vda3` is some version of the root filesystem, and a smaller partition, maybe just the updated files?
- `vdb` is the full root filesystem

