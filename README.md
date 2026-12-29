# CharacterModels

Optional runtime data for CharacterKit 4.2.1. The SDK, artwork sources, developer credentials and user feedback are excluded. The host needs access to the SDK.

| ID | Additional files under Packs/4.2.1 |
| --- | --- |
| capybara | AnimalResidents/chkit-capybara.usdz and its .json.lzfse motion data |
| longhairCat | AnimalResidents/chkit-longhair-cat.usdz and its .json.lzfse motion data |
| snowcapCat | Skins/jindo.ckskin.lzfse, shared with White Jindo |
| bellhop, black.2d (Lune) | Built from shared SDK data and code. Enable the ID when selecting the package. |

The index covers compatibility with the whole cast. This repository supplies the optional model files only. The other entries describe the base SDK. Check the index against the SHA-256 in the SDK's Runtime/CharacterAssets.lock.json before using its file sizes and SHA-256 values. Pin the tag when downloading.

With CharacterKit 4.2.1 and the local CharacterForge exporter in sibling directories, run this from CharacterForge to build a local Swift package with all five additions.

```sh
./script/download-cast.sh ~/AppPackages/CharacterKit bellhop snowcapCat black.2d capybara longhairCat
```

Assets © Axient Inc. Third-party notices are in BipedNotices.txt. Distribution of these files does not grant a license to the private SDK.

## Runtime/v1

The four-model runtime uses catalog.json to check for updates. Each catalog
contains a signed payload, a monotonically increasing generation, and a
SHA-256 and size for every optional data file. Immutable objects are shared
by models. Existing RealityKit payloads retain their original paths. Generation
2 changes Jindo and Snowcap to a smaller lossless skin encoding.
Only the SDK host can execute playback. The data repository contains no code
to load into an app. Keep the public verification key in the trusted SDK.
